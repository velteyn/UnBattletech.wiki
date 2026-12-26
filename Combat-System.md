# Combat System

Full documentation in **[`docs/combat-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)**
(encounter **setup / population / positioning** = §20; the world-map encounter **trigger** is in
[`docs/world-map.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/world-map.md) §17).

> **Status (updated 2026-12-17).** The core model is decoded and ported to the C99 recreation:
> to-hit (base/Kick/skill/attacker movement mode/target moved steps/story/heat thresholds 8/13/17/24, signed), target terrain/cover modifier
> (`0x32AE >>3` mech / `>>1` non-mech; legacy C field `heat_vis`), heat generation (mech slots 0-3/12-15 only) and full
> end-of-round dissipation (`wLoc06`, surge +6, relief -4, clamps 0..30), hit-location, cluster
> grouping, damage/overflow, crit/structure handler `0FAE:11AB` (message `"\rCritical!"`, `0x4586`
> notification flag — **not** ammo explosion), kick = attacker tonnage ÷ 5, infantry 17-byte records,
> and the wrap-up `0728:0002` spec (now ported in `btech-c` `battle_wrap_up`, `v13_wrap_up`). The RNG is a **3-byte rotate-through-carry** at `19FC:0BC0`
> (*not* an LFSR). The weapon-definition table is decoded (`DS:0x2ED8`, 33×17 B).
> Differential gates in `btech-c`: `combat_diff.py` 209/209; live AI plan+round fixture
> `ai_round_game5_v2` `ai_diff.py` 0 known-open notes. **2026-12-18 update:** producer + autonomous
> executor (`battle_run_round_ai/manual/exec` sharing `battle_run_round_exec_core`) and v21–v29 slices
> ported (destination/map/LoS/path, `1314/13D9` window, facing stream, enemy ammo `C363` alias,
> no-target slot `0x17` edge, 193B cross-row). **Open:** 17BB epilogue presentation, 16AB presentation,
> post-round `09ED=0xc8`, manual redraw, A6 E48E room branch;
> v31 full-loop audit fixes landed: `battle_post_round_rout` (`183B:0EC2` post-round draw) and
> actor-only `396C=FF` clear (`1AE8:1E28`) — tracked full-loop fixture strict exact (0 known-open).
> Open: `0800:0E4B` renderer for `32AE`/`3750` terrain/tile caches + `45CE`/`4554`.
> crit presentation side effects, unverified ammo/heat-sink/walk struct
> offsets — see [`docs/WIP.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md) and
> [honest status](https://github.com/velteyn/UnBattletech#2-current-state-2026-12-17).
>
> **2026-12-19 L-AI-1 loop wiring (`42681e1`):** `phase_combat` now supports an optional
> `LoopCombatPlan` AI mode (default SCRIPTED byte-identical): formation delta tables
> DS:3A16/3A1E/3A26/3A2A at file `0x3DBC6` (fixture `DS_3A16_formation_deltas`: party dx
> `0,0,0,1,-1,1,-1,1`, party dy `0,-1,1,0,0,-1,1,1`, enemy dx `0,0,3,-3`, enemy dy
> `-2,4,1,1`) or explicit staged positions, `battle_run_round_ai` +
> `battle_post_round_rout` under `combat_active`/sides/64-cap, records staging, D370 credits
> sync through `battle_wrap_up` (A7 scrap), combat phase moved before economy to match
> `0800:0287..02B5` → `183B:000A(0)` before `0800:02FE`. New `selftest_loop_combat_ai` →
> **30 OK groups** (derived pins explicit positions 6 rounds/6 shots/RNG `472F07`/694cr;
> seed9 5/5/`D7E421`/641; twin deterministic). The audit probe expectations (seed8
> 1 round/7 shots/`f88978`; seed9 2/9/`fafa06`) had no recorded setup and did not reproduce;
> not fitted, OPEN. Remaining OPEN (L-AI-2 landed below): L-AI-3b death prompt/restart/ (later closed M3.3a `4964d7b`)/
> 04F9/weapon swap, C1 enemy spawner `0DAB:0D3D` (traitor D330/cleanup landed below).
>
> **2026-12-19 L-AI-2 map/props staging (`558a5ad`):** original `183B:000A` arg0 does not
> load map; `1DE9` is live, spawner `0DAB:0D3D` and `183B:28DB` call `1314/1DF8`, arg2 adds
> `1314/18EF/0E4B/06C3`. Tracked map segments match raw MTP tile bytes
> (`MAP5.MTP[0x21D..0x61D]` 1024/1024; stale `MAP1.MTP[0x61D..0x121D]` 3072/3072). C:
> `BattleTileMap.col/row_off` + `battle_map_update_base` all 1DF8 words; `LoopCombatMap` +
> `loop_stage_combat_map` host-staged 0x3000 segment/window/gate; `phase_combat` cursor copy
> + map copy (base 0); formation mapping fixed (`3A26/2A`→units0..3, `3A16/1E`→C614
> records0..7 slots4..11; enemy 12..15 cursor HARNESS until C1 spawner).
> `selftest_loop_combat_map` v42 → **32 OK groups** (1DF8 vectors, unstaged L-AI-1 pins
> 6/6/472F07/694 & seed9 5/5/D7E421/641, synthetic blocked map 64 rounds/0 shots/RNG
> 08C61C/500cr twin, 1314 rebuild, formation, GAME5 save staging). OPEN: gate 0x55
> provenance, C units4..11 not alive/targeting unaffected, 0x55D2/55D6/55E0 identities,
> 3750 initial fidelity, L-AI-3 state tail landed/C1 spawner.
>
> **2026-12-19 L-AI-3 post-combat audit (read-only):** `183B:0CA1` traitor cleanup is the
> only ordinary combat `D330=0x7F` writer (gate `014A!=0 && D333!=0 && 374A!=0`; writes
> C614[D331]=FF, 4072[D331]=0, D333=0, D330=0x7F); ordinary victory/elude do not write D330.
> `183B:1251` calls `0DAB:094B` then `D335=0`; missing-HP sum over occupied C614 records
> 0..7 → `1431:000A(0)` if nonzero; `12E2` `014A==0`→141A; arg1..2 return message/window4/
> 4CAC(1); 141A restores positions/markers. Wrap gate 114A first record byte0!=FF &&
> Tech>0 → `0DAB:0002`; `04F9` grant gate 117C. Loot `0DAB:094B`: gate returns if no
> 393C/3954 markers; N=count of `3954` markers; draws exactly N (0 at N=0) of `(raw&0xF)+3`;
> floor 2 reachable at N=0 → credits +2, 0 draws (corrects old do-while/one-draw claim).
> Strings corrected: " has died..." DS:0xFB file `0x3A2AB`; "Do you want to play again?"
> DS:0x12F file `0x3A2DF` (`0x3A2BB`/`0x3A2EE` are interior, not starts); death refs
> `0800:04BC/04C1/04C4/04E5`, gate `0800:0496`; Yes `0800:4DC7` restart zeroes
> D30C..D36F/014A=1, No `[0152]=1`; `[014A]=0` writers `1631:1A9F/1AE8:1BD7/1CD3:139A`.
> C gaps/owner decisions: PARTY_WIPE outcome, loot/D335/heal, traitor subset, story/state
> out APIs, party-wipe UX, C1 spawner. Docs combat-system §20.3d/§25.6.8/§25.6.13 +
> economy/world-map/story-system/WIP synced.
>
> **2026-12-19 L-AI-3a post-combat state subset (`6f74ce4`):** `BattleOutcome.OUTCOME_PARTY_WIPE`
> (`combat_active==0` skips wrap-up/tail, latches `party_wipe`); `BattleState`
> `d330/d332/d335/w374a/party_wipe/heal_sum/heal_request/loot`; `battle_pocket_loot`
> (0DAB:094B gate slots4..11, N=3954 count, exactly N raw draws `(raw&0xF)+3`, floor 2
> reachable at N=0 -> credits +2/0 draws), `battle_heal_sum` (10*C615-C623 records0..7),
> `battle_traitor_cleanup` (gate 014A&&D333&&374A: C614[D331]=FF, 4072[D331]=0, D333=0,
> D330=0x7F); loop `LoopCombatTraitor`/`loop_stage_combat_traitor`, setup cb, heal cb,
> `LoopCombatResult`/`loop_combat_result`, `loop_combat_story_out` (out-of-band, staged
> snapshot unchanged); `phase_combat` stages D330/D335/traitor, checks traitor before rout,
> ELUDE/PARTY_WIPE/VICTORY tails, writes RNG/credits/D335 always and D330 only if cleanup
> changed it; `g.w014A` untouched. `selftest_loop_combat_post` v43 → **35 OK groups**:
> L-AI-1 pins unchanged; loot B one marker 253→+16→710, C two 253/237→+32→726, D 393C-only
> 0 draws +2→696, E 694; elude/party-wipe/rout (`C130E1`, 3 rounds/3 draws/500cr/D335
> cleared); traitor 0xFB→0x7F + gate-off; heal sum 15→cb(0); story_out/result/twin.
> HARNESS: setup cb markers/infantry/owned status, heal callback, round cap. OPEN: 04F9
> grant, weapon swap C6A7/C61F/395C, C6EB, death prompt/restart 0800:0496/4DC7 (wired M3.3a `4964d7b`), turn texts,
> presentation branches, C1 spawner, 014A dual role.

**Single doc:** all combat now lives in [`docs/combat-system.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md)
— §21 weapon system (incl. SRM/LRM cluster), §22 encounter flow, **§23 infantry/soldier combat**
(personal weapons + armour: 17-byte record, burst cap 4, armour→health damage), **§24 heat management**
(generation, pool→penalty via `wLoc06`, surge/relief, clamps 0..30; heat sinks not modelled), **§25 turn structure**,
**§26 terrain/movement effects**, **§27 physical/melee**, **§28 animations**.

### Rules-fidelity audit (2026-09-29)

| Classic tabletop rule | In this game? |
|---|---|
| Terrain → **to-hit** | ❌ no terrain TN term; TN uses attacker movement mode (`32C6` order entry0 byte0 +1: stationary FF 0, Walk0 +1, Run1 +2, Jump2 +3) + target movement (`2D1A[target moved steps 0..12]` = `00 00 00 01 01 02 02 03 03 03 04 04 04`) — corrected 2026-12-17 |
| Terrain → **movement blocking** | ✅ passability `prop < t0150` |
| Terrain → **movement cost (MP)** | ❌ none found |
| Terrain → **heat** | ❌ no terrain term; `wLoc06` starts at `(s8)order_mode+1` (stationary 0/Walk1/Run2/Jump3; Jump & accepted-step count >3 uses count; end-of-round `0FAE:0C63`) |
| **Melee weapons** (infantry) | ✅ Cudgel/Knife/Sword/VibroBlade (skill *B&Blades*) |
| **Mech Kick** | ✅ weapon #32, skill *Kick*, **TN = 3**; **damage = kicking mech's tonnage ÷ 5** |
| **Punch / Club / Charge / DFA** | ❌ not implemented |
| **Tiles taking fire / area fire** | ❌ none found |
| **Inferno** | ✅ weapon #11: **0 damage + heat surge** (target counter `0xD576`=3 → +6 heat penalty/round ×3, +18 total) |
| **Enemy AI decisions (C8, closed 2026-10-13)** | ✅ weapon pick = stage-`0xB` direct/Kick rule + `0AB2`-head nth-weapon/ammo-guard; movement = `0971` direction-8 + `2EBB` stepper + snapshot/commit + heat/LoS/range gates; auto-pilot = `[0x55F2]:0x90` → `1631:03AB` fills `0x3800`/`0x32C6` order tables; flee = 25% roll (Jenners/arena gates, two eluded exits) + enemy infantry rout (straggler >0x19, 50% remainder). Full rule tables in `docs/combat-system.md §3.1–§3.4` |
| **Combat hit animation** | ✅ impact VFX `19EF:18EF` (direct-pixel flash) |
| **Mech unit sprites** | ✅ `MECHSHAP.CMP` (Locust/Commando 2-frame walks, wrecks, Fire/Impact `0x7C-0x7F`; 2A93 bit0 toggle mask `(id&0x7E)==0x7C` matches only 0x7C/0x7D); blitted by `1000:1983` at map tiles; enum in `InceptionTools/Enums/SpriteEnum.cs`. **Sprite-id** = `fn1732(0x18)` stream byte + `0x68` (acting) / `+0xFA` (target); fire cycle `DS:0x41D8` = `7C 7D 7C FF`; **timing** = blit every 4th pass (`TEST [BP-0x4],3`) |
| **Combat sound cues** | ✅ `0000:30BF(cue)`→player (`27C5:7C52`) decodes 18 `00 00`-terminated entries at `DS:0x5008` into the `187F` **PC-speaker** API (PIT `0x42/0x43` + gate `0x61` — sound, not display); cue ids `0x1-0x9/0xB/0xD/0x12` mapped (kill = `0x8`). Workers `02A3/02EB/0345/03A8/040B` = count×(inner+delay); `0x3EB` vs `0x3EC` differ only in leaf (`0747` vs `07DA`). Stream reader `1732`: far-ptr table `DS:[0x1F6+id*4]`, auto-advance, literal return, ops `FD/FE/FF`, re-armed per pass from `[0x563E]:0x25A+unit*4` |
| **Left-panel mech portrait** | ❌ no *persistent* portrait (the mech art is the on-map sprite; `MechPortrait.cs` is an invented always-on panel UI) |
| **Left-panel animations (`O*.ANM`)** | `O*.ANM` are a **generic 88×88 animation resource** (top-left panel), no "combat vs story" split. **Decoder ✅** (`1000:AC12`, big-endian, `0xF20` frames) and **player ✅** `0000:48B7` (`"O<index>.ANM"`). **Trigger map closed (C11b, 2026-11-05 — 16 static sites, Ghidra-confirmed):** `O15` = game boot; every building entry `O0`; arena `O0`; mission-loop `O0`; post-combat unit-1 `O2`; combat `O16` (firing) + `O5` (pilot) + `O2`, attack-kind `O1`/`O3`/`O4`/`O7`, variable sites; BLD `EA` script gates (`O<cond>` mode `<action>`, incl. **stomp `O9`** = training invasion + theater); scene table `DS:0x141A` + `4602` remap. Guards: `0x2E3A` (post-combat outcome), `0x4586` (story-pending). Leftovers are live-only (clip contents, mode semantics). See §28.1a |
| **Combat UI/message pipeline** (2026-12-17) | `183B:14C3` window 4 portrait + window 3 command menu; `24F0` messages→`[55F4]:2E38`, `2556` graphics→`[55F6]:2E3A`; `2E38` gates `0FAE:1DAB` message output; `183B:1774` width 3 (x=25,y=10..12) for slots 0–3/12–15, width 1 (x=26,y=12) for others via `207F:2B87` (cell-coordinate block-fill/invert, GC5=2/GC8=FF/GC3=18h, B782 only mode 3), slots ≥0x0C return early, slots <0x0C call `22BC(slot,terrainByte)`/`2474` then `193B`; `183B:28DB` scan/path trace (slots 12–23, 30-step `1631:0006`, restore cursor `2AA3`), not encounter placement; `0FAE:03AB` order/target builder (`32C6..C9`), `0BB5` octile distance, `0F24` threat class 0–3, `1057`/`1FDF` message gates; `183B:000A` makes no w4FBC write and no `0525` palette call, prints encounter strings directly (no BLD 0x33FC). `32C6` closed 2026-12-17: 24-slot ×48-byte order/action queue (12 ×4-byte `{mode, packed coords}` entries; entry0 byte0 = movement mode FF stationary/Walk0/Run1/Jump2; `3506`=row12 base); attacker TN uses byte+1, heat uses byte+1; `2D1A` = target movement table (not terrain) |
| **Status page** (two views) | ✅ U1 layout closed 2026-12-17: world-map overhead `fn0800_3D40`→`0800:3FAE` = 24×40 8×8 fog-gated cell stamp grid + 3 bands×5 strips + 3×3 descriptor cell blocks, black bottom row + hint, blink cursor; **no** BTSTATS; sets `[014C]=1`, exit 3×3 refresh via `2DA8`. Detail browser `fn0DAB_1467`→`fn0DAB_1AFE` loads `BTSTATS.CMP` once via `063B`→`049D`→`0260/A800` (or `0086`), header `ds:127E` at (0,0); fields/coords verified: name(6,0) fg0E, tons(6,1) fg0E C734, pilot(6,2) fg2, rider(6,3) fg3, skill bars `1858(0x25,0/1/2)` widths 3/2/2, armament bar `1858(0x22,6,0x0A, C74A+count prop22)`, armament rows x0/x0B y6+, actuators (0,0x13)/(0,0x14)/conditions x0x0A y0x14..17, 11 bars `174C(x,y,armor,aux)` at `131C`/`1332` (bottom aux colour4, upper armor colour2, exact heights), heat `174C(0x100,0xB7,0x1E−heat,heat)` from `+0x6E` clamp 0..0x1E; palette `1F3D:0525` every 16 passes; waits any key `1F3D:0259`. Combat **Scan Unit** = `183B:14C3` → `183B:2591` (Friends/Enemies/Cancel) → `0DAB:1467` |
| **Weapon-definition fields** | ✅ decoded 2026-09-29 (C5): base `DS:0x2ED8`; dmg / class+cluster / min-range+heat / short+medium / long / skill |

Open items are tracked in [`docs/WIP.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md#open-items-deduplicated--canonical-details-live-in-the-linked-docs); historical session detail is archived in `docs/archive/WIP-2026-12.md`.

## Overview

Turn-based tactical combat on the fixed 13-row × (13 full tiles + half-width side byte) map viewport (216 px right region, 8-px partial rows by Y parity; NOT a visible 12×24 grid — the old "12×24" came from the per-slot path-step array at `0x40B4`) with:

- **24 unit slots**: 0-3 player mechs, 4-11 player infantry, 12-15 enemy mechs, 16-23 enemy infantry (C7-corrected slot map) — but see the roster puzzle below: these labels describe DG routing, allegiance is unconfirmed.
- **8-direction movement**: fixed step costs (C9: no terrain-derived MP cost), skill-gated LoS
- **2D6 to-hit**: Modified by skill, attacker movement mode, target moved steps, heat, story state (no terrain TN term)
- **Line of Sight**: Ray-cast using 8-direction vectors
- **Path-step array (NOT fog, corrected 2026-12-17)**: `DS:[0x55D8]→0x40B4..0x42F3` is 24 slots × 24 bytes (row stride 0x18) of up to twelve signed `(dx,dy)` movement-path pairs per slot (`0x02` = empty sentinel; `0x41D4` is just slots 12–23). `183B:000A` inits all 576 bytes to 2; `183B:193B` computes/stores advances via LoS `0971` + `1631:0006`; `183B:1774` replays pairs from (26,12) drawing glyphs from table `3B06` (16 bytes `08 01 02 00 07 00 03 00 06 05 04 00 09 03 0C 06`); `1AE8:1037` consumes them for movement animation; `1467:0D7E` zeroes all 576. Tile-property path cost uses `[5622]:7AD + [09ED]` and parity masks `3B12` = `09 03 0C 06`: cost 1 if order byte==2 or property >=0x40, else 2 when `prop & mask` set (3 if high nibble 0x20), else 1. No combat fog-of-war grid exists in the code.
- **Heat system**: Pool-based, cap 30, penalty at threshold
- **Ammo**: 10 bins per mech, per-missile for LRM/SRM

## Combat Flow

> **Roster puzzle (SOLVED live 2026-12-15 — was open 2026-12-14):** city-map
> transcript `An enemy Mech uses a SRMissile2 on Rex's Mech. Hit Right Leg.`
> settles it — the attacker carries the `An enemy` article on the exact
> dr2-pattern shot, while ours read `<Pilot>'s <Mech>` (`Jason's Mech uses a
> MachineGun on an enemy Mech. Hit Center Torso.`). Combat-roster slot 0 ≠
> story slot 0; the C7 `0-3 = P-mech` labels describe DG routing, not allegiance.
> (V2 draw model and V1 test unaffected — slot-number-driven.)

1. **Init**: Populate enemies, init path-step array to `0x02` (not fog), set phase/mode
2. **Turn loop**: Iterate 24 unit slots
3. **AI target selection**: Scan story state properties for valid targets
4. **Movement**: Pathfind toward target
5. **Fire phase**: LoS check → to-hit roll → hit location → damage → cleanup
6. **Post-combat**: Story state update, mode transition

## To-Hit Formula

`TN = 4 + attacker_move_mod (0/1/2/3) + target_move_mod (2D1A[steps]) + heat_penalty + skill_mod + range_mod`

Roll 2D6 ≥ TN to hit. Damage grouped for cluster weapons. Hit location via lookup table.

## AI System

- Preference table for target selection
- Stage counter dispatch
- Validates story state bytes for engagement logic

## Recreation status

- **Active C99 track (`btech-c/`)**: differential-gated against the original; `--selftest` 26 OK and
  `combat_diff.py` 209/209 (2026-12-17). Ring table + gates:
  [`btech-c/README.md`](https://github.com/velteyn/UnBattletech/blob/main/btech-c/README.md).
- **Frozen Godot prototype (`BattleTechCHI/`)**: a re-implementation of this spec, never diffed
  end-to-end; treat as historical/unverified (`Rebuild-Progress` page).


##### Manual player move/attack writers (verified 2026-12-18)

- **Move `183B:1C1F(slot,sel)`**: for slot<0x0C only, if `3994[slot]!=0` clears full 48-byte
  `32C6` row to FF + `1774(slot,1)` + `3994=0`; slots>=4 bypass mode/Jump(`C756`)/same-mode/confirm
  checks; scans 4-byte entries for first FF (full row stops 0x30); `22BC`/`2474` + `193B`;
  cursor loop only if `[3770]!=0`, Space/Enter exits, X 0x0D..0x27/Y 0..0x18; packs
  `{sel, hi=((Y&F000)|(X&0F00))>>8, xlo=X&7F, ylo=Y&7F}`. Duplicate scan compares +1..+3 only:
  match suppresses new entry (empty slot byte0 FF, existing duplicate stays); row-full +0x30 edge
  reachability open.
- **Attack `1543:0004(slot)`** Use Weapons: slot<0x0C clears 3994; slot>=4 → `05FD` single
  equipped weapon; mech<4 lists story +0x33..55 raw&0x7F 0x10..0x20; heat cap `[+0x6E]==0x1E`
  ORs `0x80` ×12 and exits; per-stage cell `3800+0xC*slot+i`: personal raw&0x80 → FF, ammo gate
  story +0x27+i, dead target → FF, else `&=0x7F`; stage menu `0B5E(5)` → `07CB(slot,raw-1,stage)`.
  **1543 does not touch 32C6.**
- **Picker `1543:07CB(slot,weapon,stage)`**: `[2B20]` init 0x0C; choice 0 writes
  `3800[0xC*slot+stage]=[2B20]` (0xC..0x17), choice 2 FF, choice 1 advance/wrap 0x17→0x0C.
  Resolved/updated 2026-12-18: 3994 setter = 03AB:0426, C756 = story +0x32 Jump MP, manual
  plan C API implemented (v20). Still open: row-full +0x30 reachability, picker all-dead bound.

##### Manual plan C API (implemented 2026-12-18, selftest v20)

- BattleState: `order_clear_flag[12]` ([55E6]:3994), `picker_cursor`
  ([55CA]:2B20 init 0x0C), `plan_source` tag.
- `battle_manual_move_prepare` (row clear FF if slot<0xC && flag!=0, flag=0,
  move_mode=FF), `battle_manual_move_check` (2 bypass slot>=4; 1 exit on empty
  word FFFF / jump_mp0 for sel2 / same mode; else 0 proceed),
  `battle_manual_order_insert` (dup compare +1..+3 suppress=0, full=-1,
  pack `{sel,((y>>12)&0xF)<<4|((x>>8)&0xF),x&0x7F,y&0x7F}`, move_mode sync=1),
  `battle_manual_attack_prepare` (flag=0 only), `battle_manual_attack_list`
  (crit raw&0x7F 0x10..0x20 max12), `battle_manual_attack_heat_cap` (mech
  heat==0x1E OR 0x80 all 12), `battle_manual_attack_stage` (raw bit7/dead→FF,
  live&=0x7F), `battle_manual_attack_can_fire` (ammo_stage!=0),
  `battle_picker_step` (0=select cursor,1=next wrap 0x17→0x0C,2=FF; dead skip
  bounded 12), `battle_run_round_manual` (round_begin + build paths for
  non-FF order rows + shared 12-pass exec core; AI uses same core).
- v20 selftest F1-F16 + manual round. Updated 2026-12-18: 3994 setter 03AB:0426,
  C756 story +0x32; still open: row-full reachability, picker all-dead bound, 0F24 nudge,
  move_mode resync C-only, presentation redraw.

##### Autonomous round executor `1AE8:000C` (verified 2026-12-18)

- 12 outer passes guarded `[5630]:014A != 0`.
- Per pass: movement loop slots 0..23 consumes `path_steps[slot][[562E]:[slot+78]]` dx,dy pairs
  via `1631:16AB(slot,dx,dy,1)` (accept 0): increments `[slot+78]`, commits cursor to unit
  X/Y 4004/4036, increments per-slot accepted-step `[bp-78h]` only if dx||dy nonzero; optional
  presentation; attack loop slots×stages 0..B: target `3800[0xC*slot+stage]`, heat cap override
  (party<4 +6E>=1E / enemy 0xC-0xF +66>=1E → FFFF), skip bit 0x80, class fork, stage B kick via
  C748/C749 bit3 else weapon 0x80+cell FF, `10A2` stage picker, bit7 skip, dead target FF,
  `0F24` >=3 skip, `0971` direction + `17BB` restore + `1BFE` LoS, Path A/B fire, `12C7`,
  cell |=0x80, stage loop exit (one action/unit/pass).
- Order-queue consume rows 0..B: entry0 coords match packed unit X/Y → shift 44B
  `+32CA→+32C6`, entry11 byte0 (+32F2)=FF.
- After passes `1631:0C63(&bp-78)` heat once.
- `183B:193B`: clear 40B4 row to 02; scan 4-byte order entries (stops at FIRST FF mode);
  unpack X=`xlow|(high&0x0F)<<8`, Y=`ylow|(high&0xF0)<<8`; 0971
  facing conditions; `1631:0006` steps; cost from `7AD` + `3B12` parity masks (XOR 0xA/0x5),
  1/2/3; MP budget `3770` floor 0; `3920` writeback clobber open.
- C `battle_run_round_staged` gaps: scripted plan/weapon, no 193B path/path_steps/16AB/
  slot+78/order shift/heat cap/1BFE/0F24, Manhattan move/range, extra same-side guard;
  passes 12×24×12/0x80/dead-FF/kick/guard/heat-once are correct. Helpers `16AB`/`0F24`/`0006`
  in flight.

##### `1631:03AB` order destination / 1BFE (verified 2026-12-18)

- Target selection: slot-class paired ranges 0-3→12-15 / 4-11→16-23 / 12-15→0-3 / 16-23→4-11;
  cursor-centered octile `0BB5` strict `<`; exclusions inactive, E48E cand 0x0D, enemy
  D333!=0 && D331+4==cand. No-target word compare `bp-2==0x00FF` leaves slot 0x17 typically.
- `bp-2C` range score: mech min weapon `2EE6&0xE0` over crit bytes 0x10..0x20 → `>>3` (0..28);
  infantry `(2EE6>>5)&7` via C5DB/C597.
- `1BFE` returns 1 clear / 0 blocked. 0797: score==0 → 07A3 direct target coords; else 1BFE!=0
  → 07EB range-step destination; else 07A3.
- ±6 branch (infantry targeting mech class): dest = cursor ±6 away from target as coded (carry
  fixes), sets 3992/374C, zeroes bp-2C/bp-32.
- 07EB: if dist<=score skip (entry0 remains FF); else per-axis step computed once (unsigned
  compare), do-while k=dist-score steps with carry fixes, 08AF writes entry0 from final pos
  (mixed-axis overshoot as-coded). Packed logical X=hi*0x80+lo, Y=hi*0x80+lo.
- Plan fill: infantry stage0 only; mech row clear; heat>=0x1E → 0B46 entry0 byte0 FF + OR 0x80
  (no-op; coords preserved); stages 0..9 via 10A2 (raw−1 bit7 iff story+0x27+stage!=0), stage
  0xA FF, stage 0xB target.
- 1BFE: special E48E target 0xD clear; start/ray blocked iff `7AD >= t0150`; 0971 dir rotation,
  DS tables 328A/329A/32AA/32BA/32CA (pinned in fixture: dx `[0,1,1,1,0,-1,-1,-1]`, dy
  `[-1,-1,0,1,1,1,0,-1]`, xcarry `[0,128,128,128,0,-128,-128,-128]`, ycarry
  `[-3968,-3968,0,3968,3968,3968,0,-3968]`, rowstep `[-24,-24,0,24,24,24,0,-24]`); no cap;
  blocked snaps to target; map_index base `[09ED]+0x96`; x_parity=1 (odd cursor X → +1/parity0),
  y_parity=cursor Y&1.

##### Executor helpers (verified 2026-12-18)

- **`0BB5` distance = `(max(|dx|,|dy|)>>1)+min(|dx|,|dy|)`** (NOT max+min/2).
- **`16AB`** = movement-step blocker (dx/dy dead), NOT a target selector: mech slots 0-3/12-15
  scan 8 mech slots (alive/self-skip/same Y/`|unpack(Xunit+1)-unpack(cursorX+1)|<3`), then
  same-side infantry (4-11 party mech / 16-23 enemy mech: alive/same Y/|unpackX diff|<2);
  flag!=0 attack branch flips group 4↔0x10 and kills opposite infantry matches (406A=0,
  409A=0x7E, D55E=0, C623=0, C614=FF, 014A=0 if rec<2) without setting found; infantry slots
  4-11/16-23 do exact-position occupancy (self excluded, no alive check) then scan mech slots
  0-3/12-15 same Y horizontal ±1 via 191B; return 1 blocked/0 clear.
- **`0F24(target_slot,weapon)`** = range band 0 short / 1 medium / 2 long / 3 out-of-range
  (NOT threat class): reads packed target/cursor; 0BB5 unpacks both; mech target dist>3 nudge
  targetX--/+ (carry masks) toward cursor and targetY-=2 (mask 0xF07F); dist=0BB5; band=3;
  2 if weapon+0x0F>dist; M/S from +0x0E; ×3 unless +0x0C bit7 or weapon 0x20; dist<M→1,
  dist<S→0.
- **`0006(slot,tx,ty,cx,cy,anim)`** = one-step chooser: 0971 dir + turn lerp; direction tables
  310A/311A/312A/313A/314A (pinned; 315A/315C mutable state init unknown); tile index
  `(ty>>1)*0x18+((tx-0x0D)>>1)` parity; blocked iff `7AD >= 0150` (passable `<`); mech parity
  recheck; temp cursor +16AB; success writes E486/E488, facing 3920, advances 458E/4590.
  No map bounds/return; anim timer toggles 315A countdown 0x1E / 315C^=8.
- **`22BC` mech MP**: C755 base / C756 mode2; actuator C748/C749 bit8/clear bits -> MP;
  heat+6E/5; mode1 +50%+bit0; heat1E ->0; clamp>=0. **`2474` infantry MP**: base6, slot>=0xC
  flat6; else -4, (3*C616)>>2 floor3, C621>1 halve, cap8.
- **`193B`**: no 0x30 order-row bound / no 40B4 row bound; 3920 writeback may clobber 0006
  facing; doesn't init 3770.

##### Ring 5d-b C autonomous executor (implemented 2026-12-18; open approximations)

- `battle_build_path`: clears 40B4 row 02, walks order_queue entries to unpacked coords
  (`tx=e[2]|((e[1]&0x0F)<<8)`, `ty=e[3]|((e[1]&0xF0)<<8)`), appends signed dx,dy pairs;
  original unbounded order scan/path writes modeled cross-row inside contiguous arrays
  (v29; array-end guarded). Terrain cost/7AD/0006 tables pinned/ported (v21–v23 residual:
  simplified occupancy blocker).
- `battle_round_begin`: clears path_index + per-call round_count (1AE8:0034).
- `battle_consume_ammo`: mech slots stage<0xB decrement unless FF; player `C74B` and enemy
  `C363 = C74B − 8*0x7D` both verified statically (v27; enemy 12-15 → story 4-7 +0x27+stage).
- `battle_fire_shot_exec`: TN base = 0F24 band*2+4 (not a->action), kick popcounts from
  actuators +0x24/+0x25, target-move DS:2D1A[target.round_count] via `combat_target_move_tn`;
  public `battle_fire_shot` legacy unchanged (corpus 209/209).
- `battle_run_round_ai`: plan_all + build paths; 12 guarded passes + per-unit [014A] guard;
  movement consumes path_steps with occupancy-only blocker, increments path_index/round_count;
  stage loop over target_table with signed heat cap, dead-target FF, 10A2 picker for stages
  except 0xB (incl. 0xA), stage 0xB kick actuator bit3, range band >=3 skip, ammo decrement,
  `battle_los_1bfe` with dynamic map window (v24/v25), fire_exec, cell|=0x80, one action/unit/pass; order-queue consume
  rows 0..0xB; heat once (0FAE:0C63 cleanup clears 0x80). `v18_ai_round` +
  `v19_executor_semantics` selftests; scripted runner unchanged.
- Order-entry high-nibble packing: `((y>>12)&0xF)<<4|((x>>8)&0xF)` (193B unpack).
- Live golden capture `fixtures/runtime/ai_round_game5_v1.json` (GAME5, RNG 04 03 02,
  manual mode): slot0 row `11x9 ff ff 11`/order `01 c2 20 45`/path 7x(1,1); slot1 row
  `11x3 ffx8 11`/order `01 c2 1e 49`/path 3x(1,1); infantry target stage0 `01`, orders
  `00 c2 2a/2b/2c 4c` (±6 branch), paths 2/4/4; round1 RNG 401812, enemy17 dead;
  round2 clean at return: slot0 0x21F,0xC044, slot1 0x219,0xC044, enemy20 dead (cleared),
  enemy22 0x22E,0xC04E, RNG ba0240. Live code addresses found by signature: 1631 base linear
  0xFAE0 (0006 0xFAE6, 03AB 0xFE8B, 1BFE 0x116DE), 1AE8 base 0x14650 (000C 0x1465C),
  183B seg 0x11B8.
- Open: residual no-target wrap extension (`bp-2==0x00FF`, C bounds 2 phases), 16AB presentation,
  manual redraw, 0800:0E4B map renderer/32AE/3750 writer.
  (v27 ammo alias, v28 no-target slot 0x17, v29 193B cross-row, v30 Path B row/pilot skill/heat
  fixes closed.)

##### Full-loop live capture + Path B hitloc row finding (2026-12-18)

- Captured full loop raw at `/mnt/data/opencode/full-loop-live3/`: GAME5 `2 Mechs and 4 humans`,
  auto-pilot, RNG `52c876`, 4 rounds, wrap-up `0728:0002` (ret `0x12CEE`); C plan matches live
  exactly, round1 matches first 7 shots then diverges.
- **Fixed v30:** Path B hitloc row (`1AE8:091D-0990`): `link = game[0x396C+target]` (FF ->
  fallback `game[0x45B6+target]`), `dir = 207F:0971(actor,target)` (FFFF->0), row =
  `[3858:2D11][link-dir]` (signed index; preceding bytes valid rows), hitloc =
  `[3858:2E40][row*11+2D6]`; `battle_hitloc_row_live` + per-shot `45B6` sync. Also fixed
  pilot skill subtraction (`1AE8:071B-0747`, weapon +0x10 skill class -> unit record
  `[4+class]`) and weapon heat byte (+0x0D low nibble). Dead-kill cleanup clears x/y FFFF.
  v31 closes post-round rout draw and 396C actor clear; tracked full-loop fixture is strict exact
  (0 known-open); v32 adds `battle_present_0e4b` cache helper; v33 wires it into executor movement/post-shot presentation (1AE8:11DF-1286/12C7->1631:1F09, 17BB cursor center C620<8?C620:4, 1ECE save/restore, 18EF base) and strict-gates 32AE/3750/45CE/4554/map_base every checkpoint (10 negative controls; fixture 127,085 B sha 4bccfb90...). T3 tools: BattleDrawLedger + round_ledger.py (live4 round totals and every per-shot exact; round2 [9,12,13] with present_48b7 modeled at 1AE8:1AD6, d1acfad, 0 known-open, 4 negative controls incl. old [8,13,13] rejected); live_shots_diff.py routes 141 live shots (120 routed/18 partial/3 unroutable/0 hard mismatches; immutable overlay shots-v1.normalize.json 067ad12 leaves 4 known-open notes: 2 dr2b + 2 QLESS, 7 controls). Combat audit 2026-12-19: A8 `1000:5847`=`1465:12C7` conditional ANM raw draw `1AD6→0800:48B7` implemented (entry `0800:4900` 1 raw draw; guard hit ∧ widx>=7 ∧ 42F6[target] visible ∧ [BP-0x24]!=0), outer `0D39`/`0D6E` modeled by `battle_present_post_shot` (v37; gates don't fire in live4), stale-vs-fresh 42F6 cache + D55E staging open; presentation `240B/06C3/324C/327C/17BB/1ECE/1314/18EF` no RNG/no gated state; 09ED modeled; `1AE8:1D0C` E48E branch = call 0E4B (0 RNG, room/dummy only); 0FAE:0C63 trailing C614 loop 0EA5-0F1F implemented v36 (`44c06cb`, `battle_clear_empty_c614`: i=0..15 empty C614 records byte0==0xFF -> unit=i+4 (+4 if >=0xC), i!=0 x/y=FFFF, unit>=0x10 D55E=0xFE, i==0 D55E[4]=0x96; occupied skipped, C614 read-only; live4 exact unchanged). Combat outer post-shot + E48E implemented (`dc9f9a2`, v37/v38): `battle_present_post_shot` models 0D39/0D6E 48B7 raw draws (flag_3986 clears flag_4586; 2E3A gate; target 0x0D+E48E skip; C620 mapped idx match; at most one unless 3986 clear) and `battle_present_room_dummy` models 1AE8:1C82..1D58 (guard dummy/E48E/target 0D; 17BB/1314/1ECE/18EF/0E4B once/06C3; story slots 6/7 0x7D copies from staged room_story_src; slots14/15 409A/D55E=0, facing/weapon_map 4/0, alive=1, x=0x097D, y=0x8030/0x8070; stream 0x02A0/0x27E8; E48E=0,D32F=1,window4; zero RNG). Combat audit 2026-12-19 (landed 2a577ca): 3986 writers 1AE8:0BA4/0C71 setters + 1AE8:0D76 unconditional clear + 1543:0B1A kill clear implemented in battle_apply_damage_loop/battle_present_post_shot (v39); 42F6 gate 1A25 reads before refresh 1A8D, C battle_present_shot snapshots visible[target] before 0E4B (v35); tail 1E46 deterministic 183B:27C9(0x7C,x,y) marker ring implemented via battle_marker_append (v40); D55E staging OPEN needs live capture; no-target compare is 0xFFFF (83 /7 sign-extends ff; docs earlier misread Reff 0FFh), wrap on no candidate, original unbounded rewrap past 0x17, C guards 2 phases; 193B path array 0x40B4 ends 0x42F4 followed by 42F6 slot23 unreachable 14th pair, C guard equivalent; SRM2 text index 0x1C→stats 0x1D canonical (combat.c fixed 2a577ca + full 33-entry skew pin); C614+0x0C==C620 alias proven. Still open: D55E staging, room source [569A]:0x65B identity, C620 alias writer semantics, staged dummy_flag writer, unbounded 193B/no-target extension (keep guards), marker id 0x7C identity and D497/D517 semantics, tail scratch-gate attribution.
- `battle_dissipate_heat` now clears dead mapped story-slot heat pools (`0FAE:0C63`); audit
  corrected 3994 setter = `03AB:0426`, C756 = story `+0x32` Jump MP; 0C63 trailing C614 loop
  `0EA5-0F1F` implemented 2026-12-19 v36 (`44c06cb`, `battle_clear_empty_c614`, selftest v36: empty C614 records -> unit=i+4+4 if >=0xC, i!=0 x/y=FFFF, unit>=0x10 D55E=0xFE, i==0 D55E[4]=0x96; C614 read-only; live4 exact unchanged).

##### Destination / map / LoS / 193B C port (implemented 2026-12-18, v21-v23)

- Map model `BattleTileMap` (props 0x800 = 5588:7AD, base=5586:09ED, gate=558A:0150; blocked
  prop>=gate), cursor/facing/anim/step/MP/room/d331/d333/3992/374c/weapon_map fields; open-map
  init.
- `battle_dir8` = 207F:0971 exact comparator + pinned table `TABLE_0971_DIR16` (file 0x1FD00);
  `battle_unpack_x/y`; `battle_distance_octile` unpacks packed words.
- `battle_los_1bfe` (v21 L1-L7), `battle_step_0006` (v22 anim/ring/mech recheck/commit),
  `battle_build_path` full 193B (order first-FF scan/facing/310A-314A/3B12 cost 1-3/MP floor/
  facing writeback), 16AB exact, executor movement 0800:191B carry step + 16AB flag=1.
- `battle_ai_plan_unit` full 03AB: target class scan + one wrap/exclusions/0BB5; range score
  raw crit byte → `combat_weapons[raw].b3 & 0xE0` (min>>3); 1BFE branch; ±6 far-side cursor±6
  with carry masks; 07EB dist-score carry steps; 097C melee check; signed heat cap; stage fill;
  tail 193B. `battle_range_band` packed 0F24 nudge; `combat_weapons` regenerated from live
  DS:0x2ED8 table (Cudgel..Kick; index32 Kick dmg10).
- `2474` call-arg mapping corrected: 03AB passes local+bp36 → party 4-11 record slot-4,
  enemy 16-19 record slot-12, 20-23 flat6.
- v23 live GAME5 v1 replay (slot0/1/17/20/22 orders+target rows), ±6 carry, 0F24 vectors,
  16AB tests. Live capture v2 (tracked `fixtures/runtime/ai_round_game5_v2.json`, 4 humans)
  closed the map-timing gap: 1BFE calls 1314/1DF8 before E48E, 1DF8 sets `[09ED]=xt+24*yt`
  from cursor low bytes (xt=((A44B&FF)>>1&7)+2, yt=((A44D&FF)>>1&7)+2); 03AB computes score,
  then calls 1BFE **before** the ±6 branch (branch zeroes score/LoS but base still updates).
  C `battle_los_1bfe` calls `battle_map_update_base`; `battle_run_round_exec` runs prebuilt
  plans; executor calls 1BFE LoS (actor cursor) before ammo/fire; Path A kill cleanup
  (1AE8:1B15) sets record byte0 FF/393C/409A 7E/D55E 0/x-y FFFF/target cells FF/014A idx<2;
  enemy inf weapon = unitrec record(slot-8)+0x0B; battle_init x/y sentinel FFFF. `ai_diff.py`
  (negative control) matches live plan orders/target/facing/flags/map base and round
  x/y/st/orders/target/paths/flags/RNG 690d0b->788596/unitrec/story armor; known open:
  v25 resolved slot16 path: 207F:1314 calls 13D9 nine times to rebuild the full 24x24
  property window at 1DE9:7AD..9EC from the 3x3 8x8 block neighborhood around cursor block
  ((A44B&FF)>>4,(A44D&FF)>>4); 13D9 sources grid1/2 0x424/0x664, template 0x0C1D+g1*64,
  tables 0x211D/213D, 209D, scratch 20DD; branch transform patterns/direct copy; returns
  g1|g2 at 7A4..7AC. C port `battle_map_rebuild_1314`/`battle_map_13d9` matches live
  snapshots ev024/ev034 0 diffs; fixture stores full 1DE9 map segment; ai_diff plan paths
  576/576 OK. v26 resolved facing: 0800:1732 streams (16x8 static EXE file 0x2B4F0, table
  0x3858:25A -> 0x2965:270+8*i; FD val writes 396C, FE rewinds, nonneg returns 409A) and
  2ED1 step-dir table (file 0x3D07C) ported as battle_anim_1732/battle_step_direction;
  accepted move updates 396C/stream/409A/3920; ai_diff now 0 known-open notes (round facing
  3920 + weapon_map 396C match). Open: post-round 09ED 0xc8 presentation; residual no-target
  wrap extension; 0C63 quirk; 16AB presentation; manual redraw. (v27–v29 closed enemy ammo
  alias, no-target slot 0x17 edge, 193B cross-row.)

> **2026-12-19 L-AI-3b audit (read-only):** canonical `combat-system.md` §20.3f. Death
> prompt `0800:0467..051B`: gate `[014A]==0 || [01A8]!=0`; `[014A]==0` prints
> `C614[0]==FF ? DS:F1 "Jason" : DS:F7 "Rex"` + DS:FB death text; always prints DS:12F
> prompt; `0800:1A13(1)` Yes → `4DC7`, No → `[0152]=1`; loop exits iff `[0152]!=0`.
> `0800:4DC7` restart: D452..455=FF; story0..7 byte0=FF; records1..7 byte0=FF;
> C618[0..5]=0; D30C..D36F=0; 0x45DE[0..0x20]=0; C614[0]=0; C620[0]=8; credits 0x14;
> holdings 0; D456=1; D138 blocks OR 1F; C615=8/C623=0x50/C616=9/C617=7/C61F=0/C624=0/
> C622=0/4621=0; D562=0x96; D55E[10..17]=FE; **8 raw RNG draws** (i=0..3,k∈{0,0xC};
> draw&1 → D55E[i+k]=0x92); D33F=0x32/D340=0; D450/451/557=0; marker arrays zero;
> 40A6/409A/3978/396C split 0..3 vs 4..11; cursor 0xC45/0xC019; [53D0]:64=0/:FC=1;
> 398E/374A=0; 01A8=0; 014A=1; 0152 untouched; UI calls HARNESS.
> `04F9` gate `183B:117C..124C` 4 conditions; `0DAB:04F9` actor max s8 C61D(+9) records
> 0..7, Yes/No per record, attempt loop 2 raw draws marker `(d1&3)+12*(d2&1)`, 16 word
> markers scan/clear, src=k>=12?k-8:k, refusal `(C799==3||C79A==2||C743==0)&&maxTech<4`,
> grant copies story[src][1..7C], byte0=323E[src], C79D/C620/D55E/C79A/C799/C743/C744;
> 2 draws/attempt, no credits. Weapon swap: C61F=rec0+0xB, C6A7=rec8+0xB, C6EB=rec12+0xB,
> 395C=393C+0x20; 094B weapons flag `C6EB+0x11*slot` slot4..11 → records16..23 = story0..7
> +0xB (address quirk; GAME5 20 00 FF 22 22 02 FF 4E; semantics OPEN); C625!=FF →
> 15E6(C6A7[slot]); C625==FF interactive C61F=C6A7[slot]. Recommended L-AI-3b1 death/
> restart subset, L-AI-3b2 04F9+swap. No code changed.
>
> **2026-12-21 L-AI-3b1 landed (`41e85fc`, group 38):** loop.c/.h, state.h, bld.h, main.c.
> `LoopDeathPromptCb`/`LoopDeathPromptResult`/`loop_death_prompt` (gate `[014A]==0 ||
> [01A8]!=0`; `[01A8]` = existing `BldState.menu_sel[0x11]`; Jason/Rex; Yes restart/No
> w0152=1; callback HARNESS UI), `loop_restart_new_game` exact 0800:4DC7 vector + exactly 8
> raw draws from shared roller (`rng_draw_from` exposed; `rng_draw` wraps &g), D562=D55E+4,
> new BldState fields d517[64]/d557/cache_45de[33]/d138[6]/pos_396c/3978/409a/40a6[12]/
> ui_53d0_64/fc/ui_53b0_398e/ui_53ec_374a and GameState.b4621; `[0152]` untouched; `loop_run`
> deliberately unchanged. New `selftest_loop_restart` group 38 (38 OK data/no-data; 37 prior
> groups/26 BLD pins unchanged). HARNESS/OPEN: callback UI/presentation calls; mirror
> segment identity/12-vs-24-slot mirrors/unmapped-role fields/second 0152 writer; loop
> wiring; L-AI-3b2 04F9/swap remains OPEN. Gates clean 0 warnings/38 OK data+no-data/ASan+
> UBSan/209/ai/full-loop strict/ledger/live_shots(4 notes,7 controls)/fixture/bld_tools green.
>
> **2026-12-19 C1 spawner audit (read-only):** canonical `combat-system.md` §20.3e/§20.1
> corrected: `[DS:0x5436]:0x2DF8` is static EXE (3 far ptrs 27E8:02F0/036D/03EA → runtime
> 2965 LOCUST/WASP/STINGER file 0x2B570/0x2B5ED/0x2B66A; not runtime-allocated from 1A00;
> COMMANDO 0x2B6E7). `0DAB:0D3D` file 0x9BED len0x725, only caller 183B:02E4 normal encounter:
> 1314/1DF8; 4 position draws `(RNG&7)+0xA` + sign each; clear slots12..23 only; records
> 8..15 (8 gate draws; wsum=7x(RNG&3) → DS:2CF4[wsum] weapon; C615=2D6; C623=10*C615;
> C616=2D6; C618[0..6]=RNG&3; C621=RNG&3; C622=2D6+2D6; 2D6 rejection (RNG&7)>5 via
> 0800:19DD); story4..7 (4 gate draws + selector %3 → far [DS:2DF8+4sel] copy 0x7D,
> D55E[8+i]=sel?92:0, guard party story i-4 byte0!=FF); shared-scan placement
> (prop 1DE9:7AD[idx] >0xF && <t0150=0x55; parity idx; packed X/Y; inf slots16..23 one
> cell; mech slots12..15 2-cell; 17-col inf / 9-col mech advance quirks; unbounded original
> → C HARNESS cap). Writes only C614[8..15], C724[4..7], D55E[8..15], 406A/4004/4036/
> 4014/4046[12..23], 40A2[8..15] (consumer OPEN). Derived pin seed 04 03 02 / cursor
> 0x0215/0xC035 / party occupied / synthetic prop 0x20: origin (12,22), 92 draws, end RNG
> DB D6 35, records 10,13,15 + story7 WASP, active {15,18,21,23}; confirm first test.
> Fixture anchors added (SPAWNER_0DAB_0D3D, MECH_TEMPLATES_27E8, DS_2DF8_enemy_template_ptrs,
> DS_2CF4_equip_index, DS_0150_terrain_gate, RNG_SEED_4FC0). Recommended C1a
> `battle_spawn_enemies` + data + exact placement/staged map; C1b integration/28DB (later landed M3.1 `b74b749`).
> No code changed.

> **2026-12-21 C1a enemy spawner library landed (`a12fb6d`, group 39):** new `spawner.c/.h`
> + battle.h/c mirrors (`story[8][0x7D]`, `unit_40a2[16]`) + main.c + build files. API
> `battle_spawn_enemies(BattleState*, u8 rng[3], BattleSpawnResult*)` with draws/rejections/
> rng_end/masks/x/y/selector/cap_hit/candidates; static `battle_spawn_templates[3][0x7D]`
> LOCUST/WASP/STINGER (FNV 74BF06D6/1059981C/CAC424B6), equipment table 22B, t0150=0x55,
> HARNESS cap 0x10000. Implements stages exact per ASM: 1314/1DF8, 4 origin draws, clear
> slots 12..23 only, records 8..15 (weapon sum 7×(RNG&3)→DS:2CF4, 2D6 via 19DD/19F3
> rejections, C615/C623/C616/C618/C621/C622), story 4..7 (%3 template copy, party guard
> story i-4, D55E[8+i]=sel?92:0), shared 17-column infantry scan, mech scan with 11F5 extra
> x++/counter++, 9-column x+=3 advance, second-cell `(x ^ A44B)&1`, packed X/Y transforms,
> exact failure writes. Confirm pin by independent literal reference walk: seed 04 03 02 /
> cursor 0x0215/0xC035 / party occupied / synthetic prop 0x20 -> 92 draws, 6 rejections,
> end RNG DB D6 35, records 10,13,15 values, story7 WASP, D55E[15]=0x92, active
> {15,18,21,23} at (0x020B,0xC03F)/(0x0207,0xC03F)/(0x0208,0xC03F)/(0x0209,0xC03F).
> **Correction:** emptying party story **3** yields 91 draws (story slot 7 guard); party
> story 0 empty still yields 92 (story4 gate even). HARNESS: cap deterministic remaining
> failure writes; props mirror fallback. OPEN: 40A2 consumer, C620 band, D55E semantics,
> pathological termination, sprite link, slots 4..11 alive/targeting, 28DB path trace,
> C1b integration into 183B/loop (later landed M3.1 `b74b749`). `selftest_combat_spawner` group 39 (39 OK data/no-data;
> 38 prior groups/26 BLD pins unchanged); gates clean make/CMake 0 warnings, ASan/UBSan,
> combat_diff 209/209, AI/full-loop strict/ledger/live_shots(4 notes,7 controls)/fixture/
> bld_tools green. Docs combat-system §20.3e/WIP/README/PLAN/AGENTS/wiki synced.

> **2026-12-22 L-AI-3b2 salvage + weapons flag/swap subset landed (`bbcb104`, group 40):**
> battle.c/.h/main.c. APIs: `battle_salvage_gate` (4-bit mask = 183B:117C..124C: markers,
> record, story empty, 9-byte block window bit7-clear); `battle_salvage_wrecks` exact
> 0DAB:04F9 actor signed-max +9 strict > from 0, per qualified record Yes/No, exactly 2 raw
> draws/attempt `k=(d1&3)+12*(d2&1)`, 16-word marker wrap-scan/clear/count,
> `src=k>=12?k-8:k`, refusal gate, grant copy story[src][1..0x7C]/byte0/0x79/0x76/0x75/
> 0x20/0x1F + record +0xC + units[dst].d55e; no credits. `BattleLootResult` extended
> `weapons_flag` + `c6eb_bytes[8]`; `battle_loot_apply_swaps` 094B tail through
> `battle_weapon_swap_15e6` (<=1 occupied direct C61F=arg; else menu swap chain/duplicate/
> cancel). **Corrections:** literal `C6EB+0x11*slot` slots 4..11 = story[0] offsets
> 0x0B,0x1C,0x2D,0x3E,0x4F,0x60,0x71 then story[1]+0x05 (not story[slot-4]+0xB; GAME5
> bytes 20 00 FF 22 22 02 FF 4E match); C6EB compare at file 0x9851 not 0x9852; 15E6
> multi-unit path does NOT update C61F (only <=1 direct path); save body game-state segment
> runtime 0x2A0F (selector static 0x2892 + 0x17D), not 0x3092. HARNESS: callbacks/text/menu;
> 16-word no-marker guard; story_hi[4][0x7D] staging slots 8..11. OPEN: C743/C744/C799/
> C79A/C79D meanings, C6EB flag semantics, bit7 window meaning/writer, story 8..11 identity,
> menu geometry, C625/C620 aliases. `selftest_battle_salvage` v45 group 40 (40 OK data/
> no-data; 39 prior groups/26 BLD pins unchanged): gate/actor/No/2-draw/refusal/no-dst/
> story_hi/twin/RNG, 094B pins with flag off/on, literal C6EB walk, GAME5 vector, C625 both
> paths, 15E6 direct/chain/duplicate/cancel, independent literal reference walk. Gates clean
> make+CMake 0 warnings/40 OK/ASan+UBSan/combat_diff 209/209/AI/full-loop strict/ledger/
> live_shots(4 notes,7 controls)/fixture/bld_tools green. Docs combat-system §20.3f/WIP/
> README/PLAN/AGENTS/wiki synced.

> **2026-12-22 new-game/startup + Training Center audits:** (1) **Original new game starts on
> MAP1 exterior**, not auto-entered into a BLD: `0800:4DC7` cursor `A44B=0xC45/A44D=0xC019`
> (tile `(34,12)`, opposite Citadel `(34,10)`). Old `0x0C3C/0xC04F` is `1CD3:0027`
> building-entry staging. Normal new-game RNG uses EXE seed `04 03 02`; `50C8` dither fills
> 256 draws (FNV `c4701a84`, first16 `04 8d 58 90 b0 28 f5 b8 d9 e7 65 9f 15 3e f7 ab`);
> `4DC7` 8 draws `96 AA 16 0D 0A 1C 3C FB` → state `2A D1 C0`, D55E[D/F]=92; `2DA8(4,1)`
> MAP1 load seeds 8 draws `B6 4D 0B 5E 99 20 48 94` → state `54 C0 A8` (272 total), stock
> rows Price `{C20,C45,C0F}`/PC `{C02C,C014,C06D}`/Trend `{63,51,35}`, ramp `90..CF`; entry
> `48B7(0x0F)` = O15.ANM + 1 raw draw `43` (`AA 81 50`). **Seed correction:** `25 13 90`
> at `0800:522C` is attract/DEMOFILE replay seed, not normal new-game seed. `051B` arms
> record0 (`C614=0/C620=8`) via 4072/400C/403E (story slots remain FF). (2) **Training
> Center entry**: start map slot0 `(23,57)`; step trigger + `Will you enter the Training
> Center?` Yes → `0FDC:0008(0)` → written quiz `1467:08A8` only when **index==0**, `D320==0`,
> `(3938|458C)==0` (old "index ≠0" inverted). Quiz = 3 dedup `RNG%10` parts, 16×16 silhouette
> via 4× `1F3D:031C` fg15 rects + `01FB` mask (not an image asset), menu `0x25` 20 answers
> `DS:4DE2`, correct table `DS:28EC [2,4,5,7,8,10,18,15,0,16]`; cracked `0x104DE=0xEB` always
> passes, pristine fail writes `D320=0xFF` and aborts. Then TRAINING.BLD `_ip=0`: window6
> clear/frame0 `"Greetings, cadet Youngblood..."` → `"Are you ready to accept your first
> training mission?"` Yes/No (Yes default); Yes→briefing (`F2`,`FB`)→menu7 Locust/Wasp/
> Chameleon (default Locust)→`F5 01` (1 raw RNG+48B7; `0629` mission engine stub currently
> takes C fail branch); No→`"Well, you'll never graduate..."` talk/exit. Current C app gaps:
> no font load in main SDL path (text invisible), quiz absent, new-game staging not wired.

> **2026-12-22 slice 1A exact new-game startup landed (`2bb1041`, group 41):** `loop_new_game_state`
> / `loop_new_game` / `loop_new_game_bld` / `loop_world_runtime`; default no-arg SDL startup starts
> exact MAP1 new game and loads live font `testdata/font_live.bin`. Verified RNG chain: seed `04 03
> 02`, 50C8 dither 256 draws (FNV `c4701a84`), 4DC7 8 (state `2A D1 C0`), 2DA8 8 (state `54 C0 A8`),
> 48B7(0F) 1 (`AA 81 50`) = 273 draws. Cursor `C45/C019` (tile 34,12); 2DA8 tail [0150]=55, D346=0,
> block ramp 1DE9:664 `90..CF`, stock Price `{C20,C45,C0F}`/PC `{C02C,C014,C06D}`/Trend `{63,51,35}`;
> 051B record0 arms 400C/403E/4072=cursor. HARNESS/OPEN: O15.ANM presentation, adapter/drive/title/
> first-time/load prompts skipped (platform policy), stock-row persistence into staged BLD, one-unit
> world, map viewport (phase_render heartbeat). Group 41 (41 OK data/no-data; 26 BLD pins intact).

> **2026-12-22 slice 1B Training written quiz + TRAINING opening landed (`737b084`, group 42)
+ 70 Hz retrace pacing (`cecc79e`):** new `training.c/.h` implements `1467:08A8` (gate
> index0 / D320==0 / (3938|458C)==0 before BLD load; BTSTATS.CMP background; 3 dedup `RNG%10`
> picks; 16×16 silhouette via four `031C` fg15 rects + `01FB` mask from `DS:28C4/28D8`; menu
> `0x25` 20 answers; correct `DS:28EC`; pristine fail text + `D320=0xFF` + abort; local
> patched `0x104DE=0xEB` modelled by `--quiz-cracked`) and TRAINING.BLD opening through
> `F5 01`. Corrections: normal new game has `3938=0` (`0800:5126`; `3938=1` only attract
> `0800:51F9`); `D320=0xFF` cooldown = 255 retraces (~3.6 s at 70 Hz); re-entry while
> nonzero shows *"We haven't prepared the training course…"* (reachable, not dead text).
> Real Xvfb/SDL user play verified pristine fail/cooldown/re-entry and cracked pass →
> greeting Yes/No → No decline; Yes briefing (`F2` 50 retraces) → mech menu (default 0) →
> Wasp `F5 01` → mission fail text → back. `0FDC:0629` body later landed M4.1 `e03ac64`
> (group 52); world map viewport landed M2.
> SDL loop now waits one vertical retrace (`plat_wait_retrace` 14 ms) per iteration
> (`1F3D:0006(1)`) and clears `g_fb` on prompt answer/quiz fail/BLD return.

**2026-12-24 M4.1 `0FDC:0629` mission engine + TRAINING routing landed (`e03ac64`, 52 OK):** new `mission.c/.h` `MissionHost` callbacks + `Mission` state/locals/display arrays, `mission_begin/step/grade/spawn/place_cursor`, `mission_roll_19f3/19dd`, `mission_training_route`, `mission_mech_template/140e`, embedded DS tables/text; `BldLink.mission` F5 case 0x01 yield/resume (old pins unchanged); loop host wiring `loop_mission_*` (`loop_mission_set_enabled`, `loop_mission_stage`, `loop_mission_step`, enabled by `loop_run`). Verified prologue file 0xB7E9, jump table `0FDC:086F` file 0xBA2F, `DS:1632/163A`, `DS:1642/164E`, `DS:165A` {0,1,3,5,10,14,20}, `DS:13E2` stride 4, `DS:140E`, ten texts, mech records 2965 file 0x2B280, C918=story[4]/C995=story[5]; RNG sequences exact (19F3 rejection/19DD, 0D49 draws/reserve, arg1 &7, arg3 &3+3, arg6 coin, grading args5-7 coin). TRAINING routing payload bytes 0xA87..: fail 0xAA4, pass 0xFE0, briefings 0x219, mech 0xA3F/0xA72 (Locust leaves state[2], Wasp=1, Chameleon=2), raid 0x171F, pass epilogue 0x1C66 state[0]++, fail 0x1C69; state[1]=D30D, pass clears state[3]/fail increments state[3]. Corrections: stat-write claims fixed (arg1 C61C; args>4 C61B/C61C += RNG&1 when signed <4; pass args2-7 iff C724[0]!=FF && 3992==0; D30C[3] fail count clamped 0..6 by 0D49); JSON opcode annotations shifted +2. Tests group 52 `selftest_mission` (52 OK data/no-data, 45 skips no-data); 51 prior groups/26 BLD pins unchanged; fresh pins 85A1485E/6508C370/2D44F422/7DF2D70B unchanged. Real SDL `--new-game --quiz-cracked`: 23L+90D Training Center → Yes → 8×Return quiz → arg0 mission; 74R+11D reached 0C78/C07C done=1 ticks127; 59L+45U back → graded MISSION DONE arg=0 ticks=201 pass=1; BLD resumed 0x1C6B; final frame SHA-256 identical clean build. HARNESS/OPEN: 183B:000A/48B7/16B2 host counters, 3992/32AE/398E/3772/0090 staged roles, blocking 0259 wait non-blocking, 0D1D alias, in-mission trigger suppressed, arg9 geometry/display aliasing, OOB guards, post-raid Citadel BLD, IVT/458C. Gates green. Docs combat-system/WIP/PLAN/README/AGENTS/wiki/memory synced.

**2026-12-24 M4.2b sound hooks landed (`54bbcbc`, 54 OK):** `audio_set_cue_cb`, `audio_set_enabled`/`audio_enabled` (`[015C]` initial 1/file 0x3A30C; options toggle `xor byte [015C],1` at 0800:3CE4), `audio_last_cue`; `BattleSoundCb`/`battle_set_sound_cb`; E4 0599→19BF guard `[015C]`→1000:7C52 (1FC5:0002), 0 RNG, bridge plays when sink installed and legacy/one-shot/scripted direct `audio_play_cue`; hit cue 4 (`1AE8:1A14`) wired. 19BF sites audited: 0800:4A7A=0C, E4=operand, 11B8:1739=0E, 135D=0F/10/11/0A, 1631:1A13=12, 1AE8=0D/03/05/06/0B/01/09-or-02/04/08/07. Other 19BF presentation sites (range cues/19FE/1C7A/1CA3/48B7(0,0)/11B8/135D/1631 UI) remain HARNESS/OPEN; leaf/PIT timing and runtime 5006 calibration HARNESS/OPEN. Correction: `1F3D:0287` remaps `'h'(0x68)→'H'(0x48)`; F10 extended is `0xFFBC`.

**2026-12-24 M3.1 natural encounters + spawner integration landed (`b74b749`, 59 OK):** `loop_encounter_gate`/`loop_encounter_roll` exact `0800:0287..02B5` (one unconditional `207F:0BC0` draw then `(RNG & (s16)D330)==0 && D310!=0 && D346==0`; `D335` decremented at 0800:0224 but untested; `D33D/w014A/b0057/D30C[0]` not gates). **`D310` correction:** it is `D30C[4]` invasion flag, only EXE writer mission grading `0FDC:0629` (`r2 0x8ABE`) when `[3772]` armed (`D311=1` if `C724!=FF`); pristine game has no random encounters until invasion; old "world-map active flag/writer 0FDC:1075" wrong. `LoopCombatSource` STAGED/NATURAL + `loop_set_combat_source`/`loop_combat_source`; `LoopNaturalResult`/`loop_natural_result`/`loop_arena_result`; `loop_stage_natural_bld`/`loop_natural_bld`; `loop_combat_arena`; `battle_setup_scan_28db`/`battle_marker_27c9`; CLI `--encounter MASK`. **28DB exact:** center slot `C620==8?4:(s8)C620` via 17BB+1314+1DF8, [5614/5616] step cursor, first active slot 12..23, budget 0x1E, origin (26,12), 1631:0006 with [458E/4590] advances, restore 2AA3; immediate loop-top match returns 0, only in-loop reach 1 (old "nonzero iff active extended unit" wrong). **183B:000A arg0:** saves 4024/4056→D390/D392 stride 0x1A, clears arrays, story 0..3 (3A26/2A), records 0..7 C620>=8 (3A16/1E), spawner arg0 only, 37FE=0x0F, active scan 12..23, 28DB replaces flag, 141A. **RNG:** natural pin seed 04 03 02 spawner 92 draws/6 rej/end DB D6 35/records 10/13/15/story7 WASP/active {15,18,21,23}; GAME5+captured battle map seed 04 03 02 91 draws/6 rej/B6 EB 1A/rec A4/story0/active A40000/28DB0 abort; seed 10 03 02 43 draws/3 rej/C0 40 50/rec04/story01/active 00041000/28DB1 → 3 rounds/3 shots/final B9 D9 6B credits 57→60 D335=0; arena HARNESS 0 spawner draws/21 rounds/271 shots/RNG B3 07 B1; traitor D330 0xFB→0x7F/C614[2] byte0=FF; real play 9 rounds/49 shots/RNG 27AD85 party wipe cursor 0C45/C019 preserved. Group 59 `selftest_encounter_spawn` 59 OK data/no-data; 58 prior groups/26 BLD pins/fresh pins unchanged. Real SDL: title→prompt Yes→O15→MAP1 startup 425 frames DONE; `--encounter 0x1F` natural encounter 9 rounds/49 shots→world cursor 0C45/C019; `--new-game --encounter 0x1F --frames N`; `--dump-fb FILE.ppm` 320×200 P6 192015 B. HARNESS/OPEN: 183B presentation replaced by AI executor; 28DB scroll/anim not modeled; arena 183B(arg1/2) HARNESS not auto-wired into mission scene setup (U-C12 arena setup/render OPEN); BldState 400C/403E/4072 absent / 409A 12/24 / 40A2 unknown / party wipe no death prompt / live MAP1 prob-0x0F abort (all revised/closed M3.2a `cd21f72`: prop-0x0F was `--world` origin cursor (0,2) dither tail; real cursor 576/576 passable; unified 24-slot views + 409A 24; 40A2 writers only/no reader; party wipe death prompt still OPEN). Gates green; docs/wiki/memory synced.

**2026-12-24 M3.2a combat integration closure landed (`cd21f72`, 60 OK):** `bld.h` unified record views `BLD_REC_X/Y/ACTIVE` (`400C=4004+8`, `403E=4036+8`, `4072=406A+8`), `pos_409a` 12→24, removed separate `pos_4072`/`arena_y_403e`; `bld.c` snapshot/`104E`/arena escape updated; `loop.c/.h` staging applies `183B:01F8/025E` position+active writes and mirrors 24-slot `409A/D55E/40A2` both ways; `world_overlay/world_anim/saveload/mission` unified views/24-slot 409A; `LoopNaturalResult` adds `saved_positions`, `forced_engaged`, `render_map`, `invasion_prompt`; group 60 `selftest_combat_integration`. **Live-world prop-0x0F root cause:** not staging — `--world` HARNESS origin cursor `(0,2)` makes `((x|y)>>8)==0` so `207F:104E` reads `0xB0B-0x11` dither tail (`0x0F`); real new-game cursor `0C45/C019` gives 576/576 passable and natural encounters place/run; dither ruled out. `207F:1314` over all 4096 MAP1 cursors gives identical 0x7AD windows for 64K vs 0x3000 battle copy. **24-slot identity:** `1CD3:283` `[5484]:400C=4004+8`; `183B` one segment for 4004/400C, 4036/403E, 406A/4072; `0800:0C06`/`11B8:11C6` agree. **183B args:** arg0 saves 4024/4056→D390/D392; arg≠0 skips save+spawner/28DB forcing engagement (047C); arg2 runs 1314/1DF8 map state (presentation HARNESS); [5474]:3772 pre-loop prompt latch. `40A2` writers `0DAB:1925/2230`, `0FDC:2086`, `11B8:1818`; no reader → OPEN. Group 60: 24-slot stage/mirror/twins, arena args 1/2 (forced_engaged/render_map/invasion_prompt, 0 spawner draws), NULL rng, data-backed live MAP1 natural encounter active 00A40000/91 spawner draws/6 rejects/12 rounds/39 shots/cursor 0C45/C019/world 1DE9 retained; 60 OK data/no-data; 59 prior/26 BLD pins/fresh pins unchanged. Real SDL :97 title→prompt Yes→O15→MAP1 (638 frames DONE); --encounter 0x1F live MAP1 active 00EF0000/193 draws/16 rejects/9 rounds/49 shots/party wipe/RNG 27AD85/cursor preserved; further encounters staged/returned no abort. OPEN M3.2b: 183B presentation, arena 0629(8) not auto-wired (scene_setup(2) counter, loop_combat_arena HARNESS), 3992 host 14C3, 40A2 consumer, 4014/4024 same-segment overlap, D55E live-capture staging, remaining U-C11, party wipe death prompt/restart. Gates green; docs/wiki/memory synced.

**2026-12-25 M3.2b combat engine residual closure landed (`0a531c5`, 61 OK):** `bld.h/.c` `BldState.ui_3992` ([547C]/[55F8]/[559E] shared word, in BldSnap), `BLD_POS_4024_X/Y`/`BLD_POS_4056_Y`, `bld_pos_4024_sync(st,to_4014)`, arena case 0x23 routes `0629(8)` through `BldLink.mission` when present (legacy `BLD_UI_0FDC_0629` otherwise). `loop.h/.c` `loop_mission_start(st,arg)`, arg8 synchronous, `scene_setup(2)` runs `loop_combat_arena(2,rng)`, `combat_arena_verdict` D32D, `setup_arg`/3992 staging. `battle.h/.c` `BattleState.setup_arg`, URBANMECH default room_story_src, ORDER_FLEE 3992 write. `story.h/.c` `story_marker_unpack`/`story_marker_anim_toggle`. **Arena chain:** 1CD3:1082 file 0x191B2 push8 lcall0FDC:0629; 0FDC:07F7=0D49(0x81,0)→183B:000A(2)→jmp0745; 0FDC:0894 forces [bp-10]=1 for arg8 so world inner loop never runs and epilogue 0D1D in same far call → synchronous. **D32D (183B:136D):** [014A]==0 no write; 3772!=0 elude; [bp-0C]!=0 no write ([bp-0C] set 183B:0D09 iff D32F!=0 && 406A[0]!=0 && 0x900<4004[0]<0xA07); else D32D=1 cleared if C724[0]==FF; ARENA.BLD F7 21 pays +500 or loss. **3992:** writers 183B:056B clear/183B:06D1 flee&&arg>0/1631:06EC attacker<0xC; readers 183B:07D0..0812, 0FDC:0C88 (mission args2-7 gate); loop mirrors 3992+credits. **4014/4024:** 4024=4014+0x10, 4056=4046+0x10; sites 0FDC:0D70, 183B:0067/141A, 0800:2517/31C8/6006…, 11B8:1725, 1CD3:2242/2267; synced arena boundary (0D49 read, 141A restore). **[569A]:0x65B resolved:** DS:0x569A file 0x3F84A=0x27E8 = DS:0x54F2/DS:0x2DF8 far ptrs; runtime 0x2965; 0x65B=0x2F0+7*0x7D=URBANMECH (EXE file 0x2B8DB FNV-1a32 0824F0ED). **Marker 0x7C:** 27C9 packs D497=(x|y)>>8/D4D7=x&0x7F/D517=y&0x7F; 2A93 unpacks; 2AF7/2B0C toggles bit0 when (id&0x7E)==0x7C → two-frame impact animation. **40A2 write-only:** whole-EXE `A2 40` scan exactly 4 hits all writer stores (0DAB:1925/2230, 0FDC:2086, 11B8:1818) → no consumer exists in shipped image. Group 61 `selftest_combat_residual`: 4024↔4014 sync/NULL, marker pack/unpack/toggle/ring wrap, URBANMECH identity+FNV, flee3992 arg2 vs arg0, full arena BLD run F5 23→0629(8)→combat→D32D→F7 21/E5 win/loss, credits, D390 alias save/restore, twin determinism; 61 OK data/no-data; 60 prior/26 BLD pins/fresh pins unchanged. Real SDL `--new-game` MAP1 rendered (`--dump-fb` P6 192015B); title→MUSIC_WAIT without keys (key-injection limitation); gdb -O0 natural encounter 183B arg0 spawn1/9 rounds/49 shots/193 draws/active 00EF0000/cursor preserved; ALSA non-fatal. Remain OPEN: D55E clip identity 1AE8:1623/1639 live capture, C620 band/writer unification, dummy-flag live writer, 16AB presentation/manual redraw, tail scratch-gate attribution, unbounded no-target/193B originals (C guards kept), AI f88978, movement/0006 parity/full 12-pass turn order, 183B presentation, party-wipe death prompt/restart, 32AE/3750/D346 live checks. Gates green; docs/wiki/memory synced.

**2026-12-25 M3.3a combat loop wiring + battle presentation bridge landed (`4964d7b`, 62 OK):** `loop.h/.c` adds `LoopBattleMessage` (`SETUP/ROUND/HIT/MISS/KILL/VICTORY/ELUDE/WIPE`), `LoopBattlePresentFn`/`loop_set_battle_present_cb`, `loop_battle_view_draw` + `LoopBattleViewAudit` (frames/units_drawn/last_fnv/panel_fnv/last_message/panel_unit/armor/structure/heat bar values) + `loop_battle_view_reset`, `loop_set_battle_shot_path` (HARNESS PPM capture), `loop_stage_combat_salvage_cb`/`swap_cb`, `loop_combat_death_pending`/`loop_combat_aftermath_reset`/`LoopCombatDeathAudit`/`loop_combat_death_restart`/`loop_set_death_prompt_cb`; `LoopCombatResult` salvage/loot-swap fields; `battle.h/.c` `BATTLE_MSG_*` + `BattleState.last_shot_msg`. **Victory order:** `04F9` salvage gate/body (`183B:117C..124C`) runs BEFORE wrap-up/scrap and the `1251` tail (`094B` cash → swap tail → `D335=0` → heal sum/`1431:000A(0)`); a salvage grant consumes the wreck marker so wrap-up scrap sees none. **Death/restart:** `[014A]` is the party-wipe finish; battle clears it on party death (`1631:1A9F/1AE8:1BD7/1CD3:139A`); natural/arena drivers clear `w014A`/`w014a` and latch the `0800:0496` prompt (staged HARNESS keeps old gate); `loop_run` runs the prompt after the synchronous BLD/combat stack returns, live Yes/No (default Yes), Yes → `0800:4DC7` + world render invalidation, No → `[0152]=1`. **M3.3a correction (M3.3c `23dd7e4`):** `0800:4DC7` DOES call `2DA8(4,1)` at `0800:4FF8` (8 draws/map staging) and `051B` at `0800:5094` (unit projection); full restart = pre-vector + 8 inline draws + 2DA8 8 draws/map state + 051B (the M3.3a "no 2DA8/no map re-stage" claim was wrong). **Presentation:** battle map + units `(rel & 0x7F) << 3` (`051B`/`2A93` formula) with `0E4B` windows, M3.3a panel bars (half armor 6, full 14, heat `0x1E`→14, `0x0F`→7, empty structure 0) were audit-only HARNESS, not the real HUD; `PARTY WIPED` was a HARNESS string absent from `UNBTECH.exe`; M3.3a pins `0x1200A640`/`0x04B9A7F9` were refreshed by M3.3b to `0x19FE7E9E`/`0x55A6723B`; exact HUD landed M3.3b below. New group 62 `selftest_combat_presentation`: view draw/units/bars/twins/perturb/NULL/C620 fallback/shot message; sink order `SETUP→ROUND n→outcome` + no-side-effect twins; death prompt Yes/No/Jason/Rex/`[01A8]` gate/closed/NULL default Yes/pending; salvage order gate 0xF/2 draws/marker consumed/No 0 draws/scrap-before-loot/credits/15E6 swap tail; data MAP1 battle frame; **62 OK** data/no-data; 61 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` unchanged. Real SDL: `--frames 120` title→INFOCOM; `--new-game --frames 120 --dump-fb` MAP1; `--encounter 0x1F` natural encounter presented map+units+panel+messages, party wipe at frame 37; `--death-answer no` exits, `--death-answer yes` restarts 200 frames back on world map (MAP1 `4DC7` cursor); deterministic reruns. HARNESS/OPEN at M3.3a (status after M3.3b): exact HUD/text/engage/fire stream/marker/path API closed M3.3b; still OPEN: interactive player turns/orders, per-class sprite-id composition beyond stream+base, beam/missile steppers, movement-path visuals, ammo/heat text, LoS display, combat ANM clips, `24F0/2556` outcome enum, room/dummy FX, arena death prompt while BLD active, weapon-swap menu geometry/`C6EB`, `183B:0660` raw RNG draw + invasion-edge. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live shots 141/141, fixture/bld_tools, diff-check).

**2026-12-25 M3.3b combat presentation HUD/effects landed (`771aa10`, 63 OK):** exact combat HUD windows from pinned 1E56 descriptor table (EXE `0x2B9B0`): window 4 = char (1,1) 11×11 → 88×88 px at `(8,8)..(95,95)`, window 3 = char (1,13) 11×11 → 88×88 at `(8,104)..(95,191)`, confirmed vs real capture `live-capture2/battle_menu.png` (two stacked boxes; top "Jason's / CHAMELEON", bottom command menu). `183B:000A` fills window 4 with force text then window 3 with engage prompt; `183B:14C3` fills window 4 via `0DAB:18E8` and window 3 with command menu. `loop_battle_view_draw` now draws exact windows through existing text-window engine (clear + `1E56:03F5` + frame), exact 10/8-item menu with `0B5E` XOR bar (record 3 colour `0x0E`), shot/crit messages, fire-FX sprite from exact stream; audit adds `hud_fnv`, window rects, `hud_windows`, `hud_menu_items` (10 for party mech slots 0..3 else 8), `hud_menu_sel`, `fx_sprite`; bars remain audit-only (not drawn; M3.3a HARNESS bars). New `battle.h/.c` APIs: `battle_setup_force_text` (`"Attacking force:\r"` + `"<n> 'Mech[s] and\r"` only n>0 with `0800:2A69`/DS:0x51B `s` + `"<m> human[s]."` with `0800:2A7E`/DS:0x51D `.`), `battle_setup_text` (`BATTLE_TEXT_ENGAGE/EVADE_FAIL/UNEASY/PRESS_KEY/ELUDED/NO_ESCAPE/ENGAGED` = DS 0x3428/0x343A/0x3452/0x050D/0x3936/0x3497/0x34B8), `battle_setup_engage` (exact `183B:048A..04BE`; Yes 0 draws; No exactly 1 raw draw, `(draw&3)!=0` evaded else fight + did-not-evade; independent ref draws `0x88`/`0x7E`), `battle_shot_text`/`battle_critical_text` (`"\rMissed!"`, `"\r\x06\rHit "`, `"\rKilled him!"`, `"\rCritical!"`; crit shown while `0x4586` set), `battle_weapon_name` (DS:0x2ED8 33×0x11 incl `"Kick      "`), `battle_armor_type_name/max/hud_armor_text` (DS:0x4DDB/0x4E8A, `"Ruined"` DS:0x1257), `battle_hud_party_text` (`pilot+"'s\r"+mech`, DS:0x121E); effects `battle_fire_stream` (DS:0x41D8 `7C 7D 7C FF`, re-arm `1F6[0x18]` at `1000:5FBB`), `battle_unit_blit_id` (stream + `0x68` acting `5E8F` / `0xFA` target `601E`), `battle_walk_draw_pass` (`TEST [bp-4],3` Tandy-only `w4FBA==1`; EGA every pass), `battle_marker_frame` (`(id&0x7E)==0x7C` XOR bit0 — only 0x7C/0x7D toggle), `battle_path_glyph`/`_run`/`_marker_width` (DS:0x3B06; `183B:1774` width 3 slots 0-3/12-15 else 1). No engine RNG/state changed (`battle_setup_engage` is library-only, not wired into `loop_run`); screen pins refreshed `S62_PANEL_FNV 0x1200A640 → 0x19FE7E9E`, `S62_REAL_FNV 0x04B9A7F9 → 0x55A6723B`; group 63 uses `S63_PANEL_FNV 0x19FE7E9E`, `S63_REAL_FNV 0x55A6723B`; fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B`, all 62 prior groups and 26 BLD replay pins unchanged. New group 63 `selftest_combat_hud`: 63 OK data/no-data. Real SDL: exact windows + command menu + `Killed him!` in window 4, party wipe frame 37, `--death-answer no` exits/`yes` restarts world map (`Jason`, `C-Bills: 20`), two reruns byte-identical. HARNESS/OPEN: background outside windows/frame shape id0/menu default selection/pilot-mech name source/force count mapping/FX art+placement/path glyph screen placement/walk stream runtime; interactive turns, ammo/heat text, LoS, ANM clips, `24F0/2556` enum, room dummy FX, arena death prompt, swap menu/`C6EB`, `183B:0660` raw RNG draw + invasion-edge OPEN. Gates green. **Corrections:** `PARTY WIPED` not in `UNBTECH.exe` (M3.3a HARNESS label); 0x7E/0x7F do not toggle under `(id&0x7E)==0x7C`; walk 4th-pass gate Tandy-only (`w4FBA==1`).

**2026-12-25 M3.3c full 0800:4DC7 restart correction landed (`23dd7e4`, 64 OK):** verified in `reko/segments/UNBTECH_0800.asm`/`.c`: `fn0800_4DC7` spans `0800:4DC7..5135`, calls **`2DA8(4,1)` at `0800:4FF8`** (8 raw NPC stock draws + map state: `[0150]=0x55`, `D346=0`, block-grid ramp, names/tables) and **`051B` at `0800:5094`** (unit projection), then flags 5094. M3.3a's "does not call `2DA8(4,1)`/no map re-stage" was false; caught by the free bulk-evidence A/B test (Muse Ember flagged the doc-vs-Reko contradiction; Nemotron repeated the stale doc claim). `loop_restart_new_game` kept as pre-2DA8 helper; new `loop_restart_new_game_full(gs,bs)` runs pre-vector + 2DA8 tail + 051B via `loop_new_game_map` against loaded map/runtime (missing map/NULL bs guard); `loop_death_prompt` Yes uses full; `loop_world_runtime()` returns mutable pointer. Startup `loop_new_game_state` exact 273-draw pin preserved (no double 2DA8). New group 64 `selftest_restart_4dc7`: NULL guard, missing-map pre-only/twin, MAP1 full restart 16 restart draws (state `2A D1 C0` after pre, `54 C0 A8` after 2DA8), w0150/D346, block-grid base 0x664/len64, pos_rec/pos_save/pos_397c/pos_40aa from independent draws/tail, 051B unit0 at 4004/4036/406A, twins, startup 273 pins, death prompt Yes staged 2DA8 rows/block grid; 64 OK data/no-data; 63 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` and HUD pins `0x19FE7E9E`/`0x55A6723B` unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL (Xvfb): `--new-game --encounter 0x1F --death-answer yes --frames 200` returns MAP1 world C45/C019; `--death-answer no` exits frame37. Pipeline note: free `flint-v1.1-free` built/committed the fix then hit free usage limit; general default moved to `opencode/deepseek-v4.1-flash-free`.

**2026-12-25 M5.3a SPACE action menu + Save/Load menus landed (`b467e49`, 65 OK):** `loop.h/.c` exact incremental `0800:2C50` action menu + `0800:32B3` Load menu + `0800:35D3` Save menu/messages in `loop_dispatch_key`/live loop. New loop APIs `loop_menu_reset`, `loop_menu_active`, `loop_menu_kind`, `loop_menu_audit`, `loop_menu_window`, `loop_menu_state`, `loop_menu_open_action`; `LoopMenuKind`, `LoopMenuMessage`, `LoopMenuAudit`. Menu suspends encounter/timer loop and blocks `phase_render` from overwriting; close repaints world+panel via `loop_world_paint_full` (or clears no map); successful Load replays `saveload_apply` and refreshes live cursor/unit/render/panel. `saveload.c/.h` adds `saveload_load_slot_status` (`OK/NO_FILE/NO_INFOCOM/BAD_SAVE`, existing `saveload_load_slot` preserved), `saveload_set_load_override` (test-only), `saveload_set_save_override`, `saveload_save_slot_path`, `saveload_save_slot`; `world.c/.h` adds `world_write_file` (HARNESS under --workdir/CWD); `--dump-fb` also saves final frame after loop_run exits. **Exact ASM:** `2C50` mutates window-1 top/height not x/w: fresh `(14,13,25×7)`, party `(14,12,25×8)`; menu 1 rows 7/8 `yoff=0,width=25,colour=0x0E`; draws frame id 1; chunks DS:051F/0543/055B/0592; cursor fresh (17,6)/party (17,7); party gate any story slot 0..3 byte0!=FF, Allocate row2 (Load 4/5, Save 5/6, Show 6/7). `32B3` Load: window3 `(1,13,11×11)` at (8,104) 88×88, no frame, DS:05C7, menu 0x28 file 0x2BCC0 `yoff=1,width=11,rows=7,colour=0x0E`, cursor (6,7), bar x8..95 y=(13+1+sel)*8, Cancel row6, slot rows DS:0158='1'..'6' (DS:0154 `Game0`→Game1..6); missing GameN clears win3 + DS:640+GameN+DS:658 `06 0F` + key wait; invalid version DS:601 + key wait (original 34D3 fixups; C keeps pre-load state — U-SAVE-4 boundary); missing INFOCOM original 2913 retry loop HARNESS keeps menu open. `35D3` Save: gate `D34E == state[0x42]` before menu; refusal window7 `(14,10,25×5)` clear+frame0+DS:6D2+1F3D:086A 50-retrace/drain+key wait; normal window3 clear+DS:0673, menu 0x28, no frame, cursor (6,7), Cancel row6 no key wait; no overwrite confirmation; original opens INFOCOM then existing GameN write-only without truncation (new AH=3Ch), writes version 0x0C + 0xF44 body + cursor X/Y (2+2) with per-write checks; success no message/key wait/tail repaint; failure clear win3, window fg4 (2 adapter0), DS:6AD `06 0F` + key wait+tail. Persistent shared menu selection across reopen is faithful `0B5E` +8 (after Load Five next Save opens row4); `loop_menu_reset` resets tests. New group 65 `selftest_save_load_menus` 65 OK data/no-data: fresh/party rows all slots, exact text rows/cursors/menu records/frame ids/bar pixels, all action-row mappings, Load/Save geometry/cancel/wrap/ESC ignored, missing/invalid load UI, missing-INFOCOM HARNESS, Save failure + map-room refusal, temp write/reload/capture identity, real GAME5 menu load (57cr, holdings {0,13326,0}, cursor 0x0215/0xC035, CHAMELEON, flags/UI, RNG preserved), twins, unknown-byte preservation, guards/reset; 64 prior/26 BLD/fresh/HUD pins unchanged. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE exact 7 rows; Load Five GAME5→world 57cr Jason/Rex/Russ cursor; Save temp GAME3 3913 B differs GAME5 one byte (offset 3344 D323 0x58→0x44 live tick) proving unknown-byte preservation; tracked saves untouched. HARNESS/OPEN: non-Load/Save action rows close-clean stubs `action_unsupported` (3BD0/4D57/378D/1431:000A(0)/3D40); refusal delay/key drain collapsed; invalid save leaves pre-load state unchanged (U-SAVE-4); 1631:032F(0)/28CC(1) tail disk/flush side-effects HARNESS; existing-file truncation differs on longer files (`fopen wb` vs write-only no truncation); no overwrite confirm; MAP1 assumption/other-map saves and D346!=0 135D:0004 redraw OPEN.

**2026-12-25 M5.3b settings menu + Heal Characters wiring landed (`a8111a3`, 66 OK):** `loop.h/.c` adds `LOOP_MENU_SETTINGS`, `LOOP_MENU_SETTINGS_MOVE`, `LOOP_MENU_SETTINGS_SPEED`, `LOOP_MENU_SETTINGS_OUTTAKE`, `LOOP_MENU_QUIT`, `LOOP_MENU_HEAL`; `LoopSettingsKind`, `LoopHealResult`, audit fields/counters, `loop_menu_yesno_state`, `loop_settings_kind/speed_value/outtake_value/sound_value/outtake_mask`. Exact settings `0800:3BD0`: uses current window1 from `2C50` (no `0281`/`0004`), fresh (14,13,25×7)/party (14,12,25×8), clear+03F5; main DS:896 + DS:8C9 "ff"/DS:8CC "n" + DS:8CE, menu 0x21 yoff0 width25 rows6 col0x0E, cursor end (6,5); movement DS:8F9, menu 0x27 yoff1 rows3 selection [015A]-1 (extra `--` when 4), restored yoff0 cursor (10,3), results 0/1/2→[015A] 1/2/4, D34E state[0x42] forces1; speed DS:92F, menu 0x22 yoff0 width25 rows6 col0x0E cursor (8,5), [015E] result0..5 boot default2, calls 4CAC(1); outtake DS:95D, menu 0x26 yoff1 width25 rows3 col0x0E cursor (12,3), stores [015A]/[015E]/D35B, calls 4CAC(1); quit DS:993 then DS:9CF same cursor, wrapped rows13–17 incl Yes No, 1A13(0) default No, Y/y/Left=Yes, N/n/Right=No, Enter/Space confirm, ESC/other redraw, writes [0152]=1/0. Outtake correction: D35B = BldState.state[0x4F] inside 256-byte state block (`SAVEGAME_DS_OUTTAKE=0xD35B`, body 0xD47/file 0xD48); 0800:33FE copies to menu0x26 record+8 [53E6]:02F8; DS:AC4 masks 0x0003/0x000F/0x003F; 0800:48B7 takes outtake path when `(raw_draw & mask)==0`. Heal: 0800:2D72 pushes0 → 1431:000A → 2D9F 1F3D:06C3 border repaint; same free helper as BLD case0x18, no 1FDF. New public `bld_hospital_free(BldState*)` wraps exact helper (D335 cooldown/doctor C61E/nested 0x17/1D6 dice only RNG/C623 clamp/D335=0x3F); `BLD_STATE_35B=0x4F`; 4CAC(1) via loop_world_panel_draw(...,1); 4CAC(0) via heal event sink. New group 66 `selftest_action_settings_heal` 66 OK data/no-data: routing, exact settings strings/window/cursors/menu records/wrap/ESC, all options/submenus/values, movement live MAP1 repeat, speed 4CAC(1), sound XOR both ways/audio guard, outtake D35B/masks/save-body, quit default/Yes/No/w0152, heal nobody/cooldown/wounded/doctor/rejection/treat2/mult/cap/RNG end/D335/twins; 65 prior/26 BLD/fresh/HUD pins & BLD case0x18 pins unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: settings exact 6-row menu, dynamic sound On/Off, movement One/Two/Four, speed Fastest..Keypress, outtake Show/Very Frequently/Frequently/Infrequently, quit wrapped Yes/No default No (Yes exits w0152 at frame139/400); heal fresh/GAME5 Nobody is wounded window7 with action-menu frame; wounded temp GAME5 shows Russ Hospital Surgery/Field Surgery Kit/`Jason healing.`/`Press a key.`. HARNESS/OPEN: combat speed [015E] stored/audited, actual `0xC*[015E]` retrace/keywait delays not wired into combat presentation; outtake mask/helper exposed but full EA/48B7 presentation path not newly wired; heal 50-retrace counted/keywait any-key, D335/4CAC(0) execute before UI dismiss (original keywait precedes; final state exact, timing collapsed); 4CAC window select-back not reflected in menu accessor for heal (panel pixels drawn); Allocate 4D57/Inspect 378D/Overhead 3D40 remain `action_unsupported` stubs.

**2026-12-25 M5.3c Allocate + Inspect Character action rows landed (`4a01e8d`, 67 OK):** `loop.h/.c` wires Allocate (`4D57`) and Inspect Character (`378D`); Show Overhead Map (`3D40`) remained `action_unsupported` at M5.3c (wired M5.3d below). New menu kinds `LOOP_MENU_INSPECT_PROMPT/MECH/CHAR/CHAR_DETAIL/MECH_DETAIL`, `LoopMenuMessage::LOOP_MENU_MSG_ALLOCATE_DANGER`, audit fields/counters, accessors `loop_menu_inspect_detail/character`, `loop_world_block_codes[_set]`. `bld.h/.c` adds `BldState.heat[8]` runtime-only ([5458]:slot+0x6E, not save body), public `bld_assign_1467_0002(BldState*,u16)`, `bld_party_menu_candidates()`. **4D57:** gate exactly 9 bytes `ES:[0x7A4..0x7AC]&0x80` with `ES=[53C8]`=1DE9 render segment (Reko ~0x079A is display of cmp 9h; no 0x79A range; live GAME5 table at `live-capture4/ev028_03AB_map.bin` offset 0x7A4=`9d 9e 9f 3e 3c 26 3f 39 27` bit7 set => refusal). Pass tail `1467:0002(0)` -> `4CAC(1)` -> `0388` clear window4. Fail `1CD3:17C6` window7 clear/frame0 + `DS:0xACE` `It would be dangerous to dismount so close to a populated area.` + `1F3D:086A` delay + `1F3D:0259` key wait. **378D:** window6 (14,1,25×23) clear/frame0, prompt `DS:0x6FF` rows1–3 Yes/No row4; labels `DS:0x772/0x7A3` green 0A (CGA1), 2867 fields 0F; pilot/health line (0,4) overwrites Health: to `<pilot><health phrase>`; armor paragraph row8 `4DDB[type]-C622`; traitor tell `D333 && D331==slot` `DS:0x7FF` at (0,8) fg0E sets `[53EC]:374A=1` and skips armor; toggles MedKit (8,21)=D450, Mapper (20,21)=D33D(state[0x31]), Field Surgery Kit (19,22)=D451; mech roster 1CD3:0D rows D31A+1, extra row reads list[sel] zero -> slot0. **0DAB:1AFE detail:** header DS:127E, name/tons 0E, pilot 02, rider 03/Unknown/None, 3 skill bars, armament bar C74A+count(==0x22), armament rows weapon name index v-1 + loc bands LA..H + dim08 bit7, actuators low nibble legs/high arms vs +0x69/+0x6A, 11 armor/aux bars DS:131C/1332/1306, heat clamp0..30; 378D zeroes selected story slot heat before detail; BTSTATS.CMP load-once background via render_icn_load+scene_unpack; world_render_reset zeros block codes; panel/world repaint preserved. Group 67 `selftest_action_allocate_inspect`: accessors/guards, Allocate live-table/single-byte fail/pass mapping/4CAC/0388/refusal window7/keywait/state-RNG untouched; Inspect fresh char screen, armor uninjured/lost/partial, traitor tell+374A=1, flags, roster No/extra row/slot selection, party Yes path, mech roster, 1AFE detail fields/armament/actuators/armor/heat, no-bg font render, twins, invalid guard, GAME5 block codes/CHAMELEON/Jason/Russ slot2; 67 OK data/no-data; 66 prior/26 BLD/fresh pairs `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B` & BLD case0x18/M5.3a/b checks green. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE Inspect Character window6/character screen (Jason/Weapon Cudgel/Armor None/health/Skills/MedKit No Mapper No/Field Surgery Kit No); startup GAME5 party prompt/roster/detail with BTSTATS background (Jason/Inferno/Flak Suit, CHAMELEON/COMMANDO detail, actuators OK); Allocate live pass and refusal message staged via gdb (C real-play load does not refresh 1DE9 0x7A4 table yet); tracked saves untouched. HARNESS/OPEN: 1467:0002 interactive assignment loop remains delegated `BLD_UI_1467_0002`; 1AFE 16-pass palette cycling (`1F3D:0525`/`134C`/`1360`) + heat-bar blink timer OPEN; 086A delays counted; out-of-range signed story/unit/roster indices and arg>=12 detail fields guarded; real-play load needs 1DE9 0x7A4 refresh before SPACE (OPEN); Show Overhead Map 3D40 remains stub (M5.3d).

**2026-12-25 M5.3d Show Overhead Map action row + visibility mapping landed (`d92a227`, 68 OK):** `bld.h/.c` adds `BldState.visibility[2048]` (`BLD_VISIBILITY_BYTES`) mapped from/to save body visibility block (no longer opaque; `saveload.c` round-trips GAME5 fog bytes) and `bld_invoke_0800_2da8()` exit 3×3 refresh wrapper. `loop.h/.c` adds `LOOP_MENU_OVERHEAD`, `LoopMenuAudit.overhead_*`, `loop_visibility_reveal()`, full `3D40` cursor save/restore/arrows/SPACE/forced exit and deterministic `3FAE` screen. **Verified decode corrections:** center cell builds/loads `MAP<cellByte>.MTP` (`3B68/3BB6/3B22`, `28CC(1)`, conditional `28CC(2)`), not a text label; `<0x90` tile branch is TINYLAND source `[53FC:4588]+tile*0x20` seg `[53FC:458A]`, `>=0x90` is MAP chunk via `45C2/1F51` (old docs reversed); `1F04` row stride `0x28`; `0971` clears DX before direction-bit assembly; forced non-SPACE exit when `D346!=0 || D310==0`; GAME5 cursor `0x0215/0xC035`. Exit: 3×3 `2DA8` cells only when `D346==0`, queue clear, `1DA8`, `1314/18EF/051B/06C3/4CAC(1)/0388/014C=0` + world repaint. Group 68 `selftest_action_overhead_map` 68 OK data/no-data: row fresh/party, 014C set/clear, cursor save/restore/arrow clamps/SPACE/forced exit/key ignore, 3FAE geometry/tables/labels/hint branches, center cell descriptor/MAP load, 24×40 fog pass, cursor formula/blink/RNG exact, screen FNV, exit 3×3 2DA8/1DA8 + D346 gate, twins/guards, GAME5 data; all 67 prior/26 BLD pins/fresh `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B`/action-menu checks green. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: fresh Show Overhead Map hidden-map/cursor/hint `Press any key to return to game.`, Right/forced exit pixel-identical world; GAME5 map/cursor/hint `Arrows to move, space to exit.`, arrows change overhead view, SPACE exit 0-pixel-diff world/panel; tracked saves untouched. HARNESS/OPEN: timed blink redraws collapsed (one raw `207F:0BC0` draw per 3FAE render iff cursor on-screen); `135D:0327` table swap/`D178&=0x7F` counted no-ops; DOS drive-select `28CC/207F:014C` + missing-`MAPn.MTP` retry HARNESS; TINYLAND cells beyond loaded range/palette-cycle timing/live capture frames OPEN; visibility now mapped (D118/D138 open); all SPACE action rows now wired.

**2026-12-26 M4.4b1 full `0800:2DA8` refresh + block-grid/codes landed (`743530c`, 69 OK):** `bld.h/.c` adds `Bld2da8Host` (`read_mtp`, `icn_load`, `grid_ramp`, `drive_select`), `BldLink.host_2da8/host_2da8_ctx`, `BldState.alt_x_table[16]`/`alt_y_table[16]`, map2da8_*/drive_select_*/icn_*/d1_2da8 audit fields, public `bld_invoke_0800_2da8_host`/`bld_invoke_0800_4621`; full `fn0800_2DA8` body (MAP filename, 28CC sequence, n==0x0B DESTRUCT/latch, `0800:4621` restore, MTP reads/tables, DS:170 cell ramp host call, `[014C]` gate, signed args, headless missing/truncated MTP break). `loop.c/.h` parallel exact 1DE9 model (0x3000): `loop_world_exact_prepare/reset/segment_mut`, `loop_world_invoke_2da8`, `loop_world_refresh_after_load`; host callbacks for MTP read/DESTRUCT+BTTLTECH ICN/DS:170 ramp/drive-select; `loop_world_block_codes` exact 1DE9:7A4..7AC; 32B3 3×3 refresh in `menu_after_load`; 3D40 exit exact refresh; 4DC7/new-game build exact model without extra draws; startup_load_slot_cb promotes dither + refresh after real GAME5 load. **Corrections:** args `[bp+6]`=cell index `DS:0x170[arg6]` (world4; 3×3 grid 3*row+col), `[bp+8]`=signed map-number word; filename signed decimal `MAP<decimal>.MTP` (0x80→MAP-128.MTP); MTP read NOT skipped for n=1/0xB/≥0xE (old docs wrong); only trailing `28CC(2)` conditional on n==1||n==0x0B||signed n≥0x0E; `0800:28CC` = DOS drive-select INT21h AH=0Eh, not sound (map7 2,1; map1/0xB/0x0E 2,1,2; restore adds 2,2,1,...). MTP offsets: 5 header; 0x80 NPC names; 0x100 building names; 4×0x20 X/Y/altX/altY; 0x10 slot map; 0x08 tail8; 0x1000 raw tiles at +0x21D; ramp 0x90++ DS:170[cell] at `(header[2]<<3)+header[1]`, rows=height>>3, cols=width>>3, stride8. Static caller cell table 2965:0030/EXE 0x2B2B0 sparse 256B nonzero 0x28,4B,62,66,7D,8A,A6,B9,C2,CC,D5. GAME5 MAP5.MTP 32×32 0x400 tiles: cursor 0x0215/0xC035 exact codes `98 99 9a 9c 9d 9e 3e 3e 3c` (cells/prop 576/576 vs tracked json, shadow centre 64/64, B0B intact); captured ev028 codes `9d 9e 9f 3e 3c 26 3f 39 27` = cursor 0x0220/0xC041 (block 2,4), not save cursor; reproduced. Exact 4DC7 order 104E(0xCC)→2DA8(4,1) ramp→1DA8/1886→1314 gives fresh MAP1 codes `93 94 95 9b 9c 9d a3 a4 a5`; pinned legacy paint uses inverted staging so prior fresh pins unchanged. Group 69 `selftest_bld_2da8_full` 69 OK data/no-data; all 68 prior/26 BLD/fresh/HUD/save/action pins unchanged; gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL+Xvfb+xdotool temp workdir: fresh SPACE/overhead/exit/inspect; GAME5 load menu/startup → 8 rows 57cr; Allocate natural refusal without gdb/setter; Inspect prompt/roster/detail; GAME5 overhead; tracked saves untouched. HARNESS/OPEN: 32B3 load refresh runs full 2DA8 on mirror so M5.3a save/RNG pins preserved (ledger 8 draws; original would advance shared RNG/rewrite D390 rows); legacy paint/pins retain inverted 104E/ramp staging; GAME5 s_world_map paint still stages MAP1 not MAP5; 207F:00D1 EGA path counted only; 0800:2913 missing-file UI/retry headless break; non-EGA graphics paths OPEN.
