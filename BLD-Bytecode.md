# BLD Bytecode

Full specification in **[`docs/formats/bld-bytecode.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/formats/bld-bytecode.md)**.

## Overview (loader/base corrected 2026-12-18)

BLD files are bytecode scripts that drive all building/room interactions. Each of the 26 `.BLD` files contains:

1. **2-byte little-endian payload length** at raw offset 0 (`== filesize - 2` for all 26 files)
2. **Encrypted payload from raw offset 2** — decrypted via `((b+0x29)&0xFF)^0xE9`

There is **no plaintext 8-byte header/signature/content type**: raw bytes 2-5 `EE C6 EB EA` are ciphertext of `FE 06 FD FA` (window-6 load, clear, frame 0); raw `C0 EC`/`C0 F5` decrypt to `00 FC`/`00 F7`.

Loader chain: `fn1F3D_063B` reads the 2-byte length and copies payload raw[2..] to `3092:00A0`; `fn0FDC_1D30` decrypts `0x2328` bytes at loaded segment offset `0xA0`; `fn0FDC_01C0` starts at `3092:00A0`. Thus interpreter memory base `0xA0` = payload offset 0 = **raw file offset 2**. Older notes conflated segment offset `0xA0` with raw file offset `0xA0`, which is payload offset `0x9E` (mid-stream); C `bld_load_raw` now stages payload at `BLD_BASE=0xA0` and 26 replay pins were regenerated.

## Architecture

4-layer interpreter system:

| Layer | Segment | Function |
|-------|---------|----------|
| 1 | `0FDC:0008` | Entry point, loads BLD data |
| 2 | `0FDC:01C0` | Bytecode interpreter (opcodes 0xE4-0xFF) |
| 3 | `1CD3:0004` | 47-case dispatch (shop, heal, combat, flags) |
| 4 | `1E56:03F5` | Control-code text interpreter (0x0D newline; 0x02/0x06 flush then next byte→bg/fg; 0x09 flush then next byte→cursorX; 0x13 pad-to-column; 0x20 wrap; bit7 mask+stop) |

## Cipher (corrected 2026-12-15 — the old table was the decrypt tabulated)

BLD payloads are decrypted at load (`((b+0x29)&0xFF)^0xE9` from raw offset 2 / loaded payload start) and text
bytes are then **literal ASCII** — no substitution applies after decrypt
(`0x6B`=`'k'` as in Talk/stock, `0x59`=`'Y'` as in Youngblood, `0xA0`=space,
`0x00`=skip). The old "substitution table" is the decrypt function tabulated
(raw `0x5F`→`'a'` == `dec(0x5F)`==`0x61`), which is why applying it post-decrypt
looked ~95% right while garbling words (`equipment`→`gswipmgnt`). A 26-file
survey (Dec 2026, every claim byte-checked) confirmed: `0x6B` is never a
terminator, `eouipment`/`ouite`/`reouest` are stale tool garble (not 1988 typos),
but two REAL typos survive — `craftmanship` (ARMOR), `proprieter` ×7
(WEAPON/CLOTHES). Bytes `0x80–0xE3` are structural (interpreter skips them);
every `0x81–0x87`/`0x90–0x96` byte in the decrypted payload is an opcode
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

> **Tooling (updated 2026-12-18):** C `btech-c` loader `bld_load_raw` follows the verified raw 2-byte-prefix loader and decrypts payload from raw offset 2 (26 pins regenerated; F3 table word is `base+ip+2+state*2`). `tools/bld` converter/coverage/story extractor are fixed to raw[2:] / payload offset 0 / literal ASCII: `verify_bld_tools.py` passes 26/26 byte-identical JSON round-trip and clean STORY_TEXT openings/spellings; coverage now 1827 slots, 27/28 distinct; `decode_bld_interp.py` is marked stale/legacy. F3/F9 inline table lengths use scan-ahead heuristic (`LE word < payload length`), exact runtime length menu/state-dependent.

## Key Opcodes

| Opcode | Name |
|--------|------|
| `0xE4` | WRITE_CHAR — Emit decoded character |
| `0xE8` | RNG_CHECK — Skip next opcode unless `(RNG() & mask)==0` |
| `0xEA` | COND_STATE_ACTION — If `w3938==0`, play ANM `O<cond>` mode `<action>` (the scripted-ANM trigger, C11b) |
| `0xED` | UNIT_CHECK_LOOP — **4 bytes** (`idx`, `thresh`, LE target): loop 8 unit slots (skip `C614==0xFF`), **signed** compare `C618[slot·0x11+idx]` vs `thresh` (`0FDC:041A..0473`); **match→jump, else continue**; C staged 8×0x11 unit records implemented |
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
