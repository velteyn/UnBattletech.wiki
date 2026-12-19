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

## Key Opcodes (corrected 2026-12-18 against `0FDC:01C0` + `1E56`)

| Opcode | Name / exact semantics |
|--------|------|
| `0xE4` | PLAY_SOUND — 1 byte id -> `0800:19BF` -> `1FC5:0002` (gated `[015C]`); not a text char |
| `0xE8` | RNG_CHECK — 3 operand bytes (mask + LE target); jump if `(RNG() & mask)!=0`, else +4 total |
| `0xEA` | COND_STATE_ACTION — cond + action; if `w3938==0` call `0800:48B7`; width 3 |
| `0xED` | UNIT_CHECK_LOOP — 4 bytes (`idx`,`thresh`, LE target): 8 slots stride 0x11, skip `C614==0xFF`, **signed** compare `C618[slot·0x11+idx]` vs `thresh` (`0FDC:041A..0473`); match→jump; C staging implemented |
| `0xEC` | CHECK_FLAG_EC — branch on TrainingComplete flag (2-byte LE target) |
| `0xEB` | CHECK_FLAG_EB — branch on Milestone flag (2-byte LE target) |
| `0xF0` | SET_TEXT_CURSOR — 2 cbw bytes → text cursor X (`2A0F:3748`), Y (`374E`); **not margins** |
| `0xF2` | WAIT_DELAY — `1F3D:086A`: `0006(0x32)` = 50 display retraces + `0800:2A2B` key drain; **no text render/flush**; C opt-in `BldLink` implements tick/drain |
| `0xF5` | SHOP_DISPATCH — synchronous `1CD3:0004(case)` call, return ignored, continue; no flush/yield in original; C dispatcher covers slice A pure-state + slice B text/display cases |
| `0xF9` | JUMP_INDEXED — menu `1E56:0B5E(menu)`, direct word table read (no original bounds/scan) |
| `0xFA` | WINDOW_FRAME — 1 byte id -> `1E56:0004` 9-patch frame (not sprite) |
| `0xFB` | WAIT_KEY — `1F3D:0259` (0x48→30 retraces+next byte, kbhit discard/0x50→`[0152]=1`, 1-frame wait); no text flush; C opt-in `BldLink` key/tick path |
| `0xFC` | RENDER_INLINE_TEXT — call `03F5(base+ip)` then `strlen+1` advance; no stream accumulator |
| `0xFD` | CLEAR_WINDOW — `1E56:0388` fill bg + reset cursor |
| `0xFE` | SELECT_WINDOW — `1E56:0281(id)` load descriptor + save previous live fg/bg/cursor if `[4FA2]!=0` |
| `0xFF` | EXIT — set exit flag only; outer `0FDC:0008` calls `1CD3:0004(0x0E)` |

**Window descriptor table:** static EXE file `0x2B9B0` len `0x368` (= runtime linear `0x29D80`, selector `[56DE]=0x29D8` via static `0x285B`+0x17D): windows id0..8 at +id*16, menus at 0x90+id*16 (static menu1 rows 8, +C=0x0E colour), shapes at 0x320..0x367 (12 words each, sentinel `0x00FF`; `[4FA4]` frame ids 0..4). `live_descriptors.bin` is a mutated snapshot (id1 14,13,25×7 cursor 17,7; id3 cursor 10,10; id6 cursor 6,18; menu1 rows 7/party 8; scratch), not defaults. BARRACKS `FE 06` selects static id6 `(14,1,25×23)`. C `bld_run` text/trace/FNV accumulation/yield stream is a legacy harness model; verified rendering uses `BldEvent`/`BldEventSink` + embedded static `TextWindowTable` + loop bridge (`f6810ec`: WINDOW/CLEAR/FRAME/CURSOR/TEXT events drive select/clear/03F5; BARRACKS opening draws in static id6 before F9 input). Interactive input (`198262e`) adds `1E56:0B5E` highlight menu (menu records/2B87 XOR bar/0D1D) and `0800:1A13` Yes/No (verified prompt strings/`text_03f5_len`) with staged keys/interactive pause APIs (default OFF keeps legacy pins). FA 9-patch frames implemented (`7e412fc`: 1E56:0004/01E7 + 207F:275C chunky, embedded BTBORDER 8-cell page from corrected 207F:22F8 signed-repeat RLE output FNV 0x06efbe26; frame ids 0..4). F5 dispatch slice A implemented (`78bb47b`): BldDispatchCb/BLD_YIELD_DISPATCH, bld_dispatch_state pure-state cases 0E/10/11/16/19/1A/1C/1D/1F/25/2F, BldRoomState staging, FF outer 1CD3:0004(0x0E) once, loop_bld_set_dispatcher; case table 1CD3:1762 file 0x19892 (47 entries). Slice C implemented (`9fdb216`): state cases 03 (marker arrays D457/D497/D4D7), 0F/15 equipment buys, 17 wounded scan, 1B/2E d55e flags+stored copy, 2A/2B position records/saves (single cursorY++), UI requests 12/13/14/27/28/2C as BLD_EV_UI (`BldUiId`: 11B8:0002/080A/0925/1762/152F, 1467:0002 arg 0/1, 1631:1FDF; helper bodies OPEN, no RNG drawn; 0x28 D334 if w014a==0), loop_bld_last_ui_id/arg. BLD F2/FB wait semantics + opt-in shared RNG `BldLink` implemented (`a4b4f57`): BldState.link callbacks (rng_next 207F:0BC0 shared state, wait_frames 1F3D:0006, key_ready/key_read/key_buffer_read/key_pending), loop_bld_set_link/loop_bld_link_game_rng/loop_bld_wait_ticks, bld_rng_seed_new_game (0800:522C seed 25 13 90); F2=50 retraces+key drain, FB=0x48/0x50/pending discard/timeout; default NULL keeps 26 pins. F5 dispatch slice B implemented (`df69133`): cases 02/04/0A/24/26, BldEvent arg2/arg3 + PRINT/WINDOW_FG/DRAW_TEXT, BldPrintSource verified strings/pilot names 0..10, bld_format_num16/32 (signed base-10), font_draw_00d5, adapter/unit_id_counter fields. Slice D1 implemented (`4eba3c9`): cases 05 training buy (level/skill strings, unsigned price compare, D315/credits/units), 06 stock display (holdings state[0x68+4i], E482/stock_count, text_y rows, None), 09 armour buy (menu_sel 0x0E/0x0D, no dec correction, 4F26 price, UI 0FDC:13DE idx/4DDB[idx]), 0B weapon buy (menu_sel 0x10/0x11+6/0x12+9, sel-1, 4F44 price, UI 0FDC:15E6 idx+1), 0D unit picker (case 0x0E count, menu17 top/rows/sel, pilot+CR prints, menu_cb(0x17), D31A=list[sel]); BldPrintSource appended 9 verified sources, menu_sel[0x29]/menu17_top/rows/text_x/y/stock_count fields, CR linefeed mirror; 18 OK selftests. Slice D2 implemented (`32fb18a`): cases 07/08 stock trading (menu 7 wrap, BldNumberCb 1543:0CDE, holdings state[0x68+4i], credits +/- qty, u32 clamp, draw_col/text_y draws, 35 appended verified PRINT sources) and 20 armour repair (type=C621-1, max 4DDC[idx], cost 4F3E[idx] signed diff, nested case 0x0A, yesno_cb 0800:1A13(1), per-point loop, key waits via BldLink); 19 OK selftests. Room push/pop implemented (`a6cb2f2`): cases 21/22 (0FDC:1C9B/1A26), BldRoomState story_backup/saved_primary/secondary/unit_backup/cur_story/room_active, static LOCUST template file 0x2B570, 1467:0B98 party menu model, clear+prompt/PRINT events. Hospital case 18 + 1431:000A implemented (`b5ddf57`): fee table 4F6E signed word, 25cr fail quirk, doctor max C61E, 2601 dice + 1D6 rejection via bld_rng_draw, C623 cap, D335 cooldown, BLD_STATE_325/326/335, BLD_UI_0800_4CAC, BLD_PRINT_HOSP_*. Heavy cases 01 enter-building (static 2965 templates LOCUST/WASP/CHAMELEON, UI 48B7/1732/0629, 24 passes) + 29 equip/HP clamp (D31A branch 15E6 swap via menu_cb(4), prompt 4D8A/weapon/4DA4/yesno, heal loop one raw RNG/downward 8-bit clamp) + public bld_room_restore (0FDC:1B41) implemented (`6a18183`). Heavy2 implemented (`d9b48da`): 0C building talk (map4602/npc_name/bldg_name/menu14_rows staging, 8 bump+16 activity strings, one conditional raw RNG, menu 0x14), 1E UI request BLD_UI_11B8_104E (COMMANDO body/RNG OPEN/delegated), 2D w4fbc 0->1 + BLD_UI_1CD3_2D transition request. Arena 0x23 implemented (`8da6daf`): P1 prefix, D334 gate, D32F normal/escape split, story matrix, 0FDC:1B41/UI delegation, models 48B7 and 137F single raw RNGs (new fields arena_render_10/arena_y_4036/403e/sel_406a/grid[3][3], UI ids 11B8_137F/1441, 207F_104E, 0800_2DA8, 207F_1DA8, 1543_0C72); all 47 1CD3:0004 cases now have implemented bodies; BLD runtime F1 (`c5e6c77`) adds `loop_bld_state_mut`, `loop_bld_set_number_cb`, synchronous nested interactive menu/yesno key-queue callbacks, `w4FBC` mirror, scripted FB skip, and real WEAPON.BLD replay pins (Enter/Enter menus 1E/0F, trace 00E0->00E8 and 026B->16D5, WAIT=0 because menu 0x0F target 0x16D5 is EXIT); F2 (`7c51815`) adds length-bounded `text_03f5_len` PRINT bridge, `text_menu_set_rows` menu17 row sync + confirmed-row writeback to `menu_sel`, `loop_bld_feed_event`, real THEATER(F6 N)/ENDMECH(0x2D w4FBC)/ARMOR/COMSTAR/FROB pins, WEAPON legacy pin unchanged (25 OK groups). F3 audit (2026-12-19) verified BLD option's filename table `DS:0x4EC2` EXE file `0x3F072` (26 entries; strings file `0x3E93A..0x3EA62`: TRAINING,CITADEL,COMSTAR,WEAPON,ARMOR,REPAIR,BARRACKS,LOUNGE,GARAGE,HOSPITAL,ARENA,PARTY,CLOTHES,JAIL,MAYOR,WEAPON2,THEATER,FROB,VIEWDISK,BARRACK2,ENTRANCE,HUT,ENDMECH,INSTRUCT,FINDIT,WINSCENE) and found B5 snapshot UB/false-HALT, B7 restage interactive lifetime, B8 no host event hook, B9 auto-resume/post-FF return, B11 count-only waits, phase-gate do-not-add rationale. F3a landed (`fc5e45a`): `BldSnap` struct of only u8 arrays (exact sizeof compared, defensive memset; extended with room/menu_sel/menu17/menu14/text/stock/draw_col/pos/markers/arena/map/names/adapter/unit counter; host-answer `menu_cb||yesno_cb||number_cb` HALT bypass), fresh-stage interactive OFF, `LoopBldEventHook`+`loop_bld_set_event_hook` observer at end of `bld_event_bridge` (reset stage/unstage; WEAPON 14-event/213-byte TEXT pin), `loop_bld_post_ff_result()` outer 0x0E AX audit, phase-gate/wait comments; strict-pause API OPEN; 26 pins unchanged, 25 OK selftests then + ASan/UBSan clean. F3b landed (`c0e1faa`): `world.c/.h` MTP parser verified offsets (0x00 3 header OPEN all zero/0x03 w/0x04 h/0x05 0x80 NPC/0x85 0x100 names/0x185 X/0x1A5 Y/0x1C5+0x1E5 alt cursor/0x205 slot map/0x215 tail8/0x21D tiles `(raw&0x7F)>>1`; blocks 0/1 are live X/Y, blocks 2/3 alt cursor; MAP15 star map excluded), 26-name BLD table EXE 0x3F072 strings 0x3E93A..0x3EA63, slot resolver 0x12/>=0x16 bypass, building trigger Y exact X exact/±1 scan 0..0xB first wins, D55C latch, WorldUnit gate, loop_enter_bld_slot/name + LoopBldEnterStatus, CLI --bld/--map --enter; TRAINING via loader HALT_FF text FNV ec9bc5ab trace 3a8baee2 events `8 4 6 2 0 4 2 1 0 0 0 0 0`; `selftest_bld_world` → **26 OK groups** data/no-data (21 skips no-data); all 26 pins unchanged. F4 world/loop integration landed (`46d0488`): loop world session APIs (`loop_world_load/unload/map/set_unit/unit/trigger/reset_trigger/prompt_pending/prompt_slot/prompt_answer/step/enter_slot/enter_name/bld_active`), `LoopWorldStep`, `loop_dispatch_key`; `phase_dispatch` arrow step (one-unit HARNESS bounds-only, passability/scroll/formation OPEN), trigger Y exact/X±1 + D55C latch, `0800:1A13` Yes/No prompt via text_yesno (EXE DS:0x430 lead + MTP name + '?'; call order inferred), Yes enters BLD configured interactive ON/game RNG link/bld_dispatch_state/headless number callback, BLD-active keys route to loop_bld_input_push, terminal restores world (unit/cursor preserved, latch cleared HARNESS, w014A=1); CLI `--world MAP1` starts loop with map staged (world tile render still heartbeat); `selftest_bld_world_loop` → **27 OK groups** at F4 (29 now) (Citadel HALT_FF text FNV 6E147638/217B trace D8E087D7/405B events 1 1 1 1 0 0 0 1 0 0 0 0 0; Training 067A63DD/1031B trace BC4B4FC0/2289B events 8 4 6 2 0 4 2 1 0 0 0 0 7; Y-exact reject/X-exact/MAP5 REPAIR/direct slots 0x12,22/unload/key routing; pre-existing 4-byte LSan fixed; state.h w014A comment corrected). C6a save container (`8216daa`): `savegame.c/.h` parse/write/anchors, synthetic + original/saves GAME1..6 3913-byte byte-exact round-trip, GAME5 anchors (credits 57/holdings {0,13326,0}/cursor 0x0215/0xC035/story0 CHAMELEON), `selftest_savegame` group 28. BLD UI small slice (`cb0b264`): public `text_menu_set_selection` + `bld_menu_cells_in` menu0x17 rows+selection sync (record +2 top sync OPEN), `11B8:1441` draw ledger 0/5/10/5 via `bld_rng_draw` (sprite ids OPEN), `0800:2DA8` state subset (w0150 0x55/0x21 when signed first arg v==0x0E — not cell; D346 0/1; `[014C]==0` 8 draws pos_rec/pos_save/397C/40AA; host tables/graphics OPEN; snapshot extended), `1543:0CDE` internal `bld_number_edit` fallback (BldLink keys, dry/no source 0 no block, WINDOW_FG 2/1→0F, erase geometry OPEN), `selftest_bld_ui_small` → **29 OK groups** (26 BLD pins unchanged, arena value3 draw pin 2→7). Delegated UI/RNG audit 2026-12-19 (items landed `cb0b264`): menu_sel→TextWindowTable reverse sync landed (`text_menu_set_selection`, `bld_menu_cells_in` rows+selection; record +2 top sync OPEN); `11B8:1441` 0/5/10/5 ledger via `bld_rng_draw` (value 2 4+6, value 3 loops 4,12,20,28,36; sprite ids OPEN); `0800:2DA8` state subset (gate 0x55/0x21 when signed first arg v==0x0E — not cell, D346 0/1, `[014C]==0` 8 draws pos_rec/pos_save/397C/40AA, host tables/graphics OPEN); `1543:0CDE` internal `bld_number_edit` fallback uses BldLink key_read/key_buffer_read, dry/no source returns 0 no block (256-key guard), emits WINDOW_FG 2/1→0F, buffer print/erase geometry OPEN; `11B8:104E` prefix decoded (COMMANDO 0x2B6E7, rec1 attrs+DS:1E7A 01 03 02 04 04 01 00, slot 0..3 else story4, D452=0x43/D55E=0x92, RNG base + 3+9*count + rejection + variable 183B:000A(0xFFFF) live-only; roster width blocker 8/4/4 vs 16/8/8); arena ids 0629(8)→07F7=0D49(8 variable RNG sites)+183B(2) live-only, 137F 1 draw&3 + sprite writes, 207F:104E/1DA8/1543:0C72 no RNG; outer 0FDC:0008 cleanup state subset (1E56:0281(4)/0388/0281(3)/0800:4CAC(1); slot0x14&&D342!=0 D118 zero + 135D:0004 story/unit/cursor). T3 111 non-kick hitloc capture fields added to t3-differential. Heavy remaining-case audit (2026-12-19): 11B8 file base 0xCF80; 0x01 templates are static 2965 records 0x2B570 LOCUST/0x2B5ED WASP/0x2B764 CHAMELEON; 0x29 is weapon-swap/HP downward clamp min(C623,C615*(6|7)) not healing; 0x0C is a real 0FDC:17B9 UI flow with one conditional RNG draw; 0x2D is renderer-only (4FBC 0->1, 0 RNG); 0x23 arena state split + 0FDC:1B41 restore fully decoded; 0x1E delegates to 11B8:104E COMMANDO generation (RNG 3+9N + variable 183B:000A). Open: remaining delegated UI sub-bodies/variable RNG (0FDC:0629(8)/0D49, 11B8:104E prefix/tail), live arena fixture, 2DA8 graphics/host tables, record +2 top sync, 0CDE erase geometry, outer 0FDC:0008 cleanup, save full body map/load→save identity, E4 sound (deferred), FB [458C] demo-recorder + 0x48↔F10 mapping, wait [32AC] phase. C fixture anchor `TABLE_WINDOW_DESCRIPTORS` pins file `0x2B9B0` len `0x368` (sha `2791222f…`).

## Tools

Convert between BLD and JSON:
```bash
python3 tools/bld/bld_json_converter.py to-json original/bld/
python3 tools/bld/bld_json_converter.py to-bld file.json
python3 tools/bld/bld_json_converter.py roundtrip original/bld/
```

All 26 BLD files converted to JSON are in [`json/`](https://github.com/velteyn/UnBattletech/tree/main/json).
