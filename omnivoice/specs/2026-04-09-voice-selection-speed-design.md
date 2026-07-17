# Voice Selection & Speed Control — Design Spec

## Overview

Add per-request voice selection (4 British voice presets) and speed control (0.5x–2.0x slider) to the Claude Auto Android app, threading these parameters through the full pipeline: Android app → Orchestrator → TTS-service → OmniVoice. Simultaneously switch the TTS backend from Piper to OmniVoice and rename all Kokoro references to OmniVoice.

## Voice Presets

Four British voice presets, selectable from the app:

| Name | OmniVoice Instruct String | Description |
|---|---|---|
| Fable | `female, british accent, young adult` | Young British Female |
| Shimmer | `female, british accent, middle-aged` | Mature British Female |
| Echo | `male, british accent, young adult` | Young British Male |
| Onyx | `male, british accent, middle-aged` | Mature British Male |

Default voice: **Fable**. More voices will be added later as needed.

These names already exist in the OmniVoice server's VOICE_MAP but some map to non-British instruct strings. The `shimmer` and `onyx` entries will be updated to British variants. Existing OpenAI-compatible entries (`alloy`, `nova`, etc.) and legacy Kokoro entries (`bf_emma`, `af_heart`, etc.) remain for backwards compatibility.

## Speed Control

- Continuous slider: 0.5x to 2.0x, step 0.1
- Default: 1.0x
- Passed as a float in the API request

## Architecture

### Approach: Pass voice/speed through the existing pipeline

```
Android App (SharedPreferences: voice + speed)
  → POST /v1/voice/converse (voice + speed as form fields)
    → Orchestrator reads them, passes to _text_to_speech()
      → TTS-service /v1/tts/stream (voice + speed in JSON body)
        → OmniVoiceBackend calls voice-VM /v1/audio/speech
          → OmniVoice generates audio at 24kHz
            → WAV flows back through the chain
              → Android app parses sample rate from WAV header, plays correctly
```

Voice and speed are optional form fields. If omitted, the orchestrator falls back to env var defaults (`TTS_VOICE`, `TTS_SPEED`).

## Changes by Layer

### 1. Android App

#### Settings UI (`activity_main.xml`, `MainActivity.kt`, `strings.xml`)

Add to the existing "Voice Settings" section, below the "Narration Detail Level" spinner:

- **Voice Spinner**: Dropdown with 4 options (Fable, Shimmer, Echo, Onyx). Display format: `"Fable — Young British Female"`. Saved to SharedPreferences key `"voice"`, storing the voice ID (e.g., `"fable"`). Default: `"fable"`.
- **Speed SeekBar**: Range 0.5x–2.0x, step 0.1. Label shows current value (e.g., "Speed: 1.0x"). Saved to SharedPreferences key `"speed"` as a float string. Default: `"1.0"`.

#### API Layer (`ClaudeApiService.kt`, `ClaudeApiClient.kt`)

Add two optional `@Part` form fields to `submitConverse()`:
- `@Part("voice") voice: RequestBody`
- `@Part("speed") speed: RequestBody`

`ClaudeApiClient.sendAudio()` reads `voice` and `speed` from SharedPreferences and includes them in the multipart request, following the same pattern as `detail_level`.

#### Audio Playback (`AudioPlayer.kt`, `AudioPlayerImpl.kt`, `ConversationRepository.kt`)

Add a `parseSampleRate` method to `AudioPlayerImpl` (alongside the existing `isWavFormat`) that parses sample rate from WAV header bytes 24-27 (little-endian uint32):

```kotlin
fun parseSampleRate(wavData: ByteArray): Int {
    if (wavData.size > 27 && isWavFormat(wavData)) {
        return (wavData[24].toInt() and 0xFF) or
               ((wavData[25].toInt() and 0xFF) shl 8) or
               ((wavData[26].toInt() and 0xFF) shl 16) or
               ((wavData[27].toInt() and 0xFF) shl 24)
    }
    return 16000
}
```

All 3 `audioPlayer.play(audioData)` call sites in `ConversationRepository` change to pass the parsed sample rate. This makes playback correct for any TTS backend sample rate (Piper 22050 Hz, OmniVoice 24000 Hz, etc.).

### 2. Orchestrator

#### Converse Endpoint (`main.py`)

- Add `voice: str = Form(None)` and `speed: float = Form(None)` parameters to `voice_converse()`
- Thread them through `_run_converse_pipeline()` → `_text_to_speech()`
- `_text_to_speech()` uses request values if provided, falls back to `TTS_VOICE` / `TTS_SPEED` env vars

#### Docker Compose (`deploy/app-vm/docker-compose.yml`)

- Rename env vars: `KOKORO_BASE_URL` → `OMNIVOICE_BASE_URL`, `KOKORO_API_KEY` → `OMNIVOICE_API_KEY`
- Change `TTS_BACKEND=piper` → `TTS_BACKEND=omnivoice`
- Change `TTS_VOICE=en_GB-cori-high` → `TTS_VOICE=fable`

### 3. TTS-service

#### Config (`config.py`)

Rename all `kokoro_*` fields to `omnivoice_*`:
- `omnivoice_base_url` (env: `OMNIVOICE_BASE_URL`)
- `omnivoice_api_key` (env: `OMNIVOICE_API_KEY`)
- `omnivoice_model` → default `"omnivoice"`
- `omnivoice_default_voice` → default `"fable"`
- `omnivoice_default_speed` → default `1.0`

#### Backend (`backends.py`)

- Rename `KokoroBackend` → `OmniVoiceBackend`
- Update all log/error strings from "Kokoro" to "OmniVoice"
- No logic changes — HTTP request shape already matches OmniVoice server API

#### Routes (`routes.py`)

- Update `isinstance` check from `KokoroBackend` to `OmniVoiceBackend`
- Update voice listing for OmniVoice backend to return all 4 preset voices

#### Main (`main.py`)

- Read `OMNIVOICE_*` env vars instead of `KOKORO_*`
- Rename backend selector value from `"kokoro"` to `"omnivoice"`

### 4. Voice-agent (OmniVoice Server)

#### VOICE_MAP (`deploy/omnivoice/server.py`)

Update entries so the 4 preset names map to British voices:
- `"fable"` → `"female, british accent, young adult"` (already correct)
- `"shimmer"` → `"female, british accent, middle-aged"` (was: `"female, middle-aged, moderate pitch"`)
- `"echo"` → `"male, british accent, young adult"` (was: `"male, young adult, moderate pitch"`)
- `"onyx"` → `"male, british accent, middle-aged"` (was: `"male, middle-aged, low pitch"`)

Keep all other VOICE_MAP entries (alloy, nova, legacy kokoro names) for backwards compatibility.

## Files Changed

| File | Change Type |
|---|---|
| `Claude-Auto/app/src/main/res/layout/activity_main.xml` | Modify — add voice spinner + speed slider |
| `Claude-Auto/app/src/main/res/values/strings.xml` | Modify — add voice/speed string arrays |
| `Claude-Auto/app/src/main/kotlin/.../MainActivity.kt` | Modify — wire up voice spinner + speed slider |
| `Claude-Auto/core/src/main/kotlin/.../ClaudeApiService.kt` | Modify — add voice + speed form parts |
| `Claude-Auto/core/src/main/kotlin/.../ClaudeApiClient.kt` | Modify — read prefs, include in request |
| `Claude-Auto/core/src/main/kotlin/.../AudioPlayer.kt` | Modify — no interface change needed (default param) |
| `Claude-Auto/core/src/main/kotlin/.../AudioPlayerImpl.kt` | Modify — add parseSampleRate helper |
| `Claude-Auto/core/src/main/kotlin/.../ConversationRepository.kt` | Modify — pass parsed sample rate to play() |
| `orchestrator/service/main.py` | Modify — accept + thread voice/speed |
| `orchestrator/deploy/app-vm/docker-compose.yml` | Modify — rename KOKORO→OMNIVOICE, switch backend |
| `TTS-service/server/src/tts_server/config.py` | Modify — rename kokoro→omnivoice fields |
| `TTS-service/server/src/tts_server/core/backends.py` | Modify — rename KokoroBackend→OmniVoiceBackend |
| `TTS-service/server/src/tts_server/api/routes.py` | Modify — update isinstance + voice listing |
| `TTS-service/server/src/tts_server/main.py` | Modify — update backend init + env vars |
| `voice-agent/deploy/omnivoice/server.py` | Modify — update VOICE_MAP entries |

## Not Changed

- Voice-VM deployment scripts (`deploy.sh`, `startup-script.sh`, `recover.sh`) — work as-is
- Nginx config — routes are path-based, unaffected
- Speaches config — STT-only, unaffected
- `.env` files — protected, require explicit approval before modification
- `orchestrator/.env` — no changes needed (voice VM IPs unchanged)
