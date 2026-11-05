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
- **Original**: `BTECH.EXE` (packed)
- **Unpacked**: `UNBTECH.EXE` (MS-DOS 16-bit Real Mode, MZ executable)
- **Compiler**: Microsoft C 5.0
- **Code segments**: 23 segments covering game loop, combat, rendering, BLD interpreter

### Combat System
- Turn-based, 24 unit slots (0-3 player mechs, 4-11 player infantry, 12-15 enemy mechs, 16-23 enemy infantry — C7-corrected)
- 2D6 to-hit resolution with skill, terrain, heat, and story modifiers
- 8-direction ray-cast Line of Sight
- Twin 12×24 fog of war grids
- Heat system (cap 30), ammo tracking (10 bins per mech)
- AI target selection via story state property scanning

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
