# Development shortcut

Read `PROJECT_STATE.md` first. Current checkout contains uncommitted ES5510 audio comparison and reverb work; preserve it. Continue the touchscreen-first V0.3 path, using fixed stable parameter IDs and generated pages/conditional visibility. Keep groups coherent in four Q-Links; no audio-thread allocation, locks, I/O or logging. Every visible parameter must have an audible/functional destination or be clearly non-editable. No MIDI CC assumption for insert effects.

## Start here

- Plugin schema/UI: `plugins/TROLLfxESPLabV03/src/parameter_schema.hpp`, `plugins/TROLLfxESPLabV03/ui.json`, `plugins/TROLLfxESPLabV03/src/ESPLabV03.cpp`.
- DSP: `plugins/TROLLfxESPLabV03/src/audio_engine.{hpp,cpp}`, reusable original DSP `src/original/`.
- Skin generator/validator/build/package: `tools/gen_ui.py`, `tools/validate.py`, `tools/build.py`, `tools/package.py`.
- Current schema and UI evidence: [`HANDOFF_SKIN.md`](../docs/HANDOFF_SKIN.md), [`TELEBRAIN_PARAMETER_HANDOFF.md`](../docs/TELEBRAIN_PARAMETER_HANDOFF.md).
- Emulation is a separate track; see `KNOWN_FACTS.md` before using any ES5510 or factory claims.

## Commands

Use the pinned SDK snapshot and Zig 0.17.1 environment documented in [`BUILD_COMMANDS.md`](BUILD_COMMANDS.md). Focused examples: native build, SDK host simulator, parameter/algorithm smoke, and `python3 tools/gen_ui.py ... --check`. Reserve all-target build and package validation for integration/candidate milestones. Full regression is not needed for small isolated edits.

## Current implementation priority

Keep the screen navigation and algorithm controls ahead of hardware Q-Link polish: make V0.3 touchscreen pages match supported algorithm parameters, use `visibleWhen` only for choice/bool selectors, and check generator output/parameter handles. Follow `NEXT_TASKS.md`; update the affected context page after significant changes. Resolved defects and reopen conditions are in `RESOLVED_ISSUES.md`.
