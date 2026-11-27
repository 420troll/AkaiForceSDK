# QA shortcut

Read `PROJECT_STATE.md`, then this file. Independently validate changes with focused tests; do not rerun resolved historical research absent contradictory evidence. Commands are in [`BUILD_COMMANDS.md`](BUILD_COMMANDS.md).

## Focused regressions

- UI/schema edits: regenerate/check TUI and Q-Links with `python3 tools/gen_ui.py <plugin> --check` (confirm exact CLI against `--help` if this changes); build native; run SDK validator on assembled candidate; check each tab's parameter handles and Q-Link values against parameter count. `visibleWhen` conditions must reference choice/bool parameters and valid choices/indexes.
- DSP edits: compile affected smoke/render tool with warnings as errors; test relevant parameter endpoints, state reset/restore and finite output. For reverb changes render the affected algorithm(s) wet-only and verify decay/damping/routing metrics in the selected candidate. Keep outputs in `/tmp` or clearly candidate-specific artifact directories.
- Plugin integration: native host simulator; ARMv7 build; package; validator. Full all-target and broader host regression for integration/candidate milestone.
- ES5510 comparison edits: focused `tests/audio_validation` unittest and reference-run command. Passing delay fixture is not factory audio validation.

## Evidence levels and acceptance

1. **Native source/build:** compile and simulator results only; no ARM ABI guarantee.
2. **ARM binary:** architecture/ABI/dependency/export validator results; no package or device proof.
3. **Package:** ZIP structure/hash and validator result; no installed-device proof.
4. **Hardware:** target/OS, install path, UI, Q-Link, audio/performance; not available in current evidence.

Candidate acceptance: reproducible source commit and commands; all intended focused tests pass; SDK validator reports zero errors/warnings (or each warning justified); stable parameter IDs/state; generated TUI and Q-Link maps valid; correct ARMv7 artifact and package hash recorded; no hardware claim without actual hardware evidence. Deployment needs explicit authorization.

## Established behavior / gaps

- Historical SDK host test: 20/20 passed for original SDK StereoDelay sample; V0.3 skin build: native/ARM32/ARM64, validator zero errors/warnings, 10 tabs/maps and 146 handles. These are historical snapshots, not automatic proof for modified current candidate.
- Historical exact ASR reference match only covers one original deterministic ES5510 delay program, five stimuli and specified frame lengths. No factory program execution, general ES5510 conformance, or Force runtime evidence.
- Test coverage gaps: Force touchscreen scaling/navigation, Q-Link bank/focus, actual hardware audio/CPU/memory, routing combinations, state under target host; factory ES5510 initialization/audio remains unresolved.
- Reopen a resolved issue only when new contradictory evidence appears, reproducer fails, affected code path changes, compiler/SDK/target assumptions change, or requirement expands. Preserve prior evidence and document why it no longer applies.
