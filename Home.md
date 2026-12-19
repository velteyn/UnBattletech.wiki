# UnBattletech — BattleTech: The Crescent Hawk's Inception RE Project

## Overview

Reverse engineering of **BattleTech: The Crescent Hawk's Inception** (1988, Infocom; engine by Westwood Associates), plus an active **C99 recreation** (`btech-c/`, differential-gated) and a **frozen** Godot 4 / C# prototype (`BattleTechCHI/`).

> **Honesty first.** The **RE record** (formats, story text, memory map) is broad, but several areas
> remain *inferred* or *open* (combat internals, viewport model, some story semantics, sound). The
> **Godot prototype** reads original data files but *re-implements* engine logic and has **never been
> validated end-to-end**; it is frozen until the C99 loop is green. See the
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
- **[btech-c/README.md](https://github.com/velteyn/UnBattletech/blob/main/btech-c/README.md)** — active C99 recreation: rings, gates, open items
- **[rebuild/roadmap.md](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md)** — Godot rebuild roadmap (frozen historical track)
- **[Engine Recovery Plan](Engine-Recovery-Plan)** — engine-first strategy for the shared Westwood engine
- **[Main Loop](Main-Loop)** — the `fn0800_0000` integration point: phases, gates, live behavior
- **[Combat/movement function map](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/segments-19ef-1000.md)** — runtime segments `0x1000`/`0x19EF` (recovered Spice86 codegen, 254 functions)
- **[Open Questions](Open-Questions)** — unresolved findings (the ES-vs-DS game-state segment issue is **resolved**: `0x2A0F` = game state)
- **[Work In Progress](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md)** — living list of open gaps + next actions (update each session)
- **[Secrets & Easter Eggs](Secrets-and-Easter-Eggs)** — in-game secrets/gags + the authors' own bench (`$VERIFY.EXE` decode & first run, `DEMOFILE`, startup selectors)
- **[Sources & evidence policy](https://github.com/velteyn/UnBattletech/blob/main/docs/SOURCES.md)** — what each source (binary, manual, walkthroughs, personal playtesting, sibling games) is authoritative for

> **Docs are canonical per topic** (`docs/INDEX.md`). A 2026-09-28 pass moved mis-placed behaviour to
> its canonical doc (combat setup out of **world-map**; engine viewport/input out of **story-system**;
> inventory out of **combat-system**). In particular, **`docs/formats/memory-map.md` is addresses-only**
> now. Behaviour lives in the topic docs, not the memory map.

## RE Status

Legend: 🟢 solid/verified · 🟡 partial/inferred · 🔴 open/absent

| System | Status |
|--------|--------|
| BLD format, cipher decoder, story text | 🟢 raw 2-byte length prefix + encrypted payload from raw offset 2 (corrected 2026-12-18; no plaintext header); C `bld_load_raw` stages payload at `BLD_BASE=0xA0` / decrypts loaded offset 0xA0, 26 pins regenerated; JSON/coverage/story tools fixed payload offset 0/literal ASCII, 26/26 byte-identical round-trip (`verify_bld_tools.py`), STORY_TEXT regenerated clean |
| BLD opcode interpreter (28 slots `0xE4–0xFF`) | 🟡 operand/control flow corrected (`ED` signed 8-slot unit check + staging; `F9` no table scan/clamp, C explicit bounds only; `F3` table word `base+ip+2+state*2`; no implicit OOB slack); C99 Ring 4 `bld_run` + resumable `bld_run_yield`/`bld_resume` with `phase_bld` harness staging + text-window library `1E56:0281/0388/03F5/07CB` + BARRACKS yield selftest; render event bridge landed (`f6810ec`: BldEvent/BldEventSink + embedded static 0x2B9B0 TextWindowTable + loop select/clear/cursor/03F5, BARRACKS opening in id6 before F9 input); interactive menu/YesNo input bridge landed (`198262e`: 0B5E highlight/0D1D + 0800:1A13 prompt/text_03f5_len, staged keys/pause APIs, BARRACKS Down->Enter target 0x0094); FA 9-patch frames implemented (`7e412fc`, BTBORDER cell page corrected 22F8 RLE FNV 0x06efbe26); F5 dispatch slice A landed (`78bb47b`: BldDispatchCb/BLD_YIELD_DISPATCH/BldRoomState, pure-state `1CD3:0004` cases 0E/10/11/16/19/1A/1C/1D/1F/25/2F, post-FF outer 0x0E once); F2 50-frame/key-drain + FB key semantics + opt-in shared RNG `BldLink`/new-game seed `25 13 90` implemented (`a4b4f57`); F5 dispatch slice B text/display cases 02/04/0A/24/26 + PRINT/WINDOW_FG/DRAW_TEXT events, `font_draw_00d5`, signed 207F:3BB6/3BD2 formatters implemented (`df69133`); slice C state/UI cases 03/0F/15/17/1B/2A/2B/2E + 12/13/14/27/28/2C `BLD_EV_UI` requests implemented (`9fdb216`); slice D1 shop/training cases 05/06/09/0B/0D + verified strings/menu_sel/text cursor staging + UI 0FDC:13DE/15E6 implemented (`4eba3c9`); slice D2 stock trading 07/08 + armour repair 20 (number_cb/yesno_cb/draw_col, 35 appended string sources, holdings state[0x68+4i], nested 0x0A) implemented (`32fb18a`); room push/pop 21/22 (`0FDC:1C9B/1A26` story/unit swap + LOCUST template file 0x2B570 + 1467:0B98 party menu model, BldRoomState story_backup/saved/unit_backup/cur_story/room_active) implemented (`a6cb2f2`); hospital 18 + 1431:000A (fees DS:4F6E signed, 25cr fail quirk, doctor max C61E, 2601 dice + 1D6 rejection RNG, C623 cap, D335 cooldown, BLD_UI_0800_4CAC) implemented (`b5ddf57`); heavy cases 01 enter-building + 29 equip/HP clamp + public bld_room_restore (0FDC:1B41) implemented (`6a18183`); heavy2 0C building-talk/activity/bump flow (map4602/npc_name/bldg_name/menu14_rows staging, 8 bump+16 activity strings, one conditional RNG), 1E UI request BLD_UI_11B8_104E (body OPEN), 2D w4fbc 0->1 + BLD_UI_1CD3_2D implemented (`d9b48da`); arena case 0x23 (prefix + D32F normal/escape split + story matrix + 0FDC:1B41/UI delegation, 48B7/137F single raw RNGs) implemented (`8da6daf`) — all 47 1CD3:0004 cases 0x01..0x2F now have implemented bodies; BLD runtime F1 (`c5e6c77`: `loop_bld_state_mut`, `loop_bld_set_number_cb`, synchronous nested menu/yesno key-queue callbacks, `w4FBC` mirror, scripted FB skip) + real WEAPON.BLD replay pinned (Enter/Enter, 25 OK groups; WAIT=0 because menu 0x0F target 0x16D5 is EXIT); F2 (`7c51815`: length-bounded `text_03f5_len` PRINT bridge, menu17 row sync + `menu_sel` writeback, `loop_bld_feed_event`, real THEATER/ENDMECH/ARMOR/COMSTAR/FROB pins, WEAPON legacy pin unchanged); F3a (`fc5e45a`) fixed BLD snapshot UB/false-HALT with exact-size extended `BldSnap`, host-answer HALT bypass, fresh-stage interactive OFF, `LoopBldEventHook` observer, `loop_bld_post_ff_result`, phase-gate/wait comments; F3b (`c0e1faa`) added `world.c/.h` MTP parser (verified offsets; blocks 0/1 live X/Y, 2/3 alt), 26-name BLD table EXE 0x3F072, building trigger Y exact X±1 + D55C latch, slot resolver, `loop_enter_bld_slot/name`, CLI `--bld`/`--map --enter`, TRAINING pin (text FNV ec9bc5ab, trace 3a8baee2) and `selftest_bld_world` → 26 OK groups data/no-data (21 skips no-data); F4 (`46d0488`) adds loop world session APIs (`loop_world_*`, `loop_dispatch_key`), key dispatch, building Yes/No prompt→BLD entry (interactive/RNG link/dispatcher), BLD key routing, terminal world restore, CLI `--world MAP1`, and `selftest_bld_world_loop` → 27 OK groups at F4; C6a save container (`8216daa`: savegame.c/.h parse/write/anchors, GAME1..6 3913-byte byte-exact round-trip, GAME5 anchors, `selftest_savegame` group 28); BLD UI small slice (`cb0b264`: text_menu_set_selection menu0x17 rows+selection sync (+2 top OPEN), 11B8:1441 0/5/10/5 ledger, 0800:2DA8 state subset (v==0x0E→0x21/D346=1, [014C]==0 8 draws, host tables/graphics OPEN), 1543:0CDE internal bld_number_edit fallback (BldLink keys, WINDOW_FG 2/1→0F, erase geometry OPEN), `selftest_bld_ui_small` → **29 OK groups**; 26 BLD pins unchanged, arena value3 draw pin 2→7); world tile rendering/interior art still OPEN; remaining OPEN delegated UI sub-bodies/variable RNG (0629(8)/0D49, 11B8:104E prefix/tail, outer 0FDC:0008 cleanup, live arena fixture), 2DA8 graphics/host tables, record +2 top sync, 0CDE erase geometry, save full body/load→save identity, E4 sound (deferred), FB demo-recorder/0x48↔F10, wait `[32AC]` phase open; never played end-to-end (frozen rebuild still consumes 2 bytes for `ED` and skips its check — Track 2 bug) |
| World map (64×64, 93 tiles) | 🟢 format solid |
| Local maps (15 MTP files) | 🟢 parser + structure solid |
| Fixture-first evidence | 🟢 **Golden rule (2026-12-17):** `fixtures/unbtech_exe.json` pins the **locally unpacked working copy** `UNBTECH.exe` (derived with `exepack.exe -d` from shipped packed original `BTECH.EXE`; 260528 B, SHA-256 `e2900776…ed5306`; **not an original shipped artifact**) + byte-anchored prologue slices + 17 DS table byte fixtures + 209-record corpus + optional live captures; gate `python3 tools/verify_fixture.py`. File offset+bytes is truth; docs/wiki/memory are caches; never fit — decode or measure. |
| Combat (2D6 to-hit, LoS, AI, heat, crit, kill cleanup, wrap-up, sequencing) | 🟢 core model verified; 209-record `combat_diff` 209/209 in C99; A6 kill cleanup (`0EC0:0A35`), A7 wrap-up (`0728:0002`) and 12-pass × 24-unit × 12-stage sequencing (`battle_run_round_staged`) ported (`v14`/`v13`/`v15` selftests). **2026-12-17:** combat UI/message pipeline mapped (`183B:1774/193B/28DB/2B87`, `0FAE` gates); `40B4` is a 24-slot ×24-byte per-unit path-step array, **not** fog (old fog-grid claim retired). Ring 5d-b destination/map/LoS/path + autonomous executor ported (v21–v26; `battle_compute_path`, `1BFE`+`1314/13D9` window, autoplanner/executor core, `0800:1732` facing; `ai_diff` GAME5 capture v2 0 known-open notes); remaining opens: 17BB epilogue presentation, 16AB presentation, post-round 09ED, manual redraw, A6 E48E room branch, T3 draw ledger + live-shot C routing landed (120 routed/18 partial/3 unroutable; immutable overlay shots-v1.normalize.json 067ad12 leaves 4 known-open notes: 2 dr2b + 2 QLESS, 7 negative controls); 2026-12-19 combat audit: A8 `1000:5847`=`1465:12C7` ANM raw draw at `1AE8:1AD6` implemented (`d1acfad`, `present_48b7`, round2 ledger `[9,12,13]` exact, 0 known-open/4 controls), outer `0D39`/`0D6E` call-conditional, presentation `240B/06C3/324C/327C` no RNG/gated state, `1AE8:1D0C` E48E branch = call 0E4B (0 RNG, room/dummy only), 0C63 trailing C614 loop implemented v36 (`44c06cb`, `battle_clear_empty_c614`); 0E4B paint/sprite/240B/06C3 and 1AE8:1D0C E48E branch (v32 adds battle_present_0e4b cache helper; v33 wires executor movement/post-shot presentation and strict-gates 32AE/3750/45CE/4554/map_base every checkpoint with 10 negative controls; legacy heat_vis/heat_range names are terrain/tile caches, not heat) (v27 enemy ammo C363 alias, v28 no-target slot 0x17, v29 193B cross-row, v30 Path B hitloc row/pilot skill/heat byte, v31 post-round rout RNG draw 183B:0EC2 + actor 396C clear 1AE8:1E28 — tracked full-loop fixture strict exact 0 known-open); 2026-12-17: `32C6`/`2D1A` closed as order queue/attacker movement mode + target-movement table (NOT terrain), Ring 5d-a `1631:03AB` AI plan producer ported (order_queue, 10A2 weapon stage, octile target select, 0x3800 target rows, `v16_ai_plan`), C `BattleState` path_steps[24][24] and `move_mode` rename — `docs/combat-system.md`, `docs/WIP.md` |
| Story system (3-layer state machine) | 🟡 implemented; `b0057` et al. semantics **inferred** |
| Economy/shop/inventory | 🟡 ComStar live-verified: all 3 stocks trade at **1 cr/unit** with clamps/gates (holdings `D374/D378/D37C`); **stock-holdings change tick** on `D323` wrap, pre-entry only (`bD310==0`, `wealth>=threshold`): `cx=RNG&mask[i]` (masks 255/7/1), `h*100/divisor` or `h*divisor/110` (divisors 96/90/48), BakPhar `>>2` guard; live ×100/90 on GAME5 load ticks. `D390` rows are seeded scratch, not a share quote; old `0x2A/0x2B` attribution disproven. Open: threshold writer 50→3000, `D378` dip, finance block, etc. — [`docs/economy.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/economy.md) |
| Memory map (100+ addresses) | 🟢 solid (segment model confirmed live) |
| Animation format (ANM) | 🟢 22 files O0–O21 documented (`docs/formats/anm-format.md`); generic clips, not a building→ANM map |
| Graphics format (CMP RLE, EGA planar) | 🟡 RLE formats documented; completeness unclear |
| Save file format | 🟡 container verified 2026-12-19 (`0800:32B3`/`35D3`): 3913 B = 1 byte version `0x0C` + 0xF44 body `[0x3092]:C614..D557` + 2-byte cursor X `A44B` + 2-byte cursor Y `A44D` (LE), no checksum/compression; anchors C724 story slots/CB0C visibility/D30C state/D370 credits/GAME5 57cr etc; frozen `SaveManager` 4096/cursor-BE broken; C6a landed (`8216daa`: `savegame.c/.h` parse/write/anchors, synthetic + GAME1..6 3913-byte round-trip, GAME5 anchors; `selftest_savegame` group 28; overall `--selftest` 29 OK after BLD UI small slice; full body map/load→save live identity OPEN) |
| Viewport abstraction | 🟢 core verified 2026-12-17 (no canonical viewport struct/push-pop; 4-plane VRAM pages `A000/A400/A800/AC00` with live plane-select proof 64000/64000; `245C/24D7` commit; `18EF` composition; text direct to `A000`; geometry left panel 104 px / map 216 px). `w4FBC` = CGA-only `0163` decode width, `275C` 8×8 cell stamper all 4 modes, descriptor table boot-static, window/menu UI engine `1E56` closed. Pass 10 closed static data tables (View A/B bars/palettes, descriptor pointers, path glyphs/masks/7AD path cost). Opens: object-layer paint micros, live-only message placements, exact 2B87 colour combine |
| Sound / music | 🔴 0% (format undecoded) |

## Recreation tracks

**Active: C99 recreation (`btech-c/`).** From-scratch C99 + SDL2 port built main-loop-first in rings,
each gated by differential tests against the original. Last gates (2026-12-19): clean build,
`--selftest` 29 OK (includes BLD text-window 03F5/07CB library, render event bridge, interactive menu/YesNo input, FA 9-patch frames, all 47 F5 dispatch cases, BldLink/F2/FB waits, loop runtime F1/F2/F3a, world entry F3b + F4 world/loop entry, C6a save container, BLD UI small slice), `combat_diff.py` 209/209, full-loop strict 0 known-open, round_ledger 0 known-open/4 controls, live_shots_diff 141/141 (4 known-open notes after immutable overlay); `replay_corpus.py check` 209/209 needs the Unicorn venv.
Ring status/gates: [`btech-c/README.md`](https://github.com/velteyn/UnBattletech/blob/main/btech-c/README.md).

**Frozen historical: Godot 4 / C# prototype (`BattleTechCHI/`).** Frozen until the C99 loop is green;
its Phase 4–6 pages are a record of code present, never an end-to-end verified port. See
[Rebuild-Progress](Rebuild-Progress) and the historical
[`docs/rebuild/roadmap.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md).
