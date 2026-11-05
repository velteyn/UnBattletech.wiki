# BLD Bytecode

Full specification in **[`docs/formats/bld-bytecode.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/formats/bld-bytecode.md)**.

## Overview

BLD files are bytecode scripts that drive all building/room interactions. Each of the 26 `.BLD` files contains:

1. **8-byte header** (type, paragraph count, signature `EE C6 EB EA`, content type)
2. **Metadata / cipher text** at `0x08–0x9F` — **NOT bytecode** (the interpreter never reads it as opcodes)
3. **Encrypted bytecode** starting at offset `0xA0` (the interpreter base; decrypted via `((b+41)&0xFF)^233`)

## Architecture

4-layer interpreter system:

| Layer | Segment | Function |
|-------|---------|----------|
| 1 | `0FDC:0008` | Entry point, loads BLD data |
| 2 | `0FDC:01C0` | Bytecode interpreter (opcodes 0xE4-0xFF) |
| 3 | `1CD3:0004` | 47-case dispatch (shop, heal, combat, flags) |
| 4 | `1E56:03F5` | Text renderer with word-wrapping |

## Cipher

Bytes 0x57-0x96 map to letters via a substitution table (reverse-engineered from the original game EXE). Bytes 0x80-0xE3 are structural markers (narrative mode, punctuation, price encoding).

> ⚠️ The Godot interpreter implements 28 opcodes; **two are wrong**: `ED` UnitCheckLoop consumes 2 bytes instead of 4 (`idx/threshold/LE-target`) and skips the skill check + jump entirely, and `0x23` in the `F5` dispatch is implemented as new-game init but is really arena/room combat setup. Neither has been played end-to-end. Treat its output as *unverified*.

## Opcode coverage (2026-09-28 audit)

The opcode range is **28 slots** (`0xE4–0xFF`), not "26". A decrypted linear walk of the 26 shipped
scripts (`tools/bld/opcode_coverage.py`) finds **27/28 present**; only **`0xE7` CMP_CURSOR_X** is
unobserved (unused in the corpus, not removed). Full table + method: repo
[`docs/formats/bld-opcode-coverage.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/formats/bld-opcode-coverage.md).

> **Operand corrections (Reko + r2 machine code):** `0xEB`/`0xEC` and `0xF6` each take a **2-byte WORD
> jump target** (the docs said "0 bytes"); `0xF7` takes **1 index byte + 2-byte WORD target** (docs said
> "1 byte"). These were fixed in the spec and in the Godot interpreter.
>
> `0xF6` **CHECK_CONDITION** is really a **Yes/No prompt** — `fn0800_1A13(1)` returns 1=Yes / 0=No
> (Y/y → 1, N/n → 0, Space/Enter → default). Jump to the target on Yes. Implemented in the rebuild.

> **Tooling:** `decode_bld_interp.py` walks the **raw** file from offset 8 **without decrypting**, so its
> opcode counts and jump/`CHECK_FLAG` traces are false positives (its text output is still fine). Use
> `opcode_coverage.py` for opcode/control-flow analysis.

## Key Opcodes

| Opcode | Name |
|--------|------|
| `0xE4` | WRITE_CHAR — Emit decoded character |
| `0xE8` | RNG_CHECK — Skip next opcode unless `(RNG() & mask)==0` |
| `0xEA` | COND_STATE_ACTION — If `w3938==0`, play ANM `O<cond>` mode `<action>` (the scripted-ANM trigger, C11b) |
| `0xED` | UNIT_CHECK_LOOP — **4 bytes** (`idx`, `thresh`, LE target): loop 8 unit slots, match if `C618[slot·0x11+idx] ≥ thresh` (idx 5→Tech, 6→Medical); **match→jump, else continue** (thresholds ≥244 = NOP) |
| `0xEC` | CHECK_FLAG_EC — Branch on TrainingComplete flag |
| `0xEB` | CHECK_FLAG_EB — Branch on Milestone flag |
| `0xF5` | SHOP_DISPATCH — Dispatch to fn1CD3 (47 cases) |
| `0xF9` | JUMP_INDEXED — Computed GOTO |
| `0xFF` | STOP_INTERPRETER |

## Tools

Convert between BLD and JSON:
```bash
python3 tools/bld/bld_json_converter.py to-json original/bld/
python3 tools/bld/bld_json_converter.py to-bld file.json
python3 tools/bld/bld_json_converter.py roundtrip original/bld/
```

All 26 BLD files converted to JSON are in [`json/`](https://github.com/velteyn/UnBattletech/tree/main/json).
