# Claude Code Super App — Documentation Portal

A multi-repo system that turns a car (or any speech-first surface) into a Claude Code client. You speak, Whisper transcribes, a persistent Claude Code session does the work, Kokoro/OmniVoice speaks the answer back. Also: a Telegram-driven autonomous coding agent, a markdown narration engine, and a phone UI for managing sessions and Git repos.

This portal is the cross-repo entry point. Each repo also has its own deep `docs/` directory; this folder only covers the seams between them.

## Start here

- **[Getting Started](getting-started.md)** — "I just cloned this — what do I do?" for new contributors. Pick the right repo for your role.
- **[Architecture Overview](architecture-overview.md)** — the big picture: services, machines, data flows, ASCII diagram, known systemic gotchas.
- **[Deployment](deployment.md)** — fresh GCP project → live super-app walkthrough, day-2 ops, rollback.
- **[API Contracts](api-contracts.md)** — every wire contract that spans more than one repo. Env-var matrix, auth/secrets matrix.

The root [`/README.md`](../README.md) has the elevator pitch and the repo map. The root [`/CLAUDE.md`](../CLAUDE.md) sets cross-repo rules for Claude/agents working across multiple repos at once.

## Repos

| Repo | What it is | Read its docs |
|---|---|---|
| `orchestrator/` | The central HTTP hub on the App VM. Routes voice/text/file requests to Claude Code sessions, owns the SQLite DB, owns nginx. Ships the `session-manager` host service that owns tmux + git worktrees + per-session voice-channel ports. | [architecture](../core/orchestrator/docs/architecture.md) · [api-reference](../core/orchestrator/docs/api-reference.md) · [runbook](../core/orchestrator/docs/runbook.md) |
| `voice-channel/` | Dual-transport MCP server (Bun/TS). Bridges the orchestrator's HTTP submit+poll API to a Claude Code session over MCP stdio. One process, two transports. | [architecture](../core/voice-channel/docs/architecture.md) · [api-reference](../core/voice-channel/docs/api-reference.md) · [runbook](../core/voice-channel/docs/runbook.md) |
| `voice-agent/` | The GPU compute layer. Three containers on a dedicated GCE VM: Speaches (Whisper STT) + OmniVoice (TTS + voice cloning) + nginx. OpenAI-compatible API on :8000, internal-only. | [architecture](../core/voice-agent/docs/architecture.md) · [api-reference](../core/voice-agent/docs/api-reference.md) · [runbook](../core/voice-agent/docs/runbook.md) |
| `TTS-service/` | Markdown narration engine on the App VM. Markdown in, spoken-narration WAV out. Two backends (Piper CPU local, OmniVoice GPU prod). SQLite 2-layer cache. WebSocket Web UI + Rust CLI. | [architecture](../tooling/TTS-service/docs/architecture.md) · [api-reference](../tooling/TTS-service/docs/api-reference.md) · [runbook](../tooling/TTS-service/docs/runbook.md) |
| `Claude-Auto/` | Android Auto Kotlin app — the car-side voice client. Also a phone-side UI for managing sessions, repos, files, voices. Talks only to the orchestrator. | [architecture](../apps/Claude-Auto/docs/architecture.md) · [runbook](../apps/Claude-Auto/docs/runbook.md) |
| `claude-code-bot/` | Persistent Claude Code agent driven by Telegram (and voice). Markdown skills (PR review, issue triage, code-gen, CI monitoring). No bot framework — Telegram is a Claude Code channel plugin. Owns the agent identity (CLAUDE.md/hooks/skills); session-manager owns the process. | [architecture](../core/claude-code-bot/docs/architecture.md) · [api-reference](../core/claude-code-bot/docs/api-reference.md) · [runbook](../core/claude-code-bot/docs/runbook.md) |
| `study-assistant/` | The Studij study agent: notes + `.claude/skills/` (Socratic Slovenian law tutor) + the Studij PWA frontend. Per-session git worktrees are cut from this checkout; its `state/` holds FSRS concept data. | [README](../apps/studij/study-assistant/README.md) |
| `study-service/` | Studij backend, extracted from the orchestrator (Phase 3). Owns `/v1/study/*` + `/v1/ingest/*`; calls the gateway's `/v1/agent/turn`. Built + tested, **not yet cut over** (nginx still routes study to the orchestrator). | [README](../apps/studij/study-service/README.md) |

## Design in progress

The backend is being reshaped into a use-case-agnostic **Agent Gateway** so new apps plug in as a *profile* rather than a code change:

- **[Agent Gateway + app separation](agent-gateway-and-app-separation.md)** — the target architecture, the `/v1/agent/turn` contract, agent profiles, and the migration plan. Phases 0–2 landed; Phase 3 (study-service) is built but not cut over.
- **[Phase 3 study-service scoping](phase3-study-service-scoping.md)** — the extraction: what moves, the state/DB boundaries, and the reversible cutover.

## Cross-repo rules

Every repo's `CLAUDE.md` has a "Doc Sync Rules" section. When you change code, update the docs in the same PR. When a change spans repos (e.g., the orchestrator ↔ voice-channel contract), also update [`api-contracts.md`](api-contracts.md). See [`/CLAUDE.md`](../CLAUDE.md) for the cross-repo change protocol.
