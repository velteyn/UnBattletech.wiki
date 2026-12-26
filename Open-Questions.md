# Open Questions & Unverified Discoveries

Working theories and unresolved findings. Mirrors `docs/UNVERIFIED_DISCOVERIES.md`.

> **Canonical docs win.** This page mirrors `docs/UNVERIFIED_DISCOVERIES.md` and older session
> notes. For verified current facts (economy, mech layout, combat/heat/wrap-up) see `docs/INDEX.md`,
> `docs/economy.md`, `docs/formats/memory-map.md`, `docs/combat-system.md`, and `docs/WIP.md`.

## 1. Game-state segment: ES (`0x2A0F`) vs DS (`0x1DE9`) — RESOLVED

**Status (2026-09-28): RESOLVED.** BattleTech switches data segments at runtime; the `bt_*` tools
had read everything from one fixed segment (`0x1DE9`). Corrected mapping:

| Segment | Role | Structures |
|---------|------|------------|
| `0x1DE9` | world-map / render data | cursor `0xA44B`, tile buffer `0x0F00` |
| `0x2A0F` | **game state** | state array `0xD30C`, credits `0xD370`, story `0xC724`, unit `0xC614`, flags `0xD450` |
| `0x3858` | UI/viewport globals (+ stack) | `w4FBA 0x4FBA` (boot adapter index), `w4FBC 0x4FBC` (read only in 1F3D:049D CGA decode tail), `a4FC4/a4FCC/a4FD4`; selector table `DS:0x53A0` holds `3858/1DE9/2A0F/2A0F/3858` |

Evidence: `0x2A0F:0xD370` = 20 (matched the on-screen C-Bills) and story/unit slots were populated,
while `0x1DE9` held zeros there; the cursor matched at `0x1DE9:0xA44B`.

**Fix applied (live-confirmed)**: `BattleTechMcpTools` reads state/credits/story/units/flags and combat
grids/units from `0x2A0F`, cursor from `0x1DE9`. **Combat verified live** via a save pack already in the
game folder (`GAME1`–`GAME6`): loading slot 5 puts you on the **map with your party** — combat is a
**random encounter triggered by walking** (`Attacking force: … / Engage in combat?`) — upon which
`0x2A0F` holds the unit arrays and the per-unit path-step array at `0x40B4..0x42F3` (24 slots × 24 bytes, init `0x02` empty sentinel; `0x41D4` = slots 12–23; NOT fog). No longer inferred.
*(Correction: an earlier note said slot 5 lands directly in combat — wrong.)*

## 2. Story-state semantics (`aC744[].b0057`) — SOLVED (2026-09-28, roadmap B4)

`fn1631_11AB(slot, prop)` decoded (Reko `UNBTECH_1631.c:1022-1317`). The story-flag fields are pinned
to the code: `b0057` (prop `0x1F`, d6 ∈ {2,5}) `++` capped at 2 (story/citadel progression);
`b0058` (prop `0x1F`, d6 ∈ {1,6}) one-shot latch `0→0xFF`; `b0056` (prop `0x20`) `++` cap 2, `b0055`
`++` cap 3 — on cap `b0000=0` and `wE484=1`. Property IDs `0x1C–0x23` are nibble-packed skill/
inventory flags (offsets `0x24`/`0x25`). **M4.4a `59275a0` corrections:** the handler is a
budget-spending loop (2D6: budget 1, or `((roll-8)>>1)+1` when ≥8); prop `0x1F` sub 3 clears record
`+0x1F` and sets `E484=1` (not `0xC79B`), sub 4 calls `163E(+0x55,1)`; prop `0x20` r1>3 calls
`163E(+0x53,2)`, else r2≤3→`b0056` cap2/E484 and r2>3→`b0055` cap3/E484; `163E` starts `RNG&3`
without span modulo. Repo: `docs/story/story-system.md` §17.5/M4.4a.

## 3. Tile attributes / terrain collision — SOLVED (2026-09-28, roadmap B6)

**No "water"/"wall" bits.** Each tile has one **property byte** (`+0x7AD` table, via
`[0x5586]->ptr09ED`). Passability is a **magnitude test against a per-scene gate `t0150`**:
`prop < t0150` → passable, else blocked. Reader `fn1631_0006` (Reko `UNBTECH_1631.c:90/100`); `t0150`
is set per scene by `fn135D` (`0x8B`/`0x21`). `0xFF` = maximally blocking. (The old "which bit" framing
was wrong.) Repo: `docs/world-map.md` §7a.

## 3b. (old) Tile attributes / terrain collision — SUPERSEDED by §3 + C9 (2026-11-04)

~`3000:32C6` holds tile properties; which bit is "water", which is "wall", and the movement-cost
reader (distinct from the damage check at `13DDC`) are not confirmed.~ **Closed:** one property byte, passability = `prop < t0150`; all `0x32C6` readers enumerated (to-hit +1, `0xFF` gates, pathfinding scan at `183B:19B6`); **no per-terrain movement cost exists**.

## 4. World-map data load path — loaders mapped (E4)

Title chain `BTTLTECH`←`fn0800_4621`, combat/local maps `MAP15`←`fn135D_055A` via `1F3D:0814` (`docs/formats/file-formats.md`). Visibility is bit-packed 128×128 at save offset `0x04F9`. The old heap-`384B`-vs-seg-`2A02` wording is retired.

## 5. Ammo "bridge"

Resolved: there is **no** bridge between `aD374` and mech ammo bins — ammo is per-mech + credits.

## 6. Sound / music

Format undecoded — **WONT_DO** (replaceable with modern audio).

## 7. Westwood engine viewport abstraction — RESOLVED (2026-12-17) + remaining opens

**Resolved by live plane proof + static audit (canonical: `docs/engine/viewport.md`).**
BattleTech does **not** use a canonical viewport struct (`x,y,w,h,buffer,page`), a
set-clip function, or push/pop viewports. Renderer state is scattered globals in the
render segment `0x1DE9` (Reko `246C`), plus a per-call blitter rect context
`B78A..B79C` filled by `245C`/`28EB`/`275C`. `fn207F_1B80` does not exist.

- **Runtime segments:** UI/viewport `0x3858` (`w4FBA 0x4FBA`, `w4FBC 0x4FBC`,
  masks/shifts), render/config `0x1DE9` (font `A661`, staging `244B`, `tB764`, blitter
  ctx), game state `0x2A0F`. Selector table `DS:0x53A0` holds current segment words
  (`53A0=3858, 53A2=1DE9, 53A4/53A6=2A0F, 53A8=3858`; boot `5408=3858`, `540A/540C=2A0F`).
  `w4FBA` is **not** `0x569E:0x00FD` (live `[0x569E]`=0x2A0F; `0x569E:0x00FD`=0).
- **VRAM model:** physical `A0000-AFFFF` is 4 bit-planes sharing every offset (read plane
  via GC[4] Read Map Select, write planes via sequencer map mask). Four 8KB-per-plane pages:
  `A000` visible, `A400` 256×16×16 4bpp tile atlas, `A800` staged image (`0260`→`0086`),
  `AC00` 4-plane map composition (`18EF`→`06C3`/`245C`); `B800` CGA-only. Live plane-select
  dump + recombination matches the 320×200 screenshot **64000/64000 exactly**, and on the
  world map `w014A=1` AC00 cols 13..39 == A000 cols 13..39 for all 4 planes
  (**21600/21600 bytes identical**; commit byte-proof).
  MCGA/mode-13h (`w4FBA=3`, `tB764=3`) verified live: `18EF` non-VGA branch composes 4-bpp
  nibble staging into render-seg `1DE9:244B` (160 B/row), and `06C3`→`1D3A` expands
  108 B/row (`244B+0x34`) to A000 mode-13h at x=104 (216 px; `and 0x0FF0` → bytes
  `[L&0xF0,L&0x0F,...]`), left 104 px untouched; DAC 0x20..0xF0 duplicate 0x02..0x0F;
  `round(v*255/63)` matches screenshot **64000/64000**. The old
  "`AC00` 1-bpp plane / planes 1–3 zero at `+0x2000`" was an artifact of reading only the
  selected VGA plane. No per-plane `+0x2000` CPU layout.
- **Geometry:** 320×200, 40 B/row; map region cols 13..39 (27 B = 216 px), left panel
  cols 0..12 = **104 px** (not 80; `0x50` is only the CGA `0163` decode width).
- **Flags/modes:** `w4FBA` = boot adapter index (never a screen mode); `tB764` = render
  mode word set only by `2CE1` (`0DAB:0C8F` copies w4FBA; live EGA `tB764=2`); `w4FBC`
  is **read only** in `1F3D:049D` (`w4FBA==0` CGA width `0x50` vs `0x04`, optional
  `01D7`) — live EGA `w4FBC=1` still has a 104-px panel, so it is not a global panel-width
  switch. Values: 0=CGA 2-bpp B800, 1=Tandy/4-plane, 2=EGA/VGA 320×200 4-plane, 3=320-byte
  linear copy (not proven mode X).
- **Pipeline:** Pass 1 `18EF` composes 13 tile rows × 13 full 16×16 tiles + half-width side byte from `A400` into all 4 planes of
  `AC00` (GC `0x0205` write mode 2 + `GC[8]=0`; painters `1B71/1BDF/1C83`). Pass 2 `06C3`
  → `245C(0,AC00,0,A000,0x0D,0,0x1B,200)` → `24D7` mode 2 sets GC `0x0105` (**write
  mode 1**, 4-plane latch copy) — the old "write mode 2" label was wrong. Pass 3
  `1E56:03F5` → `1F3D:00D5` → `2251` writes text directly to `A000` (bypasses AC00).
  Asset images: `049D` decode → `244B` → `0260` → `A800` → `0086` → `245C` → `A000`.
  `a4FC4` is X alignment mask, `a4FCC` end-X mask, `a4FD4` shift `[2,1,3]` (3 words; mode 3
  skips).
- **Engine identity:** FASA is only a trademark string; shared Westwood core = planar
  graphics/text primitives in `207F`/`1E56`/`1F3D` (not mode-13h-only; runtime mapping
  `runtime_phys = file - 0x1C30`).

**Live follow-up (2026-12-17):** world-map `w014A=1` commit proof: AC00 cols 13..39 ==
A000 cols 13..39 all 4 planes (21600/21600 bytes); `w014A` is the world-render gate
(nonzero renders map, zero runs BLD/text), not a suspend flag. Adapter matrix keys 1/3/4 →
`w4FBA=tB764=0/2/3` with BIOS modes 0x04/0x0D/0x13 (key 2 (Tandy) requests BIOS video mode 0x09; Spice86 aborts with `Unknown mode (modeId 9)` —
Tandy path confirmed but not runnable in current emulator).

**Pass 2 resolved (2026-12-17):** `w37FE` (game state `0x2A0F:37FE` live 0x0F) = primary text
colour word (companion 0x377E; passed to `00D5`→`2127`), not a mode flag/encounter count.
`w3988` = tile/location graphics load state (live 0; nonzero skips `240B` animation swap; 1/2/3
map/building loads). A400 filled by `0260` from decoded `3092:4614` (`0800:2E89`,
`135D:0129/06A6`) + animated tiles via `240B`→`0A9F`; A800 from title/stats/room images.
64-entry dynamic marker layer at `0x2A0F`: D457 id, D4D7 X low7, D517 Y low7, D497 packed
high bits (low nibble X bits8-11, high nibble Y bits12-15), D557 word counter wraps 0x40→0.
`183B:27C9(id,wordA,wordB)` writes them; 9 call sites (ids 0x7C,0x7E,0x7F,0x80/0x81,dynamic
at `1AE8:1C6E` [not 1AE8:3268]) used as removal/death/hit markers; new-game `0800:4F8F`
clears D497/D4D7/D517+D557 but NOT D457; 1CD3 cases 0x03/0x23 clear (D457&0x7E)==0x7C
(0x23 also D497==0x8A). `2A93` culls (`relX=X-A44B+0x1A` window 0x8D..0xA7, `relY=Y-A44D+0xC`
window 0xF080..0x0F98) and paints via `[539E]+39FA+id*4` far-ptr descriptors; writer
`1F3D:070A` allocates heap sprites (INT21 48h) via `05BC`; `0377` header `00 0D 02 00`=14x2
cols (16px), `00 07 01 00`=8x1 (8px). `0800:051B` clears 406A[0..B], paints 8+8+4 unit
descriptors and repositions units/mechs. 2A93 is the marker overlay, NOT the base map
(13 rows × 13 tiles + half-width side byte by 18EF). Tandy key2 -> BIOS mode 0x09; Spice86 crashes unknown mode 9.

**Pass 3:** `207F:275C` decoded as the adapter-specific **8×8 cell/pattern stamper**
`(srcOff,srcSeg,cellX,cellY)` (CGA B800 banked; EGA A000 4-plane via GC5=0/GC8=FF +
sequencer map mask 1/2/4/8 row 40 B; MCGA mode13h nibble-expand at `cellY*0xA00+cellX*8`;
Tandy B800), used for window-frame cells (`1E56:0004`) and stats cells (`0800:4334`).

**Pass 3b:** second `0163` caller resolved statically = `0800:1B3D` inside `fn0800_1AFD`
(CGA branch after `23EC` ANM decode; decoded frame → `246C:336B`, DL=0x16, CX=0x790;
not map-entry border assembly).

**18EF counts resolved (static 2026-12-17):** map region 216×200 = (8+13×16) × (8+12×16);
per invocation 182 tile-painter calls = 156 `1AF4` body + 12 side `1AA8` (one per body row)
+ 13 partial-row tiles + 1 partial-row side; cursor X parity picks left/right side column,
Y parity picks top partial row (Y odd, `1ACE`/`1BDF` 8px) vs bottom partial row (Y even,
`1AF4` with `A44F=1` → 8 rows); mode2 `1C83` exactly **13 times** per 18EF, `1B71`
156/169, `1BDF` 13/0.

**Resolved since:** `1C83` count = 13 side calls per 18EF / 182 tile calls total; `275C`
decoded as 8×8 cell stamper all 4 adapters; `A400`/`A800` writers mapped; `w37FE` = text
colour word, `w3988` = tile/location graphics load state; object layer producer
`183B:27C9` + descriptor table `[539E]=0x2A0F`/`0x39FA`; Tandy key2 = BIOS mode 0x09
(Spice86 unsupported).

**Pass 4 engine map (2026-12-17):** MS C runtime mapped (`2FDC` alloca, `33D0/3580/366A` stdio,
`38FD/3874/38E2` heap, `3EC4` 32-bit shift, `3BDC` kbhit, startup `2D82` argv `3000`), input
layer (`0B8A` negates extended keys → `0259` buffer/tick → `0800:218F` dispatch), sound
(`1FC5:0002` sequencer/`204B` IRQ0 PWM), timing (`0006`→`0B40` retrace), palette `0525` per
adapter; no EMS/XMS/INT33; `1F3D:0FEE` absent; `135D` has no fake dispatch table; `1F6F`
absent. 25 TITAN-shared functions mix MS C runtime with Westwood planar/text code.

**Stats/status layout (2026-12-17, U1 closed):** View A `0800:3D40`/`3FAE` = 24×40 8×8 map-cell
stamp grid + 3 bands×5 strips + 3×3 descriptor cell blocks, black bottom row + hint, blink cursor;
no BTSTATS.CMP load; sets `[014C]=1`, exit refresh 3×3 via 2DA8. View B `0DAB:1467`/`1AFE` =
BTSTATS.CMP load-once→049D→0260/A800→245C (or 0086), header ds:127E at (0,0), fields/coords
verified (name/ton/pilot/rider, skill bars 1858(0x25,0/1/2), armament bar 1858(0x22,6,0x0A,...),
actuators, 11 bars 174C(x,y,armor,aux), heat 174C(0x100,0xB7,0x1E−heat,heat)), palette
1F3D:0525 every 16 passes, wait any key. `174C` bottom rect = aux colour4, upper = armor colour2
(heights exact; old `vb−1`/order wrong). Full detail in `docs/engine/viewport.md` §Stats.

**Pass 8/9/11 closed (2026-12-17):** window/menu UI engine (`1E56` descriptors `[56DE]=0x29D8`, `0281/0388/0004/01E7/03F5/07CB/0A3B/0AE5/0B5E/0D1D`, `1543:0CDE`; SPACE menu 7 rows fresh / 8 with party inserting Allocate, Load always present) and combat UI/message pipeline (`183B:1774/193B/28DB/2B87`, `0FAE` gates, `1465/1AE8` presentation). **Fog correction:** `40B4` is a 24-slot ×24-byte per-unit movement path-step array (12 signed dx,dy pairs, `0x02` empty sentinel), NOT fog; no combat fog grid exists. **`32C6`/`2D1A` correction (pass 11):** `0x32C6` is a 24-slot ×0x30 per-unit order/action queue (12 ×4-byte `{mode, packed coords}` entries, init FF; `3506`=row12 base). Entry0 byte0 = movement mode: FF stationary/no move, 0 Walk, 1 Run, 2 Jump (player `183B:1C1F` writes menu selection; AI `1631:03AB` writes 1 if mech heat 0 else 0). Attacker TN `sign_extend(byte)+1` = 0/1/2/3; heat `wLoc06` base same; target TN table `2D1A[target accepted steps 0..12]` = `00 00 00 01 01 02 02 03 03 03 04 04 04`. Not terrain; terrain only passability/LoS (`7AD` vs `t0150`).

**Pass 7 closed (2026-12-17):** `w4FBC` has only two reads, both in `1F3D:049D` inside the
`w4FBA==0` CGA tail (`0163` width 0x04 vs 0x50, optional `01D7`); inert on adapters 1/2/3
(why live EGA `w4FBC=1` still has 104-px panel). Descriptor table `[539E]+39FA`: sole writer
`1F3D:070A`, boot 0D27 loads MECHSHAP.CMP (DS:0CC8; also BTBORDER DS:0CAE, TINYLAND DS:0CBB)
and extracts IDs **0x00–0x177 (376 sprites)** via 27 loops (ranges 24×3 / 8×1 / 14×2 / 16×2 /
11×2) into heap descriptors; readers `0800:051B`, `0800:0E4B`, `0800:2A93`, `1631:1F73`;
no per-scene repopulation.

**Window/menu UI engine (closed 2026-12-17; static table corrected 2026-12-18):** descriptor table `[56DE]=[53E4]=[53E6]=0x29D8` (live); static defaults at EXE file `0x2B9B0` len `0x368` (runtime linear `0x29D80`; `live_descriptors.bin` is a mutated snapshot with id1 14,13,25×7 cursor 17,7, id3 cursor 10,10, id6 cursor 6,18, menu1 rows 7/party 8 and scratch), windows id0..8 (static id6 14,1,25×23), menus at `0x90+id*16` (static menu1 rows 8, +C=0x0E colour), shapes 0x320..0x367 (12 words each, sentinel `0x00FF`; frame ids 0..4); window records 16 B at `id*16`: +0 X, +2 Y, +4 width, +6 height, +8 fg, +A bg, +C cursorX, +E cursorY. Functions: `0281` load descriptor (saves live fg/bg/cursor back to prior when `[4FA2]!=0`); `0388` bg clear via `1F3D:01FB` + cursor reset; `0004` 9-patch frame (far table `[4FA4]` five pointers to 0x29D8 shapes 0x350/0x338/0x320, 12 words each sentinel `0x00FF`, corners `207F:275C`, edges `01E7`); `01E7` shape-run stamper; `03F5` control text (0D newline, 02 flush+next bg, 06 flush+next fg, 09 flush+next cursorX, 13 pad-to-column, 20 wrap, bit7 mask+stop — not inversion); `07CB` flush/pad/scroll via `245C`; `0A3B` 8×8 cell copy (adapter2 `0313` planar; others stride 0x28/0x50); `0AE5` heap cells via `05BC`; `0B5E` highlight menu record `0x90+id*16` (+2 Yoff, +4 width, +6 rows, +8 selection, +C colour; Up `0xFFB8`/Down `0xFFB0` wrap; Enter/Space confirm; ESC ignored); `0D1D` normalizer (W/w/8 Up, X/x/2/` Down, A/a/4 Left, D/d/6/0C Right, Q/q/7/\\ Home, Z/z/1 End, E/e/9 PgUp, C/c/3 PgDn); `1543:0CDE` numeric editor (C internal `bld_number_edit` fallback landed `cb0b264`, buffer/erase geometry OPEN). SPACE menu: 7 rows fresh; any story slot 0–3 non-FF inserts Allocate and makes **8 rows with Load retained** (live descriptors `0D/07/07` → `0C/08/08`). `1E56:021D` does not exist; cursor reset is `0388`.

**Pass 10 closed (2026-12-17):** static data tables extracted from `UNBTECH.exe` DS file
base `0x3A1B0` and verified live: View A `A38/A46` zeros, `A54/A62` `[8,8,4,4,4,4,4,4,4,4,8,1,1,0]`,
`A70` block sizes `[1000,1000,400×8,1000,200,200]`, label coords `A8A/A92`; `DS:0170` nine
far pointers offsets `564,5A4,5E4,624,664,6A4,6E4,724,764` (file seg 1C6C → runtime 1DE9, 64-byte
blocks runtime-filled); `1DE9:424/664` runtime mask/cell scratch (static zeros); View B `1306`
aux words `1C..23,0,0,0`, `131C` X / `1332` Y words, `1348` EGA palette, `1358` 32-byte packed
MCGA DAC table, `1378`/`137C` animation values; path glyphs `3B06`, masks `3B12` `[9,3,12,6]`,
and `7AD` tile-property path cost 1/2/3 (not fog/visibility).

**Pass 12 (2026-12-17): Ring 5d-a AI plan producer ported.** `1631:03AB`/`10A2`/`0BB5` core in btech-c: `order_queue[24][12][4]` (0x32C6 rows, entry0 mode+packed coords), `ammo_stage[12]` (story +0x27+stage), `battle_distance_octile` (max+min/2), `battle_ai_select_target` (slot-class paired scan, strict <), `battle_ai_pick_weapon` (crit_slots raw&0x7F 0x10..0x20, match==stage -> raw-1 bit7 preserved iff ammo_stage!=0), `battle_ai_plan_unit/all` (mech mode Run=1 if heat==0 else Walk=0; heat>=0x1E -> order byte0 FF + target row FF; stages 0..9 target where picker!=FF, stage10 FF, stage11 target; infantry Walk + stage0 target only), `v16_ai_plan`. Docs combat-system §3.3 rewritten (03AB does NOT scan story 0x33..0x55 for target selection; that loop is weapon-entry scan/10A2). Open: autonomous round executor wiring, `1BFE` LoS/range destination adjust, melee `097C`, D333/D331/no-target edge, bit7 special routing, queue-shift consume.

**Remaining opens:** live-only combat message placements; exact `2B87`
colour-combine semantics; complete shared-function/engine spec (subsystems A–H; A–F, G/H mapped).

## 7b. Golden rule — fixture-first evidence (binding, 2026-12-17)

`fixtures/unbtech_exe.json` + `python3 tools/verify_fixture.py`: derived working-copy `UNBTECH.exe` (locally unpacked from shipped `BTECH.EXE`; not original) SHA-256
`e29007761fadd8679521d1fb1dc6b488f87c718ed8a4636cb4ffbe4bc4ed5306` (260528 B), 4 byte-anchored
prologue slices, 17 DS data-table byte fixtures (`file = 0x3A1B0 + DS_offset` for DS=0x3858),
tracked 209-record combat corpus, optional local live captures. File offset+bytes are primary
truth; runtime/Reko labels are derived aliases; docs/wiki/megamemory are caches, not evidence.
Every verified claim cites fixture/trace/bench/diff; plausible patterns stay inferred/open.
Never fit; decode or measure. See `fixtures/README.md`.

## 8. New-game start state & reaching combat (open; F5-label corrected 2026-11-05)

- **No main menu observed**: boot goes title → copyright + "Is this your first time playing
  BattleTech? Yes/No" → gameplay (auto-starts/continues).
- A fresh boot with all `GAME*` saves removed still starts on the world map at ~(34,12) with
  `Jason` and **C-Bills climbing 20 → 35 → 50** (init `tD370 = 0x14` per `fn0800_4DC7`; +15 allowance
  ticks while wealth < 50, verified live 2026-12-14: 35 at map entry, 50 minutes later; the old "20"
  was the init, the old "50" was the settled cap — both right about different moments;
  `bt_get_state` wrongly reports 0, tool bug). There is **no F5 new-game case at all**: case `0x23` was mislabeled NEW_GAME_INIT — it is arena/room combat setup (`1CD3:1062` → `fn0FDC_0629(8)`); init lives in `fn0800_4DC7` (direct code calls). The 1500-cr figure survives only in the rebuild's (wrong) `NewGameInit` — unhomed micro-item.
- **Combat now reachable** via the save pack: enable a slot (e.g. `GAME5.disabled`→`GAME5`), then
  SPACE → **Load Game** → pick it. Slot 5 loads the **map with your party**; **walk** until a random
  encounter fires to enter combat, which **live-confirmed** the `0x2A0F` segment.
- **Boot-wall note (2026-10-13)**: the space-mash auto-Continue path parks in the blank state
  (`credits=0`, tile `(34,12)`, CPU in BIOS `F000:0011`) — NEW_GAME_INIT never runs that way.
  Prefer the Load-Game route above (`GAME1`/`GAME2` are enabled in the data dir); navigate menus
  with per-screen observation instead of blind spaces.

### Training mission 1 + sleep gate + MAP1 shops (live 2026-12-14)

- **Quiz cracked at the binary**: the anatomy quiz passes on ANY answer (`0xEB` at file `0x104DE`); answered 3× with Enter, picked the **Locust**, drove the obstacle course (parked ~(53,16), D30C all zero — the pass flag lands on mission COMPLETE, not on the quiz). **Training runs outside the main-loop tick**: D323 frozen across quiz/mech-select/map-load — economy does not tick there.
- **Sleep gate verbatim** (BARRACKS, zero missions done): *"You don't really feel like sleeping, since you haven't even gone on a training mission yet. Save your nap until you have earned it."* — mission-first sleep confirmed live.
- **Shops** (fresh boot, 63 cr settled): WEAPON knives *"at only 2 C-bills apiece"* → buy → 50→48 EXACT debit + "6-day course" confirm (case `0x05`); MECHIT-LUBE repair on pristine mechs → silent return, no charge (no-damage path); apprenticeship offer 500 cr, decline → *"come back when you've got more nerve"*, no charge. Receipt location on pre-training saves unmapped (story slots all `0xFF`) — needs post-training comparison, not a bug filing.
- **Tick anywhere**: the +15 allowance fires mid-shop-wandering and inside buildings while wealth < 50 (observed 48→63, overshoots the cap — check-then-add), then stops at the cap.

## 9. COMSTAR (stock market) location — SOLVED (2026-09-28)

Per the walkthrough (`docs/walkthrough/bt-walkthrough-1.md`): at the start you are in the
**Pacifica Training School**, *"opposite the Citadel"*, with Comstar "next door" (stock market) and the
**barracks to your far left**. You enter from a city/local map, not the world map.

**Verified live (2026-09-28)**: on the **start map** the buildings are joined by a **road**. Walk the
road **east along y=12** to its east end (x≈51), then **north** up the vertical road — the **ComStar
Station** entrance is ≈ `(51,10)`, the gap between the building's two red wings (flanked by blue
domes) → *"Will you enter the ComStar Station? Yes/No"*. Inside: *"You are standing in the entry hall
of an official ComStar hyperpulse generator station… Will you: Inspect your accounts / Talk to
others / Leave."* COMSTAR also exists in **other cities** (so the earlier `(27,9) map 2` note may
describe a *different* city). COMSTAR.BLD runs the market through the **shop cases with a stock
strategy** — `0x06` display (credits + holdings), `0x07` bulk buy, `0x08` bulk sell, `0x0c` close
(menu targets `0380/0385/02CD`; decoded map in `json/COMSTAR.BLD.json`): there is **no
ComStar-specific F5 case** (the old "case `0x07` is the COMSTAR stock handler" framing was imprecise —
`0x07` is the generic 1-cr/unit bulk buy, `aD374[sel] += qty`). `fn0800_35D3` is **Save Game**,
`fn0800_32B3` is **Load Game**. Corrected 2026-11-05; shop-case framing corrected 2026-12-14.

**Also corrected**: a fresh game starts with **20 cr** (`tD370 = 0x14` in new-game init
`fn0800_4DC7`, Reko `UNBTECH_0800.c:5427`) and ticks **+15** while total wealth stays under 50,
settling at the 50 cap — live chain 2026-12-14: 35 read at map entry (= 20 + first tick) → 50
after the next tick. (An earlier edit of this line mistakenly called 50 the init; the three
50-reads it cited were all post-tick settled states.)
the docs' `NEW_GAME_INIT` = 1500 cr is wrong.

### COMSTAR navigation — mechanics solved (2026-09-28)
- **Movement = arrow keys** (`Up/Down/Left/Right`); the handler `fn0800_218F` checks negated scan
  codes (`0xB8/0xB0/0xB5/0xB3`). **Correction 2026-12-17:** `1E56:0D1D` normalizes letter/numpad
  aliases to the same navigation codes — `W/w/8` Up, `X/x/2/backtick` Down, `A/a/4` Left,
  `D/d/6/0x0C` Right, `Q/q/7/\\` Home, `Z/z/1` End, `E/e/9` PgUp, `C/c/3` PgDn (`S` unmapped);
  raw arrows pass through. See `docs/engine/input-navigation.md`.
- **Building entry** = walk onto the building's **entrance tile** → popup `Will you enter the
  <building>?  Yes/No` (no enter key). Verified: stepping onto ~`(34,10)` on the start map gives
  `Will you enter the Citadel?` → the Citadel interior.
- **Trigger-tile quirk**: after leaving a building, you must **walk down** off the trigger tile, else
  the `Will you enter ...?` popup re-fires.
- **COMSTAR entrance located and entered** on the start map: take the road **east (y=12)** to its end,
  then **north** → `(51,10)`, between the two red wings → `Will you enter the ComStar Station?`. The
  stock UI is now reachable live. See `docs/engine/input-navigation.md`.

### ComStar stock UI — live-verified flow (2026-09-28)

Entry hall: *"You are standing in the entry hall of an official ComStar hyperpulse generator station…
Will you: Inspect your accounts / Talk to others / Leave."*

- **Inspect your accounts** → retinal-scan → balance sheet → **Buy stock / Sell stock / Cancel**.
  - **Buy**: `Invest in which stock? DefHes / NasDiv / BakPhar` → `Invest how much? N` (`C-bill account: N`)
    → *"You have invested a total of N in <stock> bringing your balance in that stock to N."*
  - **Sell**: `Sell which stock?` → `Sell how much?` (`Stock account: N`) → *"You have sold a total of N
    at <stock> stock, bringing your balance in that stock to N."* — **you can only sell what you hold
    (no short selling)**; the decode caps the amount to the Stock account balance
    (`story-system.md`: `if quantity > aD374[sel] then quantity = owned`), and selecting a
    zero-holding stock errors immediately (*"You can't sell any stock you don't own!"*,
    live 2026-12-14 — pre-quantity gate, matching the broke-buy gate below).
  - Then the portfolio screen: `C-bill account: N` / `Current investments:` / `Do you want to:
    Change investments / Review prospectus / Leave ComStar`.
    - **Change investments** → the Buy/Sell/Cancel above.
    - **Review prospectus** → `Get information on: Defiance Industries / Nashsan Diversified /
      Baker Pharmaceuticals` → company blurb (no price/dividend shown).
- **Talk to others** → *"Nobody here seems interested in talking to you."*
- **Leave** → out to the local map.

Entered amounts are **share counts at a flat 1 cr/share** (live matrix 2026-12-14: buy 5 → −5 cr /
holdings +5; buy 99 @50 cr clamps to 50 — the decoded `if quantity > tD370 then quantity = credits`
cap, `story-system.md`; broke-buy gate *"You need some cash…"* with 0 cr). The `Price` field values
~3100 in the `0xD390` table are **not** share prices — no per-share price is shown on these screens.
The stock list shows 3 tickers (DefHes/NasDiv/BakPhar). The 8-entry loop is case `0x2A` position
save in THEATER.BLD, not a ComStar stock seeder (see `docs/economy.md`).

**How stock holdings change (live + machine-decoded 2026-12-15, canonical in `docs/economy.md`):**
ComStar buy/sell itself is flat **1 cr/unit** for all three stocks (no moving quote; overbuy/oversell
clamp with mirrored messages; broke-buy and wrong-stock-sell gates). The economy tick changes
holdings on `D323` wrap only while `bD310==0` (pre-invasion; `D310`=`D30C[4]` invasion flag set by `0FDC:0629` mission grading — old "world-map-active/writer 0FDC:1075" corrected M3.1 `5ff15cd`; boot/title/load windows before invasion) and `wealth >=
threshold` (`D340:D33F`; 50 new game, 3000 in GAME5): per stock `i=0..2`, `cx = RNG & mask[i]`
with masks at `[0x3858:0x2A2] = {255,7,1}`; `cx != 0 → holdings[i] = holdings[i]*100 / divisor[i]`
(divisors at `[0x3858:0x2A8] = {96,90,48}`); `cx == 0 → holdings[i] = holdings[i]*divisor[i] / 110`;
BakPhar (`i=2`) additionally `>>2` if high word != 0 or low word > 18000. Live: NasDiv
`D378 16451 → 18278` = exact ×100/90 on GAME5 load-window ticks, credits untouched. The `D390`
`Price/PC/DF1/DF2/Trend/Flag` rows are seeded scratch (deterministic per fresh boot), not a share
price; the old `0x2A/0x2B` stock-init attribution was wrong (theater/training position save/restore).
Open: threshold writer 50→3000, `D378` dip, finance block `D55D`, `D390` source tables.
`C-bill account:` on transaction screens is an entry-cash snapshot (stale after the debit; the
left-panel `C-Bills:` is live). Sell picker defaults to NasDiv (row 1), Buy to DefHes (row 0).

## 12. Combat/movement decompilation (`0x1000`/`0x19EF`) — SOLVED (2026-09-28, roadmap B1)

Reko never decompiled these runtime segments. Now: function-mapped +
[`docs/engine/segments-19ef-1000.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/segments-19ef-1000.md),
with the decompilation in `reko/gencode/` (old Spice86, doc-cited `ghidra_guess_1000_*`/`unknown_19EF_*`
names) **and freshly regenerated** with the current Spice86 into `reko/gencode-current/` (run with
`-u false` + GDB `dumpall`; the current generator names segments by runtime value: `cs1=0x017D`, …).

## 11. Map → BLD trigger map — SOLVED (2026-09-28, roadmap B3)

Each local-map building's **entrance tile** comes from the building-position tables
(`[0x53CA]:0x4564` X, `[0x53CC]:17814` Y; live segment `0x2A0F`; `tile = (word & 0x7F) >> 1`). Standing
on it triggers the Yes/No prompt `fn0800_1A13(1)`; on Yes, `fn0FDC_0008(slot)` maps the slot through
**`[0x5460]:0x4602`** (16 bytes; live segment `0x2A0F`) to the MTP **building-name index** → `.BLD`.
MAP1's slots 1/2 reproduce the live **Citadel `(34,10)`** / **ComStar `(51,10)`**, confirming the
**start map = MAP1**. The earlier "tile property `0x32C6`" theory was wrong. Full table:
[`docs/formats/map-bld-triggers.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/formats/map-bld-triggers.md).

## 10. Cadet economy & the day cycle (Pacifica Training Center) — mechanism decoded 2026-10-14

While Jason is a **cadet**, the account ticks **+15 cr** iff **wealth (credits + 3 stock holdings)
< 50** (`fn0800_29F5` threshold from `D33F/D340`; `ADD [0xD370],15`), every time the free-running
`D323` countdown hits 0 (256 main-loop passes ≈ 5 min). The "finite" behavior is the wealth cap,
not a day count. `D310≠0` (invasion flag `D30C[4]`; old "arena latch" label corrected M3.1 `5ff15cd`) suppresses it; the same block grows stocks
(`holdings×100÷divisor`, BakPhar clamp). Full rule + live confirmation in `docs/economy.md` and
`docs/story/story-system.md` §17.11.

## 12. Combat depth & rules fidelity — open items (2026-09-29)

The living gap list now lives in
[`docs/WIP.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md) (IDs **C1–C11, U1, P1–P3, T3**).
Closed this session: **C1** (per-unit attack sub-phase), **C2** (damage-overflow jump table `CS:0x118E`),
**C3** (post-fire message path `1000:5847`), **C4** (heat `penalty/5` = non-zero flag), **C5** (weapon-definition
table reader + all fields; base `DS:0x2ED8`), **C10** (Kick damage = kicking mech's tonnage ÷ 5; Inferno =
0 damage + heat surge `0xD576`=3 → +18 heat over 3 rounds), **P3** (new-pilot creation `fn11B8_0D58`).

**All closed since:** C6 (armour map + max table), C7 (equipped-weapon shortcut, shared target table), C9 (no terrain MP cost — all `0x32C6` readers enumerated), P1 (salvage routines `0000:71B2/76A9/7AFB`), P2 (wounded = derived; cases `0x17`+`0x18` dice engine), **S1–S13 story gaps** (traitor, uniform, training grading + cracked quiz, skill economy, speed-shop, repairs, garage/theft, video-store, lockpick refuted, hut quiz, hut gating, map room, arena — see WIP), **C11b** (16-site ANM trigger map, O15 = boot, EA-scripted O9, guards `2E3A`/`4586`). **Remaining: T3** (differential harness — the keystone) **+ per-item live recipes** (filed in WIP).
Closed 2026-10-13: **C8** (enemy-AI weapon pick / movement / auto-pilot / flee — full rules in
`docs/combat-system.md §3.1–§3.4`; flee handler isolated with 25% roll + Jenners/arena gates;
enemy infantry rout ×2) and **P1 mechanics** (salvage routines `0000:71B2/76A9/7AFB` on the
`1000:1ABA` victory path: upgrade-count-gated scavenge, tier table `DS:0xFA2`, Y/N wreck grants,
pocket-looting — no Tech roll exists; see `§25.6`). Hunt finds: **Spectator unit record + kill-noun exist** in the EXE (spawner
open); scene→ANM table dumped (`DS:0x141A` — O17–O21 are cutscene clips; **O15 = game-boot trigger** (`0800_0000`)); 28th BLD opcode `0xE7` implemented-but-unemitted; cache-door flag is HUT's `0x36`
(+ `0x35` = heal cooldown — HUT's SET collides and decays); all five named files (DEMOFILE/TINYLAND/WWOODBT/ENDMECH/INFOCOM) referenced.
Closed 2026-10-13: **U1** (stats = `0800:3D40` 3-column overview vs `0DAB:1467` BTSTATS detail browser;
combat Scan Unit = `183B:14C3`→`183B:2591`→`0DAB:1467`) and **C11 cue stream** (`DS:0x5008` =
PC-speaker sound cues, not display; sprite-id + every-4th-pass timing).
Residuals closed later 2026-10-13 (REA + Ghidra 12.1.4): cue workers `27C5:02A3/02EB/0345/03A8/040B`
(count×(inner+delay); `0x3EB` vs `0x3EC` = leaf `0747` vs `07DA`); stream reader `1732`
(far-ptr table `DS:[0x1F6+id*4]`, ops `FD/FE/FF`, re-armed per pass); `0B5E` = 0-based u16 menu
(Enter/Space confirm, ESC ignored — restore branch unreachable); 11-bar pairing + heat args; `2DA8` = unit refresh/setup (C state subset `cb0b264`; full graphics/host tables closed M4.4b1 `743530c`)
(not cell-draw); `207F:104E` = tile-attr lookup. **OPEN micros** (need live combat trace):
per-mech stream bytes, `0xFF`-op intent, leaf PIT details, actuator outcome enum.
**Boot wall**: space-mash auto-Continue parks in the blank state — prefer the Load-Game route
(`GAME1`/`GAME2` enabled in the data dir).

Combat art (C11, mostly closed): the original has **no persistent 80 px mech portrait** — mechs are
the `MECHSHAP.CMP` on-map sprites (Locust/Commando 2-frame walks, wrecks, Fire/Impact `0x7C-0x7F`),
registered by `18AD:070A` and blitted by `1000:1983`. `MechPortrait.cs` is an invented panel UI.
**C11b (decoder + player + combat triggers found):** `O*.ANM` are a **generic 88×88 animation
resource** shown in the top-left panel and reused by the game for many purposes — building/room
interiors, story dramatisation, and **combat dramatisation** (a mech firing, a mech **stomping** a
downed pilot, a pilot taking a hit). There is **no "combat ANM" vs "story ANM" split**; the same clips
are reused. **Decoder ✅** `1000:AC12` (`mov dx,0xF20`; literal/repeat by control-byte sign; `0x00`
extended count **big-endian**; `xor es:[di],al` delta) — reproduces `O0 = 19`. **Player ✅**
`0000:48B7 play_anm(index,mode)` builds `"O<index>.ANM"` and loops decode+blit. **Combat triggers
(enumerated):** the post-fire path plays **`O16` (0x10, mech firing)** and **`O5` (0x5, pilot)** at
`1000:52B9`/`52EE`, and `O2` at `1000:1336`; **building/room** interiors go through `0FDC:1C9B`/`1A26`.
Verified clips: cockpit `O0`, portraits `O2`/`O5`/`O12`/`O13`, infantry `O7`, **stomp `O9`**, firing
`O16`. One story example: the stomp appears around the post-training **Kurita raid** (`TRAINING.BLD`
§17.9). The 1988 print ad is an **artist's collage of real game pieces** (not a literal screenshot).
**Closed 2026-11-05:** 16 static sites (O15 boot, EA-scripted clips, entries O0, combat O16/O5/O2 + 1AE8 variable site); guards closed (`0x2E3A` = post-combat outcome word via `183B:2556`; `0x4586` = story-pending flag via `1631:11AB`). Leftovers are live-only (clip contents, mode semantics, `[bp-24]` source, `2556` enum, `4586` lifecycle, `4602` remap).

**Rules-fidelity findings (2026-09-29; corrected 2026-12-17):** terrain drives **passability/LoS** (`7AD` vs `t0150`) only —
**no terrain to-hit/heat/MP term**; to-hit uses attacker movement mode (`32C6` order byte0+1) + target moved steps (`2D1A[steps]`); physical combat = **Kick** (+ infantry personal
melee weapons), **no Punch/Club/Charge/DFA**, **no area-fire**; the combat hit effect is the **impact VFX
`19EF:18EF`**, not an ANM. Details in
[Combat-System](https://github.com/velteyn/UnBattletech/blob/main/docs/combat-system.md) §26–§28.

## 15. Border copy-walk mechanics (`fn207F_1CB8` SI stride vs 44 px strip) — CLOSED (2026-12-11)

The border *assets* are closed (44 px × 176-row strip at render-seg `0x2471`, full row
census + screen anchors in repo `docs/engine/viewport.md`, `border-strip-live.png`), but the
*copy walk* is not: `1CB8` reads with `SI+=0x34` (52) copying `0x6C` (108) bytes/step
(overlapping windows), net `DI−0x80`/iter over 50 iters — a literal Python emulation runs
`DI` negative (wrap), so the plane distribution is unmodeled. Companion puzzle: `1CB8`
targets `ES=0xB800` (CGA address) while the live mode is EGA `0x0D` (planar `0xA000`) —
the visible frame may be committed by the `fn1F3D_049D` tail (`fn207F_0163` — CGA-only,
proven model) or the `ES=0xA000` painters instead. **Dispatch half closed by live trap:** MCP exec-bps
work (`Already paused` = trip; GDB watchpoints do not — host addresses). `245C` entry
(`0x1C41C`) tripped idle + on menu-close; its stack return = `06C3+0x2D` (the insn after
06C3's `245C` call); corrected bp @ true entry `0x19263` trips immediately with zero
input — the frame loop calls `06C3` → `245C` branch (live `w4FBA==2`, stable) every
frame. Caveat that cost a round: a bp on an instruction's *second* byte never fires. **Walk
half closed the same day:** forced `w4FBA=0`, trapped `1CB8` at entry (`0x1BC78`) and
loop exit (`0x1BCF4`): finals `SI→0xA17F` (+0x7D00 = 200 copies × auto-inc `0x6C` +
`0x34`), `DI→0x1F74` (net +0xA0/iter), `DX 50→0` — static walk predicts exactly
(auto-inc was the missing term); dest planes `0x2000` apart @ `B800`. **Corruption
test** (64×red into strip gray rows, `w4FBA=0` held 4 s): zero visible change (diffs
all map-twinkle, border clean) → in EGA mode `1CB8`'s `B800` writes never display; it
is the CGA-compat painter, the visible frame comes from the `A000` path. Strip grid:
base `0x244B`, 44-B rows, feature +38. Bytes + mode flag restored, no trace.
