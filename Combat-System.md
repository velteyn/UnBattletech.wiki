# Combat System

Full documentation in **[`docs/combat-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)**
(encounter **setup / population / positioning** = §20; the world-map encounter **trigger** is in
[`docs/world-map.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/world-map.md) §17).

> **Status (2026-09-29):** the **core formulas were re-verified against the decompilation** — to-hit
> (base/Kick/skill/terrain/story/heat thresholds 8/13/17/24), heat generation **and dissipation**,
> ammo, the RNG LFSR, hit-location path A, cluster grouping, damage slot-advance and AI targeting all
> match the code (see `docs/combat-system.md` "B2 verification"). The **weapon-definition table** is now
> fully decoded (base `DS:0x2ED8`, 33×17 B): damage, cluster/personal flag, min-range+heat, packed
> short/medium range bands, long range, skill class. Remaining: the damage-overflow internals and a full
> **differential** test. See the
> [honest status matrix](https://github.com/velteyn/UnBattletech#2-honest-status-matrix).

**Single doc:** all combat now lives in [`docs/combat-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)
— §21 weapon system (incl. SRM/LRM cluster), §22 encounter flow, **§23 infantry/soldier combat**
(personal weapons + armour: 17-byte record, burst cap 4, armour→health damage), **§24 heat management**
(gen, pool→penalty, clamp 30, to-hit thresholds; heat sinks *not* modelled), **§25 turn structure**,
**§26 terrain**, **§27 physical/melee**, **§28 animations**.

### Rules-fidelity audit (2026-09-29)

| Classic tabletop rule | In this game? |
|---|---|
| Terrain → **to-hit** (cover) | ✅ `0x32C6[stride 0x30]+1` |
| Terrain → **movement blocking** | ✅ passability `prop < t0150` |
| Terrain → **movement cost (MP)** | ❌ none found |
| Terrain → **heat** (water cooling) | ❌ **not implemented** (heat code reads no terrain) |
| **Melee weapons** (infantry) | ✅ Cudgel/Knife/Sword/VibroBlade (skill *B&Blades*) |
| **Mech Kick** | ✅ weapon #32, skill *Kick*, **TN = 3**; **damage = kicking mech's tonnage ÷ 5** |
| **Punch / Club / Charge / DFA** | ❌ not implemented |
| **Tiles taking fire / area fire** | ❌ none found |
| **Inferno** | ✅ weapon #11: **0 damage + heat surge** (target counter `0xD576`=3 → +6 heat penalty/round ×3, +18 total) |
| **Enemy AI decisions (C8, closed 2026-10-13)** | ✅ weapon pick = stage-`0xB` direct/Kick rule + `0AB2`-head nth-weapon/ammo-guard; movement = `0971` direction-8 + `2EBB` stepper + snapshot/commit + heat/LoS/range gates; auto-pilot = `[0x55F2]:0x90` → `1631:03AB` fills `0x3800`/`0x32C6` order tables; flee = player-only, enemies fight to death. Full rule tables in `docs/combat-system.md §3.1–§3.4` |
| **Combat hit animation** | ✅ impact VFX `19EF:18EF` (direct-pixel flash) |
| **Mech unit sprites** | ✅ `MECHSHAP.CMP` (Locust/Commando 2-frame walks, wrecks, Fire/Impact `0x7C-0x7F`); blitted by `1000:1983` at map tiles; enum in `InceptionTools/Enums/SpriteEnum.cs`. **Sprite-id** = `fn1732(0x18)` stream byte + `0x68` (acting) / `+0xFA` (target); fire cycle `DS:0x41D8` = `7C 7D 7C FF`; **timing** = blit every 4th pass (`TEST [BP-0x4],3`) |
| **Combat sound cues** | ✅ `0000:30BF(cue)`→player (`27C5:7C52`) decodes 18 `00 00`-terminated entries at `DS:0x5008` into the `187F` **PC-speaker** API (PIT `0x42/0x43` + gate `0x61` — sound, not display); cue ids `0x1-0x9/0xB/0xD/0x12` mapped (kill = `0x8`). Workers `02A3/02EB/0345/03A8/040B` = count×(inner+delay); `0x3EB` vs `0x3EC` differ only in leaf (`0747` vs `07DA`). Stream reader `1732`: far-ptr table `DS:[0x1F6+id*4]`, auto-advance, literal return, ops `FD/FE/FF`, re-armed per pass from `[0x563E]:0x25A+unit*4` |
| **Left-panel mech portrait** | ❌ no *persistent* portrait (the mech art is the on-map sprite; `MechPortrait.cs` is an invented always-on panel UI) |
| **Left-panel animations (`O*.ANM`)** | `O*.ANM` are a **generic 88×88 animation resource** shown in the top-left panel and reused by the game for many purposes — building/room interiors, story dramatisation, and **combat dramatisation**. No "combat vs story" split. **Decoder ✅** (`1000:AC12`, big-endian, `0xF20` frames; `O0`=19 ✓) and **player ✅** `0000:48B7 play_anm(index,mode)` (builds `"O<index>.ANM"`). **All 9 call sites** enumerated (`docs/combat-system.md` §28.1a). **Combat clips:** post-fire `O16` (firing) + `O5` (pilot); the attack-kind selector `[BP-0x24]∈{1,3,4,7}` → `O1`/`O3`/`O4`/`O7`; training `O2`; default `O0`. Building/room → `O0`. Remaining: the cutscene byte-script (site 9, e.g. the **stomp `O9`**) and the `DS:0x141A` scene table (C11b). |
| **Status page** (two views) | ✅ U1 closed 2026-10-13: world-map overview `fn0800_3D40`→`0800:3FAE` (map strips + 3-column unit cells, **no** BTSTATS) vs detail browser `fn0DAB_1467`→`fn0DAB_1AFE` (loads `BTSTATS.CMP`, renders Type/Tons/Pilot/Rider/Armament+Loc/actuators/11 location bars/heat). Combat **Scan Unit** = `183B:14C3` → `183B:2591` (Friends/Enemies/Cancel) → `0DAB:1467` |
| **Weapon-definition fields** | ✅ decoded 2026-09-29 (C5): base `DS:0x2ED8`; dmg / class+cluster / min-range+heat / short+medium / long / skill |

Open items are tracked with IDs (**C1–C11, U1, P1/P2, T3**) in
[`docs/WIP.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md) — **C1–C5 closed**.

## Overview

Turn-based tactical combat on a 12×24 grid with:

- **24 unit slots**: 4 player mechs + 8 enemy infantry + 12 enemy mechs
- **8-direction movement**: Tile cost-based, skill-gated LoS
- **2D6 to-hit**: Modified by skill, terrain, heat, story state
- **Line of Sight**: Ray-cast using 8-direction vectors
- **Fog of War**: Twin 12×24 grids with LoS clearing
- **Heat system**: Pool-based, cap 30, penalty at threshold
- **Ammo**: 10 bins per mech, per-missile for LRM/SRM

## Combat Flow

1. **Init**: Populate enemies, zero fog grid, set mode flag
2. **Turn loop**: Iterate 24 unit slots
3. **AI target selection**: Scan story state properties for valid targets
4. **Movement**: Pathfind toward target
5. **Fire phase**: LoS check → to-hit roll → hit location → damage → cleanup
6. **Post-combat**: Story state update, mode transition

## To-Hit Formula

`TN = 4 + terrain_mod + heat_penalty + skill_mod + range_mod + cover_mod`

Roll 2D6 ≥ TN to hit. Damage grouped for cluster weapons. Hit location via lookup table.

## AI System

- Preference table for target selection
- Stage counter dispatch
- Validates story state bytes for engagement logic

## Rebuild Status

> ⚠️ The Godot combat code is a **re-implementation of this spec, not a verified port** — its RNG,
> to-hit, damage and AI have **never been diffed** against the original. Treat it as *unverified*
> until parity testing passes.

C# code: [`BattleTechCHI/Scripts/Combat/`](https://github.com/velteyn/UnBattletech/tree/main/BattleTechCHI/Scripts/Combat).
See [Rebuild-Progress](Rebuild-Progress) and the [true roadmap](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md) (Track 3 = differential validation).
