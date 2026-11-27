# Project state

**Repository:** `TROLLfx-Force-SDK`; active checkout observed at `/mnt/c/Users/Gamer/TROLLfx-Force-SDK`. **Branch:** `research/dsp-audio-validation`. At context creation HEAD was `c9166b14ee809597c2d8c14cc4138b29367c801d` (`Validate ES5510 delay audio against ASR reference`, 2026-11-23). The existing checkout had uncommitted edits in `docs/HANDOFF_EMULATION.md`, `docs/MAME_ES5510_ANALYSIS.md`, `src/original/dp4_reverb.hpp`, plus new `artifacts/` and renderer/analysis tools. Those are ongoing work; preserve them.

## Product direction

Touchscreen-first Force effects, ARMv7 first-class, original DSP informed by documented controls. ESP Lab V0.3 provides routing, algorithm-specific controls, eight host controller sources and two modulation slots per unit, across 10 generated skin tabs. Q-Link maps are generated per tab. Hardware screen fit, Q-Link interaction, performance and deployment remain unverified. The product is not an ASR-10 factory-effects recovery project; exact factory playback requires a complete reproducible setup state and rights-cleared inputs.

## Active work and next direction

Current checkout work is ES5510 delay audio comparison against the external ASR-10 emulator, plus an expanded DP/4-informed reverb implementation and render/measurement tools. Do not overwrite or duplicate it. Next product implementation should continue the touchscreen-first V0.3 schema/visibility/page workflow: prioritize useful algorithm-specific controls and ensure every displayed control reaches DSP; keep Q-Link behavior coherent in banks of four. Exact task sequencing is in `NEXT_TASKS.md`.

## Role labels and maintenance

At setup `/root/development` and `/root/qa` were not physical paths and no such active agents were present in the agent roster; use them as role labels if assigned later. This context is tracked in the Force SDK repo. Update only affected entries after significant work; link to the source docs/commits instead of copying large research or logs. No credentials, passwords or keys belong here.
