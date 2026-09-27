# UnBattletech — BattleTech: The Crescent Hawk's Inception RE Project

## Overview

Reverse engineering analysis and Godot 4 + C# rebuild of **BattleTech: The Crescent Hawk's Inception** (1988, Infocom). RE is ~95% complete — all major systems documented and understood.

## Repository Structure

| Directory | Contents |
|-----------|----------|
| [`docs/`](https://github.com/velteyn/UnBattletech/tree/master/docs) | Full RE documentation & analysis |
| [`tools/`](https://github.com/velteyn/UnBattletech/tree/master/tools) | Python analysis tools (BLD, assets, analysis) |
| [`reko/`](https://github.com/velteyn/UnBattletech/tree/master/reko) | Reko decompiler C output + segment files |
| [`BattleTechCHI/`](https://github.com/velteyn/UnBattletech/tree/master/BattleTechCHI) | Godot 4 + C# rebuild |
| [`spice86/`](https://github.com/velteyn/UnBattletech/tree/master/spice86) | Spice86 emulation trace outputs |
| [`json/`](https://github.com/velteyn/UnBattletech/tree/master/json) | BLD → JSON converted files |
| [`asm/`](https://github.com/velteyn/UnBattletech/tree/master/asm) | Assembly analysis |

## Key Documentation

- **[docs/INDEX.md](https://github.com/velteyn/UnBattletech/blob/master/docs/INDEX.md)** — Documentation map (canonical source per topic)
- **[context.md](https://github.com/velteyn/UnBattletech/blob/master/docs/context.md)** — Master overview + known/unknown
- **[combat-system.md](https://github.com/velteyn/UnBattletech/blob/master/docs/combat-system.md)** — Canonical combat spec
- **[world-map.md](https://github.com/velteyn/UnBattletech/blob/master/docs/world-map.md)** — Canonical world-map spec
- **[formats/](https://github.com/velteyn/UnBattletech/tree/master/docs/formats)** — file formats, BLD bytecode, ANM, memory map
- **[rebuild/roadmap.md](https://github.com/velteyn/UnBattletech/blob/master/docs/rebuild/roadmap.md)** — Godot rebuild roadmap
- **[Engine Recovery Plan](Engine-Recovery-Plan)** — engine-first strategy for the shared Westwood engine
- **[Open Questions](Open-Questions)** — unresolved findings (incl. the ES-vs-DS game-state segment issue)

## RE Status

| System | Status |
|--------|--------|
| BLD bytecode (26 opcodes, cipher decoder) | ✅ Complete |
| World map (64×64 tile grid, 93 tiles) | ✅ Complete |
| Local maps (15 MTP files) | ✅ Complete |
| Combat system (2D6 to-hit, LoS, AI) | ✅ Documented |
| Story system (3-layer state machine) | ✅ Complete |
| Economy/shop/inventory | ✅ Complete |
| Memory map (100+ addresses) | ✅ Complete |
| Animation format (22 ANM files) | ✅ Complete |
| Graphics format (CMP RLE, EGA planar) | ✅ Complete |
| Save file format | ✅ Complete |

## Godot Rebuild Progress

**Phase 5** — ANM animation system + ViewportManager: runtime ANM decompression, layout management, building ANM display shipping.

**Phase 6** — Combat mech panel ANM, map cursor ANM, stock-market RE/dispatcher cases (0x2A/0x2B), and the Spice86 `master` sync (upstream `ILogger`, MCP transport PR #2246, A:/B: game-data mount moved into `BattleTechOverrideSupplier`).

| Phase | Status |
|-------|--------|
| 0-1: Core engine, data models, loaders | ✅ Done |
| 2: Tile rendering, world/local maps | ✅ Done |
| 3: BLD interpreter, dialogue, shop, 47-case dispatch | ✅ Done |
| 4: Combat system (init, movement, LoS, to-hit, damage, AI, heat, ammo, fog, kill chain, player input, grid UI) | ✅ Done |
| 5: ANM animation + ViewportManager | ✅ Done |
| 6: Combat mech panel ANM, map cursor ANM, stock cases, Spice86 sync | ✅ Done |
| 7: Polish (Godot stock UI, BTBORDER.CMP, TileMapLayer migration, w4FBC refactor) | ⬜ Pending |
