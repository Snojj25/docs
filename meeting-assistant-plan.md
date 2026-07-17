# Design: Meeting Assistant (voice-first field-sales copilot)

> **Status:** v1 **built + tested locally; not yet wired into the super-app.**
> **Date:** 2026-07-03
> **Decision owner:** @Snojj25
> **Scope:** new app on the existing Agent Gateway — `meeting-assistant/` agent
> repo + `meeting-service/` backend + a web client + one profile. No
> orchestrator / session-manager / Voice-VM code changes.
> **Builds on** [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md) §7 ("add a new app").

## What was built (2026-07-03)

- **`meeting-assistant/`** — the agent: persona `CLAUDE.md`, five skills
  (capture / brief / extract-actions / draft-followup / recall), `.mcp.json`
  (Google Workspace MCP), settings, sample KB note.
- **`meeting-service/`** — FastAPI backend modeled on `study-service`: sessions +
  STT→agent→TTS turn pipeline + transcripts + local TTS, plus a **follow-up
  ledger** derived from the `meeting/v1` envelope (`/v1/meeting/actions`,
  `/v1/meeting/accounts`). **22 unit/integration tests green**; an in-process
  HTTP-level E2E smoke passes (create → turn → ledger → accounts, real
  `gateway.py` httpx path via a fake gateway).
- **Web client** — `meeting-service/webui/index.html` (record + chat + ledger),
  served at `/ui`.
- **Docs** — this file, both repo READMEs + `meeting-service/CLAUDE.md`, and the
  cross-repo contract in [`api-contracts.md`](api-contracts.md) §13.

The three open decisions below resolved as: **D1** a minimal web client now (full
Studij PWA fork deferred); **D2 hybrid** — the agent owns the KB in Google Drive
via MCP *and* `meeting-service` owns transcripts + the cross-meeting ledger; **D3**
all four tools wired. Not yet done (needs approval — edits protected deploy
configs): the engine **profile**, nginx `location /v1/meeting/`, and the compose
service. Snippets in [`../apps/meeting/meeting-service/README.md`](../apps/meeting/meeting-service/README.md)
§ "Deploying into the super-app".

## TL;DR

A voice-first assistant for people who go to meetings and drive between them
(sales, BD, field reps). It nails one tight loop around a single meeting —
**brief before, capture after, act on it, recall later** — reusing the entire
existing speech + agent stack. It plugs in as a *profile*, exactly the path the
Agent Gateway refactor was built to enable: **zero core changes**.

Codename suggestion: **Scout** (or Wingman).

---

## Open decisions (confirm before building)

These three forks change the build. Defaults below are the recommendation; they
are **not yet confirmed by the owner**.

| # | Decision | Recommended default | Alternatives |
|---|---|---|---|
| D1 | **Client surface** | Phone PWA first (fork Studij PWA) | Android Auto first; both |
| D2 | **State / knowledge base** | Google Drive via MCP (no backend) | Dedicated `meeting-service`; local repo `state-cli` files |
| D3 | **Tools wired in v1** | Calendar (r/w), Gmail (read+draft), Tasks (r/w), Drive/Docs KB | subset of the above |

Rationale for each is in §3 and §4.

---

## 1. Who it's for & the core loop

A field salesperson / BD rep: drives a lot, has back-to-back meetings and
pitches, needs hands-free help before and after each one. The 80/20 is a loop
around **one meeting**, matched to the drive-to / drive-from rhythm:

1. **Before** (driving *to* the meeting) — get briefed.
2. **After** (driving *away*) — brain-dump what happened, turn it into a note +
   actions + follow-ups.
3. **Anytime** — recall what you know about an account or what's on your plate.

Everything outside that loop is deferred (see §5).

---

## 2. Features (v1)

Four features, no more. The discipline is deliberate.

| # | Feature | Moment | Behavior |
|---|---|---|---|
| 1 | **Pre-meeting brief** | Drive to | "Brief me on my 2pm" / "Brief me on Acme" → reads calendar for the meeting + attendees, pulls the account's KB notes and recent email threads with those people, speaks a ~20s brief: who they are, last interaction, open items, 2–3 talking points. |
| 2 | **Post-meeting capture** *(core)* | Drive from | Voice brain-dump → structured meeting note (attendees, summary, decisions, objections, next steps). Asks 1–2 clarifying questions. Files it under the account. Confirms back. |
| 3 | **Action items & follow-ups** | After capture | Extracts to-dos → creates tasks; **drafts** a follow-up email (never auto-sends); creates a calendar follow-up/reminder. Everything outbound is spoken back and confirmed first. |
| 4 | **Recall anytime** | Any time | "What do I know about Acme?", "What are my open tasks?", "When did I last talk to Jane?" → retrieval across KB + tasks + calendar + email. |

### Guardrails (baked into the persona from day one)
- **Email is draft-only** in v1 — never auto-send.
- **Confirm out loud before any write** — calendar events, task creation.
- **Short spoken replies** — the user is driving.

---

## 3. Architecture

```
 Phone PWA (fork of Studij)          in-car voice (later: Claude-Auto AA)
        |  record / type                        |
        +--------------+------------------------ +
                       v  HTTPS + Bearer, same-origin /v1/*
        +--------------------------------------------+
        |  AGENT GATEWAY  (unchanged)                |
        |  POST /v1/agent/turn -> session -> text+meta|
        +--------------+------------------------------+
                       v  (engine, unchanged)
        +--------------------------------------------+
        |  Claude session (tmux, --resume)           |
        |  profile: meeting-assistant                |
        |  - CLAUDE.md persona (sales EA)            |
        |  - .claude/skills/ (brief, capture, ...)  |
        |  - .mcp.json -> Google Workspace MCP       |
        +--------------+------------------------------+
                       v  MCP tools
   Calendar (r/w) . Gmail (read + draft) . Tasks (r/w) . Drive/Docs = KB (r/w)
```

**Reused unchanged:**
- **Voice VM** — Whisper STT + OmniVoice TTS (record→transcribe→speak).
- **Agent Gateway** — `POST /v1/agent/turn` (text|audio → session → text +
  opaque metadata + audio). Opaque metadata lets the agent return structured
  results (extracted tasks, which account it filed under) with no gateway change.
- **Engine** — session-manager + tmux + voice-channel, `--resume` giving each
  conversation real cross-turn memory.

**New, and small:**
1. **`meeting-assistant/` agent repo** — templated on `study-assistant`:
   `CLAUDE.md` persona (identity + guardrails + mode/routing table), a
   `.claude/skills/` set (`brief-meeting`, `capture-meeting`, `extract-actions`,
   `draft-followup`, `recall`), and a repo-root `.mcp.json`.
2. **Profile** — a `meeting-assistant` entry in `session-manager/profiles.py`
   (repo, English STT, a voice, optional turn wrapper).
3. **Client** — a fork of the Studij PWA (`study-assistant/frontend`, Vite +
   React + TS): strip the study screens, repoint the single `src/lib/api.ts`
   seam at the meeting session, restyle. Voice capture, two-phase audio polling,
   transcript rendering, and PWA install come free.

### D2 — knowledge base = Google Drive via MCP
Per-account notes as Docs/markdown in a Drive folder, read/written through the
**same** Workspace MCP as everything else. Key simplicity move: no custom DB, no
persistence code, survives across sessions (lives in the user's Google account),
and it **sidesteps the worktree-ephemerality trap** that made study-assistant's
state boundary painful (see `agent-gateway-and-app-separation.md:98` correction).
The brief in feature #1 gets richer over time for free.

### No `meeting-service` for v1
The Claude session holds conversation memory (`--resume`); the KB lives in Drive;
the gateway's generic session/conversation endpoints handle listing. A thin
domain service (templated on `study-service` — FastAPI, own SQLite, calls
`/v1/agent/turn`) only earns its place with **dashboards, cross-device structured
history, or team features**. Designed-in, deferred.

---

## 4. Tools (D3) — one MCP server

A comprehensive Google Workspace MCP (e.g. `taylorwilsdon/google_workspace_mcp`)
covers Gmail, Calendar, Drive, Docs **and** Tasks under one OAuth-scoped server —
so calendar + email + to-dos + KB are a single wiring step.

**Wiring mechanism (confirmed against the repo):** register the server either as
a **repo-root `.mcp.json`** in `meeting-assistant/` (mirroring
`voice-channel/.mcp.json` — preferred, no core change) or in
`session-manager/main.py:_build_claude_cmd()` (the inline `--mcp-config` that
currently hard-codes only `voice-channel`). Then allowlist the resulting
`mcp__…` tool names in the repo's `.claude/settings.json`.

**Scopes:** Calendar read+write, Gmail read + draft (no send), Tasks read+write,
Drive/Docs read+write.

---

## 5. Deliberately deferred (the "not a million features" line)

- **Live meeting audio recording + diarization** — heavy (long audio, speaker
  ID, hands-free capture while driving). The voice brain-dump covers ~80%.
- **CRM sync (Salesforce/HubSpot)** — start with the Drive KB; add a CRM MCP
  later with no core change.
- **Auto-sending email** — draft-only in v1 (safer; matches "email for reading").
- **Team / multi-user, pipeline dashboards, analytics** — this is what would
  later justify a `meeting-service`.

---

## 6. Build phases (each independently testable)

- **Phase 0 — agent repo skeleton.** `meeting-assistant/` with `CLAUDE.md`
  persona + guardrails + the first skill (`capture-meeting`). Test as a plain
  Claude Code session locally.
- **Phase 1 — tools.** Add `.mcp.json` (Workspace MCP), OAuth, allowlist. Prove
  brief + capture + task/draft creation end-to-end in the terminal.
- **Phase 2 — profile + gateway.** Register the profile; create a session with
  it; drive one full turn through `POST /v1/agent/turn`.
- **Phase 3 — client.** Fork the Studij PWA; strip study screens; repoint
  `api.ts`; restyle.
- **Phase 4 (optional, later).** In-car surface (Claude-Auto AA) and/or
  `meeting-service` if the Drive KB is outgrown.

---

## 7. Cross-repo docs to update when built

Per [`/CLAUDE.md`](../CLAUDE.md) cross-repo protocol, when this ships:
- Register the new agent↔gateway usage and the profile in
  [`api-contracts.md`](api-contracts.md) (new profile; the
  `meeting-assistant` repo as a turn caller).
- The new `meeting-assistant/` repo gets its own `CLAUDE.md` + `docs/`.
- If a `meeting-service` is later added, follow the study-service pattern
  (compose entry, Makefile target, nginx `location`, `repos.conf`).
