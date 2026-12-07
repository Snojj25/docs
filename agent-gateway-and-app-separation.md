# Design: Agent Gateway + App Separation

> **Status:** Phases 0–2 landed (Agent Gateway `/v1/agent/turn` + profiles live, 282 tests green). Phase 3 (study-service extraction) built + tested, not yet cut over.
> **Date:** 2026-07-01 (updated 2026-07-22)
> **Decision owner:** @Snojj25
> **Scope:** cross-repo (orchestrator, session-manager, study-assistant, new `study-service`, Studij PWA, nginx)
> **Supersedes nothing; extends** [`architecture-overview.md`](architecture-overview.md) and [`api-contracts.md`](api-contracts.md).

## TL;DR

Today the **orchestrator** is two things fused into one process: a generic
"talk to a Claude Code agent" gateway **and** the entire Studij (study-assistant)
backend. This doc proposes splitting them:

- The orchestrator becomes a thin, use-case-agnostic **Agent Gateway** — one
  generic turn pipeline (`text | audio → agent session → text + opaque metadata
  + optional audio`), plus session/repo lifecycle, files, Voice-VM proxy, and
  narration. **No domain logic.**
- A session gains an **agent profile** (which repo/worktree = which skills +
  persona, which voice, which language, which metadata schema). Study becomes
  *one profile*. A new use-case = a new profile, not a core change.
- **Studij moves into its own repo + service** (`study-service`) that owns all
  study domain state and calls the gateway's generic turn API. The Studij PWA
  talks to `study-service`; `study-service` talks to the gateway.

The payoff: adding a new app or use-case (a different tutor, a support agent, a
research assistant) requires **zero orchestrator changes** — you write skills in
a repo, pick a profile, and either call the gateway directly (stateless apps) or
stand up a thin domain service (stateful apps).

---

## 1. Context — what we have

The system is already four logical layers; three of them are cleanly separated
and reusable. The coupling is concentrated in **one** layer.

| Layer | Component(s) | Coupled to "study"? |
|---|---|---|
| **1. Compute substrate** | Voice VM (`voice-agent`): Whisper STT + OmniVoice TTS, OpenAI-compatible HTTP | ❌ Generic |
| **2. Agent execution engine** | `session-manager` + tmux + `voice-channel` (MCP `voice_reply`) | ❌ Generic |
| **3. Hub** | `orchestrator` (FastAPI) | ✅ **Fused with Studij** |
| **4. Surfaces / apps** | Claude-Auto (Android), Studij PWA, Telegram bot, TTS narration UI | mixed |

The engine (Layer 2) already runs *a* Claude Code session in a worktree; nothing
about it knows what "study" is. The Voice VM (Layer 1) is a standalone speech
service. Android (Layer 4) already talks only to the gateway. **The only place
study logic leaks into shared infrastructure is the orchestrator.**

### 1.1 The coupling, measured

The orchestrator's ~45 routes split almost cleanly:

**Generic (belongs in the gateway):**
`/auth/verify`, `/health`, `/v1/voice/converse` (+poll), `/v1/files/*`,
`/v1/narrate`, `/v1/audio/*` + `/v1/models` (Voice-VM proxy),
`/api/sessions/*`, `/api/repos/*`, `/api/status`, `/api/conversations/*`.

**Studij-specific (an app living inside the hub):**
`/v1/study/sessions` (CRUD/prune/detail), `/v1/study/scope-suggestions`,
`/v1/study/progress`, `/v1/study/turn` (+poll +audio stream),
`/v1/study/sessions/{id}/audio/{turn}`, `/v1/ingest/*` — **~14 routes** — plus
`service/study.py` (**330 LOC**: envelope, concepts, progress, transcripts, TTL
prune) and the `study_sessions` table in the shared DB.

### 1.2 How a study turn works today (the seam to generalize)

1. Studij PWA → `POST /v1/study/turn` (audio + `session_id` + `quality`) → `202 {job_id}`.
2. `_run_study_turn_pipeline` (`main.py:706`): **STT** (`_speech_to_text`) →
   `run_study_turn` → best-effort **TTS** (`_text_to_speech`).
3. `run_study_turn` (`main.py:660`): finds the study session's linked
   `claude_session_id`, resolves the voice-channel URL (`_voice_url_for_session`),
   wraps the message as `<turn session="study_X" mode="discuss">…</turn>`, and
   calls `_voice_channel_request`. The Claude session replies via the
   `voice_reply` MCP tool with **text + an opaque metadata envelope**.
4. Poll `GET /v1/study/turn/{job_id}` → envelope + `audio_status`; audio streams
   from `/audio/stream`.

Steps 1–2 and 4 are **already generic** (STT → session → TTS → poll). The only
study-specific parts are: the `<turn>` wrapper, the envelope *interpretation*,
and the domain state (`study.py`). That is the whole generalization.

### 1.3 Where "study-ness" actually lives

Almost none of it is in the orchestrator's *behavior* — it's in the **study-assistant repo**:

- `.claude/skills/` — `ask-question`, `grade-answer`, `listen-narrate`,
  `pick-next-concept`, `start-quiz-session`, … (the tutoring logic).
- `CLAUDE.md` — the Slovenian CPP/ZPP tutor persona.
- `notes/` — the study material.
- `bin/state-cli` + `state/` — `concepts.json`, `sessions.json`, `transcripts/`.

The orchestrator's `study.py` is mostly **state plumbing + progress
aggregation** over `state/`. That means the split is tractable: the *agent* is
already a separate repo; we're extracting the *server-side plumbing* to sit next
to it.

### 1.4 The hard part: shared-filesystem state

> **Correction (Phase 3 scoping, 2026-07-01):** the shared-write picture below
> turned out to be inaccurate. At runtime `state-cli` writes the agent's
> **per-session worktree** copy of `concepts.json`/`sessions.json` (git-tracked),
> while `study.py` writes the **base** checkout — *different directories* — and
> `transcripts/` is orchestrator-exclusive. There is no shared-write file. See
> [`phase3-study-service-scoping.md`](phase3-study-service-scoping.md) §1 for the
> verified map; the original text below is kept for history.

`study.py` and the study **agent** both read/write the same directory:

```
/opt/superapp/study-assistant/state/{concepts.json, sessions.json, transcripts/*.json}
```

The orchestrator container bind-mounts `state/` **read-write** (compose line 70;
`notes/` is RO). So state is **co-owned**: the orchestrator writes transcripts
and session rows; the agent's `bin/state-cli` writes concepts and session
markers. **A repo split must convert this shared-write contract into an API (or
a clear single-owner) boundary** — this is the main surgery, called out in §5.

---

## 2. Target architecture

```
        ┌── Android (Claude-Auto) ──┐   ┌── Studij PWA ──┐   ┌── Telegram ──┐   ┌── App #5 ──┐
        │  generic agent client     │   │ study product  │   │  bot surface │   │  (future)  │
        └────────────┬──────────────┘   └───────┬────────┘   └──────┬───────┘   └─────┬──────┘
                     │ HTTPS+Bearer             │ HTTPS+Bearer       │ (in-engine)     │
                     │                          ▼                    │                 │
                     │              ┌───────────────────────┐        │                 │
                     │              │  study-service (NEW    │        │                 │
                     │              │  repo+container)       │        │                 │
                     │              │  owns study state,     │        │                 │
                     │              │  /v1/study/*, ingest   │        │                 │
                     │              └───────────┬───────────┘        │                 │
                     │                          │ generic turn API   │                 │
                     ▼                          ▼                    │                 ▼
        ┌────────────────────────────────────────────────────────────────────────────────────┐
        │  AGENT GATEWAY  (slimmed orchestrator)                                              │
        │  • POST /v1/agent/turn  (text|audio → session → text + opaque metadata + audio)     │
        │  • sessions/repos lifecycle · files · Voice-VM proxy · narration · auth             │
        │  • NO domain logic, NO study import                                                 │
        └───────────────┬───────────────────────────────────────────────┬────────────────────┘
                        │ HTTP localhost                                 │ HTTP+Bearer
                        ▼                                                ▼
        ┌───────────────────────────────┐                 ┌──────────────────────────────┐
        │ AGENT EXECUTION ENGINE        │                 │  VOICE VM (STT + TTS)         │
        │ session-manager + tmux +      │                 │  Whisper + OmniVoice          │
        │ voice-channel · AGENT PROFILES│                 └──────────────────────────────┘
        └───────────────────────────────┘
```

Two new abstractions carry the whole design:

### 2.1 The generic Agent Turn contract (the gateway's public API)

One modality-agnostic primitive that **replaces** today's `/v1/voice/converse`,
the text path, and `/v1/study/turn` with a single shape:

```
POST /v1/agent/turn                              → 202 {job_id}
  Body (multipart or JSON):
    session_id     : the target agent session
    input          : { text } | { audio: <wav>, stt: {tier?, language?} }
    context?       : opaque JSON the caller wants wrapped into the prompt
                     (e.g. study's {mode, session}) — gateway passes it verbatim
    reply?         : { want_audio: bool, voice?, speed? }

GET /v1/agent/turn/{job_id}                       → poll
    { status, text, metadata, audio_status, timings:{stt_ms,llm_ms,tts_ms} }
    metadata = OPAQUE JSON from the agent's voice_reply — gateway never inspects it

GET /v1/agent/turn/{job_id}/audio/stream          → PCM stream (as today)
```

Key rule: **`metadata` is opaque.** The gateway carries the envelope out of
`voice_reply` and passes it through. Study's citations/concept/progress fields
become the *app's* concern, not the gateway's. (This is a small change — the
plumbing already treats `metadata` as an arbitrary blob; we just stop letting
`study.py` live in the hub.)

`/v1/voice/converse` and `/v1/study/turn` can remain as **thin
back-compat shims** over `/v1/agent/turn` during migration, then be retired.

### 2.2 The agent profile

Today a session is generic but "study" behavior is discovered by a hardcoded
`get_repo_by_name(user_id, "study-assistant")` lookup (`main.py:494`). Replace
that with a first-class **profile** attached to a session at creation:

```
profile = {
  id            : "study-assistant",           # stable key
  repo          : "study-assistant",           # worktree source = skills+notes+persona
  voice         : "vc_39af6c21d5ad",           # default TTS voice
  stt_language  : "sl",                          # default STT hint
  stt_tier      : "accurate",
  turn_wrapper  : "<turn session=\"{sid}\" mode=\"{mode}\">{msg}</turn>",  # optional
  metadata_schema: "study/v1"                    # documentation only; gateway stays opaque
}
```

Profiles live in the engine (session-manager) config, not in code branches.
"Study" is the first profile; a new app registers a new profile. The gateway and
engine contain **no per-app conditionals**.

### 2.3 study-service (new repo + container)

A thin FastAPI (or Bun) service that owns everything study-specific:

- **HTTP surface:** all of today's `/v1/study/*` and `/v1/ingest/*`.
- **State:** the study domain store — sessions, transcripts, concepts, progress,
  ingest files. **Sole owner** of what is today `state/` (see §5 for the
  agent-boundary resolution).
- **Turn execution:** calls the gateway's `POST /v1/agent/turn` with
  `context = {mode, session}` and `reply.want_audio`, instead of reaching into
  voice-channel itself.
- **Deploy:** its own container on the App VM behind nginx (`/v1/study/*` →
  study-service), authenticated with `APP_API_TOKEN` (or its own token).

---

## 3. New cross-repo contracts this creates

Per [`/CLAUDE.md`](../CLAUDE.md) cross-repo protocol, these must be documented in
[`api-contracts.md`](api-contracts.md) when built:

1. **Studij PWA → study-service** (was → orchestrator). Same `/v1/study/*`
   shapes; only the host/routing changes. Lowest-risk part.
2. **study-service → gateway** — the generic `/v1/agent/turn` API. New contract.
3. **study-service ↔ study agent** — the state boundary that replaces today's
   shared-write `state/` directory (§5). New contract; the delicate one.
4. **Agent profile registry** (engine config) — the session↔profile mapping.

---

## 4. Migration plan (incremental — every phase ships independently)

**Phase 0 — this doc + lock the turn contract.** Agree on `/v1/agent/turn` shape.

**Phase 1 — confirm the shared stages, don't over-merge (in-orchestrator, no external change).**
*Revised after reading the code:* the STT-in, agent-call, and TTS-out **stages
are already shared helpers** — `_speech_to_text`, `_voice_channel_request`, and
`_text_to_speech` — and both `_run_converse_pipeline` (voice) and
`_run_study_turn_pipeline` (study) already compose them. The two pipelines differ
in *orchestration* (job-status transitions, per-stage timings, `audio_status`
streaming) and, critically, in **study's domain logic** — the `<turn …>` wrapper,
`build_envelope`, transcript persistence, and session-ending — which live in
`run_study_turn`.

The trap: naively collapsing both into one `_run_turn` would pull that study
domain logic **into** the shared core — the exact opposite of this design's goal.
So Phase 1 is deliberately thin: keep study's domain logic in `run_study_turn`
(the seed of `study-service`), and only unify what is genuinely domain-free
(e.g. the "no speech detected" guard + STT timing). The real leverage is Phase 2
(the generic `/v1/agent/turn` endpoint) and Phase 3 (moving study out), **not** a
pipeline merge. Treat Phase 1 as cleanup, not the main event.

**Phase 2 — expose `/v1/agent/turn` + profiles.** Add the generic endpoint over
the Phase-1 primitive. Add the `profile` field to sessions in session-manager;
"study" becomes the first profile; drop the hardcoded repo-name lookup.

> **Status (2026-07-01): endpoint + profile abstraction landed, additive & non-breaking.**
> `POST /v1/agent/turn` + `GET /v1/agent/turn/{job_id}` + `GET|HEAD
> /v1/agent/turn/{job_id}/audio` are implemented in `service/main.py`
> (`AgentTurnJob`, `_run_agent_turn_pipeline`). It targets any active Claude
> session, forwards the message verbatim, and passes `metadata` through opaquely.
>
> **Agent profiles landed too:** a `profile` column on `sessions` (nullable,
> additive migration); a registry in `service/profiles.py` (built-ins +
> `PROFILES_CONFIG` overlay); session-manager `POST /sessions` accepts `profile`,
> validates it, and auto-links its repo; the orchestrator's study lookup now finds
> the session **by profile** (with a legacy repo-link fallback that backfills the
> marker), retiring the hardcoded `get_repo_by_name(…, "study-assistant")` path;
> and `/v1/agent/turn` fills unset voice/language/tier from the session's profile.
> "study-assistant" is the first profile. Full suite **278 green** (16 new tests).
>
> **Phase 2 complete (2026-07-01, later):** nginx now exposes `/v1/agent/*`
> (Bearer-only, `proxy_buffering off` for streaming), and a **sentence-streaming**
> sub-route `GET /v1/agent/turn/{job_id}/audio/stream` mirrors the study one via a
> shared `_tts_stream_response` helper (the study endpoint was refactored onto it).
> A per-request `stream=true` on submit defers inline TTS. Full suite **282 green**.
> **Phase 3** (extract `study-service`) can now begin.

**Phase 3 — stand up `study-service` (new repo).** Move `study.py`, `/v1/study/*`,
`/v1/ingest/*` into it. It calls `/v1/agent/turn`. Point nginx `/v1/study/*` and
the Studij PWA at study-service. Orchestrator still carries the old routes as
fallback until parity is proven. **Scoped in detail** —
[`phase3-study-service-scoping.md`](phase3-study-service-scoping.md): what moves,
the (lighter-than-feared) state boundary, the DB migration, nginx re-point, and a
reversible cutover plan.

**Phase 4 — delete study from the orchestrator.** Remove `study.py`, the
`/v1/study/*` + `/v1/ingest/*` routes, and the `study_sessions` schema from the
gateway. Orchestrator is now the pure Agent Gateway.

**Phase 5 — write the "add a new app" guide (§7)** and, to prove it, migrate a
second surface (e.g. narration) onto the generic turn API with zero core changes.

Each phase is a green checkpoint and a natural commit boundary. Deploy is the
owner's call as usual.

---

## 5. The state-boundary problem (must solve before Phase 3 completes)

Today `state/` is co-written by the orchestrator and the agent's `bin/state-cli`.
Options, in order of preference:

- **(A) study-service owns transcripts + sessions + progress; agent owns
  concepts.** The agent stops writing session/transcript JSON and instead emits
  everything it needs in the `voice_reply` **metadata envelope**; study-service
  persists it. `concepts.json` (derived from `notes/` by `state-cli sync-concepts`)
  stays agent-owned and is read by study-service (or exposed via a tiny read API).
  Cleanest single-owner split; requires touching a few study-assistant skills.
- **(B) study-service exposes a small state API** (`GET/POST /state/...`) that
  `bin/state-cli` calls instead of writing files. Keeps agent logic, but adds a
  network hop from inside the session and a new contract to version.
- **(C) Keep the shared directory** as an explicit, documented filesystem
  contract between study-service and the agent (both mount it). Least work, but
  preserves the coupling we're trying to remove — only acceptable as an interim.

**Recommendation: (A).** It's the only option that actually decouples, and the
envelope already exists as the carrier.

**Related DB question:** `study_sessions` currently lives in the shared
`superapp.db` (`db.py`). For a true repo split, study-service should own its own
store and reference only the gateway `session_id`. This is the single biggest
piece of surgery; if we want to defer it, Phase 3 can temporarily keep
study-service reading the shared DB (coupling remains at the DB layer) and cut it
over in a later phase.

---

## 6. Risks & open questions

- **Extra hop / latency.** Studij → study-service → gateway → engine adds one
  localhost hop vs. today's Studij → orchestrator → engine. Expected negligible
  (same VM), but measure against the STT/LLM/TTS timings we already emit.
- **Auth surface.** Does study-service sit behind the same `APP_API_TOKEN` (nginx
  `auth_request`) or get its own token? Recommend same token, same nginx pattern.
- **Ops surface.** One more container to build/deploy/monitor (new `make
  deploy-study-service`, compose entry, systemd/health). Weigh against the
  independence gained.
- **Back-compat window.** Keep `/v1/study/*` on the orchestrator until the PWA is
  fully cut over; retire only after parity soak.
- **Voice-channel wrapper.** The `<turn …>` wrapper is study-specific; it becomes
  study-service's `context`, not gateway code. Confirm no other caller relies on
  the gateway adding it.

---

## 7. The payoff — "add a new app" guide (target state)

Once Phases 1–5 land, integrating a new use-case is:

1. **Write the agent.** A repo with `.claude/skills/` + `CLAUDE.md` (persona) +
   `notes`/tools as needed. Optionally define a metadata-envelope schema.
2. **Register a profile.** Add the repo + a profile entry (voice, language,
   optional turn wrapper). Create a session with that profile.
3. **Choose a client path:**
   - *Stateless app* → call `POST /v1/agent/turn` on the gateway directly.
   - *Stateful app* (needs progress/history/domain state like Studij) → stand up
     a thin domain service that calls the gateway turn API and owns its own store.
4. **Point your UI** at the gateway (generic) or your domain service.
5. **Ship.** No orchestrator, session-manager, or Voice-VM changes.

That checklist — *no core changes required* — is the concrete test of whether
this refactor succeeded.

---

## 8. What this doc does **not** decide

- The exact `study-service` stack (Python/FastAPI to reuse `study.py` vs. Bun).
- Whether `study-service` gets its own DB now or after Phase 3.
- Whether Android's `/v1/voice/converse` migrates to `/v1/agent/turn` or keeps
  its shim indefinitely.
- Profile storage format (config file vs. DB table).

These are Phase-1/2 design questions to settle once the direction is approved.
```