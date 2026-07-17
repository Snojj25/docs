# Voice Cloning — Implementation Plan

**Date:** 2026-04-16
**Goal:** Let users record a 3–10s audio clip in the Android app, upload it, and have the OmniVoice TTS model speak future responses in that cloned voice.

---

## Decisions (locked in by user)

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | Reference clips stored on **local volume on the voice VM** | Simple, fast. Loss = re-upload. No GCS bucket. |
| 2 | **Global voices** (no per-user scoping) | Simpler MVP. Multi-user comes later. |
| 3 | **3–10 second** reference clips | Per OmniVoice docs — longer degrades quality. |
| 4 | **No text/transcript storage** — Whisper auto-transcribes at upload time | Skip persistent ref_text storage. Pay the Whisper cost ONCE at upload (cached into the prompt). |
| 5 | **Pre-compute and cache `VoiceClonePrompt`** at upload time | Major perf win — see "Caching Strategy" below. |
| 6 | **No consent / safety enforcement** | MVP. Add later. |

---

## Caching Strategy — the key technical insight

OmniVoice exposes a first-class `create_voice_clone_prompt()` API that returns a serializable `VoiceClonePrompt` dataclass:

```python
@dataclass
class VoiceClonePrompt:
    ref_audio_tokens: torch.Tensor   # encoded audio codec tokens (C, T)
    ref_text: str                    # transcription (or "" if Whisper-omitted)
    ref_rms: float                   # loudness reference
```

**At upload time (once per voice):**
1. Decode WAV → run silence trimming → run audio codec encoder → optionally run Whisper ASR
2. Pack into `VoiceClonePrompt`
3. Save with `torch.save(prompt, "/data/voices/{voice_id}.pt")`

**At synthesis time (every request):**
1. `torch.load("/data/voices/{voice_id}.pt")` (fast — just deserialize a small tensor)
2. `model.generate(text=..., voice_clone_prompt=prompt)` — skips ALL audio encoding, ASR, silence removal

In-memory LRU cache the loaded prompts so we don't even hit disk on hot voices.

**Source:** confirmed in `omnivoice/models/omnivoice.py:85` (`VoiceClonePrompt`), `:587` (`create_voice_clone_prompt`), `:921` (the skip-encoding branch when `voice_clone_prompt` is passed).

---

## Storage Layout (voice VM)

```
/data/voices/                          # persistent volume on voice VM
  ├─ {voice_id}.pt                     # serialized VoiceClonePrompt
  ├─ {voice_id}.wav                    # original upload (kept only for re-encode if model upgrades)
  └─ index.json                        # {voice_id: {name, created_at, duration_s}}
```

`voice_id` = `vc_` + 12-char random hex (e.g., `vc_a3f1b2c4d5e6`). Easy to differentiate from preset voice names like `fable`.

---

## API Changes

### 1. voice-agent (`voice-agent/deploy/omnivoice/server.py`)

**New endpoints:**

```
POST   /v1/voices              multipart: name, audio_file → {id, name, created_at}
GET    /v1/voices                                          → [{id, name, created_at, duration_s}, ...]
DELETE /v1/voices/{voice_id}                               → 204
```

**Modified endpoint:**

`POST /v1/audio/speech` — `voice` field accepts EITHER:
- A preset name (`fable`, `shimmer`, `echo`, `onyx`) → existing instruct path
- A clone ID (`vc_...`) → load cached `VoiceClonePrompt`, pass as `voice_clone_prompt=`

Branching in `synthesize_speech()`:
```python
if req.voice.startswith("vc_"):
    prompt = _load_voice_prompt(req.voice)  # LRU-cached
    audio = model.generate(text=req.input, voice_clone_prompt=prompt, speed=req.speed)
else:
    instruct = _resolve_instruct(req.voice)
    audio = model.generate(text=req.input, instruct=instruct, speed=req.speed)
```

### 2. TTS-service (`TTS-service/server/src/tts_server/`)

- `OmniVoiceBackend.synthesize_sentence()` — no change needed; already passes `voice` through to voice-agent.
- Add new pass-through endpoints:
  - `POST /v1/voices` → proxies multipart upload to voice-agent
  - `GET /v1/voices` → proxies list (and merges with preset voices in the existing `/v1/voices` response)
  - `DELETE /v1/voices/{voice_id}` → proxies delete

### 3. Orchestrator (`orchestrator/service/main.py`)

- Add `POST /v1/voices` (proxy to TTS-service) — accepts `multipart/form-data` from Android.
- Add `GET /v1/voices` (proxy).
- Add `DELETE /v1/voices/{voice_id}` (proxy).
- `POST /v1/voice/converse` — no change needed; `voice` field already accepts arbitrary string, just forwards.

### 4. Android (`Claude-Auto/`)

**New UI: "Add a voice" screen**
- Tap-and-hold record button (or 5s countdown → auto-stop at 10s max)
- Show waveform / duration
- Text input for voice name
- Upload → store returned `voice_id` locally
- Optimistic add to voice picker

**Voice picker changes** (`SettingsFragment.kt`)
- Spinner now lists: presets + saved cloned voices (dynamic from local storage)
- "Add new voice…" item at the bottom of the spinner
- Long-press cloned voice → delete option

**API client** (`ClaudeApiService.kt`)
```kotlin
@Multipart
@POST("v1/voices")
suspend fun uploadVoice(
    @Part("name") name: RequestBody,
    @Part audio: MultipartBody.Part
): Response<VoiceUploadResponse>

@GET("v1/voices")
suspend fun listVoices(): Response<VoicesListResponse>

@DELETE("v1/voices/{voice_id}")
suspend fun deleteVoice(@Path("voice_id") voiceId: String): Response<Unit>
```

---

## Implementation Phases

Each phase ends with something testable. Stop and verify before moving on.

### Phase 1 — Voice-agent server: core cloning support
- Add `/v1/voices` POST/GET/DELETE
- Add `_load_voice_prompt()` with LRU cache (functools.lru_cache or cachetools)
- Modify `synthesize_speech()` to branch on `vc_` prefix
- Add `Whisper` dependency (already pulled in by omnivoice — verify)
- Persist to `/data/voices/`
- Add Docker volume mount for `/data` in deployment
- **Test:** `curl` upload a sample WAV, then `curl` /v1/audio/speech with the returned voice_id, verify cloned audio plays

### Phase 2 — TTS-service pass-through
- Add proxy endpoints in `routes.py`
- Update `OmniVoiceBackend` if needed (probably not)
- Merge cloned voices into `/v1/voices` response alongside presets
- **Test:** hit TTS-service endpoints, confirm they reach voice-agent and return correctly

### Phase 3 — Orchestrator pass-through
- Add proxy endpoints in `main.py`
- **Test:** end-to-end via curl: orchestrator → TTS-service → voice-agent

### Phase 4 — Android UI
- "Add a voice" screen with audio recorder (existing recording infra in app already)
- Voice picker dynamic list
- Upload + delete flows
- Persist cloned voice list locally (for offline picker rendering)
- **Test:** in the car, record a 5s clip, set as voice, ask Claude something, hear cloned response

---

## Risks / Open Questions

1. **Disk persistence on voice VM** — does the current voice VM deploy have a persistent volume, or is `/data` ephemeral on restart? **Action: check `voice-agent/gcp-command.txt` and the GCE config when starting Phase 1.**
2. **Whisper download size** — first-time ASR will pull a Whisper model. Bake it into the Docker image or accept a one-time cold start? **Recommend: bake into Dockerfile.**
3. **Voice ID enumeration in Android** — picker needs to call `GET /v1/voices` on app start. Cache locally to avoid blocking the UI.
4. **Concurrent uploads** — file write to `/data/voices/` should be atomic (write to `.tmp`, rename) to avoid half-written prompts. Trivial fix, just don't forget.
5. **Reference clip too short / silent** — voice-agent should validate `duration >= 3.0` before encoding. Return a clean 400 if too short.

---

## Out of Scope (deferred)

- Per-user voice scoping (currently global)
- Consent recording / safety gating
- Voice cloning across languages (model supports it but quality varies)
- GCS-backed storage
- Voice library sharing between users
- Re-cloning UI (user just deletes + re-uploads if they want a redo)

---

## File-Level Diff Summary

| File | Change |
|------|--------|
| `voice-agent/deploy/omnivoice/server.py` | +3 endpoints, +cache, +branching in synth |
| `voice-agent/deploy/omnivoice/Dockerfile` | +volume mount, +Whisper model preload |
| `voice-agent/deploy/omnivoice/requirements.txt` | verify whisper transitive dep |
| `TTS-service/server/src/tts_server/api/routes.py` | +3 proxy endpoints, merge in /v1/voices |
| `orchestrator/service/main.py` | +3 proxy endpoints |
| `Claude-Auto/core/src/main/kotlin/.../ClaudeApiService.kt` | +3 API methods + DTOs |
| `Claude-Auto/app/src/main/kotlin/.../SettingsFragment.kt` | dynamic voice list, delete UI |
| `Claude-Auto/app/src/main/kotlin/.../` | new "Add Voice" Activity/Fragment |
| `Claude-Auto/app/src/main/res/layout/` | new layout for record screen |
