# Candidate/artifact index

Hashes were measured from the current workspace when this index was created. They identify existing files only; source may have changed since a candidate was built. Rebuild/repackage before treating as a new candidate. Distinguish native tests, ARM binaries, ZIP packages and hardware evidence.

| Candidate | Path | SHA-256 | Evidence/status |
|---|---|---|---|
| ESP Lab V0.1 package | `plugins/TROLLfxESPLab/dist/esp-lab-1.0.0-mpc.zip` | `2271860e5f30dfa6fbfb2e6e7ce878c79ca76e6d2552235c6f13c0f32ea29493` | Historical package, desktop validated; no hardware deployment |
| ESP Lab V0.1 ARMv7 | `plugins/TROLLfxESPLab/build/TROLLfx - VST - ESP Lab/VST/esp-lab-arm32.so` | `74fcba42ba9572ef702c09f6bd1c03843b125635adb70b40da6613628f178e5b` | ARM artifact, not device runtime proof |
| ESP Lab V0.2 package | `plugins/TROLLfxESPLabV02/dist/esp-lab-v0-2-0.2.0-mpc.zip` | `f979db5a919f15fe2474a026670e2765b556e38d706275094d2aa6c79bedcd6f` | Historical package; retained rollback identity |
| ESP Lab V0.2 ARMv7 | `plugins/TROLLfxESPLabV02/build/TROLLfx - VST - ESP Lab V0.2/VST/esp-lab-v02-arm32.so` | `450695bbee948eee668ff8a00f87f89216b093663c1f2817b6d7110b13fffa7f` | ARM artifact, not device runtime proof |
| ESP Lab V0.3 package | `plugins/TROLLfxESPLabV03/dist/esp-lab-v0-3-0.3.0-mpc.zip` | `aaee7c24a49a3fc9512ded6336db5cb548bdfb75092ea0b3d21cb44d602ed46e` | Current known packaged skin candidate; historical SDK validation, hardware untested |
| ESP Lab V0.3 ARMv7 | `plugins/TROLLfxESPLabV03/build/TROLLfx - VST - ESP Lab V0.3/VST/esp-lab-v03-arm32.so` | `6ea30a1c2e68615412036e823acc4705ddc0e0544e17071c95523f1c4d6106aa` | ARM artifact, not device runtime proof |

ES5510 test artifact program/audio hashes and reverb render inventory: [`HANDOFF_EMULATION.md`](../docs/HANDOFF_EMULATION.md), `artifacts/es5510-emulation/RESULTS.txt`, `artifacts/reverb-issue3/MEASUREMENTS.md`. Raw/proprietary ASR-10 capture material remains outside this repository.

## Installer / hardware connection

`tools/mpc_remote.py` provides remote add/update/remove/export/doctor/restart operations; see its `--help`. The example IP `192.168.1.50` is illustrative only. No verified target IP, credentials or tested installer rollback transaction are recorded. Separate V0.1/V0.2 package identity is the documented rollback path. Keep credentials out of repository/context.

## Generated V0.3 GUI files

| Generated file | SHA-256 |
|---|---|
| `plugins/TROLLfxESPLabV03/build/TROLLfx - VST - ESP Lab V0.3/Plugin Skins/TUI.json` | `4123a63701e90249fd92fbc529de916c227da03bfadb7fc16eb472e64f30c276` |
| `plugins/TROLLfxESPLabV03/build/TROLLfx - VST - ESP Lab V0.3/Plugin Skins/Q-Links.json` | `ff830419207eba1195d82901f7e693b2f445d232fc10f00eb2f8324af2d9b472` |

These are workspace build outputs, not a claim that all SDK environments produce identical bytes. Reproducibility checks must pin input `ui.json`, `params.json`, SDK/generator revision and compare the two generated files independently from the final package.
