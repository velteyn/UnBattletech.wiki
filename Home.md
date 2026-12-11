# UnBattletech — BattleTech: The Crescent Hawk's Inception RE Project

## Overview

Reverse engineering analysis and Godot 4 + C# rebuild of **BattleTech: The Crescent Hawk's Inception** (1988, Infocom; engine by Westwood Associates).

> **Honesty first.** The **RE record** (formats, story text, memory map) is broad, but several areas
> remain *inferred* or *open* (combat internals, viewport model, some story semantics, sound). The
> **Godot rebuild** reads original data files but *re-implements* engine logic and has **never been
> validated end-to-end**; combat and viewport are reconstructions. See the
> [README](https://github.com/velteyn/UnBattletech#read-this-section-before-trusting-anything-else-in-this-repo)
> for the authoritative status matrix.

**Two deliverables, in parallel:** **(1) the documented RE** (stands on its own, and is the spec) and
**(2) the recreation that poses on (1)**. The dependency is one-way — the recreation can only be as
faithful as the RE is complete and verified.

## Repository Structure

| Directory | Contents |
|-----------|----------|
| [`docs/`](https://github.com/velteyn/UnBattletech/tree/main/docs) | Full RE documentation & analysis |
| [`tools/`](https://github.com/velteyn/UnBattletech/tree/main/tools) | Python analysis tools (BLD, assets, analysis) |
| [`reko/`](https://github.com/velteyn/UnBattletech/tree/main/reko) | Reko decompiler C output + segment files |
| [`BattleTechCHI/`](https://github.com/velteyn/UnBattletech/tree/main/BattleTechCHI) | Godot 4 + C# rebuild |
| [`json/`](https://github.com/velteyn/UnBattletech/tree/main/json) | BLD → JSON converted files |
| [`asm/`](https://github.com/velteyn/UnBattletech/tree/main/asm) | Assembly analysis |

## Key Documentation

- **[docs/INDEX.md](https://github.com/velteyn/UnBattletech/blob/main/docs/INDEX.md)** — Documentation map (canonical source per topic)
- **[context.md](https://github.com/velteyn/UnBattletech/blob/main/docs/context.md)** — Master overview + known/unknown
- **[combat-system.md](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)** — Canonical combat spec
- **[world-map.md](https://github.com/velteyn/UnBattletech/blob/main/docs/world-map.md)** — Canonical world-map spec
- **[formats/](https://github.com/velteyn/UnBattletech/tree/main/docs/formats)** — file formats, BLD bytecode/opcode-coverage, ANM, **map→BLD triggers**, **weapon system**, memory map
- **[rebuild/roadmap.md](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md)** — Godot rebuild roadmap
- **[Engine Recovery Plan](Engine-Recovery-Plan)** — engine-first strategy for the shared Westwood engine
- **[Main Loop](Main-Loop)** — the `fn0800_0000` integration point: phases, gates, live behavior
- **[Combat/movement function map](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/segments-19ef-1000.md)** — runtime segments `0x1000`/`0x19EF` (recovered Spice86 codegen, 254 functions)
- **[Open Questions](Open-Questions)** — unresolved findings (the ES-vs-DS game-state segment issue is **resolved**: `0x2A0F` = game state)
- **[Work In Progress](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md)** — living list of open gaps + next actions (update each session)
- **[Sources & evidence policy](https://github.com/velteyn/UnBattletech/blob/main/docs/SOURCES.md)** — what each source (binary, manual, walkthroughs, personal playtesting, sibling games) is authoritative for

> **Docs are canonical per topic** (`docs/INDEX.md`). A 2026-09-28 pass moved mis-placed behaviour to
> its canonical doc (combat setup out of **world-map**; engine viewport/input out of **story-system**;
> inventory out of **combat-system**). In particular, **`docs/formats/memory-map.md` is addresses-only**
> now. Behaviour lives in the topic docs, not the memory map.

## RE Status

Legend: 🟢 solid/verified · 🟡 partial/inferred · 🔴 open/absent

| System | Status |
|--------|--------|
| BLD format, cipher decoder, story text | 🟢 round-trip BLD↔JSON byte-identical |
| BLD opcode interpreter (28 slots `0xE4–0xFF`) | 🟡 operand sizes corrected (incl. `ED` = 4 bytes, match→jump); never played end-to-end (rebuild still consumes 2 bytes for `ED` and skips its check — Track 2 bug) |
| World map (64×64, 93 tiles) | 🟢 format solid |
| Local maps (15 MTP files) | 🟢 parser + structure solid |
| Combat (2D6 to-hit, LoS, AI) | 🟡 ~90% documented; parts **inferred**; never diffed vs original |
| Story system (3-layer state machine) | 🟡 implemented; `b0057` et al. semantics **inferred** |
| Economy/shop/inventory | 🟡 buy/sell validated live (holdings `D374/D378/D37C`, 26 B table, exact debits); old 0x2A/0x2B attribution disproven — see `docs/economy.md`; day-cycle/fee isolation open |
| Memory map (100+ addresses) | 🟢 solid (segment model confirmed live) |
| Animation format (ANM) | 🟢 format documented; **no ANM assets in repo** |
| Graphics format (CMP RLE, EGA planar) | 🟡 RLE formats documented; completeness unclear |
| Save file format | 🟡 parser exists; round-trip **unverified** |
| Viewport abstraction | 🔴 incomplete (no canonical viewport struct found; Dec 2026: dispatch `06C3` + blitter `1CB8` live-mapped; `0163` XLAT model proven byte-exact (CGA-only); 44×176 census = screen-derived reference) |
| Sound / music | 🔴 0% (format undecoded) |

## Godot Rebuild Progress

*(The phase names below are reorganisation labels; the real test of progress is verification, not code.)*

**Phase 5** — ANM animation system + ViewportManager (runtime ANM decompression, layout management) — code present, unverified.

**Phase 6** — Combat mech panel ANM, map cursor ANM, stock-market RE/dispatcher cases (0x2A/0x2B), and the Spice86 `master` sync (upstream `ILogger`, MCP transport PR #2246, A:/B: game-data mount moved into `BattleTechOverrideSupplier`; 2026-10-13: fast-forward to `28a877fc`, clean rebuild, no API breaks) — code present, unverified.

> "Done" here means **code present**, not **behaviour verified**. The authoritative plan is
> [`docs/rebuild/roadmap.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md).

| Phase | Status |
|-------|--------|
| 0-1: Core engine, data models, loaders | Implemented — unverified |
| 2: Tile rendering, world/local maps | Implemented — unverified (tilesets not in repo) |
| 3: BLD interpreter, dialogue, shop, 47-case dispatch | Implemented — unverified (opcode gaps) |
| 4: Combat system | ⚠️ **Re-implementation, not a verified port** — never diffed vs original |
| 5: ANM animation + ViewportManager | Implemented — unverified (ANM assets absent) |
| 6: Combat mech panel ANM, map cursor ANM, stock cases, Spice86 sync | Implemented — unverified |
| **Track 3: differential-validation harness (emulator vs rebuild)** | ⬜ Pending — the keystone |
| 7: Polish (Godot stock UI, BTSTATS, TileMapLayer migration, w4FBC refactor, sound) | ⬜ Pending |
