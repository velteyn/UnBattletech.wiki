# Technical Analysis

> **Honesty note (2026-09-28).** This is a *summary index*. Behavioural detail that used to be
> duplicated here now lives in the canonical docs. Combat internals, the viewport model and some
> story semantics remain **inferred**; the Godot rebuild is a **re-implementation, not a verified
> port**. See the [honest status matrix](https://github.com/velteyn/UnBattletech#2-honest-status-matrix).

The former monolithic `TECHNICAL_ANALYSIS.md` has been split into canonical topic docs:

- **[`docs/combat-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)** — combat + ammo
- **[`docs/story/story-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/story/story-system.md)** — story system
- **[`docs/world-map.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/world-map.md)** — world map & navigation

See [`docs/INDEX.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/INDEX.md) for the full documentation map.

## Summary

### Executable
- **Original shipped binary**: `BTECH.EXE` (EXEPACK-packed; pristine 1988 floppy 152429 B, SHA-256 `615c7535dee64038c50aaa21a32012811e134bf0d743adf61ecd6b9d55034103`; project packaged copy 152429 B, SHA-256 `15a1712682cf1fe50ca9e6a68a4b31d3bef7912401915edf7bb6242be193562a` carries the known one-byte quiz-bypass crack at packed `0xD2DE`/unpacked `0x104DE`: `0xEB` vs pristine `0x74`)
- **Locally unpacked working copy**: `UNBTECH.EXE` (MS-DOS 16-bit Real Mode, MZ executable; created by the project author with `exepack.exe -d` for manual analysis because the packed version gave strange tool results at the time — **not an original shipped artifact**; deterministic unpack, 260528 B, SHA-256 `e29007761fadd8679521d1fb1dc6b488f87c718ed8a4636cb4ffbe4bc4ed5306`)
- **Compiler**: Microsoft C 5.0
- **Code segments**: 23 segments covering game loop, combat, rendering, BLD interpreter

### Combat System
- Turn-based, 24 unit slots (0-3 player mechs, 4-11 player infantry, 12-15 enemy mechs, 16-23 enemy infantry — C7-corrected)
- 2D6 to-hit resolution with skill, attacker movement mode, target moved steps, heat, and story modifiers (no terrain TN term; corrected 2026-12-17)
- 8-direction ray-cast Line of Sight
- 24-slot ×24-byte per-unit movement path-step array at `0x40B4` (NOT fog; 12 signed dx,dy pairs/slot, `0x02` empty sentinel; `0x41D4` = slots 12–23)
- Heat system (cap 30), ammo tracking (10 bins per mech)
- AI target selection via story state property scanning
- Recent decodes (2026-12-11, see repo `docs/combat-system.md` §7.14.3/§7.16): `1631:1122` location→slot map + `wE484` writer; actuator damage → movement-MP cut (`183B:22BC`, heat-independent); prop-index resolver (`183B:273D`); unit-map placement scan (`183B:2835`); case `0x09` repair price gate

### Story System
- 3-layer state machine: `D30C[256]` generic state + story properties (`fn1631_11AB`) + milestone flags (`bD450`/`bD451`)
- BLD script interpreter (`fn0FDC_01C0`) + `fn1CD3_0004` dispatch (47 cases)
- 26 BLD script files drive all interactions
- Canonical: [`docs/story/story-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/story/story-system.md)

### World Map
- 64×64 tile grid (93 tile types)
- 2048-byte bit-packed visibility (128×128)
- 15 local maps (MAP1-15.MTP)
- 22 location entries mapped to BLD scripts

### Memory Map
- Full memory map + address reference in **[`docs/formats/memory-map.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/formats/memory-map.md)**

### Authors' test bench (2026-11-08)
The shipped game contains the authors' own test/debug harness — no cheat menu, but real tooling:
- **`DEMOFILE`** — a 1023-byte recorded keystroke macro used by the attract demo. The game ships
  a record/playback engine; the **playback wrapper is the universal key-wait** (`173D:0259` →
  runtime `18BA:0259`, file `0x1AA29`), so setting `[0x2A0F:0x3938]=1` turns *any* session into
  deterministic scripted play. Proven live mid-game 2026-11-08 (script cursor advanced 25 bytes).
  Playback ignores the (dead) recording gate `[0x458C]`; all `[0x3938]` side effects are input-only.
- **`$VERIFY.EXE`** — disk-integrity QA utility (1988-10-25, 16,281 B, sha256 `b410e7135dc48523452dfd14f2288a1374f9d26f6774337a554190811e1a856d`). Not a CRC: it sums every unsigned byte of a 91-entry / 78-file two-disk manifest into one 32-bit accumulator and compares with `0x0440E075`, printing `%d%%` progress per entry and one final GOOD/NO GOOD (no per-file verdict/table). First run 2026-12-19: all names present, byte-sum `0x0440E0EC` (delta +119, `GOOD` after synthetic -119 on scratch `O3.ANM`); host replica `tools/analysis/verify_disk_qa.py`.
- **Startup selectors** — adapter `1–4` and drive `1–3` prompts (video/disk test switches).
- No debug hotkeys, DEBUG/TEST/CHEAT strings, or command-line parse exist.
Details: [`docs/tools/staging-triggers.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/tools/staging-triggers.md).
Secrets/easter-eggs inventory + `$VERIFY.EXE` full run/decode: [Secrets & Easter Eggs](Secrets-and-Easter-Eggs).

### Address mapping (pinned 2026-11-08)
`runtime segment = link segment + 0x17D`; `file = link_phys + 0x3400 = runtime_phys + 0x1C30`;
DS data `file = DS*16 + off + 0x1C30`; Reko pseudo-segments `file = reko_linear + 0x1D00`.
Anchors: RNG `19FC:0BC0` → file `0x1C7B0`; key-wait `18BA:0259` → file `0x1AA29`.
