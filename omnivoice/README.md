# OmniVoice — archived planning docs

Design notes and plans for the **OmniVoice** GPU TTS work (voice selection speed, voice
cloning). The `omnivoice/` directory used to sit at the repo root but held no code — only
these planning docs — so it was folded in here during the repo reorg.

The OmniVoice engine itself lives in the code repos that use it:
[`core/voice-agent/`](../../core/voice-agent/README.md) (the GPU STT/TTS service) and
[`tooling/TTS-service/`](../../tooling/TTS-service/README.md) (the narration engine that
proxies it).

## Contents

- [`plans/`](plans/) — implementation plans.
- [`specs/`](specs/) — design specs (voice-selection speed, voice-cloning).
