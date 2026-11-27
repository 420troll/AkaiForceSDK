# Validated build and focused test commands

Commands below are repository-root relative. SDK pin: `febd2ca5bd9eb16c4a412837196e145566bc981b`; historical tested Zig Python package `0.17.1`. Avoid rebuilding over active work without coordinating with its owner.

## Native and portable plugin build

```sh
python3 tools/build.py plugins/TROLLfxESPLabV03 --target native --toolchain gcc
.sdk-tools/host_sim plugins/TROLLfxESPLabV03/build/native/esp-lab-v0-3.so test --seconds 2 --wav /tmp/esp-lab-v03-test.wav

PYTHONPATH=/tmp/trollfx-zig \
ZIG_GLOBAL_CACHE_DIR=/tmp/trollfx-zig-cache \
ZIG_LOCAL_CACHE_DIR=/tmp/trollfx-zig-local-cache \
python3 tools/build.py plugins/TROLLfxESPLabV03 --target all --toolchain zig --zig /usr/bin/python3
python3 tools/package.py plugins/TROLLfxESPLabV03
```

The historical sample 20-check host command and results are in [`SDK_COMPATIBILITY.md`](../docs/SDK_COMPATIBILITY.md). V0.3 candidate outputs and hashes are recorded in `ARTIFACT_INDEX.md`.

## UI generation / focused source checks

```sh
python3 tools/gen_ui.py --help
python3 tools/gen_ui.py \
  --params plugins/TROLLfxESPLabV03/build/params.json \
  --ui plugins/TROLLfxESPLabV03/ui.json \
  --out /tmp/esp-lab-v03-ui-check
```

This writes generated TUI/Q-Link JSON under `/tmp`; compare it with the candidate generated files. There is no `--check` option in the inspected SDK. Native smoke example:

```sh
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -O2 \
  src/original/modulation_smoke.cpp -o /tmp/modulation-smoke
/tmp/modulation-smoke
```

## ES5510 and audio comparison

```sh
g++ -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror \
  experimental/emulation/mame_es5510_standalone.cpp \
  experimental/emulation/mame_es5510_standalone_test.cpp \
  -o /tmp/es5510-standalone-test
/tmp/es5510-standalone-test

PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests/audio_validation -v
PYTHONDONTWRITEBYTECODE=1 python3 tools/audio_validation/run.py \
  --reference-root /path/to/asr10-emulator \
  --out /tmp/es5510-audio --rate 44100 --frames 16384
```

External ASR-10 source is required for comparative run and is not included. Current working tree may add focused reverb commands; see its uncommitted tool/docs before using. Full ES5510 harness commands/results: [`HANDOFF_EMULATION.md`](../docs/HANDOFF_EMULATION.md).
