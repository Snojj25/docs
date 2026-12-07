# Architecture Overview

The Claude Code Super App turns a car (or any speech-first surface) into a Claude Code client. A user speaks; the audio is uploaded to a hub on a small always-on VM; the hub calls a GPU VM for transcription; the transcript is delivered to a persistent Claude Code CLI session running in tmux; Claude's reply is sent through the same GPU VM for speech synthesis; the resulting WAV is returned to the client and played back. The same hub also serves a Telegram-driven autonomous coding agent, a markdown narration engine, and a phone UI for managing sessions and Git repos.

This page is the cross-repo map. Each section is one paragraph and a link — depth lives in each repo's `docs/`.

> **Where this is heading:** [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md) reframes the orchestrator as a use-case-agnostic **Agent Gateway** and pulls Studij out into its own repo/service, so new apps plug into the same lower layers without touching the hub. Phases 0–2 have landed (generic `/v1/agent/turn` + agent profiles). The **meeting assistant** (voice-first field-sales copilot) is the first app built on this pattern — see [`meeting-assistant-plan.md`](meeting-assistant-plan.md). Phase 3 (study-service extraction) is built but not yet cut over.

---

## The big picture

```
                      ┌───────────────────────────────────────────────────────────┐
                      │                       USER SURFACES                       │
                      └───────────────────────────────────────────────────────────┘
                         │                       │                          │
                  Android Auto +              Telegram                 curl / Web UI
                  phone UI (Kotlin)            mobile                  (browser)
                  Claude-Auto repo               │                          │
                         │                       │                          │
                         │ HTTPS + Bearer        │ Bot API poll             │ HTTPS + Bearer
                         │ APP_API_TOKEN         │ TELEGRAM_BOT_TOKEN       │ APP_API_TOKEN
                         ▼                       │                          ▼
   ┌───────────────────────────────────────────────────────────────────────────────┐
   │  GCE App VM (tee-testing-agent, e2-standard-2, always-on, us-central1-a)      │
   │                                                                               │
   │   ┌────────────┐      ┌────────────────────────┐      ┌──────────────────┐    │
   │   │  nginx     │◄────►│  orchestrator (FastAPI)│◄────►│  tts-service     │    │
   │   │  :80/:443  │      │  :8080  (Docker)       │      │  :8000  (Docker) │    │
   │   │  (Docker)  │      │                        │      │  Piper or proxy  │    │
   │   └────────────┘      └─────────┬──────────────┘      └────────┬─────────┘    │
   │                                  │ HTTP (no auth)               │ HTTPS+Bearer│
   │                                  │ host.docker.internal:9001    │ to Voice VM │
   │                                  ▼                              │             │
   │                       ┌────────────────────────┐                │             │
   │                       │  session-manager       │                │             │
   │                       │  systemd, :9001        │                │             │
   │                       │  owns tmux + worktrees │                │             │
   │                       └─────────┬──────────────┘                │             │
   │                                  │ spawns / kills tmux           │             │
   │                                  ▼                               │             │
   │       ┌────────────────────────────────────────────────┐         │             │
   │       │  tmux: session-1, session-2, ... session-N     │         │             │
   │       │  each = `claude` CLI in /data/sessions/<id>/   │         │             │
   │       │  each forks a voice-channel MCP child          │         │             │
   │       │   ┌──────────────────────────────┐             │         │             │
   │       │   │ voice-channel (Bun)          │             │         │             │
   │       │   │ MCP stdio ↔ Claude           │             │         │             │
   │       │   │ HTTP :9000 (default bot)     │◄─orchestrator HTTP    │             │
   │       │   │ HTTP :9100-9199 (per session)│  submit+poll, no auth │             │
   │       │   └──────────────────────────────┘             │         │             │
   │       └────────────────────────────────────────────────┘         │             │
   │                                                                  │             │
   │   /data/sqlite/superapp.db   ←── shared by orchestrator +         │             │
   │                                   session-manager via import db   │             │
   │   /data/sessions/<id>/{tree, uploads, .session-id}                │             │
   │   /data/repos/<slug>/        /data/audio/<conv>.wav               │             │
   └───────────────────────────────────────────────────────────────────┼─────────────┘
                                                                       │
                                              Internal GCP network     │
                                              HTTP + VOICE_API_KEY     │
                                                                       ▼
                                  ┌──────────────────────────────────────────────────┐
                                  │  GCE Voice VM (tee-agent-extensions,              │
                                  │     n1-standard-4 + NVIDIA T4, on-demand)         │
                                  │                                                   │
                                  │   ┌────────┐ ┌──────────────┐ ┌──────────────┐   │
                                  │   │ nginx  │ │ speaches     │ │ omnivoice    │   │
                                  │   │ :8000  │ │ Whisper STT  │ │ TTS + clone  │   │
                                  │   └────────┘ │ float16 CUDA │ │ FastAPI      │   │
                                  │              └──────────────┘ └──────────────┘   │
                                  │   /v1/audio/transcriptions  → speaches             │
                                  │   /v1/audio/speech          → omnivoice            │
                                  │   /v1/voices                → omnivoice            │
                                  └──────────────────────────────────────────────────┘
```

Protocols:
- `═►` HTTPS + Bearer `APP_API_TOKEN` (client → hub)
- `─►` HTTP + Bearer `VOICE_API_KEY` (hub → GPU VM)
- `─►` HTTP no auth (hub → host services on localhost)
- MCP stdio (Claude ↔ voice-channel child process)

---

## Per-service role

**orchestrator** is the central HTTP hub. Docker containers (nginx + FastAPI orchestrator + TTS-service + a profile-gated study-service) plus two host systemd services (session-manager + claude-code-bot) on a single GCE App VM. Accepts authenticated client requests and routes them to: Whisper STT and Kokoro/OmniVoice TTS on the Voice VM; one or more persistent Claude Code sessions in tmux; the markdown narration loopback. It now also exposes the use-case-agnostic **Agent Gateway** (`POST /v1/agent/turn`) and gives sessions an **agent profile** (`sessions.profile` → `service/profiles.py`), so a new app is a config entry rather than new hub code — see [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md). State lives in `/data/sqlite/superapp.db` shared between orchestrator and session-manager via `import db`. Deep dive: [`../core/orchestrator/docs/architecture.md`](../core/orchestrator/docs/architecture.md).

**voice-channel** is the MCP bridge. Single Bun/TypeScript process; Claude Code forks it at startup as an MCP stdio plugin, and it simultaneously opens an HTTP server (port 9000 for the default bot session, 9100–9199 for per-user sessions) that the orchestrator uses to submit voice/narration jobs. Async submit+poll decouples the orchestrator's request cycle from Claude's variable latency. The single MCP tool it exposes — `voice_reply` — carries response text plus optional structured metadata. No DB, no outbound HTTP, 5-minute TTL on completed entries. Deep dive: [`../core/voice-channel/docs/architecture.md`](../core/voice-channel/docs/architecture.md).

**voice-agent** is the GPU compute layer. A dedicated GCE VM (n1-standard-4 + NVIDIA T4) running three Docker containers: Speaches handles STT via Whisper `small` (CUDA float16), a custom OmniVoice FastAPI wrapper handles TTS with voice-design and voice-cloning, nginx routes both behind a single OpenAI-compatible HTTP API on port 8000. Internal-only firewall. The App VM's `tts-service` proxies TTS calls to it; orchestrator proxies STT calls directly. Deep dive: [`../core/voice-agent/docs/architecture.md`](../core/voice-agent/docs/architecture.md).

**TTS-service** is the markdown narration engine. Docker container on the App VM (port 8000). Accepts markdown text or a URL; generates a spoken narration by routing through the orchestrator's `/v1/narrate` endpoint (backed by a Claude Code session); synthesizes speech sentence-by-sentence using either local Piper ONNX (CPU) or the Voice VM's OmniVoice API (GPU). `TTS_BACKEND=omnivoice` in production; `piper` is CPU local-dev and the manual fallback. Two-layer SQLite cache (narrations + audio, 72h TTL). Exposes `POST /v1/tts/stream`, `WS /v1/tts/web`, and a static Web UI at `/web`. Deep dive: [`../tooling/TTS-service/docs/architecture.md`](../tooling/TTS-service/docs/architecture.md).

**Claude-Auto** is the Android Auto Kotlin client — the primary way to use the system from a car. Captures voice via `AudioRecord` (16 kHz PCM), wraps it as WAV, submits to the orchestrator over HTTP, polls until ready, plays back through car speakers via `AudioTrack` with `USAGE_ASSISTANT` audio focus. A companion phone UI (same APK) manages sessions, repos, file attachments, voice settings. Android Auto surfaces use Car App Library 1.7.0 with category `IOT` and three screens: session picker → conversation main → history. Talks only to the orchestrator; never directly to the Voice VM. Deep dive: [`../apps/Claude-Auto/docs/architecture.md`](../apps/Claude-Auto/docs/architecture.md).

**claude-code-bot** is the Claude Code agent layer. A persistent `claude` CLI process inside a tmux session managed by `session-manager`. Users submit tasks via Telegram (Claude Code channel plugin, polling) or voice (MCP child process); the agent routes them through markdown skills (PR review, issue triage, code generation, CI monitoring, heartbeat) using Claude Code's built-in tooling. No custom bot framework, no API server, no DB. Hooks, skills, memory, agent identity live in this repo. The session-manager owns the process; this repo owns what the process does once running. Deep dive: [`../core/claude-code-bot/docs/architecture.md`](../core/claude-code-bot/docs/architecture.md).

**study-service** is the Studij backend, extracted from the orchestrator (Phase 3). A FastAPI container on the App VM (port 8081, **profile-gated**) that owns the Studij product surface — `/v1/study/*` (session lifecycle, turns, per-turn audio, FSRS progress) and `/v1/ingest/*` (PDF upload) — plus its own `study.db` and transcript store. For the one thing it can't do itself, the agent LLM hop, it calls the orchestrator's `/v1/agent/turn` (STT via the gateway proxy, TTS local against tts-service). **Built + tested but not yet cut over:** nginx still routes `/v1/study` to the orchestrator; the study agent's skills/notes/FSRS state live in [`study-assistant`](../apps/studij/study-assistant/README.md). Deep dive: [`../apps/studij/study-service/README.md`](../apps/studij/study-service/README.md) + [`phase3-study-service-scoping.md`](phase3-study-service-scoping.md).

**meeting-service** is the meeting assistant backend, the first app built on the Agent Gateway pattern. A FastAPI service (port 8082) that owns `/v1/meeting/*` — sessions, STT→agent→TTS turns, transcripts, and a cross-meeting **follow-up ledger** derived from the `meeting/v1` envelope (`/v1/meeting/actions`, `/v1/meeting/accounts`). Calls the orchestrator's `/v1/agent/turn` for the agent hop; does its own TTS against tts-service. Google OAuth (HMAC session cookie) scopes data per user. **New — built + tested locally, not yet wired** (needs the engine profile, nginx `location /v1/meeting/`, and the compose service). Deep dive: [`../apps/meeting/meeting-service/README.md`](../apps/meeting/meeting-service/README.md) + [`meeting-assistant-plan.md`](meeting-assistant-plan.md).

**meeting-assistant** is the meeting agent brain — a `CLAUDE.md` persona (sales-copilot grounding discipline, outbound-action safety) plus five `.claude/skills/` (brief-meeting, capture-meeting, extract-actions, draft-followup, recall) and a Google Workspace MCP config. Emits the `meeting/v1` metadata envelope that meeting-service interprets. A pluggable profile on the Agent Gateway; **zero core changes** required. Deep dive: [`../apps/meeting/meeting-assistant/README.md`](../apps/meeting/meeting-assistant/README.md).

**meeting-car** provides in-car voice surfaces (Android Auto + iOS CarPlay) for the meeting assistant — a thin voice client of `meeting-service`. **New.** Deep dive: [`../apps/meeting/meeting-car/docs/architecture.md`](../apps/meeting/meeting-car/docs/architecture.md).

**muse** is a generative music app — "describe a song, hear it seconds later." Spotify-style UI with Android + iOS clients and a FastAPI backend. **Standalone — does not touch the voice/Claude-Code core.** Deep dive: [`../apps/muse/README.md`](../apps/muse/README.md).

---

## Major data flows

### 1. Voice command from Android Auto

1. User taps mic in the car. `AudioRecord` captures 16 kHz PCM.
2. App wraps PCM in a 44-byte RIFF/WAV header (`PcmToWavConverter`) and POSTs `multipart/form-data` to `POST /v1/voice/converse` with the active `session_id`. Bearer `APP_API_TOKEN` in `Authorization`. Returns `202 {job_id}`.
3. nginx proxies to orchestrator. Orchestrator forwards the audio to the Voice VM's `POST /v1/audio/transcriptions` (Bearer `VOICE_API_KEY`, internal IP, Whisper `small`).
4. Orchestrator looks up the session's `voice_port` in SQLite and POSTs the transcript as JSON to `http://localhost:<port>/voice` on the App VM. voice-channel returns `202 {request_id, status: "pending"}` and forwards the text to Claude over MCP stdio as a channel notification.
5. Android polls `GET /v1/voice/converse/{job_id}`. Orchestrator polls voice-channel's `GET /voice/{request_id}` until `completed`.
6. Claude eventually calls the `voice_reply` MCP tool with the response text. voice-channel marks the entry completed.
7. Orchestrator pulls the text, POSTs it to `tts-service:8000/v1/tts/stream` (raw PCM out + `X-Sample-Rate` header), wraps the PCM in WAV, writes to `/data/audio/<conv_id>.wav`, and returns it on the next client poll as `audio/wav`.
8. Android `AudioTrack` plays the WAV with `USAGE_ASSISTANT` audio focus.

### 2. Text / study turn

Same flow without steps 1, 3, 7, 8. Client POSTs JSON to `/v1/text/converse` or `/v1/study/sessions`. Reply is JSON (text + optional structured envelope: scope suggestions, citations, concept slug, progress). See `orchestrator/docs/api-reference.md` § "Text / study".

### 3. Markdown narration

A user pastes markdown into the TTS Web UI (`WS /v1/tts/web` on `tts-service:8000`) or invokes the Rust CLI (`tts-read`). `tts-service` POSTs the markdown to `http://orchestrator:8080/v1/narrate`; orchestrator routes through a Claude Code session to generate the narration text; tts-service synthesizes sentence-by-sentence via Piper or the Voice VM's OmniVoice; PCM streams back. Two-layer SQLite cache (narrations + audio, 72h TTL) skips redundant LLM calls and re-synthesis.

### 4. Telegram task

claude-code-bot's persistent `claude` process has the Telegram channel plugin loaded globally on the VM. Users message the bot; CLAUDE.md routes natural-language tasks to skills (`/pr-review`, `/issue-triage`, `/code-gen`, `/deploy-check`, etc.); the agent runs `gh`, edits code, runs CI checks, posts results back to Telegram. No HTTP server, no inbound port. See [`../core/claude-code-bot/docs/architecture.md`](../core/claude-code-bot/docs/architecture.md).

### 5. File upload + reference

Client POSTs a file to `/v1/files/upload` (Android: from the phone-side UI). Orchestrator writes it under `/data/sessions/session-<id>/uploads/<file_id>_<safe_name>`. Client then POSTs `/v1/files/reference` with the `file_id`; orchestrator injects a reference into the next turn. claude-code-bot's persistent default session also receives a notification so the user can chat about the file via Telegram.

---

## Per-user Claude Code session model

There are two kinds of `claude` processes in the system:

1. **The default bot session.** Launched once at boot by `claude-code-bot.service` (systemd oneshot + RemainAfterExit) via `start.sh`. Uses the default voice-channel on port **9000**. Has the Telegram channel plugin loaded. Its working directory is `/opt/superapp/claude-code-bot/`. The tmux session name is `agent` (legacy) — **not `session-N`** — so the orchestrator's `--resume` capture does not work for this session; its history is lost on restart. See [`../core/claude-code-bot/docs/api-reference.md`](../core/claude-code-bot/docs/api-reference.md) § "Known gotchas".

2. **Managed sessions.** Created on demand via `POST /api/sessions` and started via `POST /api/sessions/{id}/activate`. session-manager:
   - serializes via `_activate_lock`, enforces `MAX_ACTIVE_SESSIONS=3` (429 if exceeded);
   - atomically allocates the lowest free port in `VOICE_PORT_MIN..VOICE_PORT_MAX` (`9100..9199`) via `db.allocate_voice_port`;
   - kills any stale `session-<id>` tmux;
   - builds `claude --dangerously-load-development-channels server:voice-channel --remote-control --dangerously-skip-permissions [--resume <claude_session_id>]`;
   - spawns `tmux new-session -d -s session-<id> -c <worktree_path> -e VOICE_CHANNEL_PORT=<port> -- claude ...`;
   - watches the pane: sends `Down`+`Enter` on the bypass-permissions prompt, `Enter` on confirm prompts, declares ready on `"listening for channel messages"` (≤45s);
   - polls `http://localhost:<port>/health` for ≤20s (non-fatal);
   - marks status=`active` in SQLite.

Working directory: `/data/sessions/session-<id>/tree/` — a git worktree on branch `session/<slug>` if the session was linked to a repo. Resume: `_capture_session_id` reads `/data/sessions/session-<id>/.session-id` (written by the `scripts/capture-session-id.sh` SessionStart hook) on stop, so re-activation can `--resume` with the saved Claude session id. Stale cleanup runs on session-manager startup: every DB-`active` row is reconciled against `tmux has-session`; orphans are marked stopped, ports released.

The wire contract for all of this is in [`api-contracts.md`](api-contracts.md) § "orchestrator ↔ session-manager" and [`../core/orchestrator/docs/architecture.md`](../core/orchestrator/docs/architecture.md) § "Per-user Claude Code instance lifecycle".

---

## Deployment topology

Two GCE VMs in one project, one region, one zone (`us-central1-a` by default):

| VM | Machine type | Always on? | What runs on it |
|---|---|---|---|
| App VM (`tee-testing-agent` / `superapp-core`) | `e2-standard-2`, CPU | Yes | nginx + orchestrator + tts-service (Docker Compose) · **study-service** (Docker, profile-gated `study`, port 8081 — Phase 3 Studij backend, stood up but not yet cut over) · **meeting-service** (port 8082 — built + tested, not yet wired) · session-manager + claude-code-bot (systemd host) · voice-channel (child of claude-code-bot) · SQLite + filesystem state under `/data/` |
| Voice VM (`tee-agent-extensions`) | `n1-standard-4` + NVIDIA T4 | No (scale-to-zero) | speaches + omnivoice + nginx (Docker Compose) |

Exposed ports:
- App VM **80, 443** (nginx, internet-facing).
- Voice VM **8000** (internal-only firewall — App VM → Voice VM via internal IP).
- All other ports (8080, 8000-tts, 9000, 9001, 9100–9199) are localhost-only on the App VM.

Filesystem (App VM):
- `/data/sqlite/superapp.db` (WAL mode, shared writers)
- `/data/sessions/session-<id>/{tree, uploads, .session-id}`
- `/data/repos/<slug>/`
- `/data/audio/<conv_id>.wav`
- `/data/tts-cache/`
- `/opt/superapp/{orchestrator,voice-channel,TTS-service,claude-code-bot}/`
- `/opt/superapp/study-assistant/{state,notes}/` (bind-mounted RO into orchestrator container)

Filesystem (Voice VM):
- `/data/hf-cache/` (Whisper + OmniVoice weights)
- `/data/voices/` (`.pt` + `.wav` for voice clones; persists across spot preemption; lost on VM delete)

---

## Auth model

Four secrets, four scopes:

| Secret | Held by | Used to authenticate |
|---|---|---|
| `APP_API_TOKEN` | Android, web UI, curl, tts-service | client → nginx → orchestrator. Generated once by `deploy/app-vm/deploy.sh` and stored as GCE instance metadata `app-api-token`. |
| `VOICE_API_KEY` | orchestrator, tts-service | App VM → Voice VM (`Authorization: Bearer`). Same value used for STT and TTS proxy. |
| `TELEGRAM_BOT_TOKEN` | claude-code-bot only | Telegram channel plugin → Bot API (polling). Lives in `/opt/superapp/claude-code-bot/.env` (systemd `EnvironmentFile`). |
| GitHub creds | session-manager + Claude sessions | `git clone` / `git push` from worktrees. |

Internal HTTP traffic on the App VM (orchestrator ↔ session-manager ↔ voice-channel) is **unauthenticated** because it's localhost-only. Internal traffic between App VM and Voice VM is HTTP + Bearer only — no TLS — because the GCP firewall pins it to the internal network. Full matrix: [`api-contracts.md`](api-contracts.md) § "Auth/secrets matrix".

The Voice VM is always deployed with `--internal-only`; see the security model section in [`../core/voice-agent/docs/runbook.md`](../core/voice-agent/docs/runbook.md) for the firewall assumptions and the HTTPS requirement if that flag is ever omitted.

---

## Scale-to-zero and fallbacks

The **Voice VM** is scale-to-zero: stop it from the GCP console (or `make stop-voice` in `orchestrator/`) when not in use. Cold start ≈ 60–120 s (VM boot + container start + lazy model load on first request). Spot/preempted instances are restarted automatically; voice clones survive at `/data/voices/`.

When the Voice VM is down:
- **STT** has **no fallback** — `/v1/voice/converse` returns 503 once Whisper requests time out.
- **TTS** has a *manual* fallback: set `TTS_BACKEND=piper` on tts-service and restart. Piper runs entirely on CPU (Piper ONNX voices in `TTS-service/server/voices/`). **There is no automatic runtime failover** — tts-service will keep trying OmniVoice and failing until the env var is flipped. See [`../tooling/TTS-service/docs/runbook.md`](../tooling/TTS-service/docs/runbook.md).

---

## Known systemic gotchas

These are cross-cutting issues found across the audit. Each is covered in detail in the cited repo's `docs/`.

| Gotcha | Where it bites | Cited in |
|---|---|---|
| **Default bot session is named `agent`, not `session-N`** → its `claude_session_id` is never captured, so `--resume` does nothing → bot history is lost on restart. | claude-code-bot, orchestrator | [`../core/claude-code-bot/docs/api-reference.md`](../core/claude-code-bot/docs/api-reference.md), [`../core/orchestrator/docs/architecture.md`](../core/orchestrator/docs/architecture.md) |
| **T4 16 GB VRAM with both Speaches and OmniVoice `count: all` GPU** → OOM under concurrent STT+TTS load. | voice-agent | [`../core/voice-agent/docs/runbook.md`](../core/voice-agent/docs/runbook.md) |
| **No automatic OmniVoice → Piper runtime fallback** in tts-service — failover is manual via env var. | TTS-service | [`../tooling/TTS-service/docs/runbook.md`](../tooling/TTS-service/docs/runbook.md) |
| **`make talk` broken** in orchestrator Makefile (and the underlying `talk.sh`). | orchestrator | [`../core/orchestrator/docs/runbook.md`](../core/orchestrator/docs/runbook.md) |
| **`.env.example` stale across repos** — voice-agent's `VOICE_API_KEY` doesn't match `client.py`'s `API_KEY`; TTS-service is missing `OMNIVOICE_*` and `ORCHESTRATOR_URL`. | voice-agent, TTS-service | their `docs/runbook.md` |
| **No HTTPS internally** — App VM ↔ Voice VM is HTTP + Bearer; if firewall is misconfigured, `VOICE_API_KEY` goes in cleartext over the network. | voice-agent | [`../core/voice-agent/docs/runbook.md`](../core/voice-agent/docs/runbook.md) |
| **TTS-service has no auth on any endpoint**, and `WS /v1/tts/web` `_read_local_file` does no path sanitization → path-traversal risk. | TTS-service | [`../tooling/TTS-service/docs/api-reference.md`](../tooling/TTS-service/docs/api-reference.md) |
| **Android `network_security_config.xml` permits cleartext globally** + `ALLOW_ALL_HOSTS_VALIDATOR` for Android Auto host validation. | Claude-Auto | [`../apps/Claude-Auto/docs/architecture.md`](../apps/Claude-Auto/docs/architecture.md) |
| **`app/release/app-release.aab` checked into git** in Claude-Auto. | Claude-Auto | [`../apps/Claude-Auto/docs/runbook.md`](../apps/Claude-Auto/docs/runbook.md) |
| **`voicePort` field on `SessionInfo`** is surfaced to the UI but never used to open a separate connection. | Claude-Auto | [`../apps/Claude-Auto/docs/architecture.md`](../apps/Claude-Auto/docs/architecture.md) |

When you touch one of these, update the cited doc too. See [`/CLAUDE.md`](../CLAUDE.md) for cross-repo change protocol.
