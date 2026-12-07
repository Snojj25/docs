# Phase 3 Scoping: Extract `study-service`

> **Status:** Built + tested locally, not yet cut over (nginx still routes study to the orchestrator).
> **Date:** 2026-07-01 (updated 2026-07-22)
> **Parent:** [`agent-gateway-and-app-separation.md`](agent-gateway-and-app-separation.md) §4 Phase 3, §5
> **Prereq:** Phase 2 complete — the gateway exposes `/v1/agent/turn` and sessions are profile-typed.

## TL;DR

Move Studij's server-side (`service/study.py`, all `/v1/study/*` + `/v1/ingest/*`
routes, the `study_sessions` table) out of the orchestrator into a new
`study-service` container/repo that **calls the gateway's `/v1/agent/turn`** to
run turns and owns its own state.

**The headline finding from mapping the agent side:** the shared-write state
coupling this design originally feared **does not exist at runtime**. So Phase 3
is much closer to a *lift-and-rewire* than a hard decoupling surgery. The only
genuine boundary work is (a) giving `study_sessions` its own store and (b)
pointing the turn execution at `/v1/agent/turn` instead of reaching into
voice-channel. Both are mechanical.

Estimated shape: **one new small FastAPI service** (≈ the current `study.py` +
the study routes, near-verbatim), **one DB migration** (copy `study_sessions`),
**one nginx re-point**, **one compose service**. Incremental and reversible (the
nginx flip is the cutover switch).

---

## 1. The state coupling is lighter than assumed (correction)

The design doc §1.4/§5 and [`api-contracts.md`](api-contracts.md) §10 describe the
study `state/` dir as **co-owned shared-write** by `study.py` and the agent's
`state-cli`. **That is inaccurate.** Verified against the study-assistant repo:

- `state-cli` resolves `state/` relative to **`Path.cwd()`** — the agent's
  **per-session git worktree** (`/data/sessions/session-<id>/tree/`), not an env
  var or absolute path (`state/_lib/cli.py`).
- `state/concepts.json` and `state/sessions.json` are **git-tracked** (no
  `.gitignore` entry), so each worktree checks out its **own** copy.
- The orchestrator's `study.py` reads/writes the **base** checkout
  (`STUDY_STATE_DIR=/opt/superapp/study-assistant/state`).

So at runtime the two write **different directories**. The real ownership map:

| File | Agent (in worktree) | Orchestrator (base dir) | Reality |
|---|---|---|---|
| `transcripts/*.json` | never touches it (not git-tracked, absent from worktrees) | **writes + reads + deletes** | **orchestrator-owned, exclusive** |
| `concepts.json` (FSRS) | **writes** (`grade-answer`, `sync-concepts` → its worktree copy) | reads only (progress view) | agent writes worktree; orch reads base — **already decoupled** |
| `sessions.json` (summaries) | **writes/appends** (`end-session-summary` → worktree copy) | reads + removes-on-prune (base) | agent writes worktree; orch reads/prunes base — **already decoupled** |
| `notes/**` | reads | reads (scope suggestions) | content, read-only both sides |
| `ingest/*.pdf` | reads (start-ingest) | writes (upload endpoint) | endpoint-owned; agent reads |

**Consequence for Phase 3:** there is **no shared-write file to untangle**.
Transcripts are already orchestrator-exclusive; concepts/sessions are already
split (agent→worktree, orch→base).

**Latent quirk worth noting (NOT a Phase 3 task):** because the agent's FSRS
updates land in the ephemeral worktree copy while `/v1/study/progress` reads the
**deployed base** `concepts.json`, the progress view reflects the last-deployed
snapshot, not the agent's live SRS state. This is a pre-existing issue,
orthogonal to extraction. Flagged for later (§8).

> **Doc fix owed:** correct the "co-owned shared-write" line in
> [`api-contracts.md`](api-contracts.md) §10 and the design doc §1.4/§5 to the map
> above.

---

## 2. What moves vs what stays

**Moves out → `study-service`:**

| Thing | Detail |
|---|---|
| Routes | `/v1/study/*` (sessions CRUD/prune/detail, `scope-suggestions`, `progress`, `turn` + poll + `audio` + `audio/stream`, session-audio GET/POST) and `/v1/ingest/*` (upload/list/delete) — **14 endpoints the Studij PWA calls** (§5). |
| Module | `service/study.py` (330 LOC) — envelope build, progress aggregation, transcript r/w, audio paths, prune, ingest — **self-contained, near-verbatim portable**. |
| DB | `study_sessions` table + 8 helpers (`create/get/end/delete/bump/list_expired/list_all_ids/get_active_ingest_by_filename`). |
| Domain logic | the `<turn session=… mode=…>` wrapper + `build_envelope` (`run_study_turn`). |

**Stays in the gateway (study-service becomes a client):**

| Thing | study-service uses it via |
|---|---|
| STT + agent-call + TTS | `POST /v1/agent/turn` (+ `/audio/stream`) — replaces the direct `_speech_to_text`/`_voice_channel_request`/`_text_to_speech` calls |
| Session lifecycle | `GET /api/sessions` (filter `profile==study-assistant`), `POST /api/sessions`, `.../activate` |
| Voice-VM proxy, files | unchanged gateway routes |

The turn metadata already flows through opaquely: the agent's `voice_reply`
carries `{mode, citations, current_concept, session_state}`; the gateway passes
it through untouched; study-service interprets it into its envelope. **This works
today** — no gateway change needed for the envelope.

---

## 3. The new `study-service`

- **Stack:** Python / FastAPI. Reuse `study.py` + the study routers essentially
  as-is (they already assume `service/` layout). Lowest-risk; avoids a rewrite.
- **HTTP surface:** the same `/v1/study/*` + `/v1/ingest/*` paths (the PWA is
  same-origin and unaware of the backend split — see §5).
- **Store:** its own SQLite (`/data/sqlite/study.db`) for `study_sessions`;
  its own writable dir for transcripts + response audio + ingest PDFs.
- **Outbound:** the gateway (`http://orchestrator:8080`) for turns and session
  lookup, with `APP_API_TOKEN` Bearer.

---

## 4. Boundary resolutions (concrete)

### 4a. DB — `study_sessions` gets its own store
- study-service owns `study_sessions` in `study.db`. `user_id` and
  `claude_session_id` become **opaque ints** it stores but doesn't FK into the
  gateway DB.
- **Finding the Claude session:** `GET /api/sessions`, filter
  `status=='active' && profile=='study-assistant'` (the list already returns
  `profile` after Phase 2). Optionally add a `?profile=` query param to the
  gateway for convenience — not required.
- **Migration:** one-time copy of existing `study_sessions` rows from
  `superapp.db` → `study.db` (a ~10-line script; the table is self-contained).

### 4b. State/filesystem
- **transcripts + response audio + ingest** → study-service owns exclusively in
  its own data dir. transcripts are already orchestrator-exclusive, so this is a
  clean move (change `STUDY_STATE_DIR`/`AUDIO_DIR` to study-service-local paths).
- **concepts.json + sessions.json** (progress + scope views) → study-service
  reads the **base study-assistant checkout read-only** (mount `state/` +
  `notes/` RO), exactly replicating today's orchestrator behavior. The agent is
  **unchanged**.
- **Cleaner option for `recent_sessions`** (defer): study-service already has
  every turn (transcripts), so it can derive "recent sessions" from its own store
  instead of reading `sessions.json` at all — removing the last base-`state/`
  read. Recommend as a fast-follow, not a blocker.

### 4c. Turn execution (as built)
```
study-service: wrap `<turn session=SID mode=MODE>MSG`  →
  POST /v1/agent/turn { session_id: <claude session int>, text: <wrapped>, speak:false }
  ← { text, metadata:{mode,citations,current_concept,session_state} }   (text-only)
  → build_envelope(...) → persist transcript → update study_sessions → TTS locally
```
**Refinement over the original plan:** the gateway is used for the **agent LLM hop
only** (text in → text + opaque metadata). study-service keeps owning **persistent
per-turn audio**, so it does **STT** via the gateway's `/v1/audio/transcriptions`
proxy and **TTS** locally against `tts-service` (whole-WAV + framed streaming,
moved verbatim). This avoids threading study's on-disk audio through the gateway's
ephemeral in-memory agent-turn jobs, and lets `study.py` + the audio helpers move
unchanged. `STUDY_TTS_STREAMING` stays a study-service env (defers TTS to
`/v1/study/turn/{job}/audio/stream`).

---

## 5. New cross-repo contracts

1. **Studij PWA → study-service.** The PWA is **same-origin** (`/v1/*`, no base
   URL, token injected by nginx) — so re-pointing is a **pure nginx change**:
   `location /v1/study/` and `/v1/ingest/` proxy to the new `$study` upstream
   instead of `$orchestrator`. The PWA bundle does not change. The 14 endpoints
   (below) must be served identically by study-service.

   | Method | Path |
   |---|---|
   | GET | `/v1/study/scope-suggestions`, `/v1/study/progress`, `/v1/study/sessions`, `/v1/study/sessions/{id}` |
   | POST | `/v1/study/sessions`, `/v1/study/turn`, `/v1/study/sessions/{id}/audio/{turnId}` |
   | GET | `/v1/study/turn/{job}`, `/v1/study/turn/{job}/audio/stream`, `/v1/study/sessions/{id}/audio/{turnId}` (+HEAD) |
   | DELETE | `/v1/study/sessions/{id}` |
   | GET/POST/DELETE | `/v1/ingest/files`, `/v1/ingest/upload`, `/v1/ingest/files/{filename}` |

   (Plus `POST /v1/audio/transcriptions` for confirm-before-send — **stays on the
   gateway**, so the PWA keeps hitting the gateway for that one.)

2. **study-service → gateway:** `/v1/agent/turn` (+`/audio/stream`), `/api/sessions*`.
3. **study-service ↔ agent:** read-only base `state/` + `notes/`. No writes, no
   API — the agent is untouched.

---

## 6. Deployment changes

- **compose:** add a `study-service` service (build context = new repo `server/`),
  `expose: 8081`, env (`APP_API_TOKEN`, `ORCHESTRATOR_URL=http://orchestrator:8080`,
  `STUDY_DB_PATH=/data/sqlite/study.db`, its own `STUDY_DATA_DIR`,
  `STUDY_STATE_DIR`+`STUDY_NOTES_DIR` mounted **RO**, `INGEST_DIR`), bind mounts.
- **nginx:** `$study = http://study-service:8081`; flip `/v1/study/` + `/v1/ingest/`
  to `$study` (keep the `satisfy any` Basic-auth-or-Bearer block for the PWA).
- **pipeline:** new sibling repo in `repos.conf` + `setup-vm.sh` clone;
  `make deploy-study-service` + a `deploy-component.sh` case; a `deploy.sh` step.
- **gateway config smell to fix in passing:** `TTS_VOICE=vc_39af6c21d5ad` (the
  Slovenian study clone) is currently hardcoded on the *orchestrator* container in
  compose — a study-specific default in the generic gateway. It should live in the
  **study profile** (`profiles.py`) / study-service config, not the gateway.

---

## 7. Cutover plan (incremental, reversible)

1. **Scaffold** `study-service` repo: copy `study.py` + study/ingest routers;
   swap turn execution to call `/v1/agent/turn`; own `study.db`; RO base state.
2. **Stand it up** alongside the orchestrator (compose service, not yet routed).
   The orchestrator keeps serving `/v1/study/*` — nothing user-facing changes.
3. **Migrate** `study_sessions` rows → `study.db`; verify parity against a few
   live sessions (progress, a resumed transcript, a new turn) hitting study-service
   directly on `:8081`.
4. **Flip nginx** `/v1/study/` + `/v1/ingest/` → `$study`. Soak. Rollback = flip
   back (both services still present).
5. **Phase 4:** delete study code + `study_sessions` from the orchestrator; it is
   now the pure gateway.

Each step ships on its own; steps 1–3 are invisible to users; step 4 is the switch.

---

## 8. Risks & open questions

- **DB migration** is one-time and small, but must run before the nginx flip;
  after the flip, the orchestrator's `study_sessions` goes stale (fine — deleted in
  Phase 4). Don't dual-write.
- **Extra hop:** PWA → study-service → gateway → engine adds one localhost hop
  vs today. Negligible (same VM), but measure against existing `stt/llm/tts` timings.
- **Latent SRS/progress quirk** (§1): progress reads the deployed base
  `concepts.json`, not the agent's live worktree FSRS state. Pre-existing;
  extraction preserves current behavior. Decide separately whether to fix (would
  require the agent to persist SRS somewhere study-service reads).
- **Session sweeper:** the orchestrator currently runs `prune_expired_sessions`
  hourly — that job moves to study-service.
- **`/v1/audio/transcriptions`** stays on the gateway; confirm the PWA's
  confirm-before-send path still targets it (it does — separate nginx block).
- **Own DB vs shared:** recommend **own** (`study.db`) for true independence; the
  alternative (keep reading `superapp.db`) leaves a coupling and only defers the
  migration.

---

## 9. Recommended first step

**Phase 3.0 — scaffold + stand up (invisible to users).** Create the
`study-service` repo, move `study.py` + the study/ingest routers, rewire turn
execution to `/v1/agent/turn`, give it `study.db` + RO base state, and add the
compose service **without** flipping nginx. That proves the lift end-to-end on
`:8081` before any user-facing cutover — and it's the natural first PR to review.
