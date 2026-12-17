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
| 4 | `1E56:03F5` | Control-code text interpreter (0x0D newline; 0x02/0x06 flush then next byte→bg/fg; 0x09 flush then next byte→cursorX; 0x13 pad-to-column; 0x20 wrap; bit7 mask+stop) |

## Cipher (corrected 2026-12-15 — the old table was the decrypt tabulated)

BLD files are decrypted at load (`((b+0x29)&0xFF)^0xE9` from `0xA0`) and text
bytes are then **literal ASCII** — no substitution applies after decrypt
(`0x6B`=`'k'` as in Talk/stock, `0x59`=`'Y'` as in Youngblood, `0xA0`=space,
`0x00`=skip). The old "substitution table" is the decrypt function tabulated
(raw `0x5F`→`'a'` == `dec(0x5F)`==`0x61`), which is why applying it post-decrypt
looked ~95% right while garbling words (`equipment`→`gswipmgnt`). A 26-file
survey (Dec 2026, every claim byte-checked) confirmed: `0x6B` is never a
terminator, `eouipment`/`ouite`/`reouest` are stale tool garble (not 1988 typos),
but two REAL typos survive — `craftmanship` (ARMOR), `proprieter` ×7
(WEAPON/CLOTHES). Bytes `0x80–0xE3` are structural (interpreter skips them);
every post-`0xA0` `0x81–0x87`/`0x90–0x96` byte in the corpus is an opcode
operand or jump-table byte, never text. VIEWDISK @088E (VERDICT 2026-12-15:
**intentional diegetic corruption**, not a bug): `uxxedsd .d.dke 32fffrhntg t`
sits in an unconditionally rendered page degrading exactly at the payload
(`When you get to the cache, …`), framed by the next page (`tries repeatedly
to recover… damage too extensive`) — the file's damaged-disk fiction (HUT
repair + S12 password). VIEWDISK plays at the MAP14 cache interior (BARRACK2
wreckage early view), NOT at (27,12) — that tile is THEATER.
Full rule + evidence: repo `docs/formats/file-formats.md` § Text decoding.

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

> **Tooling (updated 2026-12-15):** `bld_json_converter.py` walks the **decrypted**
> stream since 2026-12-11 (opcodes/operands/jump tables are game-domain and
> citable), but its `decoded` text fields still apply the RAW table post-decrypt
> (double-map — do NOT cite decoded text), miss all uppercase/`k` letters, and
> mis-segment inline F3 jump tables as text. `decode_bld_interp.py` walks
> **raw** bytes without decrypting, so both its opcodes and its text are stale.
> Use `opcode_coverage.py` for control flow, and decrypt-then-read-literally
> for text (see Cipher above).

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
