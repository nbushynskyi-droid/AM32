# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

AM32 brushless ESC firmware (C, bare-metal, many MCU families). This checkout is a fork; changes should stay small and upstreamable. Primary target family: **STM32G431**.

## Build

- The canonical build is GNU Make, not the README's Keil instructions and not CLion's `CMakeLists.txt` (auto-generated from `CMakeLists_template.txt`, F051-only, no board define, no `-Werror`; do not edit or rely on it for other MCUs).
- Toolchain is bundled, not on PATH: run `make arm_sdk_install` once (populates gitignored `tools/`), then use `tools/windows/make/bin/make` on Windows.
- `make <FILE_NAME>` builds one board (e.g. `make REF_G431`), `make g431` builds a family, `make targets` lists all, `make clean` wipes `obj/`. Output: `obj/AM32_<TARGET>_<MAJOR>.<MINOR>.{elf,bin,hex}`. Python 3 is required (bin post-step runs `Src/DroneCAN/set_app_signature.py`).
- `-Werror -Wall -Wextra -Wundef` — any new warning breaks every target. Shared code (`Src/`, `Inc/`) compiles for all 12 MCU families, so a change there should be built for more than one family.
- Flash is tight (32K parts like F051/F031/G031 especially); check the `--print-memory-usage` output when adding code to shared files.
- Static analysis: `bash .claude/scripts/cppcheck.sh [BOARD] [files...]` (cppcheck is in `C:\Program Files\Cppcheck`, not on PATH). Clean baseline for `warning,portability`; don't fix pre-existing style nits in unrelated code.
- No unit tests; behavioral testing is SITL (`Mcu/SITL/`, see `env_setup_scripts/README-SITL.md`).

## Targets and MCU selection

- Boards are `#ifdef <TARGET>` blocks in `Inc/targets.h`. The Makefile discovers targets by grepping `#define FILE_NAME "..."` lines: the name must contain `_<MCU>` (e.g. `_G431`) or the board is silently not built. `// DISABLE_BUILD` excludes it.
- A `_CAN` suffix pulls in DroneCAN sources and `ldscript_CAN.ld` (only G431, L431, SITL support it).
- Per-family build config lives in root-level `<mcu>makefile.mk` files; per-family code in `Mcu/<mcu>/`. Never modify vendor code under `Mcu/*/Drivers/`.

## Versioning and EEPROM

- `Inc/version.h`: keep the exact `#define VERSION_MAJOR N` single-space format — the Makefile parses it with `cut`.
- `Inc/eeprom.h` `EEprom_t` byte offsets are a public contract with external configurators (esc-configurator, am32.ca) and DroneCAN params. Don't reorder/resize fields; a layout change needs an `EEPROM_VERSION` bump plus migration in `loadEEpromSettings()` (`Src/main.c`).

## Style

- 4-space indent, WebKit-style braces (`format.sh` = `clang-format -style=WebKit`, despite `.editorconfig` saying 2). Don't reformat untouched code — keep diffs minimal for upstream.

## Git

- Short, imperative, lowercase-ok commit subjects matching history (e.g. "Add oversampling for stspin-g031 adc"). One logical change per commit; branch off `main` for PRs.
