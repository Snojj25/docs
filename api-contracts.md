# Cross-Service API Contracts

Every wire contract in the super-app that spans more than one repo. Per-repo internals live in each repo's `docs/api-reference.md`; this page is the **between-the-repos** view. If a contract on this page changes, both the originating and receiving repo's `docs/api-reference.md` must be updated **and so must this file** (see [`/CLAUDE.md`](../CLAUDE.md) § "Cross-repo change protocol").

> **Proposed direction:** [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md) proposes slimming the orchestrator into a use-case-agnostic Agent Gateway and moving Studij into its own repo/service. Several contracts below (client → orchestrator study routes, the shared study `state/` dir, the shared `superapp.db`) are what that design would restructure.

---

## 1. Client → orchestrator (HTTPS + Bearer)

Every external client (Android `Claude-Auto`, curl, `make talk`, the web UI) talks to the orchestrator over `https://<APP_VM>/...` with `Authorization: Bearer ${APP_API_TOKEN}`. nginx fronts the orchestrator container; `/auth/verify` is the auth delegate. Full request/response shapes in [`../core/orchestrator/docs/api-reference.md`](../core/orchestrator/docs/api-reference.md).

**Voice (async submit + poll):**
- `POST /v1/voice/converse` (multipart: WAV + `session_id`) → `202 {job_id}`
- `GET /v1/voice/converse/{job_id}` → `audio/wav` when ready, `202 {status:"pending"}` otherwise
- `DELETE /v1/voice/conversations/{id}` — cancel/cleanup
- `GET /v1/voice/health`

**Generic agent turn (use-case-agnostic — the Agent Gateway seam):**
- `POST /v1/agent/turn` (multipart: `session_id` = a **Claude session id**, exactly one of `audio`/`text`, `speak?`, `stream?`, `voice?`, `speed?`, `language?`, `quality?`) → `202 {job_id}`. Unset `voice`/`language`/`quality` default from the session's agent profile (`sessions.profile`).
- `GET /v1/agent/turn/{job_id}` — poll: pending/processing/error/completed; completed = `{text, metadata (opaque), audio_status, audio_url?, timings}`. The gateway forwards the message verbatim and passes the agent's `metadata` envelope through **untouched** — no domain logic.
- `GET|HEAD /v1/agent/turn/{job_id}/audio` — serve the in-memory WAV (`audio/wav`) once `audio_status == "ready"`; `409` while pending/none.
- `GET /v1/agent/turn/{job_id}/audio/stream` — stream the reply's TTS as raw PCM sentence-by-sentence (paired with `stream=true` on submit); tees the WAV back into the job so `/audio` serves it afterward.
- **Auth/exposure:** nginx `/v1/agent/*`, **Bearer only** (API clients / domain services like a future `study-service`, not the token-less browser PWA). This is the reusable core the [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md) design has apps/`study-service` call instead of the study/voice-specific routes below.

**Text / study:**
- `POST /v1/text/converse` — JSON in/out
- `POST /v1/study/sessions` — opens a study turn
- `GET /v1/study/scope-suggestions`, `GET /v1/study/progress`
- `POST /v1/study/converse` — voice study turn (multipart: WAV + `session_id`) → `202 {job_id}`
- `GET /v1/study/converse/{job_id}` — poll: pending/processing/error/completed; completed = turn envelope + `audio_url` + `elapsed_ms`
- `POST /v1/study/turn` — voice study turn (multipart: WAV + `session_id`); accepts optional `quality` field (`fast|accurate|max`, default = `STT_DEFAULT_TIER`) to select the Whisper model for this request → `202 {job_id}`
- `GET /v1/study/turn/{job_id}` — poll: same states as above; completed response additionally includes `stt_ms`, `llm_ms`, `tts_ms` (per-stage latencies) and `audio_status` (`none|pending|ready`). Text is decoupled from audio (Phase 3A): the turn completes with the reply text *before* TTS finishes; `audio_url` populates when `audio_status` becomes `ready`.
- `GET /v1/study/turn/{job_id}/audio/stream` — (Phase 3B, opt-in via `STUDY_TTS_STREAMING=1`) stream the turn's TTS as raw 16-bit LE mono PCM, sentence-by-sentence (headers `X-Sample-Rate`/`X-Channels`/`X-Bits-Per-Sample`); tees the full audio to the WAV file. `409` if text not ready / no audio.
- `GET /v1/study/sessions/{session_id}` — session metadata + persisted transcript (`turns[]`). Each turn whose saved WAV exists on disk is stamped with a resolved `audio_url` server-side (via `study.attach_audio_urls`), so clients render saved audio on reopen without a per-turn `HEAD` probe; turns with no WAV omit the field.
- `GET /v1/study/sessions/{session_id}/audio/{turn_id}` — serve saved TTS response WAV (`audio/wav`)
- `POST /v1/study/sessions/{session_id}/audio/{turn_id}` — retroactive TTS synthesis: synthesize audio for a past turn that has no WAV yet; reads `assistant_text` from the transcript, writes `AUDIO_DIR/study/<session_id>/<turn_id>.wav`; synchronous (~1-3 s), idempotent (returns existing WAV without re-synthesizing), session-state agnostic (works for active and ended sessions; no active Claude session required) → `200 {audio_url, audio_status:"ready"}` / `404` / `422` / `502` / `503`

**Narration loopback (called by tts-service, not directly by external clients):**
- `POST /v1/narrate` — markdown in, narration text out

**Files:**
- `POST /v1/files/upload`, `POST /v1/files/reference`, `GET /v1/files/list`, `DELETE /v1/files/{file_id}`

**Sessions (proxied to session-manager):**
- `GET /api/sessions`, `POST /api/sessions`, `DELETE /api/sessions/{id}`
- `POST /api/sessions/{id}/{activate,stop,close}`
- `GET /api/sessions/{id}/conversations`, `GET /api/conversations/{id}/audio`

**Repos (proxied to session-manager):**
- `GET /api/repos`, `POST /api/repos`, `POST /api/repos/clone`
- `POST /api/repos/{id}/{fetch,pull}`, `GET /api/repos/{id}/branches`
- `DELETE /api/repos/{id}`

**Voice VM proxy (orchestrator forwards to Voice VM — OpenAI-compatible):**
- `POST /v1/audio/transcriptions`, `POST /v1/audio/speech`, `GET /v1/models`
- `GET /v1/voices`, `POST /v1/voices`, `DELETE /v1/voices/{voice_id}`
- `GET /proxy/audio/{path}` — passthrough for audio assets

**Status:**
- `GET /health` (no auth), `GET /api/status`, `GET /api/conversations`, `GET /api/debug/audio-files`

The Android client (`Claude-Auto`) uses every one of these except `/v1/narrate` and `/proxy/audio/`. See [`../apps/Claude-Auto/docs/architecture.md`](../apps/Claude-Auto/docs/architecture.md) § "Server side".

---

## 2. orchestrator ↔ voice-channel (HTTP, localhost, no auth)

The orchestrator container POSTs voice / narration jobs to a voice-channel HTTP server running on the **App VM host** (not in Docker — reachable from the container at `host.docker.internal:<port>`).

**URL pattern:**
- For the default bot session (`claude-code-bot.service`): `http://host.docker.internal:9000/voice` (fallback when a session has no `voice_port`; configurable as `VOICE_CHANNEL_URL`).
- For per-user managed sessions: `http://host.docker.internal:<voice_port>/voice`, where `voice_port ∈ [VOICE_PORT_MIN, VOICE_PORT_MAX] = [9100, 9199]`, allocated atomically by `session-manager` and stored in SQLite (`sessions.voice_port`).

**Submit:**
```
POST /voice
Body: {text, user_id?, detail_level?, type?, files?}
→ 202 {request_id, status: "pending"}
```

**Poll:**
```
GET /voice/{request_id}
→ {status: pending|completed|error, response?, metadata?, elapsed_ms}
```

`response` is the text from Claude's `voice_reply` MCP tool. `metadata` is the **opaque per-app turn envelope** Claude attached, forwarded **verbatim** — voice-channel does not interpret it (the app backend is its sole reader). Claude populates `voice_reply`'s `metadata` object with its app's fields: `study/v1` (mode, citations, current_concept, session_state — also accepted as legacy top-level args) or `meeting/v1` (intent, account, note, actions_created, drafts_created, events_created, pending_confirmation, session_state). Completed entries live in voice-channel's in-memory TTL store for 5 minutes.

There is **no auth** on voice-channel — it's localhost-only. See [`../core/voice-channel/docs/api-reference.md`](../core/voice-channel/docs/api-reference.md) for the wire-level details. The orchestrator-side function is `service/main.py::_voice_channel_request`; URL selection is `_voice_url_for_session`.

---

## 3. orchestrator ↔ session-manager (HTTP, localhost, no auth)

session-manager is a FastAPI host process on `http://host.docker.internal:9001` (no auth, localhost-only). It owns tmux, git worktrees, and voice-port allocation. The orchestrator proxies most `/api/sessions*` and `/api/repos*` requests to it. Direct endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/sessions` | list all sessions |
| POST | `/api/sessions` | create new session (DB row + optional worktree). Body `{name, repo_id?, working_dir?, profile?}`; a known `profile` (`orchestrator/service/profiles.py`) auto-links its repo when `repo_id` is omitted and is persisted on `sessions.profile` |
| GET | `/api/sessions/{id}` | one session |
| DELETE | `/api/sessions/{id}` | stop + delete worktree + remove row |
| POST | `/api/sessions/{id}/activate` | spawn tmux + claude (serialized by `_activate_lock`, 429 if cap exceeded) |
| POST | `/api/sessions/{id}/stop` | capture `.session-id`, kill tmux, release port |
| POST | `/api/sessions/{id}/close` | like stop, but skip capture (next activate starts fresh) |
| GET | `/api/sessions/{id}/conversations` | per-session conversation history |
| GET | `/api/repos` | list cloned repos |
| POST | `/api/repos/clone` | git clone into `/data/repos/<slug>/` |
| POST | `/api/repos/{id}/{fetch,pull}` | sync |
| GET | `/api/repos/{id}/branches` | list branches |
| DELETE | `/api/repos/{id}` | delete (refuses if any session linked) |
| POST | `/v1/generate` | one-shot `claude -p` (Claude subscription) → `{text}`; body `{prompt, system?, model?}`. Backs the orchestrator's public `/v1/generate` (§14) |

See [`../core/orchestrator/docs/api-reference.md`](../core/orchestrator/docs/api-reference.md) § "Session-manager API".

---

## 4. orchestrator ↔ tts-service (HTTP, container network)

The orchestrator POSTs to the tts-service container directly:

```
POST http://tts-service:8000/v1/tts/stream
Body: {text, voice, speed, format?}
→ 200 application/octet-stream
   Body: raw 16-bit LE mono PCM
   Header: X-Sample-Rate: <int>
```

Orchestrator wraps the raw PCM in a RIFF/WAV header and writes the result to `/data/audio/<conv_id>.wav`. Configurable via env: `TTS_SERVICE_URL` (default `http://tts-service:8000`), `TTS_VOICE` (default `en_GB-cori-high`; `fable` in compose), `TTS_SPEED`. Full spec: [`../tooling/TTS-service/docs/api-reference.md`](../tooling/TTS-service/docs/api-reference.md).

> **Conditional contract:** this Piper path is used **only when `TTS_BASE_URL` is unset**. When `TTS_BASE_URL` is set, voice-reply TTS goes straight to `${TTS_BASE_URL}/v1/audio/speech` (OpenAI-compatible, returns WAV) and tts-service is bypassed entirely. `TTS_BASE_URL` is orchestrator-only — see [`../core/orchestrator/docs/runbook.md`](../core/orchestrator/docs/runbook.md) §1.

The tts-service callback to the orchestrator for markdown narration:

```
POST http://orchestrator:8080/v1/narrate
Body: {markdown, ...}
→ 200 {narration_text}
```

tts-service uses 180-second timeout for this call; on failure falls back to verbatim markdown-stripping. The narration is then synthesized sentence-by-sentence.

---

## 5. orchestrator ↔ voice VM (HTTPS-replaceable HTTP + Bearer)

The orchestrator calls the Voice VM directly over the internal GCP network. **No TLS** — auth is `Authorization: Bearer ${VOICE_API_KEY}` only. Endpoint base: `http://${VOICE_VM_INTERNAL_IP}:8000`.

> **Override:** `STT_BASE_URL` (STT) and `TTS_BASE_URL` (TTS `/v1/audio/speech`) replace this base per-direction when set — the two directions may point at different hosts/ports (e.g. parakeet `:8100` + OmniVoice `:8200`). These are orchestrator-only env vars (see [`../core/orchestrator/docs/runbook.md`](../core/orchestrator/docs/runbook.md) §1). The table below still describes the wire shape; only the base URL changes.

| Method | Path | Backend container |
|---|---|---|
| POST | `/v1/audio/transcriptions` | speaches (Whisper `small`, CT2 float16) |
| POST | `/v1/audio/translations` | speaches (STT + English translate) |
| POST | `/v1/audio/speech` | omnivoice |
| GET | `/v1/models` | speaches |
| GET / POST / DELETE | `/v1/voices[/{voice_id}]` | omnivoice |
| GET | `/health` | nginx (no auth) |

STT input: any ffmpeg-decodable, up to 50 MB, resampled to 16 kHz mono. TTS output: WAV/FLAC/Opus, 24 kHz mono.

Speech-to-text model is selected per-request by quality tier (`fast` → `Systran/faster-whisper-small`; `accurate` → `deepdml/faster-whisper-large-v3-turbo-ct2`; `max` → `Systran/faster-whisper-large-v3`). Default tier is `STT_DEFAULT_TIER` (default `accurate`). The `fast` and `accurate` models are warmed into VRAM at boot; `max` is on-demand. Full spec: [`../core/voice-agent/docs/api-reference.md`](../core/voice-agent/docs/api-reference.md).

> Gotcha: `voice-agent/.env.example` defines `VOICE_API_KEY`, but `voice-agent/src/client.py` reads `API_KEY` and falls back to `"test-key"` if unset. Keep both env names in sync. Cited in [`../core/voice-agent/docs/runbook.md`](../core/voice-agent/docs/runbook.md).

---

## 6. tts-service ↔ voice VM (HTTP + Bearer, OmniVoice proxy)

When `TTS_BACKEND=omnivoice`, tts-service proxies synthesis to the Voice VM. Base URL: `OMNIVOICE_BASE_URL=http://${VOICE_VM_INTERNAL_IP}:8000`. Auth: `OMNIVOICE_API_KEY=${VOICE_API_KEY}`. httpx timeout: 60 s per sentence.

```
POST {OMNIVOICE_BASE_URL}/v1/audio/speech
Body: {input, voice, format, ...}
→ 16-bit LE mono PCM at OMNIVOICE_SAMPLE_RATE (24000Hz default).
   (tts-service strips WAV header internally before re-streaming raw PCM.)
```

When `TTS_BACKEND=piper`, no Voice VM call — Piper ONNX runs locally. There is **no automatic runtime failover** between backends — flipping requires an env-var change + restart. See [`../tooling/TTS-service/docs/runbook.md`](../tooling/TTS-service/docs/runbook.md).

---

## 7. session-manager ↔ tmux ↔ Claude Code

session-manager spawns Claude Code via tmux. The contract:

**Session naming:** `session-<N>` where `N = sessions.id` (DB primary key). Hardcoded in `session-manager/main.py:142,352` and in `scripts/capture-session-id.sh:12` (regex `^session-([0-9]+)$`).

**The default bot session does NOT follow this naming** — it's named `agent` (legacy). As a result, the `.session-id` capture hook never fires on the default session, and its history is lost on restart. See [`../core/claude-code-bot/docs/api-reference.md`](../core/claude-code-bot/docs/api-reference.md).

**Spawn command** (built by session-manager):
```
tmux new-session -d -s session-<id> -c <worktree_path> -e VOICE_CHANNEL_PORT=<port> -- claude --dangerously-load-development-channels server:voice-channel --remote-control --dangerously-skip-permissions [--resume <claude_session_id>]
```

**Prompt acceptance** (session-manager pane scraper, 1 Hz):
- "bypass permissions mode" → send `Down` then `Enter`
- "press Enter to confirm" → send `Enter`
- "listening for channel messages" → declare ready (≤ 45 s)
- Then poll `http://localhost:<port>/health` (≤ 20 s, non-fatal)

**Capture-on-stop:** a SessionStart hook (`scripts/capture-session-id.sh`) writes `/data/sessions/session-<N>/.session-id` whenever Claude reports its session id. On stop, session-manager reads this file and stores it in `sessions.claude_session_id` for `--resume` on the next activate.

For per-component schema (env vars Claude receives, hook locations, `--remote-control` semantics), see [`../core/claude-code-bot/docs/architecture.md`](../core/claude-code-bot/docs/architecture.md) and [`../core/orchestrator/docs/architecture.md`](../core/orchestrator/docs/architecture.md) § "Per-user Claude Code instance lifecycle".

---

## 8. claude-code-bot ↔ session-manager (activate-on-startup)

When `claude-code-bot.service` starts (systemd oneshot + RemainAfterExit), `start.sh` does **not** launch claude directly. Instead it calls session-manager:

```
curl -X POST http://localhost:9001/api/sessions    # ensure "default" session exists
curl -X POST http://localhost:9001/api/sessions/<default_id>/activate
```

This delegates lifecycle ownership (tmux naming, claude argv, voice port allocation, prompt acceptance, DB state) to session-manager while keeping the systemd boundary in claude-code-bot.

A separate `health-check.sh` (system cron) re-activates any session that DB says is `active` but `tmux has-session` denies. See [`../core/claude-code-bot/docs/api-reference.md`](../core/claude-code-bot/docs/api-reference.md) § "Service interactions".

---

## 9. The shared SQLite contract

**Both** `orchestrator/service/` and `orchestrator/session-manager/` `import db` from `service/db.py`. **Both** write `/data/sqlite/superapp.db` (WAL mode). This is the single source of truth for session state.

session-manager imports `db.py` via `ORCHESTRATOR_SERVICE_DIR=/opt/superapp/orchestrator/service` on `sys.path` — so if you ship a breaking schema change, both must restart.

Schema highlights:
- `sessions(id, name, status, working_dir, claude_session_id, voice_port, repo_id, autostart, profile, ...)`
  - `autostart` (INTEGER 0/1) is desired-running state, distinct from runtime `status`. `session-manager` sets it on `/activate` and clears it on `/stop`/`/close`; boot crash-cleanup resets `status` but preserves `autostart`. The `autostart-sessions.service` oneshot unit reads it to re-activate sessions after a reboot (skipping `default` and already-active sessions). Both schema writers must keep the column name in sync.
  - `profile` (TEXT, nullable) is the agent-profile id (see `orchestrator/service/profiles.py`); NULL = a generic session. `session-manager` sets it at creation (validating against the registry and auto-linking the profile's repo); the orchestrator's study lookup reads it (and backfills `study-assistant` on legacy repo-linked sessions), and `/v1/agent/turn` reads it for voice/language/tier defaults. Additive + nullable, so pre-profile rows and old code are unaffected.
- `repos(id, slug, url, default_branch, ...)`
- `conversations(id, session_id, ...)` + `messages(id, conversation_id, ...)`
- `files(file_id, session_id, path, mime, ...)`

Full schema: [`../core/orchestrator/docs/architecture.md`](../core/orchestrator/docs/architecture.md) § "SQLite schema". Both writers must agree on column names and the `allocate_voice_port` semantics (atomic, lowest-free in `[VOICE_PORT_MIN, VOICE_PORT_MAX]`).

When you change the schema, you must update **`orchestrator/docs/architecture.md` AND `orchestrator/docs/api-reference.md`** in the same PR (this is in the orchestrator's CLAUDE.md doc-sync rules), and run both services on the new code simultaneously — there is no online migration story.

---

## 10. Filesystem contracts

Paths the services agree on by convention (all on the App VM, in the orchestrator container and the host processes that share the same bind mounts):

| Path | Producer | Consumer |
|---|---|---|
| `/data/sqlite/superapp.db` | orchestrator + session-manager (writes) | orchestrator + session-manager (reads) |
| `/data/sessions/session-<id>/tree/` | session-manager (git worktree create) | claude (cwd), orchestrator (file uploads) |
| `/data/sessions/session-<id>/uploads/<file_id>_<safe_name>` | orchestrator (`POST /v1/files/upload`) | claude (references via `/v1/files/reference`) |
| `/data/sessions/session-<id>/.session-id` | claude SessionStart hook (`scripts/capture-session-id.sh`) | session-manager (read on stop for `--resume`) |
| `/data/repos/<slug>/` | session-manager (`POST /api/repos/clone`) | session-manager (worktree source), claude |
| `/data/audio/<conv_id>.wav` | orchestrator (TTS reply persist) | orchestrator (`GET /api/conversations/{id}/audio`), Android playback |
| `/data/audio/study/<session_id>/<turn_id>.wav` | orchestrator (voice study TTS persist) | orchestrator (`GET /v1/study/sessions/{id}/audio/{turn_id}`); cleaned up with the study session via `_delete_session_artifacts` on prune/explicit-delete |
| `/data/tts-cache/` | tts-service (narration + audio cache) | tts-service |
| `/opt/superapp/{orchestrator,voice-channel,TTS-service,claude-code-bot}/` | `setup-vm.sh` clone | per-service |
| `/opt/superapp/study-assistant/notes/` | external (manual content) | orchestrator (bind-mounted **RO**) |
| `/opt/superapp/study-assistant/state/transcripts/` | orchestrator `study.py` (**RW**, exclusive; not git-tracked) | orchestrator | study-turn transcripts — the agent never touches these |
| `/opt/superapp/study-assistant/state/{concepts,sessions}.json` | **agent** `state-cli` writes its **per-session worktree** copy (git-tracked); orchestrator reads the **base** copy for progress (+ prune-removes `sessions.json` entries) | both, but **different dirs — NOT shared-write** | Corrects an earlier "co-owned" note; see [`phase3-study-service-scoping.md`](phase3-study-service-scoping.md) §1 |
| `/opt/superapp/claude-code-bot/.env` | operator (TELEGRAM_BOT_TOKEN) | claude-code-bot.service (`EnvironmentFile`) |
| (Voice VM) `/data/hf-cache/` | speaches + omnivoice (lazy download) | speaches + omnivoice |
| (Voice VM) `/data/voices/` | omnivoice (`POST /v1/voices` clones) | omnivoice |

---

## 11. Env vars shared across services

Vars that more than one service reads. Per-service-only vars are documented in each repo's `docs/runbook.md`.

| Env var | Read by | Default | Notes |
|---|---|---|---|
| `APP_API_TOKEN` | orchestrator (verify), tts-service (called clients), nginx (`auth_request` delegate) | empty → auth disabled | Generated once by orchestrator deploy.sh, stored in GCE instance metadata. |
| `VOICE_API_KEY` | orchestrator (Voice VM calls), tts-service (OmniVoice calls) | empty | Same key, two callers. **Note:** voice-agent reads it as `API_KEY` in client.py — name mismatch. |
| `VOICE_VM_INTERNAL_IP` | orchestrator, tts-service | empty → 503 on voice endpoints | Set during `voice-agent` deploy. |
| `VOICE_CHANNEL_URL` | orchestrator | `http://localhost:9000` | Fallback only — per-session port from DB takes precedence. |
| `VOICE_CHANNEL_TIMEOUT` | voice-channel (in-memory TTL), session-manager (health wait, 20 s) | 120000 ms (voice-channel) / 20 s (session-manager) | Two different things, similar names. |
| `SESSION_MANAGER_URL` | orchestrator, claude-code-bot | `http://localhost:9001` | |
| `TTS_SERVICE_URL` | orchestrator | `http://localhost:8000` | In Compose, name resolves to `http://tts-service:8000`. **Legacy/Piper path** — used only when the orchestrator-only `TTS_BASE_URL` is unset (when set, voice-reply TTS goes to `${TTS_BASE_URL}/v1/audio/speech` and this is bypassed). `STT_BASE_URL`/`TTS_BASE_URL` are orchestrator-only and documented in that repo's runbook §1, not here. |
| `TTS_VOICE`, `TTS_SPEED` | orchestrator (defaults for TTS calls) | `en_GB-cori-high` / `1.0` | tts-service may override via per-request body. |
| `TTS_BACKEND` | tts-service | `piper` (local), `omnivoice` (prod) | Determines whether Voice VM is called. |
| `STT_MODEL_FAST` | orchestrator | `Systran/faster-whisper-small` | Whisper model for the `fast` quality tier; warmed at VM boot. |
| `STT_MODEL_ACCURATE` | orchestrator | `deepdml/faster-whisper-large-v3-turbo-ct2` | Whisper model for the `accurate` quality tier (default); warmed at VM boot. |
| `STT_MODEL_MAX` | orchestrator | `Systran/faster-whisper-large-v3` | Whisper model for the `max` quality tier; on-demand only (not warmed at boot). |
| `STT_DEFAULT_TIER` | orchestrator | `accurate` | Default STT tier when caller omits `quality`; `fast \| accurate \| max`. |
| `STT_LANGUAGE_DEFAULT` | orchestrator | `sl` | Default language hint forwarded to Whisper; `""` or `auto` = auto-detect. |
| `ORCHESTRATOR_URL` | tts-service | required for narration loopback | Missing from TTS-service `.env.example` — stale. |
| `OMNIVOICE_BASE_URL`, `OMNIVOICE_API_KEY` | tts-service | (per `.env`) | Should equal `http://${VOICE_VM_INTERNAL_IP}:8000` and `${VOICE_API_KEY}`. |
| `DB_PATH` | orchestrator, session-manager | `/data/sqlite/superapp.db` | Same DB, two writers. |
| `SESSIONS_DATA_DIR`, `REPOS_DATA_DIR` | session-manager | `/data/sessions`, `/data/repos` | Bind-mounted into orchestrator container so it can read uploads. |
| `VOICE_CHANNEL_DIR` | session-manager (passes to claude), claude-code-bot | `/opt/superapp/voice-channel` | |
| `ENABLE_WORKTREES` | session-manager | `1` | Set `0` for legacy single-tree mode. |
| `MAX_ACTIVE_SESSIONS` | session-manager | `3` | Across all users. |
| `PROFILES_CONFIG` | orchestrator, session-manager | unset | Optional path to a JSON file of agent profiles, merged over `service/profiles.py` built-ins. Lets ops add an app profile without a code change. |
| `VOICE_PORT_MIN`, `VOICE_PORT_MAX` | session-manager | `9100`, `9199` | Per-session voice-channel allocation range. |
| `TELEGRAM_BOT_TOKEN` | claude-code-bot only | required | Lives in `/opt/superapp/claude-code-bot/.env`. |
| `GCP_PROJECT`, `GCP_ZONE`, `APP_VM_NAME`, `VOICE_VM_NAME`, `VOICE_VM_INTERNAL_IP`, `APP_VM_EXTERNAL_IP`, `GCP_SERVICE_ACCOUNT` | orchestrator Makefile + scripts | per `.env.example` | Top-level Makefile also reads `PROJECT`, `APP_VM_NAME`. |

For exhaustive per-service env documentation, see each repo's `docs/runbook.md`.

---

## 12. Auth / secrets matrix

| Secret | Who holds it | Why | Where it's stored |
|---|---|---|---|
| `APP_API_TOKEN` | Android `Claude-Auto`, web UI, curl users, tts-service container, nginx `auth_request` | Front-door client → orchestrator authentication | GCE instance metadata `app-api-token`; copied into `/opt/superapp/orchestrator/.env`; in Android: `SharedPreferences("api_key")` |
| `VOICE_API_KEY` | orchestrator container, tts-service container (as `OMNIVOICE_API_KEY`) | App VM → Voice VM authentication for STT *and* TTS | `orchestrator/.env` on App VM; `voice-agent/.env` on Voice VM |
| `TELEGRAM_BOT_TOKEN` | claude-code-bot.service only | Polls Telegram Bot API via Claude Code's `plugin:telegram` channel plugin | `/opt/superapp/claude-code-bot/.env` (systemd `EnvironmentFile`) |
| GitHub deploy keys | session-manager + per-session claude processes | `git clone`, `git push` from worktrees; `gh` CLI in agent skills | `~/.ssh/` on App VM as deploy keys per repo |
| `CLAUDE_SESSION_ID` (per-session) | session-manager (reads on stop) | `--resume` continuity across restarts | `/data/sessions/session-<N>/.session-id` (written by SessionStart hook) |

**Internal localhost traffic is unauthenticated.** orchestrator → voice-channel and orchestrator → session-manager rely on the kernel boundary of the App VM. If you ever expose port 9000, 9001, or 9100-9199 outside localhost, you must add auth.

**Internal cross-VM traffic is HTTP + Bearer, no TLS.** App VM → Voice VM relies on the GCP firewall pinning ingress to the internal IP. Misconfigure the firewall → `VOICE_API_KEY` goes in cleartext on the network. See [`../core/voice-agent/docs/runbook.md`](../core/voice-agent/docs/runbook.md).

**TTS-service has no auth on any endpoint.** It is inside the App VM private network, but `WS /v1/tts/web` has a path-traversal risk in `_read_local_file`. Don't expose `/v1/tts/` outside the App VM until both are addressed. See [`../tooling/TTS-service/docs/api-reference.md`](../tooling/TTS-service/docs/api-reference.md).

---

## 13. Meeting assistant contracts (`meeting-service` + `meeting-assistant`)

> **Status: built, NOT yet wired.** Both repos are complete and tested; the
> orchestrator-side glue (nginx `location /v1/meeting/`, compose service, engine
> profile) is documented but **not applied** — it edits protected deploy configs
> and awaits owner approval. See [`../apps/meeting/meeting-service/README.md`](../apps/meeting/meeting-service/README.md)
> § "Deploying into the super-app".

**13a. Web/PWA client → meeting-service** (HTTPS + Bearer, same-origin `/v1/meeting/*`).
Same pattern as Studij → study-service: the browser calls same-origin `/v1/*`; a
proxy (nginx prod) injects the Bearer. Routes are listed in
[`../apps/meeting/meeting-service/README.md`](../apps/meeting/meeting-service/README.md) § "HTTP API".
Unified turn: `POST /v1/meeting/turn` (multipart `audio`|`text`) → **202 job_id**
→ poll `GET /v1/meeting/turn/{job_id}`. Plus session CRUD, the `/v1/meeting/actions`
ledger, and `/v1/meeting/accounts`.

**v1.1 identity:** the client first signs in via **Sign in with Google**
(login-only) — `POST /v1/meeting/auth/google` with a Google ID token sets an
HMAC-signed **session cookie**; `/v1/meeting/auth/me` + `/logout` manage it. All
`/v1/meeting/*` data routes then require that cookie and are **scoped per user**.
With app-level login, nginx should drop its shared Basic gate on `/ui` +
`/v1/meeting/` (the service is the gate). Operator sets `GOOGLE_CLIENT_ID` +
`SESSION_SECRET`; end users configure nothing.

**13b. meeting-service → Agent Gateway** (HTTP + Bearer, localhost). Identical to
the study-service → gateway contract (§1 `/v1/agent/turn`):
- `GET /api/sessions` — find the active session with `profile == "meeting-assistant"`.
- `POST /v1/agent/turn` `{session_id, text, speak:"false"}` → **202 job_id**, poll
  `GET /v1/agent/turn/{job_id}` → `{status, text, metadata}`. Text-only;
  meeting-service does its own TTS against tts-service (§4).
- `POST /v1/audio/transcriptions` — STT for audio turns (Voice-VM proxy).

**13c. meeting-assistant agent → meeting-service, via the `meeting/v1` envelope.**
The agent replies through the voice-channel `voice_reply` MCP tool with text + an
**opaque** metadata blob. The gateway passes it through untouched (§1 rule:
`metadata` is opaque); meeting-service is the sole interpreter. Fields:

```
intent: brief|capture|actions|draft|recall|other · account · note (markdown, capture turns)
actions_created[]{title,due,target} · drafts_created[]{to,subject,body}
events_created[]{title,when,attendees} · pending_confirmation[] · session_state: active|ended
```

meeting-service files `note` in its **own** account-notes KB (v1 is self-contained
— no Google Drive), records `actions_created`/`drafts_created`/`events_created` into
its `actions` ledger (kinds task/draft/event; draft `body` → `mailto:` in the
client), and stamps `account` onto the session. It also injects a `<context>`
digest (accounts + recent notes + open follow-ups) **before** each turn so the
agent grounds brief/recall with no tools. This is a contract **between two repos**
— change it in [`../apps/meeting/meeting-assistant/CLAUDE.md`](../apps/meeting/meeting-assistant/CLAUDE.md)
(emitter), `meeting-service/server/meeting.py` (interpreter), and here, together.

**13d. New engine profile** `meeting-assistant` (repo `meeting-assistant`,
`stt_language: en`). A new use-case = a new profile, per §2.2 of the gateway
design. meeting-service targets sessions by this profile (`MEETING_PROFILE`).

**13e. meeting-service store.** Own SQLite `meeting.db` (`MEETING_DB_PATH`),
tables `meeting_sessions` + `actions` — never the shared `superapp.db` (cf. §9).
Transcripts under `MEETING_DATA_DIR`, audio under `AUDIO_DIR/meeting/`.

---

## 14. muse (song app) ↔ orchestrator (subscription-backed lyrics)

Muse's backend writes acestep song **lyrics + captions** with Claude. With
`MUSE_LYRICIST=orchestrator` it calls the orchestrator instead of holding an Anthropic API
key, so generation uses the **Claude subscription** on the app VM (no per-token cost).

- **Wire**: `POST {ORCHESTRATOR_URL}/v1/generate`, `Authorization: Bearer {ORCHESTRATOR_API_KEY}`.
  Body `{ "system": "<songwriter prompt>", "prompt": "<request + 'return JSON'>", "model"?: "opus" }`.
  Response `{ "text": "<JSON {caption, lyrics}>" }` — Muse parses `text` into `{caption, lyrics}`.
- **Downstream**: orchestrator service `/v1/generate` → session-manager `/v1/generate` (host, :9001, §3) →
  `claude -p --output-format json --system-prompt … [--model …]` on the app-VM host (subscription login).
- **Auth**: nginx `location /v1/generate` → `auth_request /auth` (Bearer), same as other `/v1/*` routes.
- **Endpoints**: Muse `muse/backend/muse_backend/engine/lyricist.py` (`_via_orchestrator`); orchestrator
  `orchestrator/service/main.py` + `orchestrator/session-manager/main.py` (`/v1/generate`); `orchestrator/nginx/nginx.conf`.
- **Fallback**: any failure → Muse's local template lyric engine, so the song still generates.

Generic by design: `/v1/generate` is a plain `{prompt, system?, model?} → {text}` completion, reusable by
other apps that want subscription-backed text. Muse-side docs: `muse/docs/api.md` §env + `muse/docs/architecture.md` §1.

## 15. muse (song app) ↔ generation-models gateway (song generation + lyric alignment)

Muse's backend drives the super-app GPU model gateway (`generation-models/`) over its
uniform async job API for two job types:

- **`acestep`** — song generation. `POST /v1/jobs {model:"acestep", params:{caption, lyrics, duration, ...}}`
  → poll `GET /v1/jobs/{id}` → download the WAV (`output_uris`, or the media broker).
- **`align`** — karaoke lyric alignment. After an acestep song finishes, Muse backfills
  per-line `start_s`/`end_s` by `POST /v1/jobs {model:"align", params:{lyrics, duration_s}, input_files:["song.wav"]}`,
  `PUT`-uploading the finished WAV to the returned `input_upload_urls["song.wav"]`, polling to `done`,
  then fetching `alignment.json` via the media broker. The align job runs Demucs vocal isolation +
  wav2vec2 (`MMS_FA`) forced alignment of the **known** lyric text (not ASR) and returns
  `{lines:[{start_s, end_s, text, section, words:[]}]}` — the same shape as Muse's `lyric_lines`.

- **Wire**: `POST {MODEL_API_URL}/v1/jobs` (auth `X-API-Key: {MODEL_API_KEY}`), poll, media-broker download.
  Same contract for both job types; only `model`/`params`/`input_files` differ.
- **Auth**: single shared `X-API-Key` (a Muse **backend** secret, never shipped to the apps).
- **Endpoints**: Muse `muse/backend/muse_backend/engine/acestep.py` + `muse/backend/muse_backend/engine/align.py`;
  gateway `generation-models/API.md` (§acestep, §align) + `generation-models/models.yaml`.
- **Fallback**: any `align` failure (gateway has no `align` model, timeout, job `failed`) → Muse keeps the
  untimed lyrics; songs still generate. Toggle with `MUSE_ALIGN=auto|off`.
- **Source-of-truth**: the gateway contract is `generation-models/API.md`; this section is the cross-repo
  pointer. Muse-side docs: `muse/docs/api.md` §env + `muse/docs/architecture.md` §1.

---

## When to update this file

This file documents **only contracts that cross repo boundaries.** Update it when:

- An HTTP endpoint listed here changes its path, method, request shape, or response shape.
- An env var listed here changes name, default, or which services read it.
- A filesystem path listed here changes owner/consumer.
- The auth model on any inter-service hop changes.
- A new inter-service hop is added.

Update the per-repo `docs/api-reference.md` in the **same PR** for each repo on either side of the contract. See [`/CLAUDE.md`](../CLAUDE.md) for the protocol.
