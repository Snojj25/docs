# Getting Started

You just cloned `claude-superapp/`. This page orients you. For deeper material, follow the links — don't try to read everything.

## What you cloned

A monorepo-of-repos. `claude-superapp/` is a parent directory that contains eight independent Git repos. Each repo has its own `README.md`, `CLAUDE.md`, and `docs/` directory. There is no top-level package, no top-level lockfile — only a top-level `Makefile` that wraps a few `gcloud` commands and a `setup-vm.sh` that bootstraps the App VM.

```
claude-superapp/
├── Makefile, setup-vm.sh        ← top-level deploy shims
├── README.md, CLAUDE.md         ← portal + cross-repo rules
├── docs/                        ← THIS DIRECTORY — cross-cutting docs only
├── orchestrator/                ← HTTP hub / Agent Gateway + session-manager + SQLite
├── voice-channel/               ← MCP bridge (Bun/TS, host process)
├── voice-agent/                 ← Whisper STT + OmniVoice TTS (GPU VM)
├── TTS-service/                 ← markdown narration (App VM container)
├── Claude-Auto/                 ← Android Auto + phone UI (Kotlin)
├── claude-code-bot/             ← Telegram-driven agent (skills + CLAUDE.md)
├── study-assistant/             ← Studij study agent (notes + skills) + PWA frontend
└── study-service/               ← Studij backend (Phase 3, built; not yet cut over)
```

## What each repo does, in one sentence

- **orchestrator** — every external client talks to this. Routes voice/text to a tmux'd Claude Code session; now also exposes the use-case-agnostic Agent Gateway (`/v1/agent/turn`).
- **voice-channel** — sits between the orchestrator (HTTP) and Claude Code (MCP stdio). One Bun process, two transports.
- **voice-agent** — the GPU VM. Whisper for STT, OmniVoice for TTS.
- **TTS-service** — pastes a markdown doc, gets a podcast-style narration. Container on the App VM.
- **Claude-Auto** — the Android app that runs in the car. The whole reason this thing exists.
- **claude-code-bot** — `claude` running 24/7 in tmux, reading Telegram, doing PR reviews and CI checks.
- **study-assistant** — the Studij tutor agent (notes + Socratic skills) + the Studij PWA. Study sessions run in worktrees cut from here.
- **study-service** — the Studij backend (`/v1/study/*` + `/v1/ingest/*`), extracted from the orchestrator; calls the gateway to reach the agent. Built, not yet cut over.

## Where to start, by role

**Operator** (you need to keep the system running)
1. [`architecture-overview.md`](architecture-overview.md) — get the map in your head.
2. [`deployment.md`](deployment.md) — the deploy flow.
3. [`../core/orchestrator/docs/runbook.md`](../core/orchestrator/docs/runbook.md) — the most useful runbook in the repo set.

**App developer** (you're touching server-side code)
1. [`architecture-overview.md`](architecture-overview.md) §§ "Data flows" and "Per-user session model".
2. [`api-contracts.md`](api-contracts.md) — what wire contracts you must not break silently.
3. The relevant repo's `docs/architecture.md` and `docs/api-reference.md`.

**Voice/audio developer** (Whisper, OmniVoice, Kokoro, Piper)
1. [`../core/voice-agent/docs/architecture.md`](../core/voice-agent/docs/architecture.md)
2. [`../tooling/TTS-service/docs/architecture.md`](../tooling/TTS-service/docs/architecture.md) — the fallback layer.
3. [`api-contracts.md`](api-contracts.md) § "orchestrator ↔ tts-service" and § "tts-service ↔ voice VM".

**Android developer**
1. [`../apps/Claude-Auto/docs/architecture.md`](../apps/Claude-Auto/docs/architecture.md)
2. [`../core/orchestrator/docs/api-reference.md`](../core/orchestrator/docs/api-reference.md) — the only API surface the Android app sees.

## Local dev story

What runs locally and what doesn't:

| Service | Local? | Notes |
|---|---|---|
| `orchestrator` | Yes | `docker compose up orchestrator` from `orchestrator/deploy/app-vm/`. Needs `/data` dirs on disk. |
| `TTS-service` | Yes (Piper backend) | `TTS_BACKEND=piper` runs entirely on CPU. Set `TTS_BACKEND=omnivoice` only if you can reach the Voice VM. |
| `voice-channel` | Yes | `bun server.ts`. Pure HTTP+MCP, no GPU, no DB. |
| `voice-agent` | **No** | Needs NVIDIA T4 + CUDA 12.4. Local dev paths bypass STT and use Piper TTS. |
| `claude-code-bot` | Yes (with caveats) | Needs a Telegram bot token and a tmux that the human can attach to. |
| `Claude-Auto` | Yes (Android Studio emulator) | Point `server_host` SharedPreference at your local orchestrator. |

The common local combo: **orchestrator + voice-channel + Piper-mode TTS-service + an Android-Auto emulator** is enough to round-trip voice locally on a laptop, with no GPU. Whisper-on-CPU is not part of the codebase; STT in local mode is currently unwired (see voice-agent `docs/runbook.md`).

To run the full stack locally you need a GCP project — there is no docker-compose superset that mocks the GPU containers.

## First-time GCP setup

See [`deployment.md`](deployment.md) for the end-to-end walkthrough. The short version: provision the App VM via `make setup` from `orchestrator/` (which invokes `setup-vm.sh` from this directory on the VM), then provision the Voice VM via `make deploy` from `voice-agent/`. Secrets generation is in [`../core/orchestrator/docs/runbook.md`](../core/orchestrator/docs/runbook.md).

## The CLAUDE.md doc-sync rules

Every repo has a `CLAUDE.md` with a **Doc Sync Rules** section. These rules tell Claude (and you) which `docs/*.md` files MUST be updated when a given code path changes. Example: if you change `service/main.py` route shapes in `orchestrator/`, you must also update `orchestrator/docs/api-reference.md` in the same PR.

These rules exist because this codebase is touched mostly by AI agents working in narrow contexts. Without them, docs decay in days. With them, a PR that breaks doc-sync is visibly incomplete.

When a change spans repos (e.g., the wire contract between orchestrator and voice-channel), update **both** repos' `docs/api-reference.md` AND [`docs/api-contracts.md`](api-contracts.md) here. See [`/CLAUDE.md`](../CLAUDE.md) for the protocol.

## What to read next

- New to the project? → [`architecture-overview.md`](architecture-overview.md)
- Need to deploy? → [`deployment.md`](deployment.md)
- Looking up a contract? → [`api-contracts.md`](api-contracts.md)
