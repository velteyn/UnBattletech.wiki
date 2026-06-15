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

- **[CONTEXT.md](https://github.com/velteyn/UnBattletech/blob/master/docs/CONTEXT.md)** — Master context document (all systems)
- **[TECHNICAL_ANALYSIS.md](https://github.com/velteyn/UnBattletech/blob/master/docs/TECHNICAL_ANALYSIS.md)** — Full technical analysis (combat, story, maps)
- **[MEMORY_MAP.md](https://github.com/velteyn/UnBattletech/blob/master/docs/MEMORY_MAP.md)** — Complete memory map
- **[BLD_BYTECODE.md](https://github.com/velteyn/UnBattletech/blob/master/docs/BLD_BYTECODE.md)** — BLD bytecode specification
- **[REBUILD_PLAN.md](https://github.com/velteyn/UnBattletech/blob/master/docs/REBUILD_PLAN.md)** — Godot rebuild plan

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

**Phase 4** — Combat system + story-ready: all gaps closed, end-to-end playable

| Phase | Status |
|-------|--------|
| 0-1: Core engine, data models, loaders | ✅ Done |
| 2: Tile rendering, world/local maps | ✅ Done |
| 3: BLD interpreter, dialogue, shop, 47-case dispatch | ✅ Done |
| 4: Combat system (init, movement, LoS, to-hit, damage, AI, heat, ammo, fog, kill chain, player input, grid UI) | ✅ Done |
| 5: Story integration (BLD path fix, room interactions, ENDMECH/WINSCENE dispatch) | ✅ Done |
| 6: Animations | ⬜ Pending |
| 7: Polish (TODOs, TileMapLayer migration, BTBORDER.CMP) | ⬜ Pending |
