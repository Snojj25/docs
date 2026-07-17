# Voice Selection & Speed Control Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add per-request voice selection (4 British presets) and speed control (0.5x–2.0x) to the Android app, threading parameters through Orchestrator → TTS-service → OmniVoice, while renaming all Kokoro references to OmniVoice.

**Architecture:** Voice and speed are sent as optional multipart form fields from the Android app through the existing `/v1/voice/converse` pipeline. Each layer passes them through to the next. The TTS backend switches from Piper (local ONNX) to OmniVoice (remote GPU). The Android app parses the WAV header sample rate for correct playback at any sample rate.

**Tech Stack:** Kotlin/Android (Retrofit, SharedPreferences, Material Components), Python/FastAPI (orchestrator, TTS-service), Docker Compose

---

### Task 1: Rename KokoroBackend → OmniVoiceBackend in TTS-service

**Files:**
- Modify: `TTS-service/server/src/tts_server/core/backends.py:55-117`
- Modify: `TTS-service/server/src/tts_server/api/routes.py:90-94,144-152`
- Modify: `TTS-service/server/src/tts_server/main.py:38-49`
- Modify: `TTS-service/server/src/tts_server/config.py:22-31`

- [ ] **Step 1: Rename class and references in backends.py**

In `TTS-service/server/src/tts_server/core/backends.py`, rename `KokoroBackend` to `OmniVoiceBackend` and update all string references:

```python
class OmniVoiceBackend:
    """TTS backend that calls OmniVoice via the voice-agent HTTP API."""

    def __init__(
        self,
        base_url: str,
        api_key: str = "",
        model: str = "omnivoice",
        default_voice: str = "fable",
        default_speed: float = 1.0,
        sample_rate: int = 24000,
    ) -> None:
        self._base_url = base_url.rstrip("/")
        self._api_key = api_key
        self._model = model
        self._default_voice = default_voice
        self._default_speed = default_speed
        self._sample_rate = sample_rate
```

In `synthesize_sentence`, update error messages:

```python
                raise SynthesisError(
                    f"OmniVoice returned {resp.status_code}: {resp.text[:200]}"
                )
```

```python
        except httpx.ConnectError as exc:
            raise SynthesisError(f"OmniVoice unreachable: {exc}") from exc
        except httpx.TimeoutException as exc:
            raise SynthesisError(f"OmniVoice timed out: {exc}") from exc
```

- [ ] **Step 2: Rename config fields in config.py**

In `TTS-service/server/src/tts_server/config.py`, replace all `kokoro_*` fields with `omnivoice_*`:

```python
    # Backend selection: "omnivoice" or "piper"
    tts_backend: str = "piper"

    # Upstream OmniVoice backend via voice-agent HTTP API
    omnivoice_base_url: str = ""
    omnivoice_api_key: str = ""
    omnivoice_model: str = "omnivoice"
    omnivoice_default_voice: str = "fable"
    omnivoice_default_speed: float = 1.0
    omnivoice_sample_rate: int = 24000
```

- [ ] **Step 3: Update main.py backend instantiation**

In `TTS-service/server/src/tts_server/main.py`, update the backend selection block (lines 38-49):

```python
    if settings.tts_backend == "omnivoice":
        from tts_server.core.backends import OmniVoiceBackend

        backend = OmniVoiceBackend(
            base_url=settings.omnivoice_base_url,
            api_key=settings.omnivoice_api_key,
            model=settings.omnivoice_model,
            default_voice=settings.omnivoice_default_voice,
            default_speed=settings.omnivoice_default_speed,
            sample_rate=settings.omnivoice_sample_rate,
        )
        logger.info("Using OmniVoice backend at %s", settings.omnivoice_base_url)
```

- [ ] **Step 4: Update routes.py isinstance checks and voice listing**

In `TTS-service/server/src/tts_server/api/routes.py`, update the import and isinstance checks:

Replace `from tts_server.core.backends import PiperBackend` with:

```python
from tts_server.core.backends import OmniVoiceBackend, PiperBackend
```

Update voice resolution in `tts_stream` (line 90-94):

```python
    if isinstance(synthesizer, PiperBackend):
        voice_name = body.voice or settings.tts_default_voice
    else:
        # OmniVoiceBackend
        voice_name = body.voice or synthesizer.default_voice
```

Update voice listing in `list_voices` (line 144-152):

```python
    if isinstance(synthesizer, PiperBackend):
        raw = synthesizer.list_voices()
    else:
        # OmniVoiceBackend: return the preset voices
        raw = [
            {"name": "fable", "language": "en_GB", "quality": "high"},
            {"name": "shimmer", "language": "en_GB", "quality": "high"},
            {"name": "echo", "language": "en_GB", "quality": "high"},
            {"name": "onyx", "language": "en_GB", "quality": "high"},
        ]
```

- [ ] **Step 5: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/TTS-service
git add server/src/tts_server/core/backends.py server/src/tts_server/config.py server/src/tts_server/main.py server/src/tts_server/api/routes.py
git commit -m "refactor: rename KokoroBackend to OmniVoiceBackend and update config fields"
```

---

### Task 2: Update OmniVoice server VOICE_MAP

**Files:**
- Modify: `voice-agent/deploy/omnivoice/server.py:48-66`

- [ ] **Step 1: Update VOICE_MAP entries for the 4 British presets**

In `voice-agent/deploy/omnivoice/server.py`, update the VOICE_MAP so `shimmer`, `echo`, and `onyx` map to British voices (fable is already correct):

```python
VOICE_MAP: dict[str, str] = {
    # OpenAI-compatible canonical names — British voice presets
    "fable":   "female, british accent, young adult",
    "shimmer": "female, british accent, middle-aged",
    "echo":    "male, british accent, young adult",
    "onyx":    "male, british accent, middle-aged",
    # Other OpenAI-compatible names (non-British)
    "alloy":   "female, middle-aged, moderate pitch",
    "nova":    "female, young adult, high pitch",
    # Legacy Kokoro voice names → closest OmniVoice mapping (backwards compat)
    "af_heart":    "female, young adult, moderate pitch",
    "af_bella":    "female, young adult, high pitch",
    "af_nicole":   "female, middle-aged, moderate pitch",
    "bf_emma":     "female, british accent, young adult",
    "bf_isabella": "female, british accent, middle-aged",
    "bm_daniel":   "male, british accent, young adult",
    "bm_george":   "male, british accent, middle-aged",
    "am_adam":     "male, young adult, moderate pitch",
    "am_michael":  "male, middle-aged, low pitch",
}

DEFAULT_VOICE = "fable"
```

- [ ] **Step 2: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/voice-agent
git add deploy/omnivoice/server.py
git commit -m "feat: update VOICE_MAP with British voice presets and default to fable"
```

---

### Task 3: Update orchestrator docker-compose.yml

**Files:**
- Modify: `orchestrator/deploy/app-vm/docker-compose.yml:34-35,50-52`

- [ ] **Step 1: Update environment variables**

In `orchestrator/deploy/app-vm/docker-compose.yml`, update the orchestrator service env vars:

```yaml
      - TTS_VOICE=fable
      - TTS_SPEED=1.0
```

Update the tts-service env vars:

```yaml
      - TTS_BACKEND=omnivoice
      - OMNIVOICE_BASE_URL=http://${VOICE_VM_INTERNAL_IP}:8000
      - OMNIVOICE_API_KEY=${VOICE_API_KEY}
```

- [ ] **Step 2: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/orchestrator
git add deploy/app-vm/docker-compose.yml
git commit -m "feat: switch TTS backend to omnivoice and rename env vars"
```

---

### Task 4: Thread voice/speed through orchestrator converse endpoint

**Files:**
- Modify: `orchestrator/service/main.py:158,184,214-219,437-468`

- [ ] **Step 1: Add voice and speed parameters to voice_converse endpoint**

In `orchestrator/service/main.py`, update the `voice_converse` endpoint (line 214) to accept voice and speed:

```python
@app.post("/v1/voice/converse", status_code=202)
async def voice_converse(
    audio: UploadFile = File(...),
    conversation_id: str = Form(None),
    audio_format: str = Form(None),
    detail_level: str = Form("standard"),  # overview | standard | detailed
    voice: str = Form(None),
    speed: float = Form(None),
):
```

- [ ] **Step 2: Pass voice and speed to _run_converse_pipeline**

Update the `asyncio.create_task` call (line 238):

```python
    asyncio.create_task(_run_converse_pipeline(job_id, audio_bytes, filename, detail_level=detail_level, voice=voice, speed=speed))
```

- [ ] **Step 3: Update _run_converse_pipeline signature and TTS call**

Update the function signature (line 158):

```python
async def _run_converse_pipeline(job_id: str, audio_bytes: bytes, filename: str, detail_level: str = "standard", voice: str = None, speed: float = None):
```

Update the TTS call (line 184):

```python
        response_audio = await _text_to_speech(base, tts_text, voice=voice, speed=speed)
```

- [ ] **Step 4: Update _text_to_speech to accept per-request voice/speed**

Update the function (lines 458-468):

```python
async def _text_to_speech(base_url: str, text: str, voice: str = None, speed: float = None) -> bytes:
    """Send text to TTS service and return WAV audio bytes."""
    try:
        async with httpx.AsyncClient(timeout=60.0) as client:
            resp = await client.post(
                f"{TTS_SERVICE_URL}/v1/tts/stream",
                json={
                    "text": text,
                    "voice": voice or TTS_VOICE,
                    "speed": speed or TTS_SPEED,
                },
            )
```

- [ ] **Step 5: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/orchestrator
git add service/main.py
git commit -m "feat: thread voice and speed parameters through converse pipeline"
```

---

### Task 5: Android app — add sample rate parsing to AudioPlayerImpl

**Files:**
- Modify: `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/audio/AudioPlayerImpl.kt:82-88`
- Modify: `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt:108,152,207`

- [ ] **Step 1: Add parseSampleRate method to AudioPlayerImpl**

In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/audio/AudioPlayerImpl.kt`, add a `parseSampleRate` method after `isWavFormat` (line 88):

```kotlin
    fun parseSampleRate(data: ByteArray): Int {
        if (data.size > 27 && isWavFormat(data)) {
            return (data[24].toInt() and 0xFF) or
                   ((data[25].toInt() and 0xFF) shl 8) or
                   ((data[26].toInt() and 0xFF) shl 16) or
                   ((data[27].toInt() and 0xFF) shl 24)
        }
        return 16000
    }
```

- [ ] **Step 2: Update ConversationRepository to pass parsed sample rate**

In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt`, change the type of `audioPlayer` from `AudioPlayer` to `AudioPlayerImpl` in the constructor (line 15) so we can call `parseSampleRate`:

Actually, the cleaner approach is to add `parseSampleRate` to the `AudioPlayer` interface. In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/audio/AudioPlayer.kt`:

```kotlin
interface AudioPlayer {
    suspend fun play(audioData: ByteArray, sampleRate: Int = 16000)
    fun stop()
    fun isPlaying(): Boolean
    fun parseSampleRate(data: ByteArray): Int
}
```

Then update all 3 call sites in `ConversationRepository.kt`:

Line 108 — in `approveAndSend()`:
```kotlin
                        audioPlayer.play(response.audioData, audioPlayer.parseSampleRate(response.audioData))
```

Line 152 — in `replayMessage()`:
```kotlin
            audioPlayer.play(audioData, audioPlayer.parseSampleRate(audioData))
```

Line 207 — in `fetchAndPlayConversationAudio()`:
```kotlin
                        audioPlayer.play(audioBytes, audioPlayer.parseSampleRate(audioBytes))
```

- [ ] **Step 3: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/Claude-Auto
git add core/src/main/kotlin/com/snojj25/claudeauto/core/audio/AudioPlayer.kt core/src/main/kotlin/com/snojj25/claudeauto/core/audio/AudioPlayerImpl.kt core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt
git commit -m "feat: parse WAV sample rate from header for correct playback"
```

---

### Task 6: Android app — add voice and speed to API layer

**Files:**
- Modify: `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiService.kt:13-18`
- Modify: `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiClient.kt:28-47`
- Modify: `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt:86-87`

- [ ] **Step 1: Add voice and speed parts to ClaudeApiService**

In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiService.kt`, update `submitConverse`:

```kotlin
    @Multipart
    @POST("v1/voice/converse")
    suspend fun submitConverse(
        @Part audio: MultipartBody.Part,
        @Part("conversation_id") conversationId: RequestBody,
        @Part("audio_format") audioFormat: RequestBody,
        @Part("detail_level") detailLevel: RequestBody,
        @Part("voice") voice: RequestBody,
        @Part("speed") speed: RequestBody
    ): Response<ResponseBody>
```

- [ ] **Step 2: Update ClaudeApiClient.sendAudio to accept and pass voice/speed**

In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiClient.kt`, update the `sendAudio` method signature (line 28):

```kotlin
    suspend fun sendAudio(wavData: ByteArray, conversationId: String, detailLevel: String = "standard", voice: String = "fable", speed: Float = 1.0f): Result<AudioResponse> {
        return try {
            val jobId = submitAudio(wavData, conversationId, detailLevel, voice, speed).getOrElse { return Result.failure(it) }
            pollForResult(jobId)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
```

Update `submitAudio` (line 37):

```kotlin
    private suspend fun submitAudio(wavData: ByteArray, conversationId: String, detailLevel: String, voice: String, speed: Float): Result<String> {
        val audioPart = MultipartBody.Part.createFormData(
            "audio",
            "recording.wav",
            wavData.toRequestBody("audio/wav".toMediaType())
        )
        val conversationIdBody = conversationId.toRequestBody("text/plain".toMediaType())
        val audioFormatBody = "wav".toRequestBody("text/plain".toMediaType())
        val detailLevelBody = detailLevel.toRequestBody("text/plain".toMediaType())
        val voiceBody = voice.toRequestBody("text/plain".toMediaType())
        val speedBody = speed.toString().toRequestBody("text/plain".toMediaType())

        val response = apiService.submitConverse(audioPart, conversationIdBody, audioFormatBody, detailLevelBody, voiceBody, speedBody)
```

- [ ] **Step 3: Update ConversationRepository to read voice/speed from prefs and pass to sendAudio**

In `Claude-Auto/core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt`, update `approveAndSend()` (lines 86-87):

```kotlin
                val detailLevel = prefs.getString("detail_level", "standard") ?: "standard"
                val voice = prefs.getString("voice", "fable") ?: "fable"
                val speed = prefs.getString("speed", "1.0")?.toFloatOrNull() ?: 1.0f
                val result = apiClient.sendAudio(wavData, conversationId, detailLevel, voice, speed)
```

- [ ] **Step 4: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/Claude-Auto
git add core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiService.kt core/src/main/kotlin/com/snojj25/claudeauto/core/network/ClaudeApiClient.kt core/src/main/kotlin/com/snojj25/claudeauto/core/state/ConversationRepository.kt
git commit -m "feat: send voice and speed parameters in converse API request"
```

---

### Task 7: Android app — add voice spinner and speed slider UI

**Files:**
- Modify: `Claude-Auto/app/src/main/res/values/strings.xml`
- Modify: `Claude-Auto/app/src/main/res/layout/activity_main.xml:88-99`
- Modify: `Claude-Auto/app/src/main/kotlin/com/snojj25/claudeauto/app/MainActivity.kt:76-94`

- [ ] **Step 1: Add string resources**

In `Claude-Auto/app/src/main/res/values/strings.xml`, add these entries before the `</resources>` closing tag:

```xml
    <string name="voice_label">Voice</string>
    <string-array name="voice_labels">
        <item>Fable — Young British Female</item>
        <item>Shimmer — Mature British Female</item>
        <item>Echo — Young British Male</item>
        <item>Onyx — Mature British Male</item>
    </string-array>
    <string-array name="voice_values">
        <item>fable</item>
        <item>shimmer</item>
        <item>echo</item>
        <item>onyx</item>
    </string-array>
    <string name="speed_label">Speed: %s</string>
```

- [ ] **Step 2: Add voice spinner and speed slider to layout**

In `Claude-Auto/app/src/main/res/layout/activity_main.xml`, add after the detail level spinner (after line 99, before the divider View):

```xml
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/voice_label"
            android:textSize="14sp"
            android:layout_marginTop="12dp"
            android:layout_marginBottom="4dp" />

        <Spinner
            android:id="@+id/spinnerVoice"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="12dp" />

        <TextView
            android:id="@+id/txtSpeedLabel"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Speed: 1.0x"
            android:textSize="14sp"
            android:layout_marginBottom="4dp" />

        <SeekBar
            android:id="@+id/seekBarSpeed"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:min="0"
            android:max="15"
            android:progress="5"
            android:layout_marginBottom="8dp" />
```

Note: SeekBar range 0–15 maps to speed 0.5x–2.0x with step 0.1 (progress 5 = 1.0x, formula: `speed = 0.5 + progress * 0.1`).

- [ ] **Step 3: Wire up voice spinner in MainActivity**

In `Claude-Auto/app/src/main/kotlin/com/snojj25/claudeauto/app/MainActivity.kt`, add after the detail level spinner block (after line 94):

```kotlin
        // Voice spinner
        val spinnerVoice = findViewById<android.widget.Spinner>(R.id.spinnerVoice)
        val voiceLabels = resources.getStringArray(R.array.voice_labels)
        val voiceValues = resources.getStringArray(R.array.voice_values)
        val voiceAdapter = android.widget.ArrayAdapter(this, android.R.layout.simple_spinner_item, voiceLabels)
        voiceAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinnerVoice.adapter = voiceAdapter

        val savedVoice = prefs.getString("voice", "fable") ?: "fable"
        val savedVoiceIndex = voiceValues.indexOf(savedVoice)
        if (savedVoiceIndex >= 0) spinnerVoice.setSelection(savedVoiceIndex)

        spinnerVoice.onItemSelectedListener = object : android.widget.AdapterView.OnItemSelectedListener {
            override fun onItemSelected(parent: android.widget.AdapterView<*>?, view: View?, position: Int, id: Long) {
                prefs.edit().putString("voice", voiceValues[position]).apply()
            }
            override fun onNothingSelected(parent: android.widget.AdapterView<*>?) {}
        }
```

- [ ] **Step 4: Wire up speed slider in MainActivity**

Continuing in `MainActivity.kt`, add after the voice spinner block:

```kotlin
        // Speed slider
        val txtSpeedLabel = findViewById<TextView>(R.id.txtSpeedLabel)
        val seekBarSpeed = findViewById<android.widget.SeekBar>(R.id.seekBarSpeed)

        val savedSpeed = prefs.getString("speed", "1.0")?.toFloatOrNull() ?: 1.0f
        val savedProgress = ((savedSpeed - 0.5f) / 0.1f).toInt().coerceIn(0, 15)
        seekBarSpeed.progress = savedProgress
        txtSpeedLabel.text = getString(R.string.speed_label, String.format("%.1fx", savedSpeed))

        seekBarSpeed.setOnSeekBarChangeListener(object : android.widget.SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(seekBar: android.widget.SeekBar?, progress: Int, fromUser: Boolean) {
                val speed = 0.5f + progress * 0.1f
                txtSpeedLabel.text = getString(R.string.speed_label, String.format("%.1fx", speed))
                if (fromUser) {
                    prefs.edit().putString("speed", String.format("%.1f", speed)).apply()
                }
            }
            override fun onStartTrackingTouch(seekBar: android.widget.SeekBar?) {}
            override fun onStopTrackingTouch(seekBar: android.widget.SeekBar?) {}
        })
```

- [ ] **Step 5: Commit**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/Claude-Auto
git add app/src/main/res/values/strings.xml app/src/main/res/layout/activity_main.xml app/src/main/kotlin/com/snojj25/claudeauto/app/MainActivity.kt
git commit -m "feat: add voice picker and speed slider to settings UI"
```

---

### Task 8: Build and verify Android app

**Files:** (no new files — build verification)

- [ ] **Step 1: Build the Android app**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/Claude-Auto
./gradlew assembleDebug 2>&1 | tail -20
```

Expected: BUILD SUCCESSFUL

- [ ] **Step 2: Fix any compilation errors**

If the build fails, read the error output and fix. Common issues:
- Missing imports (add `import android.widget.SeekBar` if needed)
- `android:min` attribute on SeekBar requires API 26+ (the app already targets 26+, so this should be fine)

- [ ] **Step 3: Commit fixes if any**

```bash
cd /Users/snojj25/Desktop/Projects/claude-superapp/Claude-Auto
git add -A
git commit -m "fix: resolve build issues from voice/speed UI changes"
```

---

### Task 9: End-to-end integration test

**Files:** (no file changes — manual verification)

- [ ] **Step 1: Test OmniVoice with each preset voice via curl**

Run from the local machine against the voice-VM:

```bash
for voice in fable shimmer echo onyx; do
  echo "Testing voice: $voice"
  curl -s -X POST http://35.193.203.109:8000/v1/audio/speech \
    -H "Authorization: Bearer ca59b4982ad4e0d4f63ec7bc67db8598" \
    -H "Content-Type: application/json" \
    -d "{\"model\":\"omnivoice\",\"voice\":\"$voice\",\"input\":\"Hello, this is a test of the $voice voice.\",\"response_format\":\"wav\"}" \
    -o "$TMPDIR/test_${voice}.wav" && echo "OK: $(wc -c < "$TMPDIR/test_${voice}.wav") bytes" || echo "FAILED"
done
```

Expected: 4 WAV files, each with different voice characteristics.

- [ ] **Step 2: Test speed parameter**

```bash
curl -s -X POST http://35.193.203.109:8000/v1/audio/speech \
  -H "Authorization: Bearer ca59b4982ad4e0d4f63ec7bc67db8598" \
  -H "Content-Type: application/json" \
  -d '{"model":"omnivoice","voice":"fable","input":"Testing speed control at one point five x.","response_format":"wav","speed":1.5}' \
  -o "$TMPDIR/test_speed.wav" && afplay "$TMPDIR/test_speed.wav"
```

Expected: Noticeably faster speech than default.

- [ ] **Step 3: Verify WAV sample rate in generated files**

```bash
python3 -c "
import struct, sys
for f in ['fable','shimmer','echo','onyx']:
    path = '$TMPDIR/test_' + f + '.wav'
    with open(path, 'rb') as fh:
        fh.seek(24)
        sr = struct.unpack('<I', fh.read(4))[0]
        print(f'{f}: {sr} Hz')
"
```

Expected: All show `24000 Hz`.
