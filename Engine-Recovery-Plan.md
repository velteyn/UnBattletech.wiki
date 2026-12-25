# Engine Recovery Plan (Westwood engine-first)

> Strategy: recover the **shared Westwood engine** as a coherent, subsystem-ordered spec
> *first*, then treat BattleTech as data + game logic on top — instead of ad-hoc clue-scattering.

## Premise

BattleTech: The Crescent Hawk's Inception (1988) is a **Westwood Associates** game built on the
same in-house engine as **Mars Saga** (1988) and **Mines of Titan** (1989), related to later
Westwood titles (Eye of the Beholder, Kyrandia, Lands of Lore). Same-era programmers: Louis
Castle, Barry Green, Michael Goldberg. The engine's subsystems can be recovered once and
cross-checked against sibling binaries.

## Golden rule — fixture-first evidence (binding, 2026-12-17)

**Executable bytes and witnessed runtime artifacts are the only ground truth; docs, wiki and
megamemory are caches of interpretations.** Run `python3 tools/verify_fixture.py`.

- Frozen manifest `fixtures/unbtech_exe.json` pins the locally created unpacked working copy `UNBTECH.exe` (derived from shipped packed `BTECH.EXE` with `exepack.exe -d`; not an original artifact) size `260528` / SHA-256
  `e29007761fadd8679521d1fb1dc6b488f87c718ed8a4636cb4ffbe4bc4ed5306`, 4 byte-anchored
  prologue slices, 17 DS data-table byte fixtures (`file = 0x3A1B0 + DS_offset` for runtime
  `DS=0x3858`), the tracked 209-record combat corpus, and optional local live captures
  (`live_descriptors.bin`, `mode13_palette.json`, `mode13_shot2.png`). See
  `fixtures/README.md`.
- **File offset + bytes/hash is primary truth.** Runtime segment:offset, Reko pseudo-segment
  labels and `ghidra_guess_*` names are derived aliases; per-module bias exceptions exist
  (`00D5` observed 0x18C75 vs formula 0x18C81; Reko_linear +0x1D00 non-uniform).
- Every verified claim cites a fixture ID / byte anchor / witnessed trace / bench / green diff.
  Plausible patterns stay 🟡 inferred / ❓ open. **Never fit; decode or measure.**
- A new verified anchor/table requires manifest update + gate + docs/wiki/memory sync in the
  same turn (Documentation Priority Rule).

1. Acquire sibling binaries (DOS **Mars Saga**, **Mines of Titan**) for cross-reference (local only).
2. **Fingerprint the engine**: match shared code by byte signatures, constants, table layouts and
   call patterns → a "shared vs game-specific" function map.
3. Reverse in dependency order, validating with Spice86 traces + the MCP harness.
4. Write the engine spec under `docs/engine/`.
5. Then map BattleTech-specific content (story/combat/economy/maps) on top.

## Subsystems (dependency order)

| # | Subsystem | Key questions |
|---|-----------|---------------|
| A | Memory model / startup | PSP/segment layout; segments resolved (`0x3858` UI, `0x1DE9` render, `0x2A0F` state); MS C startup `207F:2D82–2E3B`, alloca `2FDC`, heap `38FD/3874/38E2`, stdio `33D0/3580/366A`, kbhit `3BDC`; **no EMS/XMS/INT33**; protection screen |
| B | Resource system | `.CMP/.ICN/.MTP/.ANM/.BLD` formats + loader; the Westwood RLE |
| C | Rendering / viewport | **resolved 2026-12-17:** no viewport struct/set-clip/push-pop; scattered `1DE9` globals + per-call rect `B78A..B79C`; 4-plane VRAM pages `A000/A400/A800/AC00`; commit `245C/24D7`; `tB764`; asset staging `0260`/`0086`; text direct `03F5→00D5→2251` |
| D | Input | **keyboard only (no INT33 mouse code)**; `207F:0B8A` INT16 + negate extended keys, `1F3D:0259` ring buffer/ticks, `1E56:0D1D` normalize (arrows + W/A/D/X/Q/E/Z/C + numpad, S unmapped), `0800:218F` cursor dispatch; menu/cursor loop |
| E | Text | **resolved 2026-12-17:** `1E56` window/menu engine — descriptor table `[56DE]=0x29D8` (static EXE file `0x2B9B0` len `0x368`; live dump mutated), 16B records: x,y,w,h,fg,bg,cursorX,cursorY; menu records `0x90+id*16`: Yoff,width,rows,sel,+A,colour(+C; static menu1 rows 8/+C=0x0E), shapes `0x320..0x367` sentinel `0x00FF`; `0281` load/save, `0388` clear+cursor reset, `0004` 9-patch, `01E7` shape-run, `03F5` control text (0D newline, 02→bg, 06→fg, 09→cursorX, 13 pad, bit7 mask+stop), `07CB` scroll via 245C, `0AE5/0A3B` cell copy, `0B5E` highlight menu; `1543:0CDE` numeric editor; BLD ops `FE`/`FD`/`FA`/`F0`/`FC` map to select/clear/frame/cursor/inline text |
| F | Sound / music | PC-speaker sequencer `1FC5:0002` (DS:0x5008 table, DS:0x5006 bound), speaker helpers `207F:001C...00A9`, `204B` IRQ0/INT8 PWM player, wrapper `0800:19BF` gated `[015C]`; data format WONT_DO |
| G | Timing / animation | frame counter, ANM page swap, economy tick |
| H | Script / event system | BLD bytecode + `fn1CD3` dispatch (game-specific layer) |

## Immediate first steps

1. ~~**Resolve the memory model (A)**~~ — **DONE (2026-09-28, refined 2026-12-17)**: `0x2A0F` =
   game state; `0x1DE9` = render/config data; `0x3858` = UI/viewport globals (selectors at
   `DS:0x53A0`).
2. ~~**Recover the viewport workflow (C)**~~ — **DONE core (2026-12-17)**: no canonical viewport
   struct/set-clip/push-pop; VRAM pages + plane proof + commit/text pipeline mapped live.
   See [`docs/engine/viewport.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/viewport.md);
   remaining opens listed there (object-layer paint micros, live-only message placements, exact `2B87` colour combine).
3. ~~Acquire Mines of Titan and begin fingerprinting~~ — **DONE** (see Progress below).

## Progress

- **2026-09-27**: Acquired the authentic DOS **Mines of Titan** (`TITAN.EXE`, Westwood/Infocom 1989,
  PLINK86 overlays) and stashed it under `original/siblings/` (gitignored). First cross-binary
  fingerprint vs BattleTech found **39 shared engine runs, 3451 bytes** (two clusters: a core
  module at `UNBTECH ~0x1EC–0x1FC` ↔ `TITAN ~0x0C5–0x0EF`, and another at `UNBTECH ~0x3A–0x3F`
  ↔ `TITAN ~0x18–0x1A`). Full table in `docs/engine/fingerprint-mines-of-titan.md`.
- **Packing checked**: `BTECH.EXE` is EXEPACK-packed (unpacked via `exepack.exe`); `TITAN.EXE` is
  **not** packed (no EXEPACK/other packer signatures; data tables byte-identical) — so the
  fingerprint is valid.
- **First shared engine routines identified** (rendering segment **207F**): the VGA **write-mode-2
  blitter** (`fn207F_0313` family — `mov dx,0x3CE; mov ax,0x205`), the 2-bit mask expansion
  (`207F:0A49` — `mov dx,0xF00F`, masks `C0/30/0C/03`), and a framebuffer scroll. Confirms the
  shared graphics/text core uses **VGA/EGA planar 4-plane primitives** (read-map-select plane reads, write-mode-2/set-reset, 2-bit mask expansion, page scroll). It is not mode-13h-only: the live BattleTech session runs EGA BIOS mode 0Dh (320×200×16, 4 planes); TITAN may use the same primitives in its own adapters. See `docs/engine/fingerprint-mines-of-titan.md`.
- **Shared-function map (25 functions)**: mapped every shared byte-run to its Reko function.
  25 functions are shared with Mines of Titan, concentrated in the **graphics/text subsystem** —
  segment `207F`, the text/window renderer (`1E56`), and border/config (`1F3D`). **Correction
  2026-12-17:** the 25 shared functions mix the **MS C 5.x runtime** (alloca/stdio/heap/
  32-bit shift/kbhit/retrace) with Westwood planar/text code (`0313`, format-02 RLE `2368`,
  `01D7/022A`, `1E56` window/text); the CRT matches are compiler artifacts, not shared
  Westwood engine. `1F6F` has no code in Reko; real coordinate primitives are `207F:0971/
  1314/1DF8`.
- **Scope of the shared core**: lowering the match threshold found no new segments — the shared
  surface is Westwood planar graphics/text/window code plus shared MS C runtime static code
  and data tables (no `1F6F` segment exists in Reko).
  **Loader / RLE / input are NOT shared** (Mines of Titan packs resources into `DISK*.DAT` archives
  vs BattleTech's individual files), i.e. Mines of Titan kept the renderer but evolved the loader.
- **Combat encounter flow documented** (`docs/combat-system.md` §22): world-map random encounter →
  setup prompts (Engage? / computer-fight? / messages / graphics) → tactical command menu
  (Walk..Begin Fight) → combat messages (miss / hit location) → Flee ("You have eluded your enemies!").
  Live combat data confirmed in segment `0x2A0F`.
- **Memory model (subsystem A) refined**: runtime data segments identified — `0x1DE9` world-map/render
  data, **`0x2A0F` game state** (state/credits/story/units/flags), `0x3858` UI/viewport struct. The
  `bt_*` MCP tools were fixed to read each structure from its correct segment (was reading all from
  `0x1DE9`, hence zeros). See [Open Questions](Open-Questions).
- **Mars Saga (1988) DOS is unavailable**: archive.org's `msdos_Mars_Saga_1988` item is mislabeled
  (contains Mines of Titan), and the `MarsSaga_449` ISO is a DOSBox bundle that also only ships
  Mines of Titan. Genuine Mars Saga is **C64 / Apple II** (6502) — not byte-fingerprintable against
  x86. So Mines of Titan is the only x86 sibling for now.
- **Viewport workflow (subsystem C) consolidated** into `docs/engine/viewport.md`: the mode-selected
  viewport (`w4FBA` per-mode tables `a4FC4`/`a4FCC`/`a4FD4`), the clipped filled-rectangle primitive
  (`fn1F3D_031C`), border dispatch (`fn1F3D_06C3`), the `tB764` blitter, and the 3-pass pipeline.
  **Runtime segment RESOLVED**: the game switches `DS` — `0x1DE9` = map/render data, **`0x3858` = UI/viewport
  globals**. Captured live (breakpoint on `fn1F3D_031C` @ `0x18EBC`): `w4FBA=3`, `w4FBC=1`,
  `a4FC4=[3,1,7,0]` (X alignment mask), `a4FCC=[0x1FC,0x1FE,0x1F8,0x1FF]` (end-X mask),
  `a4FD4=[2,1,3]` (3 words; old `[2,0,1,0]` value was wrong 2026-12-17). Runtime mapping
  `runtime_phys = file - 0x1C30` (`file 0x1AE93 → runtime 0x19263` for `06C3`).
- **2026-12-17 — viewport / inner-engine uncover pass 1 (canonical: `docs/engine/viewport.md`):**
  Live plane-select dump (`GC[4]=0..3`) reconstructs the 320×200 screenshot **64000/64000**
  exactly: VRAM aperture `A0000-AFFFF` is 4 bit-planes sharing every offset; pages `A000`
  visible, `A400` 256×16×16 4bpp tile atlas, `A800` staged image, `AC00` 4-plane map
  composition; `B800` CGA-only. Geometry: map cols 13..39 (27 B=216 px), left panel cols
  0..12 = 104 px (`0x50` is only the CGA `0163` decode width). No canonical viewport
  struct/push-pop; render state = scattered `1DE9` (Reko `246C`) globals + per-call blitter
  rect `B78A..B79C`. `w4FBA` at `0x3858:0x4FBA` (not `0x569E:0x00FD`); `w4FBC` read only in
  `1F3D:049D`'s CGA decode tail; `tB764` set only by `2CE1` (live EGA=2); `24D7` mode 2
  sets GC `0x0105` = **write mode 1** 4-plane latch copy (old "write mode 2" wrong);
  `18EF` sets GC `0x0205` + bit mask 0; text `03F5→00D5→2251` writes directly to `A000`.
  Fingerprint updated: shared Westwood core = planar graphics/text primitives (not
  mode-13h-only); FASA is only a trademark string. Docs/wiki/WIP/megamemory synced.
  Remaining: live adapter matrix, `1C83` per-tile count, `0377/28EB/2A93` object layer,
  `275C` full decode, `w4FBC` CGA-only decode tail, `w3988`/`w37FE`, stats View A/B closed,
  combat UI/message pipeline and `40B4` path-step array verified 2026-12-17 (no fog grid).
  Pass 10 closed the static data tables (View A/B bars/palettes, descriptor pointers, path glyphs
  `3B06`/masks `3B12`, `7AD` path cost).


**Progress (2026-12-17 pass 4 — engine-map audit):**
- **MS C runtime mapped:** startup `207F:2D82–2E3B`; argv parser `207F:3000`; `2FDC` alloca/`__chkstk`; stdio `33D0` fopen / `3580` fread (CRLF/^Z) / `366A` fgets-like / `3356` fclose / `3308` error; heap `38FD/3874/38E2/3A5E/3ACC`; 32-bit right shift `3EC4`; kbhit `3BDC` (INT21 AH=0Bh). No EMS/XMS/INT33 calls exist.
- **Input:** extended key negation is in `207F:0B8A` (INT16h); `1F3D:0259` buffers at `[56F4]:39F8`, maps 0x68→0x48, waits ticks via `1F3D:0006` (0x1E after 0x48, else 1), calls `3BDC`; movement handlers are called by `0800:218F`, not 0259.
- **Timing/palette:** `1F3D:0006` → `207F:0B40` retrace wait (3DA bit3); `1F3D:0525` is a **16-colour palette loader** (Tandy `2B45`, EGA `022A`, MCGA `207F:0FEE` INT10 AX=1010h), not an anim tick; stats animation passes DS:0x1348/0x1358 palette tables.
- **Corrections:** `1F3D:0FEE` does not exist (207F:0FEE); `135D` has 13 ordinary functions and no `DISP/LOAD/INIT/CLEAR` +0x10/+0x20/+0x30 dispatch table; `fn1F6F` absent; sound sequencer `1FC5:0002`/`204B`; all docs/wiki/megamemory synced.

**Progress (2026-12-17 passes 5–9):** marker/object layer verified (`183B:27C9` fields `D457/D497/D4D7/D517`, D4D7=X, D517=Y, 9 call sites, 2A93 cull math, descriptor table `[539E]+39FA` from `1F3D:070A` heap alloc) and stats/status View A/B layout closed (View A `3D40/3FAE` 24×40 map-cell grid + strips/fog, no BTSTATS; View B `1467/1AFE` BTSTATS load + exact field/bar coords, `174C(x,y,armor,aux)` bottom aux/upper armor, `1858` fill-from-index). See `docs/engine/viewport.md`.

**2026-12-19 world-map render slice audit (read-only):** `1314`/`13D9`/`18EF` are
`207F` routines (no `fn0800_1314`); runtime `1DE9` maps to EXE file base `0x1FAC0`.
Static anchors corrected (earlier audit off by 0x400): `TABLE_1DE9_209D` file `0x21B5D`
len 64 sha `e3a878f2…`; `TABLE_1DE9_211D` file `0x21BDD` len 32 sha `513e0371…`;
`TABLE_1DE9_213D` file `0x21BFD` len 32 sha `d81bed15…` (byte-identical to tracked runtime
map segments; fixture anchors added). Verified EGA pipeline: `207F:1314` → `207F:18EF`
(13 tile rows × 13 full tiles + half-width side byte from `A400` into `AC00`; 182 calls; `1C83=13`, `1BDF=13 iff Y odd else 0`,
`1B71=156/169`; **tile=prop** (A400+prop*32; old audit prop>>3 wrong), stride 0x28) → `1F3D:06C3`→`245C`/`24D7` commit cols 13..39
to `A000`; no RNG; `0800:051B` marker/unit layer separate; EGA left-panel writer OPEN.
C gaps: `13D9/1314/1DF8` exist but 0x3000 raw cap too small for world grid1 `0x90..0x9F`
(needs 64K segment); missing `18EF` composer, `A400` atlas/`0260`, planar→chunky, 24D7
plane wrapper, `phase_render` world call (heartbeat); `world.c` discards raw MTP bytes.
OPEN decode links: A400 source chain (0/240 naive layout), `0x424/0x664` population,
left panel, cursor/unit/marker overlay, movement/scroll, palette loader `1F3D:0525`.
Proposed W0 shared map-window core 64K → W1 `18EF` composer/commit/chunky → W2 CLI
`--render-world MAP1 OUT.ppm` + optional `phase_render` hook → W3 capture diff. Reference
live hashes (not gates; 11:55 has no cursor; input-side v2 cursor 0x0215/0xC033 mismatched):
AC strip `0x97f0ee3e`, full chunky `0xfa1baa06`,
map region `0x3622a872`, left panel `0xa50bcf3d`, A400 `0x65552d71`; 11:39 plane set
incoherent (must not pair). Docs `engine/viewport.md`/WIP/AGENTS synced.

**2026-12-19 world-map deep audit (A400 atlas + block grids + fixture plan):** `063B` reads
raw[2:] → `049D` fmt1 `22F8`/fmt2 `2368` → 32000 B nibble → `0260` expands 0x1F40 source
bytes into 4 EGA planes 0..0x1F3F (8000 B/plane = 250×32 B tiles; tiles FA..FF stale); tile
index is linear 32-byte planar/128-byte nibble chunks. `MAP*.MTP` never reaches A400;
**world A400 = BTTLTECH.ICN** via `0800:4621`/DS:0xA9A; `MAP.ICN` (`135D:055A`) is the
overhead/star-map atlas; `0800:240B`/`0A9F` overwrites 10 animated tiles DS:0x4B0
`57 58 59 5A 5B 69 6A 6B 6F 71` when [3988]==0. Independent proof: BTTLTECH decode+0260 vs
coherent 11:55 live A400 planes 0/1/2/3 differs **0/9/4/2 bytes**, all in animated tiles
105/111/113. Live A400 hash `0x65552d71` is FNV-1a over the four live planes × 0x2000
in plane order (re-verified; earlier test used wrong FNV basis). Block grids: nine 0x40 cells 1DE9:564..7A3 via DS:0x170; `0x664` primary
center; `0x424` shadow center is bit7-cleared copy of 0x664 via 1886+11BB (`value-0x80` at
0x1CEC3 bytes `8A D8 80 EB 80 C3`); `0800:2DA8` ramp 0x90++ writes arg6=4; `104E/0BFB`
segments static tile-type/region map 1DE9:B0B (768 B, 703 nonzero, file `0x205CB`, fixture
anchor `TABLE_1DE9_B0B_TILE_TYPES`, matches runtime segments). No MTP raw-tile→grid-code
mapping; 0x424/0x664 zero in EXE; exact grid population OPEN. W2/W3: capture full 1DE9 64K
(or subset)+A400/AC00/A000 planes+cursor A44B/A44D+w5800 phase+adapter on fresh MAP1 fixed
cursor animation parked; 11:55 `map_plane{0..3}.bin` coherent (11:39 incoherent
15877/21600); no cursor with 11:55 planes; reference hashes chunky A000 `0xfa1baa06`/map
`0x3622a872`/left `0xa50bcf3d`/A400 `0x65552d71`/AC strip `0x97f0ee3e` all reproducible
from the coherent 11:55 set (AC strip = per y,p `AC00[p][y*40+13:y*40+40]`). Cursor
`0x0215/0xC033` is recorded input-side in live-capture4/base_cursor + ai_round_game5_v2
(not paired with 11:55 planes; v2 cross-pair fails 24 803 plane bytes). No full 64K 1DE9
artifact exists. Order: W0 →
W3a capture-first → W1a ICN/0260 gate → W1b composer/commit/chunky → W2 CLI/world hook →
later 104E/0BFB grid. Routine file offsets in audit sometimes off by a few bytes; pin by
bytes/labels. Docs viewport/file-formats/WIP/AGENTS synced.

**2026-12-19 world render W0/W1 landed (`aa362d1`):** new `map_window.c/.h` 64K segment
core (`map_window_13d9/rebuild_1314/base_1df8/base_calc`; 16-bit offset wrap/bounds guards;
battle wrappers delegate, `battle_map_13d9` public; private `MAP_WINDOW_EMBEDDED` copy in
battle.c for playtest helpers). `render.c/.h`: `render_world_compose/compose_stats` (exact
182-call `18EF` walk: wrappers push/pop DI, `1C83=13`, `1BDF=13 iff Y odd else 0`,
`1B71=156/169`, GC[5]=2/GC[8]=0 latch 4-plane byte copy, **tile=prop**, only cols 13..39/
rows 0..199 written), `render_world_commit` (24D7 mode2 clamp, 4-plane 27 B/row×200 copy),
`render_planar_to_chunky`. Live A400/AC00 capture X odd/Y odd: 155/156 body blocks exact
A400 tile copies tile ids 15..249 (observed not gate). New group 36 `selftest_world_compose`
(36 OK data/no-data; 35 prior groups/26 BLD pins unchanged): W0 64K grid1 0x90/0x9F/0x3000
cap guard/edges/wrapper parity/guarded 1DF8; W1 five cursor parities vs literal reference
walk, call census, exact coverage/no strays, commit, chunky. `phase_render` still heartbeat;
W1a then landed `ffc9157`; W2 CLI/hook, W3 capture remain open. Docs viewport/WIP/README/PLAN/AGENTS synced.

**2026-12-19 block-grid derivation audit:** byte-exact fresh MAP1 frame is **NOT derivable
from shipped data alone**. `1DE9:B0B` is 768 B static (old 24×24 label inconsistent; geometry
OPEN; block-corner stride 0x10). `207F:104E` reads a 4×4 corner window at `0xAFA+wArg04` =
`B0B+(wArg04−0x11)` (world `wArg04=(A44B|A44D)>>8`); nine 0x40 cells at `0x564+0x40*k` come
from overlapping 2×2 groups. `0BFB` midpoint-subdivides edges (`0D07` top/bottom, `0D79`
left/right, `0DF8` interior ring) with dither `[0x9FB+[0x9F9]]`, storing high nibbles only.
Live cursor 0x0215/0xC033 → w=0xC2; Python replica matches NW corners and top row/left
column **68/72 each** (4 misses = 4×4 party marker in centre cell 4). **Blocker:** `0800:50C8`
fills 0x100-byte dither table `1DE9:9FB..AFA` from RNG at main-loop entry (one draw/byte;
play-history dependent, not shipped constant; zeroing changes 7/9 top edge, 8/9 left edge).
`0x664` gets 2DA8 0x90++ ramp (world arg6=4), `0x424` shadow via 1886/11BB (value≥0x80 →
value−0x80 else N/E/S/W bits); 135D:055A/079C overhead fill; 1314 reproduces live 0x7AD
576/576. OPEN: 0DF8 ring-walk, party-marker bounds local, 0x9F9 indexing past 0xFF, B0B
geometry, 0x101D overlap. Minimal W3a capture: 256 B dither 9FB..AFA + A44B/A44D + party
position/units + adapter/map + A400/AC00 (or full 64K 1DE9 for templates 0x301D..0x341D/
MTP 0x101D); derive 0x564..0x7A3/0x424/0x7AD to check. Needs map_window 104E/0BFB/0D07/0D79/
0DF8/1886/11BB + 2DA8 marker helper with explicit dither parameter; world.c keep raw MTP
bytes. **Correction (2026-12-22):** real fresh new-game cursor is `0x0C45/0xC019` (MAP1 tile
34,12); old `0x0C3C/0xC04F` is building-entry staging. Normal new-game dither is deterministic
from EXE seed `04 03 02` + 256 draws; 0x664/0x424/0x564 derive from MAP1 load + static B0B;
capture still recommended until `104E/0BFB/0DF8` implemented. Owner decisions: fresh MAP1
cursor vs post-training, staged dither vs boot RNG replay, capture 0x3000 vs 64K. Docs
viewport/main-loop/WIP/AGENTS synced.

**2026-12-19 world render W1a landed (`ffc9157`):** `render.c/.h` adds
`render_expand_0260` (exact `207F:0260`: CX=0x1F40 iterations, 4 source bytes -> one byte
per 4 planes 0..0x1F3F; pixel bit p -> plane p; tile-linear 32-byte planar/128-byte nibble
chunks; tiles 0xFA..0xFF untouched), `render_icn_load` (`1F3D:063B` validates u16 prefix
`<= raw_len-2` and reads raw[2:] + `1F3D:049D` fmt1 -> `decode_row_major_22f8(raw+3,
prefix-1)`, fmt2 -> new exact `decode_col_major_2368` in assets.c/.h), and
`render_a400_from_icn` (page tail 0x1F40..0x1FFF caller/stale). Legacy `decode_col_major`
is NOT exact vs `2368` (BTTITLE.CMP exact FNV `0x5e04241e` vs legacy pin `0x0ab25950`);
old ring-2 fmt2 pins preserved untouched. fmt2 exact by ASM but no shipped fmt2 ICN live
gate. Live gate: shipped BTTLTECH.ICN decode+0260 vs coherent `viewport-live/map_plane{0..3}.bin`
A400 differs **0/9/4/2 bytes** in planes 0/1/2/3, all in animated tiles 105/111/113; decode
FNVs BTTLTECH `0xc3537ad1`, MAP `0x8c561185`, STARLEAG `0xb83e5cdc`. New group **37**
`selftest_world_icn` (37 OK data/no-data; 36 prior groups/26 BLD pins unchanged):
hand bit-order vector, tile-linear vs screen-row, literal reference walk, source tail to
0x1F3F, untouched 0x1F40..0x1FFF, ICN NULL/short/zero-prefix/truncated/unknown-format
rejects, prefix-bounds-stream, fmt2 routing, `2368` wrap/negative-repeat/16-bit zero count,
file-backed BTTLTECH header/FNV/live diff, MAP/STARLEAG. HARNESS/OPEN: live-artifact paths
loud-skip when absent; `render_icn_load` stricter than `049D` (fmt1/2 only, truncated
rejected); W2 CLI/`phase_render` hook, W3 dither capture, A400 block grids/left panel OPEN.

**2026-12-19 L-AI-3b + C1 audit:** canonical docs `combat-system.md` §20.3e/§20.3f. C1
spawner `0DAB:0D3D` stage/RNG/placement decoded; static template table corrected (EXE
DS:0x2DF8 → LOCUST/WASP/STINGER, not runtime-allocated); fixture anchors added
(`SPAWNER_0DAB_0D3D`, `MECH_TEMPLATES_27E8`, `DS_2DF8_enemy_template_ptrs`,
`DS_2CF4_equip_index`, `DS_0150_terrain_gate`, `RNG_SEED_4FC0`). L-AI-3b death prompt/
`0800:4DC7` restart (exact state + 8 raw RNG draws), `04F9` salvage grant (actor max Tech,
2 draws/marker attempt, story copy), weapon swap/C6EB address quirk (`C6EB+0x11*slot` =
story0..7 +0xB, GAME5 bytes verified). Next builders: L-AI-3b1, C1a. No code changed.

**2026-12-19 W3a capture feasibility audit (read-only):** no existing artifact is a complete
W3a capture. Outputs-only 11:55 `viewport-live/map_plane{0..3}.bin` (coherent 4×64K; FNV
f9e43459/3958c23a/b224948f/81ddc098; AC00==A000 strip 21600/21600; A400 65552d71/chunky
A000 fa1baa06/map 3622a872/left a50bcf3d/AC strip 97f0ee3e reproducible; prop only 155/156
body match at X odd/Y odd; no 1DE9/cursor/party/adapter). Inputs-only live-capture4/v2
(1DE9 0..0x2FFF, cursor 0x0215/0xC033, dither, grids, party; no VRAM; with EXE 1DE9:0x3000
reproduces 1314 576/576, blocks 9/9, 0x2CD..2D2 6/6). Do not pair 11:39 planes, live-snapshot
11:24, mode13, renders/* (ac00.bin is 1DE9:0xAC00 phys 0x28A90 not composition seg 0xAC00
phys 0xAC000; render_capture.py/render_diff.py AC00 gate wrong buffer; a000.bin mode-13h
linear top 32768; no full segment). Minimal W3a = one paused same-frame dump: 1DE9 64K +
2A0F 64K + four GC[4]-selected VRAM planes (IO 0x3CE/0x3CF) + regs/mode/palette/screenshot/
meta; render_capture.py cannot do it; headless Spice86 feasible but repo dll stale (2026-11-07
vs newer MCP source) and audit did not run it. Proposed fixture `/mnt/data/opencode/
w3a-world-map1/` (seg_1de9/seg_2a0f/plane0..3/meta/explain) or tracked JSON; verify_fixture
structural checks + C future-group `selftest_world_capture` G1 1314 (satisfiable from v2),
G2 18EF vs captured AC00 except pinned explain cells, G3 commit 21600/21600, G4 chunky FNV
per capture, future G5 grids from B0B+dither. OPEN 0DF8 ring, 9F9 past FF, B0B geometry,
0x101D overlap, marker-overlay 0800:051B geometry, renders ac00 identity. Owner decisions:
fresh MAP1 vs GAME5, 64K vs 0x3000, stage dither vs boot replay, tracked vs local, cursor
parity. No code changed; docs viewport/main-loop/WIP/wiki/memory synced.

**2026-12-21 L-AI-3b1 death prompt + `0800:4DC7` restart landed (`41e85fc`, group 38):**
loop.c/.h/state.h/bld.h/main.c (+528/-8). APIs: `LoopDeathPromptCb` (party_wipe/name/user;
nonzero Yes), `LoopDeathPromptResult` SKIP/CONTINUE/EXIT, `loop_death_prompt(GameState*,
BldState*, cb, user)` exact gate `[014A]==0 || [01A8]!=0`, name `C614[0]==FF ? "Jason":"Rex"`,
Yes->restart, No->w0152=1, continue iff w0152==0; `loop_restart_new_game(GameState*,
BldState*)` exact 4DC7 vector + exactly 8 raw draws from shared roller (`rng_draw_from`
exposed; `rng_draw` wraps &g). `[01A8]` = existing `BldState.menu_sel[0x11]`
(`BLD_MENU_SEL_01A8`); `D562=D55E+4` -> `d55e[4]`; new BldState fields d517[64], d557,
cache_45de[33], d138[6], pos_396c/3978/409a/40a6[12], ui_53d0_64/fc, ui_53b0_398e,
ui_53ec_374a and GameState.b4621. D452..455 map to room.stored, story/units/state[0..0x63],
credits/holdings/cursor/thresholds, slot byte arrays; `[0152]` untouched. `loop_run`
deliberately unchanged (inline gate would alter existing BLD/world pins). New
`selftest_loop_restart` group **38** (38 OK data/no-data; 37 prior groups/26 BLD pins
unchanged): gate truth table, Jason/Rex, Yes/No, NULL=Yes, sentinel-filled vector, 8 draws
from actual roller/end state, explicit-GameState by-value isolation, twin determinism,
`[0152]` untouched. HARNESS/OPEN: callback UI/presentation calls, GameState/BldState mirror
segment identity, 12-vs-24-slot mirrors, roles of 45DE/D138/[53D0]/[53B0]/[53EC]/[4621]/
D557-hi, second `[0152]` writer, loop wiring. Gates clean 0 warnings/38 OK data+no-data/
ASan+UBSan/209/ai/full-loop strict/ledger/live_shots(4 notes,7 controls)/fixture/bld_tools
green. Docs combat-system §20.3f/main-loop/WIP/README/PLAN/AGENTS/wiki/memory synced.

**2026-12-21 C1a enemy spawner library landed (`a12fb6d`, group 39):** new spawner.c/.h,
battle.h/c mirrors (`story[8][0x7D]`, `unit_40a2[16]`), main.c, Makefile/CMakeLists.
`battle_spawn_enemies(BattleState*, u8 rng[3], BattleSpawnResult*)` implements exact
`0DAB:0D3D` stages 1-6: 1314/1DF8, 4 origin draws, clear slots 12..23, records 8..15
(7×RNG&3 weapon sum → DS:2CF4, 2D6 19DD/19F3 rejection, C615/C623/C616/C618/C621/C622),
story 4..7 (%3 template copy, party story i-4 guard, D55E[8+i]), shared 17-col infantry
scan, mech 11F5 extra x++/counter++, 9-col x+=3 advance, second-cell `(x ^ A44B)&1`,
packed transforms, exact failures; static LOCUST/WASP/STINGER 125B templates (FNV
74BF06D6/1059981C/CAC424B6), equip table 22B, t0150=0x55, HARNESS cap 0x10000. Pin confirmed
by independent literal reference walk: 92 draws/6 rejections/end RNG DB D6 35/records
10,13,15/story7 WASP/D55E[15]=0x92/active {15,18,21,23} at (0x020B,0xC03F)/(0x0207,0xC03F)/
(0x0208,0xC03F)/(0x0209,0xC03F). Correction: party story 3 empty → 91 draws; party story 0
empty → still 92 (story4 gate even). OPEN: 40A2 consumer/C620 band/D55E/pathological
termination/sprite link/slots4..11, 28DB trace, C1b integration into 183B/loop.
`selftest_combat_spawner` group 39 (39 OK data/no-data; 38 prior groups/26 BLD pins
unchanged). Gates clean make/CMake 0 warnings/ASan+UBSan/combat_diff 209/209/AI/full-loop
strict/ledger/live_shots(4 notes,7 controls)/fixture/bld_tools green. Docs combat-system
§20.3e/WIP/README/PLAN/AGENTS/wiki synced.

**2026-12-22 L-AI-3b2 salvage + swap subset landed (`bbcb104`, group 40):** battle.c/.h/
main.c. `battle_salvage_gate` exact 183B:117C..124C 4-bit gate; `battle_salvage_wrecks`
exact 0DAB:04F9: actor signed max `(s8)(+9)` strict > from 0; qualified record Yes/No;
2 raw draws/attempt `k=(d1&3)+12*(d2&1)`; 16 marker wrap-scan/clear/count; `src=k>=12?k-8:k`;
refusal gate `(story[src][0x75]==3||[0x76]==2||[0x1F]==0)&&maxTech<4`; grant story copy
1..0x7C, byte0=wreck_type[src], [0x79]=record i, rec[0xC]=dst, units[dst].d55e, [0x76]/
[0x75]=1, [0x20]/[0x1F] set if zero; no credits. `BattleLootResult` `weapons_flag` +
`c6eb_bytes[8]`; `battle_loot_apply_swaps`/`battle_weapon_swap_15e6` 094B tail: C625!=FF ->
15E6 per 395C marker; C625==FF interactive compare; occupied <=1 direct C61F=arg else menu
chain/duplicate/cancel. **Corrections:** literal C6EB+0x11*slot = story[0] offsets 0x0B,
0x1C,0x2D,0x3E,0x4F,0x60,0x71 then story[1]+0x05 (not story[slot-4]+0xB; GAME5 20 00 FF 22
22 02 FF 4E); C6EB compare file 0x9851 not 0x9852; 15E6 multi-unit does not write C61F;
save body game-state runtime segment 0x2A0F (selector 0x2892+0x17D), not 0x3092. HARNESS:
callbacks/text/menu, 16-word no-marker guard, story_hi[4][0x7D] slots 8..11. OPEN:
C743/C744/C799/C79A/C79D meanings, C6EB flag semantics, bit7 window meaning/writer,
story 8..11 identity, menu geometry, C625/C620 aliases. `selftest_battle_salvage` v45 group
40 (40 OK data/no-data; 39 prior groups/26 BLD pins unchanged). Gates clean make+CMake
0 warnings/40 OK/ASan+UBSan/combat_diff 209/209/AI/full-loop strict/ledger/live_shots(4
notes,7 controls)/fixture/bld_tools green. Docs combat-system §20.3f/WIP/README/PLAN/
AGENTS/wiki synced.

**2026-12-22 slice 1B Training quiz/opening (`737b084`, group 42) + pacing (`cecc79e`):**
`training.c/.h` implements `1467:08A8` quiz and TRAINING.BLD opening through `F5 01` with
persistent new-game BldState carry-in/sync-back; `--quiz-cracked` selects local patched
semantics (default pristine). Real Xvfb/SDL user-play verified full walk→prompt→quiz→fail/
cooldown/`We haven't prepared…` and cracked pass→greeting/No/Yes brief→mech menu→Wasp→
mission fail→back. `plat_wait_retrace` paces SDL loop to ~70 Hz (`1F3D:0006(1)`) and UI
cleared between world/BLD while map renderer OPEN. Boot/title audit: `INFOCOM` 700 retraces
or key → `BTTITLE`/border/tinyland/mechshap/ANIMATE/BTTLTECH + dither → `WWOODBT.SIF` music
wait → `4DC7` → first-time/load prompts (window 6/3) → `0000(0)` → `O15.ANM` window 4
(fixed caller `0800:0023`, 6 frames, ~146 retraces) → MAP1. `WWOODBT.SIF` = PC music
sequence; `ANIMATE.ICN` = map-tile animation source; O15 not an orphan; prompt precedes O15.
Docs main-loop/combat-system/story/anm-format/file-formats/memory-map/WIP/README/PLAN synced.

**2026-12-22 master completion plan + unknown register (docs `3da5600`):**
[`btech-c/PLAN.md`](https://github.com/velteyn/UnBattletech/blob/main/btech-c/PLAN.md)
defines milestones M0–M7 with exit gates: M0 capture/bench rails + tracked unknown IDs; M1
ANM/title presentation (`INFOCOM`→`BTTITLE`/dither→`WWOODBT` music wait→first-time/load prompt→
load menu/O15) + live original save load/save; M2 block grids/`phase_render` map + sprites/
2-frame walk/traversal; M3 natural spawner + combat residuals + presentation/loop wiring;
M4 `0FDC:0629` grading/all eight missions + every building/campaign branch; M5 economy/
equipment/character + complete save mapping; M6 remaining ANM/UI/audio policy; M7 scripted
full campaign + GAME1..6 load→save/original-emulator acceptance + release gates. §5 lists
stable unknown IDs (`U-START/SAVE/R/B/C/E/A-*`) with required closure artifact per item;
current baseline 42 OK groups / 209 combat corpus / full-loop strict / ledger exact, world
map visual renderer + live save load still OPEN. Plan rule: no milestone on code alone —
only evidence artifacts + real SDL user play; unknown closed / HARNESS / out-of-scope.

**2026-12-22 audio policy decided (user-directed, docs audio patch):** sound is a small part
of the game and will be reproduced in **rudimentary SDL2 square-wave form** from original
data — `WWOODBT.SIF` title stream (`204B:0298` PC tick path) and the already-decoded
`DS:0x5008` cue table (`0800:19BF`/`1000:7C52`, cue 1..18; 3-byte tones + `0x3E9..0x3EC`
commands) + `E4` hooks. SDL2 audio queue/device callback with a tiny `{freq=1193182/divisor,
duration_ms}` event player; `--mute`/no-device/headless falls back to silent; exact
PC-speaker PIT/IRQ/Tandy/SN76489 timing is HARNESS/out-of-scope. Selftests verify SIF/cue
parsing and event order without an audio device; real play checks audible title music/cues.
See `btech-c/PLAN.md` "Decided audio policy" + M6.2, `main-loop.md` boot note,
`combat-system.md` §28.1.

**2026-12-22 plan-file consolidation:** the temporary `docs/complete-rebuild-plan.md` was merged into the existing canonical C plan `btech-c/PLAN.md` (Part I master completion plan M0–M7 + unknown register + audio policy; Part II historical ring/slice record), eliminating duplicate plan docs. `docs/complete-rebuild-plan.md` no longer exists; the Godot `docs/rebuild/roadmap.md` remains frozen historical, `docs/WIP.md` owns live open status.

**2026-12-22 M1.1 ANM decoder/player landed (commit `3aa340c` cherry-pick `a95f551`, docs `3701d8f`, `998dc30`, group 43, 43 OK):** new `btech-c/src/anm.c/.h`: exact XOR-delta RLE decoder `207F:23EC` (0xF20/frame; literal/repeat/BIG-ENDIAN extended count; running XOR; consumed bytes incl. truncated run), frame count timing (`anm_frame_delay = ((hdr[0x20+idx]*hdr[0x32])*3)>>2`), header-stop player count (`0800:4A4F`), `48B7/1AFD` gate/timing/player state machine (one raw RNG draw, pre50/post60, index8 7 passes), nibble→pixel + clipping draw, O15 window4 88×88 at (8,8), CLI `--render-anm`. **Count correction:** complete/playable ANM frame counts = leading nonzero header-byte run = player frames: O0..O21 = 18,14,29,12,13,8,31,6,3,12,5,6,11,3,9,6,7,1,1,1,1,1 (old table was run+1 incl. trailing partial frame); O15 6 frames/delays 6/100? pre50+post60=146 retraces, frame FNVs EB75A3A3 3730B70F 9E1FD873 01713B2F B45117FF 9D81C397. Independent Python reference `anm_ref.py` hashes; docs anm-format/combat-system/PLAN/README/WIP synced. OPEN: title wiring M1.2, exact planar draw `207F:0572/1E37`, RNG/mask detail. Gates clean make/CMake 0 warnings, 43 OK data+no-data (21 skips), ASan/UBSan/LSan clean, diffs green (combat_diff 209/209, full-loop strict, ledger 0/4, live shots 141/141, fixture/bld_tools).

**2026-12-22 M1.4 live GAME1-6 save load + capture/write subset landed (commit `b51a305`, 45 OK):** new `saveload.c/.h` APIs (`saveload_load_slot/path`, `saveload_apply/capture/capture_base/write_path`, `saveload_candidate/find_slot`); main `startup_load_slot_cb` wired to load menu rows 0..5 (`original/saves/GAME<N>`/`Game<N>`/root search; INFOCOM.CMP required). Maps units C614, story C724..CB0B (range corrected), D30C state + GameState aliases, D390 8×0x1A BldPosRec mapped fields (x,y,w4,w6,b8,b9; tails opaque), credits/holdings, D450/D451, stored D452..455, unit id, marker arrays D457/D497/D4D7/D517 + D557, cursor footer; post-load fixups + HARNESS 051B cursor staging; raw body retained so all six GAME1..6 load→capture→write byte-identical (unknown/opaque bytes preserved). GAME5 pins 57/{0,13326,0}/0x0215/0xC035/CHAMELEON/D450=1/D456=4/D557=14/threshold 0x0BB8. RNG not in save/not restored; no map id → MAP1 assumed (all shipped cursors fit). Real Xvfb/SDL route INFOCOM→title→N→load q→Yes→Down×4→GAME5→O15→loop verified. OPEN/HARNESS: invalid save DS:0601 message+keywait vs C stays menu; post-load 104E/2DA8/1DA8 redraw; [53D8]:3920/[53E6]:02F8; D346!=0 135D; visibility opaque (mapped M5.3d `d92a227`); D118/D138; pos_rec/state alias; action-menu Save/Load M5.3. Docs memory-map/WIP/PLAN/README/wiki/memory synced.

**2026-12-22 M2.1/M2.2 block grids + phase_render MAP1 paint landed (commits `465cf0a`, CLI fix `b95f11f`, 46 OK):** `map_window.c/.h` explicit-segment `map_window_stage_dither`, `map_window_104e_corners`, `map_window_0bfb` (0D07/0D79/0DF8), `map_window_104e` (9 cells+1886), `map_window_1886`, `map_window_11bb`, `map_window_block_ramp` (constants 0x2D3/0x324/0x564/0x9F9/0x9FB/B0B/0x424/0x664); `render_world_paint` = 1314→18EF→06C3/245C/24D7→chunky; `loop_world_render_init/paint/paint_frames/render_world_cli`; `phase_render` paints MAP1 when w014A!=0/world loaded/UI idle; `WorldMap.raw_tiles` retained for 0x101D; static EXE segment template; A400 cached from BTTLTECH.ICN. CLI `--render-world MAP1 --out FILE.ppm` seeds 50C8 dither 256 draws from 04 03 02 (fixed b95f11f; prior b417… omitted dither); PPM md5 688fcf0a154e33fee391133f71b5dd95, pixel FNV 85a1485e matching fresh paint. Verified: 104E subdivision list matches v2 capture byte-exact; B0B/dither pristine; 1314 v2 prop 576/576; dither FNV C4701A84; fresh MAP1 frame FNV 85A1485E deterministic/cursor-sensitive; coherent 11:55 hashes reproduced (A400 65552D71 diff 15 animated bytes; chunky FA1BAA06; map 3622A872; left A50BCF3D; AC strip 97F0EE3E; 24D7 identity 0 rows differ). Real Xvfb/SDL default title→prompt Yes→O15→visible MAP1 terrain; Right scrolls/paints. OPEN/HARNESS: fresh W3a capture differential; 0x9F9 index high-byte/fill values; B0B 2-D geometry; party-marker bounds/[53D0]:0x30+si table; left EGA panel cols0..12 (black placeholder); cursor/unit/marker sprites; tile/NPC animation; palette 0525; 0x101D overlap state; A400 cache/session; static template from EXE. Selftest group 46 `selftest_world_paint`; 46 OK data/no-data (34 skips no-data); make/CMake 0 warnings, ASan/UBSan/LSan clean, combat_diff 209/209, ai/full-loop/ledger/live_shots/fixture/bld_tools green. Docs viewport/WIP/PLAN/README/wiki/memory synced.

**2026-12-23 M6.2a sound cue sequencer + E4 hook landed (commit `da51c2b`, 47 OK):** new `audio.c/.h` loads `DS:0x5008` EXE `0x3F1B8` (18 entries; start words 0,10,20,30,40,50,71,88,112,122,132,156,173,200,252,273,294,304; zero fill 313), exact cue-entry resolver/command walker and `AudioTone{divisor,hz=1193182/div,ms,op,flags}` projection. Exact commands/order/divisors (cue1 sweep 500..1490 step10→2386..800Hz; cue6 8 events 596→119Hz; cue15/16 120/180 events; total 10153 capped 4096 stored). `loop.c` BLD `E4` event calls `audio_play_cue(arg0)`; main loads cue table at title hand-off/`--new-game`/`--world` and feeds SDL square-wave backend; public API for future combat `19BF` calls. HARNESS/APPROX: duration iterations×1µs nominal clamp 2–2000ms / 2s normalization; ops1/3/4 simplified CLICK events; `DS:0x15C` guard; runtime 0x5006=(w3FF4-4)/6 min1 calibration; exact PIT/Tandy timing OPEN. Docs combat-system §28.1/memory-map/main-loop/WIP/PLAN/README synced; 47 OK data/no-data (35 skips); make/CMake/ASan/UBSan/LSan/diffs/fixture/bld_tools green.

**2026-12-23 M2.3/M2.4 map visual audit (read-only; docs `5447cc3`):** canonical section appended to `docs/engine/viewport.md`. Per-spin world order `1314→18EF→051B→06C3`, `240B` every spin, `24C2` every 3rd; `1CD3:17C6` is BLD dispatcher, not renderer. `2A93` 64-marker layer formulas/cull/toggle (7C↔7D/7E↔7F) + `183B:27C9`; `051B` 8 party + 8 story + 4 fade layers, unit0 at px(208,96), formation tables file 0x3DBC6, fresh new game no cursor bracket and unit sprite appears next spin. Left EGA panel: windows 3/4 + `4CAC/4AA6/4BC1/1FDF` (BDC row13, pilot names col1, C-Bills row22/green 23), FNV gates `a50bcf3d`/`76b828f9`/`fa254ea7`/`af82112f`; strings/fonts all shipped. MECHSHAP 070A extraction 376 ids (0x92..0x9D 12×24×24), facing stream `1732` 16×8×8 file 0x2B4F0 is a 4-id cycle (not 2-frame); `240B` 10 tile animations ×3 phases source `3092:D582` OPEN; `24C2` NPC wander. Plan M2.3a world_panel → M2.3b MECHSHAP/0377/overlay → M2.3c anim/240B/24C2 → M2.4 traversal/passability/deep-water/formation; OPEN list (marker cull borrow, 070A roles, direction-label consumer, anim source, descriptor pass, palette DAC, W3a capture) recorded.

**2026-12-23 M4.1 `0FDC:0629` mission engine audit (read-only; docs `d964386`):** full flow in `docs/combat-system.md` §25.6.12. `0FDC` base file 0xB1C0 (`0629` file 0xB7E9), jump table `0FDC:086F` file 0xBA2F (args 0..9/>9). 0629 sets up mission (0D49 spawn), runs world-map inner loop (keys/retrace/240B/24C2/18EF/051B/06C3, gate warning 146B, corner/rubble/arg9 menus), then grades: arg0 timed corner+ticks<0xD7 (Locust −50), arg1 rubble no-hands vs restore + C61C+1 clamp3, args2..7 pass iff C724!=FF && [3992]==0; arg>4 C61B/C61C += RNG&1 when <4; 3772 → D310=1, D311 if mech!=FF, clear 3772; arg8 immediate; arg9 4-slot selection/third pick 48B7. 0D49 spawn (story[4+i] copy, fail count D30C[3] clamp6 + DS:165A, 5/3 RNG crit draws, display arrays, unit slot 8+i, reserve group a!=0 with 19DD/19F3 rejection RNG + stats), 134B cursor placement. TRAINING.BLD routing after F5 01: state[20]=FF, F7 04→raid 0x171F (48B7(9,1), D330=3F, state[13]=0), F7 01→pass table/0x0FDB or ADD state[3]→fail table 0xAA4; pass epilogue 0x1C66 increments state[0] then 0x1C69, fail 0x1C69 retry; briefings 0x219/mech menu 0xA3F. Corrections: timed/rubble/gunnery DO write stats (C61C/C61B random coin flips not combat wins); pass exact condition; fail count consumed by 0D49. Suggested mission.c/.h API/callback plan + tests + OPEN list in docs/WIP.

**2026-12-23 M2.3a world left EGA panel + O15 window persistence landed (commit `867ac43`, 48 OK):** new `world_panel.c/.h` (`WorldPanel`, init/set_o15_frame/clear_win4, `world_panel_draw` 4CAC, draw_unit 4AA6, draw_bar 4BC1, format_credits 3BD2+1FDF, fill/outline 01FB/031C, pilot name DS:1CA). Window3 (1,13,11,11) BDC at (9,13), up to 4 pilot rows col1 at rows 0x0E+2i, bars 6×14 at cols72/80/88 (outline 0E, fill 0A, damage overlay x74..76 col4), C-Bills row22/green width-10 row23; window4 (1,1,11,11) persistent O15 88×88 at (8,8). `loop_world_paint_full`, `phase_render`, `--render-world` include panel; startup draws panel after 4DC7/32B3, syncs O15 frames, prompt text retained during O15 (matches title_key). FNV gates matched: map_mcp/a50bcf3d, game5_loaded/76b828f9, title_key+O15 frame3/fa254ea7; walk1/af82112f SKIP (direction-label consumer OPEN). New full frame+panel pin C2029B6C (map-only 85A1485E kept), fresh panel pin 7DF2D70B. Real Xvfb/SDL prompt+O15+panel, MAP1+panel (C-Bills 35 after allowance), GAME5 load verified. OPEN: direction label, pilot ids>10, CGA branch live-test, damage overlay capture, other window4 writers; HARNESS periodic panel repaint/local descriptor table. Group 48 OK data/no-data (38 skips); make/CMake/ASan/UBSan/LSan/diffs/fixture/bld_tools green. Docs viewport/WIP/PLAN/README/wiki/memory synced.

**2026-12-23 M2.3b MECHSHAP 376 sprites + 0377 blit + 051B/2A93 overlay landed (commit `160141e`, 49 OK):** new `world_overlay.c/.h` APIs (`mechshap_load/load_sheet/desc/reset/loaded`, `world_overlay_blit` 0377 plane/bit/clip/row_trim, `marker_add` 27C9, `markers` 2A93, `units` 051B, `formation` 191B, `WorldOverlayState`). `render_world_paint_overlay` overlays AC00 between 18EF and 06C3 commit; loop loads MECHSHAP/uses overlay in phase_render/`--render-world`, panel preserved. Verified 070A header/data geometry with **expanded** 0572 staging (0xA0 pitch), all 17 ranges cover 376 ids; MECHSHAP 16918B fmt02 sheet FNV ADBB8393; 376 ids extracted; sprite FNVs 0x92..0x9D pinned. **Correction:** fresh sprite id is **0** (`D55E[0]=0`,`409A[0]=0`), not 0x92 (D55E=0x92 is BLD 0x1B); 4DC7 post-dither draws set only D55E[D]/[F]=0x92. Fresh pins: map-only 85A1485E unchanged, map+overlay 6508C370, map+overlay+panel 2D44F422 (CLI md5 4309a26b…), panel 7DF2D70B; diff base→overlay exactly 24×24 box at (208,96), reconstruction byte-exact. Real SDL player mech visible/pixel-identical at (208,96); Down scrolls, Up restores map+sprite to 0 diff (176 diffs vs offline frame were X11 mouse pointer); credits 35→50. OPEN/HARNESS: W3a fresh capture differential, marker cull borrow, [398E] pass/[3C42] treated desc0x92, D1F9 writer, 409A slots>12 treated0, CGA 28EB, GAME5 marker pin. Group 49 OK data/no-data (83 skips); make/CMake/ASan/UBSan/LSan/diffs/fixture/bld_tools green. Docs viewport/WIP/PLAN/README/wiki/memory synced.

**2026-12-23 M2.3c world animation landed (commit `4e90ba0`, 50 OK):** new `world_anim.c/.h` (`world_anim_stream_init/next`, `WorldAnimState`, direction/facing helpers, `world_anim_expand_0572/source_from_animate/tile_0a9f/apply/240b`, `world_anim_npc_24c2`, loop per-spin/arrow/ANIMATE/MTP staging/accessors). Corrections: 1732 `0xFD n` stores n at 396C+slot (direction marker) and returns next byte (no skip); `0xFE n` subtracts n from [1F6]; `0xFF` latent infinite loop bounded in C; facing table is 16 streams×8 B=128 B at file 0x2B4F0 (not 16×8×8); DS:25A 0x270+8d slots0..3 / DS:27A 0x2B0+8d slots4..B; 4DC7 ptr 0x270/0x27E8. **3092:D582 source closed:** Reko segment immediates +0x800 high; raw 0800:320B dx=0x2892; ANIMATE.ICN→049D nibble→0572 in place (0x780 words→0xF00 B)→0A76 to 2892:D582; phase0 0A9F on BTTLTECH A400 reproduces live 11:55 A400 0 diffs all 4 planes. DS:4B0 tiles verified file 0x3A660; direction-label consumer pinned 0800:00B3..00E3 printing DS:1AA strings (UI wiring OPEN). Pins unchanged 85A1485E/6508C370/2D44F422/7DF2D70B; group 50 checks D55E bases, 240B phase cadence, 57FE every 3rd, arrow stream advance with staged story slot. Real SDL arrows scroll (Left 249156 px); tile anim not observable on shipped MTPs; fresh party sprite doesn't walk-animate (story slots FF; exact). OPEN/HARNESS: 1631:0006 host cb, D1F9 writer, 240B/24C2 world path only, 3988 guard 0 producer, CGA 28A8, 409A tail slots 0, 4DC7 D55E-by-story/0x27E8 alias. Group 50 OK data/no-data (86 skips); make/CMake/ASan/UBSan/LSan/diffs/fixture/bld_tools green. Docs viewport/WIP/PLAN/README/wiki/memory synced.

**2026-12-23 M2.4 world traversal passability/deep-water/formation/scroll landed (commit `1dcc5ba`, 51 OK):** `world.c/.h` APIs `world_passable(prop,gate)` (strict `prop < gate`), `world_tile_prop`, `world_cursor_tile_x/y`, `world_deep_mask/slot/water` + `WORLD_DEEP_WATER_MESSAGE`, `world_step_prop_index`, `world_step_blocked`, `world_formation_delta`, `world_direction_label`, `world_check_building_trigger_exact`, `WORLD_GATE_DEFAULT 0x55` (gates 0x55/0x8B/0x21). `map_window.c/.h` `map_window_prop`, `map_window_cursor_word_step`, `map_window_cursor_step` (exact 207F:158C/163B/16E3/17C5 Y before X; X page high byte ±1 clamp 0/0xF; Y page high nibble ±0x10 clamp 0/0xF0; page change flat-shifts 3×3, rebuilds 3 cells, re-derives 1886 shadow, writes 2DA8 queue; 104E refactored on mw_18d8). `loop.c/.h` exact `world_traverse_exact`, `[015A]` repeat (`loop_world_repeat_key`, breaks only D55C; 00EC clears D55C), deep latch/message/segment_mut, `loop_world_set_cursor/gate/repeat`. **Corrections:** party trigger loop `400C/403E/4072` compares X exact/Y exact; X±1 is only story/NPC loop `4004/4036/406A` (story checks gate before trigger, party after); formation slot0 (0,0) means unit0==cursor (old cursor+(0,−2) wrong); 191B masks 0xF7F/0x80/0xF07F/0xF80; property index identity x=form_dx+dx+0x1A, y=form_dy+dy+0x0C, row ((y&~1)>>1)*0x18 DS:48C, col sar(x-0xD,1), parity +1/+0x18 added to [09ED] lands cursor window cell; deep water block-edge-only mask, DS:4A0 {0,5,3,0,7,8,6,0,1,2…} slot, 1DE9:7A4+slot==0x0F from 13D9 grid1|grid2; direction labels DS:160 → DS:1AA. Pins unchanged 85A1485E/6508C370/2D44F422/7DF2D70B. Real SDL: 5U Citadel prompt→Citadel menu; 23L+89D Training Center prompt→quiz; Right moves 22,359 map px with panel 0 px identical; deep water unreachable fresh MAP1. OPEN/HARNESS: 2DA8/1DA8 queue drain body [53D0]+30 ramp, direction-label print, 2C50 SPACE stub, per-scene t0150 writer, exact-mode prompt deferred Yes/No, D55C deep latch vs WorldTrigger latch, interactive GAME5 load not re-run. Group 51 `selftest_world_traverse` OK data/no-data (43 skips no-data); make/CMake/ASan/UBSan/LSan/diffs/fixture/bld_tools green. Docs WIP/PLAN/README/viewport/input-navigation/world-map/map-bld-triggers/bld-bytecode/AGENTS/wiki synced.

**2026-12-24 M4.1 `0FDC:0629` mission engine + TRAINING routing landed (commit `e03ac64`, 52 OK):** new `mission.c/.h` APIs (`MissionHost` callbacks, `Mission` state, `mission_begin/step/grade/spawn/place_cursor`, `mission_roll_19f3/19dd`, `mission_training_route`, `mission_mech_template/140e`, embedded tables/text); `BldLink.mission` F5 01 yield/resume; loop `loop_mission_*`. Verified prologue 0xB7E9, jump table 0FDC:086F file 0xBA2F, DS tables 1632/163A/1642/164E/165A/13E2(stride4)/140E, 10 strings, mech 2965 0x2B280, C918=story[4]/C995=story[5], RNG sequences (19F3/19DD/0D49/arg1/arg3/arg6/grading). TRAINING routing 0xA87.. fail 0xAA4/pass 0xFE0/briefings 0x219/mech 0xA3F/0xA72 (Locust leaves state[2], Wasp=1, Chameleon=2)/raid 0x171F/epilogues 0x1C66/0x1C69; state[1]=D30D, pass clears state[3], fail increments it. Corrections: stat-write claims fixed; JSON opcode annotations shifted +2. Group 52 selftest_mission 52 OK data/no-data (45 skips no-data); 51 prior groups/26 BLD pins unchanged; pins 85A1485E/6508C370/2D44F422/7DF2D70B unchanged. Real SDL --new-game --quiz-cracked: 23L+90D Training Center → Yes → 8×Return quiz → arg0 mission; 74R+11D corner 0C78/C07C done=1 ticks127; 59L+45U back → MISSION DONE arg=0 ticks=201 pass=1, BLD resumed 0x1C6B; final frame identical clean build. HARNESS/OPEN: 183B:000A/48B7/16B2 host counters, 3992/32AE/398E/3772/0090 staged, blocking 0259 wait non-blocking, 0D1D alias, in-mission trigger suppressed, arg9 geometry/display aliasing, OOB guards, post-raid Citadel BLD, IVT/458C. Gates green; docs/wiki/memory synced.

**2026-12-24 M4.2a BLD helpers/tails/contract bodies landed (commit `2a8b323`, 53 OK):** `137F`/`1441` `[54EC]` staging writes + ledger corrected **0/5/10/7** (value3 7 draws `bx=4..0x34` step8 `cmp 0x3C` file 0xE3C2; old 0/5/10/5 wrong; arena value3 total 9 draws); `152F` save/clear/restore cursor D10/7024→D00/7014 C620[0]=8 nested 0629(9) STINGER template 2965:3EA file 2B66A FNV CAC424B6 ([014A]!=0 first empty story slot, i=5→6 quirk); `1762` ammo-purchase screen (party menu 1467:0B98, story +33..+55 ids 10..20, capacity C78F-C74B, qty 1543:0CDE, price DS:2046+id effective 2060 table 0A 0F 19 1E 1E 3C 50, 18 constant 2, no RNG); `1467:0002` arg1 resets C620=8/story +79/+7A=FF, arg0 rebuilds, menu17 staging; `17B9` contract re-verified + 0B5E initial selection wrap; `0CDE` per-pass buffer print + 1F3D:01FB erase geometry; `183B:000A` argFFFF rules + BldCombatSetupCb (0490 skipped, 0660/0818/0EC2 conditions); `text_menu_set_top` +2; `bld_menu_cells_in` top/rows/sel; `4CAC(1)` body via `world_panel_draw(clear=arg)` + `135D:0004` tail [4FBC]=1/[3988]=2/C620=8. Group 53 selftest_bld_helpers 53 OK data/no-data; 52 prior groups/26 BLD pins unchanged; pins 85A1485E/6508C370/2D44F422/7DF2D70B unchanged. Real SDL regression title→prompt→O15→MAP1+panel+mech intact; 23L+89D Training Center training text/stats back to MAP1; 0x0C headless `--map MAP2 --enter 7` LOUNGE.BLD 197 dispatches text FNV CF0F5249 trace B411282D. HARNESS/OPEN: full 183B battle driver host callback, [54EC] buffer identity, 1762 formatter/OOB, 1467 assignment/nested 0008(17), 135D graphics/0AB6, D118/3248, 0x0C runtime buffers/D319>15/menu14 window, 0CDE source tables/host render, strict dispatch pause. Gates green; docs/wiki/memory synced.

**2026-12-24 M4.2b BLD runtime hardening + E4/19BF sound hooks landed (commit `54bbcbc`, 54 OK):** loop strict dispatch pause HARNESS APIs (`loop_bld_set_dispatch_wait`, dispatch_* , `loop_bld_complete_dispatch`, `BldState.yield_dispatch_case`), default auto-resume preserved; wait phase `loop_bld_set_wait_phase`/`wait_phases` + `BldLink.wait_phase`/`frames_phase0/1`; recorder `BldLink.demo_recorder` (`458C`), `key_record`, `demo_keys_recorded`/`demo_h_remaps`; audio `audio_set_cue_cb`, `audio_set_enabled`/`audio_enabled` (`015C`), `audio_last_cue`; battle `BattleSoundCb`/`battle_set_sound_cb`. Correction `0x48↔F10` = actually `'h'(0x68)→'H'(0x48)` (`1F3D:0287`), F10 extended `0xFFBC`; 0259 scripted buffer/`0x48`→`0006(0x1E)`/`3BDC` ready→`[0152]`/`0x50`→`[0152]`/`458C` store+repeat; `[32AC]` read only by `1F3D:0006`, set 0 at 0DAB:0B95/1 at 0DAB:0C7E, phase0 active→inactive/phase1 inactive→active, F2 086A does not set; E4 0599→19BF `[015C]` guard→7C52 (1FC5:0002) 0 RNG, [015C] initial 1/file 0x3A30C toggled at 0800:3CE4; 19BF sites audited; E4 bridge+direct audio_play_cue, hit cue 4 via battle_set_sound_cb. Group 54 selftest_bld_runtime_m42b 54 OK data/no-data; 53 prior/26 BLD pins/pins unchanged; real SDL default title→prompt→O15→MAP1, --new-game, --world, --bld TRAINING pin unchanged; no-device safe. HARNESS/OPEN: strict pause HARNESS, hardware retrace/boot phase, host menu cursor reset, other 19BF presentation sites, leaf/PIT timing, SDL options toggle. Gates green; docs/viewport-combat-system/wiki/memory synced.

**2026-12-24 M4.3a story-hub buildings + post-raid branches landed (commit `42e2687`, 55 OK):** `bld.h/.c` `BldRoomHandlerCb`/`BldCondActionCb` E9/EA hooks (`0FDC:04CC/0494`, EA `[5462]:3938==0` gate, `cond_block`, operands always consumed, legacy trace/pins unchanged); correction `D30C[0x0E]` is not stored raid flag but F5 case 0x0E (`1CD3:0AF2`) occupied unit-slot count 1..7. Interactive branch scenarios for CITADEL (state[1] texts, state[6] 1→2, 0x16 first-visit FF), BARRACKS (anxiety gate), BARRACK2 (wreckage/count gate), COMSTAR, LOUNGE (0x2E→0x2F device), PARTY (0x1C/0x1D, EA(6,1)), MAYOR (newspaper/holodisk/HP clamp C623 9→5), JAIL (D334/w014A Stinger); 38 real-BLD scenarios deterministic twice. Group 55 selftest_story_hub_buildings 55 OK data/no-data; 54 prior groups/26 BLD pins/fresh pins unchanged. Real SDL title→prompt→O15→MAP1+loop; `--map/--enter` all eight hubs entered; no fatal audio; screenshot tool absent. HARNESS/OPEN: scripted F9/F6/number answers, E9 hireling UI/EA 48B7 host hooks, `[5462]:3938` identity, case 0x0C runtime tables. Gates green; docs/wiki/memory synced.

**2026-12-24 M4.3b service/amenity buildings interactive flows landed (commit `7c1e262`, 56 OK):** weapon price table 11 entries ending `...,250,1500,1500` (entry10 inferno `DS:0x4F6C`=0x05DC/file 0x3F11C; entry11+ overlaps 0x4F6E OPEN); group-55 harness extended (scripted RNG via BldLink, host menu mirror into menu_sel, staging/assertions, BTECH_HUB_DEBUG). New group 56 selftest_service_buildings: 81 data scenarios across ARMOR/WEAPON/WEAPON2/CLOTHES/REPAIR/GARAGE/HOSPITAL/ARENA/THEATER, twice byte-identical; RNG only hospital 1D6 rejection, arena 48B7/137F/1441, weapon2 heal clamp. All 55 prior groups/26 BLD pins/fresh pins unchanged. Real SDL title→prompt→O15→MAP1 screenshots; --world MAP2 panel/O15 border/cursor+keys; entries MAP2:6 ARMOR, MAP2:5 WEAPON, MAP5:5 WEAPON2, MAP2:9 CLOTHES, MAP2:3 REPAIR, MAP2:0 GARAGE, MAP2:4 HOSPITAL, MAP2:1 ARENA, MAP6:7 THEATER; 7 HALT_FF, REPAIR/HOSPITAL ERR_OVERFLOW only headless auto-driver; no fatal audio. HARNESS/OPEN unchanged (delegated UI bodies 0FDC:13DE/15E6, 1431:000A, 11B8:0002/080A/0925, 207F:104E, 1543:0C72, 0FDC:0629; arena flags host-staged; price entry11+). Gates green; docs/wiki/memory synced.

**2026-12-24 M4.3c cache/endgame buildings + story transitions landed (commit `c79055b`, 57 OK):** only main.c (+534); all opcodes/F5 used already implemented; EA opt-in BldCondActionCb (cond = ANM index: 48B7 builds O<decimal>.ANM; WINSCENE O10–O14, raid O9). Payload corrections: HUT Q1 ED 05 04→0x946 (Tech +9 @0x93E), Q2 ED 06 04→0xDBE (Medical +10 @0xC8E; 0xDBE is RENDER_TEXT success page → Q3/Q4/Tellhim/holodisk repair/cache directions/F4 35=1@0x1E5F/F4 36=1@0x1E62 replay, exit 0x1E67; Q1 fail F8→0x1E68 prints stammer+machine guns+exit; gauntlet passable); FROB ends 0xDD9 (no 0xE00+; face puzzle is HUT); ENTRANCE F7 32→0x80/F7 36@0x237→0x2BA; INSTRUCT/VIEWDISK linear (VIEWDISK ends F4 32 01@0xDCE); ENDMECH F4 3F 01@0x5 + F5 2D@0xB2 (no 1000:6354/show-pattern); WINSCENE EA pairs (0A,01)..(0E,01) at 0x5/0xEB/0x354/0x4C0/0xB87 + F7 3F→0x874 else F8→0x999; FINDIT linear 720B. TRAINING correction: F4 0D 00+F5 0C@0x1BE6 are leave path after F8 0x1C63, not raid (raid exits 0x1BE3). Flags D30C[30]→0FDC:00DB viewer (consumer OPEN), [31]→FROB, [32]→FROB/ENTRANCE, [35]→HUT, [36]→ENTRANCE, [3F]→WINSCENE, D310/D311→TRAINING. Map mutation `[53D0]:0x00FC`=1 new game/load→0x0B when D310!=0 (0800:341B); raid calls 2DA8(0x0B,4)/writes [5604]:0xFC=0x0B (183B:0FC0); b0057 0→1→2 via property 0x1F subcode 5 (1631:1347–135E, cap2), reads 1543:00EB/183B:2657/0DAB:3393/1AE8:0336; loader consumer OPEN (U-R8). Group 57 selftest_cache_endgame 26 real-BLD scenarios + carried chain; 57 OK data/no-data; 56 prior groups/26 BLD pins/fresh pins unchanged. Real SDL title→prompt→O15→MAP1 + Citadel prompt/Enter; CLI --bld all 8 HALT_FF; MAP12:0 HUT/MAP14:0 ENTRANCE/MAP7:5 FROB HALT_FF. Gates green; docs/wiki/memory synced.

**2026-12-24 M4.4a map transition + story-progress/flag closure landed (commit `59275a0`, 58 OK):** new `story.c/.h` (`story_prop_11ab`/`StoryPropHost`/`StoryPropResult`, crit tables, `StoryMapState`/`story_map_*`, NPC nibble/timer/remap, marker append/clear). `[53D0]:0xFC/+0x64`/`[5604]:0xFC` write-only (no reader in EXE); MAP11 via explicit `2DA8(0x0B,4)` + different MTP; `2DA8` sets `[0150]=0x55,D346=0`, n==0x0E→0x21/1, first n==0x0B→DESTRUCT.ICN/w4FBC=1/latch3988=1, non-0xB restores BTTLTECH.ICN via 0800:4621/MTP skip n=1/0xB/≥0xE. No runtime tile-property writer; [0150] writer pair 0x8370/0x8376/reader 0x5E04/0x5E0C; D311 writer 0x8ACC. `1631:11AB` corrected: budget loop/formula, Critical/4586, overkill band/actuator clears, prop1F latch/sub2-5/cap, prop20 r1>3→163E(+0x53,2), r2<=3→b0056 cap2, r2>3→b0055 cap3; 163E RNG&3 no modulo. Marker D517 never cleared/arena D497==0x8A; 393C/3954 alias. D333 6 readers/2 writers, D335 2/3; owned roles unchanged. NPC 24C2 D399 countdown/slot0 clamp/D398 waypoint/remap `(old<<4)|lookup[old&7]`; initial/high nibble OPEN. Group 58 selftest_story_state 58 OK data/no-data; 57 prior/26 BLD pins/fresh pins unchanged; playtest helpers include story.c. Real SDL/CLI: MAP1/new-game/training entry/title→prompt→O15→loop; ALSA warnings only; post-O15 framebuffer repaint OPEN. OPEN: 2DA8 graphics/3×3/[014C], DS:2E38/4586/E484/slot>7, NPC schedules, D311 reader, D333 readers, MAP11 tile diff, D390 row. Gates green; docs/wiki/memory synced.

**2026-12-24 M3.1 natural encounters + spawner integration landed (commit `b74b749`, 59 OK):** `loop_encounter_gate`/`loop_encounter_roll` exact 0800:0287..02B5 (unconditional 207F:0BC0 draw, `(RNG&(s16)D330)==0 && D310!=0 && D346==0`; D335 decremented untested; D33D/w014A/b0057/D30C[0] not gates); **D310 = D30C[4] invasion flag**, only writer 0FDC:0629 mission grading (r2 0x8ABE) when 3772 armed (D311=1 if C724!=FF), pristine no encounters until invasion (old world-map-active/writer 0FDC:1075 wrong). LoopCombatSource STAGED/NATURAL, loop_combat_arena, loop_stage_natural_bld, battle_setup_scan_28db/battle_marker_27c9, phase_timer 0800 suspension, loop_run NATURAL, CLI --encounter MASK. 28DB exact center slot/budget 0x1E/origin (26,12)/1631:0006/2AA3, immediate loop-top match returns 0. 183B:000A arg0 stage/place/spawn/AI executor. RNG natural pin 92 draws/6 rej/DB D6 35/records 10/13/15/story7 WASP/active {15,18,21,23}; GAME5 captured map seed 10 03 02 → 3 rounds/3 shots/B9 D9 6B/credits 57→60/D335=0; arena HARNESS 21 rounds/271 shots; real play natural encounter 9 rounds/49 shots/RNG 27AD85 returned cursor 0C45/C019. Group 59 selftest_encounter_spawn 59 OK data/no-data; 58 prior groups/26 BLD pins/fresh pins unchanged. Real SDL Xvfb :97 title→prompt Yes→O15→MAP1 startup 425 frames; --encounter 0x1F; --dump-fb PPM. HARNESS/OPEN: 183B presentation AI executor, 28DB present, arena staging/U-C12 setup/render, BldState 400C/403E/4072, 409A 12/24, 40A2 consumer, party wipe death prompt, live-world prop-0x0F staging gap. Gates green; docs/wiki/memory synced.

**2026-12-24 M3.2a combat integration closure landed (commit `cd21f72`, 60 OK):** unified 24-slot record views `400C=4004+8`/`403E=4036+8`/`4072=406A+8`, `pos_409a` 24, staging 183B:01F8/025E + 409A/D55E/40A2 mirrors, LoopNaturalResult fields; live-world prop-0x0F root cause `--world` HARNESS origin cursor (0,2) dither-tail read, real cursor 0C45/C019 gives 576/576 passable natural encounters; dither not cause, 64K vs 0x3000 battle copy identical over 4096 MAP1 cursors; 183B args arg0 save+spawner/arg≠0 forced engagement/arg2 1314+1DF8; 40A2 writers-only/no reader OPEN. Group 60 selftest_combat_integration 60 OK data/no-data; 59 prior/26 pins/fresh pins unchanged. Real SDL live MAP1 natural encounter 9 rounds/49 shots party wipe RNG 27AD85 cursor preserved. OPEN M3.2b (closed/revised by M3.2b `0a531c5` below): 183B presentation, arena 0629(8) auto-wire, 3992 host 14C3, 40A2 consumer, 4014/4024 overlap, D55E live staging, remaining U-C11, party wipe death prompt/restart. Gates green; docs/wiki/memory synced. **M3.2b closed:** arena synchronous auto-wire/D32D, 3992 shared word, 4014/4024 view sync, 40A2 write-only, [569A]:0x65B=URBANMECH, marker 0x7C.

**2026-12-25 M3.2b combat engine residual closure landed (commit `0a531c5`, 61 OK):** `BldState.ui_3992` shared word/BldSnap, `bld_pos_4024_sync`, arena case 0x23→`BldLink.mission` 0629(8) auto-wire synchronous (`loop_mission_start`, `scene_setup(2)`=`loop_combat_arena(2,rng)`, D32D verdict 183B:136D, 3992 writers 183B:056B/06D1/1631:06EC readers 183B:07D0..0812/0FDC:0C88), 4014/4024 = +0x10 view sync, URBANMECH default room_story_src, ORDER_FLEE 3992. [569A]:0x65B=URBANMECH (runtime 0x2965, EXE file 0x2B8DB FNV 0824F0ED); marker 0x7C pack/unpack/bit0 toggle two-frame impact; 40A2 write-only (whole-EXE A2 40 scan 4 writer hits no consumer). Group 61 selftest_combat_residual 61 OK data/no-data; 60 prior/26 BLD pins/fresh pins unchanged. Real SDL MAP1 render/gdb -O0 natural encounter 9 rounds/49 shots. OPEN: D55E live clip, C620/dummy/16AB/tail scratch/no-target193B/AI f88978/movement-turn-order/183B presentation/party-wipe death prompt/32AE-3750-D346 live checks. Gates green; docs/wiki/memory synced.

**2026-12-25 M3.3a combat loop wiring + battle presentation bridge landed (`4964d7b`, 62 OK):** `loop.h/.c` adds `LoopBattleMessage` (`SETUP/ROUND/HIT/MISS/KILL/VICTORY/ELUDE/WIPE`), `LoopBattlePresentFn`/`loop_set_battle_present_cb`, `loop_battle_view_draw` + `LoopBattleViewAudit` (frames/units_drawn/last_fnv/panel_fnv/last_message/panel_unit/armor/structure/heat bar values) + `loop_battle_view_reset`, `loop_set_battle_shot_path` (HARNESS PPM capture), `loop_stage_combat_salvage_cb`/`swap_cb`, `loop_combat_death_pending`/`loop_combat_aftermath_reset`/`LoopCombatDeathAudit`/`loop_combat_death_restart`/`loop_set_death_prompt_cb`; `LoopCombatResult` salvage/loot-swap fields; `battle.h/.c` `BATTLE_MSG_*` + `BattleState.last_shot_msg`. **Victory order:** `04F9` salvage gate/body (`183B:117C..124C`) runs BEFORE wrap-up/scrap and the `1251` tail (`094B` cash → swap tail → `D335=0` → heal sum/`1431:000A(0)`); a salvage grant consumes the wreck marker so wrap-up scrap sees none. **Death/restart:** `[014A]` is the party-wipe finish; battle clears it on party death (`1631:1A9F/1AE8:1BD7/1CD3:139A`); natural/arena drivers clear `w014A`/`w014a` and latch the `0800:0496` prompt (staged HARNESS keeps old gate); `loop_run` runs the prompt after the synchronous BLD/combat stack returns, live Yes/No (default Yes), Yes → `0800:4DC7` + world render invalidation, No → `[0152]=1`. **M3.3a correction (M3.3c `23dd7e4`):** `0800:4DC7` DOES call `2DA8(4,1)` at `0800:4FF8` (8 draws/map staging) and `051B` at `0800:5094` (unit projection); full restart = pre-vector + 8 inline draws + 2DA8 8 draws/map state + 051B (the M3.3a "no 2DA8/no map re-stage" claim was wrong). **Presentation:** battle map + units `(rel & 0x7F) << 3` (`051B`/`2A93` formula) with `0E4B` windows, M3.3a panel bars (half armor 6, full 14, heat `0x1E`→14, `0x0F`→7, empty structure 0) were audit-only HARNESS, not the real HUD; `PARTY WIPED` was a HARNESS string absent from `UNBTECH.exe`; M3.3a pins `0x1200A640`/`0x04B9A7F9` were refreshed by M3.3b to `0x19FE7E9E`/`0x55A6723B`; exact HUD landed M3.3b below. New group 62 `selftest_combat_presentation`: view draw/units/bars/twins/perturb/NULL/C620 fallback/shot message; sink order `SETUP→ROUND n→outcome` + no-side-effect twins; death prompt Yes/No/Jason/Rex/`[01A8]` gate/closed/NULL default Yes/pending; salvage order gate 0xF/2 draws/marker consumed/No 0 draws/scrap-before-loot/credits/15E6 swap tail; data MAP1 battle frame; **62 OK** data/no-data; 61 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` unchanged. Real SDL: `--frames 120` title→INFOCOM; `--new-game --frames 120 --dump-fb` MAP1; `--encounter 0x1F` natural encounter presented map+units+panel+messages, party wipe at frame 37; `--death-answer no` exits, `--death-answer yes` restarts 200 frames back on world map (MAP1 `4DC7` cursor); deterministic reruns. HARNESS/OPEN at M3.3a (status after M3.3b): exact HUD/text/engage/fire stream/marker/path API closed M3.3b; still OPEN: interactive player turns/orders, per-class sprite-id composition beyond stream+base, beam/missile steppers, movement-path visuals, ammo/heat text, LoS display, combat ANM clips, `24F0/2556` outcome enum, room/dummy FX, arena death prompt while BLD active, weapon-swap menu geometry/`C6EB`, `183B:0660` raw RNG draw + invasion-edge. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live shots 141/141, fixture/bld_tools, diff-check).

**2026-12-25 M3.3b combat presentation HUD/effects landed (`771aa10`, 63 OK):** exact combat HUD windows from pinned 1E56 descriptor table (EXE `0x2B9B0`): window 4 = char (1,1) 11×11 → 88×88 px at `(8,8)..(95,95)`, window 3 = char (1,13) 11×11 → 88×88 at `(8,104)..(95,191)`, confirmed vs real capture `live-capture2/battle_menu.png` (two stacked boxes; top "Jason's / CHAMELEON", bottom command menu). `183B:000A` fills window 4 with force text then window 3 with engage prompt; `183B:14C3` fills window 4 via `0DAB:18E8` and window 3 with command menu. `loop_battle_view_draw` now draws exact windows through existing text-window engine (clear + `1E56:03F5` + frame), exact 10/8-item menu with `0B5E` XOR bar (record 3 colour `0x0E`), shot/crit messages, fire-FX sprite from exact stream; audit adds `hud_fnv`, window rects, `hud_windows`, `hud_menu_items` (10 for party mech slots 0..3 else 8), `hud_menu_sel`, `fx_sprite`; bars remain audit-only (not drawn; M3.3a HARNESS bars). New `battle.h/.c` APIs: `battle_setup_force_text` (`"Attacking force:\r"` + `"<n> 'Mech[s] and\r"` only n>0 with `0800:2A69`/DS:0x51B `s` + `"<m> human[s]."` with `0800:2A7E`/DS:0x51D `.`), `battle_setup_text` (`BATTLE_TEXT_ENGAGE/EVADE_FAIL/UNEASY/PRESS_KEY/ELUDED/NO_ESCAPE/ENGAGED` = DS 0x3428/0x343A/0x3452/0x050D/0x3936/0x3497/0x34B8), `battle_setup_engage` (exact `183B:048A..04BE`; Yes 0 draws; No exactly 1 raw draw, `(draw&3)!=0` evaded else fight + did-not-evade; independent ref draws `0x88`/`0x7E`), `battle_shot_text`/`battle_critical_text` (`"\rMissed!"`, `"\r\x06\rHit "`, `"\rKilled him!"`, `"\rCritical!"`; crit shown while `0x4586` set), `battle_weapon_name` (DS:0x2ED8 33×0x11 incl `"Kick      "`), `battle_armor_type_name/max/hud_armor_text` (DS:0x4DDB/0x4E8A, `"Ruined"` DS:0x1257), `battle_hud_party_text` (`pilot+"'s\r"+mech`, DS:0x121E); effects `battle_fire_stream` (DS:0x41D8 `7C 7D 7C FF`, re-arm `1F6[0x18]` at `1000:5FBB`), `battle_unit_blit_id` (stream + `0x68` acting `5E8F` / `0xFA` target `601E`), `battle_walk_draw_pass` (`TEST [bp-4],3` Tandy-only `w4FBA==1`; EGA every pass), `battle_marker_frame` (`(id&0x7E)==0x7C` XOR bit0 — only 0x7C/0x7D toggle), `battle_path_glyph`/`_run`/`_marker_width` (DS:0x3B06; `183B:1774` width 3 slots 0-3/12-15 else 1). No engine RNG/state changed (`battle_setup_engage` is library-only, not wired into `loop_run`); screen pins refreshed `S62_PANEL_FNV 0x1200A640 → 0x19FE7E9E`, `S62_REAL_FNV 0x04B9A7F9 → 0x55A6723B`; group 63 uses `S63_PANEL_FNV 0x19FE7E9E`, `S63_REAL_FNV 0x55A6723B`; fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B`, all 62 prior groups and 26 BLD replay pins unchanged. New group 63 `selftest_combat_hud`: 63 OK data/no-data. Real SDL: exact windows + command menu + `Killed him!` in window 4, party wipe frame 37, `--death-answer no` exits/`yes` restarts world map (`Jason`, `C-Bills: 20`), two reruns byte-identical. HARNESS/OPEN: background outside windows/frame shape id0/menu default selection/pilot-mech name source/force count mapping/FX art+placement/path glyph screen placement/walk stream runtime; interactive turns, ammo/heat text, LoS, ANM clips, `24F0/2556` enum, room dummy FX, arena death prompt, swap menu/`C6EB`, `183B:0660` raw RNG draw + invasion-edge OPEN. Gates green. **Corrections:** `PARTY WIPED` not in `UNBTECH.exe` (M3.3a HARNESS label); 0x7E/0x7F do not toggle under `(id&0x7E)==0x7C`; walk 4th-pass gate Tandy-only (`w4FBA==1`).

**2026-12-25 M3.3c full 0800:4DC7 restart correction landed (`23dd7e4`, 64 OK):** verified in `reko/segments/UNBTECH_0800.asm`/`.c`: `fn0800_4DC7` spans `0800:4DC7..5135`, calls **`2DA8(4,1)` at `0800:4FF8`** (8 raw NPC stock draws + map state: `[0150]=0x55`, `D346=0`, block-grid ramp, names/tables) and **`051B` at `0800:5094`** (unit projection), then flags 5094. M3.3a's "does not call `2DA8(4,1)`/no map re-stage" was false; caught by the free bulk-evidence A/B test (Muse Ember flagged the doc-vs-Reko contradiction; Nemotron repeated the stale doc claim). `loop_restart_new_game` kept as pre-2DA8 helper; new `loop_restart_new_game_full(gs,bs)` runs pre-vector + 2DA8 tail + 051B via `loop_new_game_map` against loaded map/runtime (missing map/NULL bs guard); `loop_death_prompt` Yes uses full; `loop_world_runtime()` returns mutable pointer. Startup `loop_new_game_state` exact 273-draw pin preserved (no double 2DA8). New group 64 `selftest_restart_4dc7`: NULL guard, missing-map pre-only/twin, MAP1 full restart 16 restart draws (state `2A D1 C0` after pre, `54 C0 A8` after 2DA8), w0150/D346, block-grid base 0x664/len64, pos_rec/pos_save/pos_397c/pos_40aa from independent draws/tail, 051B unit0 at 4004/4036/406A, twins, startup 273 pins, death prompt Yes staged 2DA8 rows/block grid; 64 OK data/no-data; 63 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` and HUD pins `0x19FE7E9E`/`0x55A6723B` unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL (Xvfb): `--new-game --encounter 0x1F --death-answer yes --frames 200` returns MAP1 world C45/C019; `--death-answer no` exits frame37. Pipeline note: free `flint-v1.1-free` built/committed the fix then hit free usage limit; general default moved to `opencode/deepseek-v4.1-flash-free`.

**2026-12-25 M5.3a SPACE action menu + Save/Load menus landed (`b467e49`, 65 OK):** `loop.h/.c` exact incremental `0800:2C50` action menu + `0800:32B3` Load menu + `0800:35D3` Save menu/messages in `loop_dispatch_key`/live loop. New loop APIs `loop_menu_reset`, `loop_menu_active`, `loop_menu_kind`, `loop_menu_audit`, `loop_menu_window`, `loop_menu_state`, `loop_menu_open_action`; `LoopMenuKind`, `LoopMenuMessage`, `LoopMenuAudit`. Menu suspends encounter/timer loop and blocks `phase_render` from overwriting; close repaints world+panel via `loop_world_paint_full` (or clears no map); successful Load replays `saveload_apply` and refreshes live cursor/unit/render/panel. `saveload.c/.h` adds `saveload_load_slot_status` (`OK/NO_FILE/NO_INFOCOM/BAD_SAVE`, existing `saveload_load_slot` preserved), `saveload_set_load_override` (test-only), `saveload_set_save_override`, `saveload_save_slot_path`, `saveload_save_slot`; `world.c/.h` adds `world_write_file` (HARNESS under --workdir/CWD); `--dump-fb` also saves final frame after loop_run exits. **Exact ASM:** `2C50` mutates window-1 top/height not x/w: fresh `(14,13,25×7)`, party `(14,12,25×8)`; menu 1 rows 7/8 `yoff=0,width=25,colour=0x0E`; draws frame id 1; chunks DS:051F/0543/055B/0592; cursor fresh (17,6)/party (17,7); party gate any story slot 0..3 byte0!=FF, Allocate row2 (Load 4/5, Save 5/6, Show 6/7). `32B3` Load: window3 `(1,13,11×11)` at (8,104) 88×88, no frame, DS:05C7, menu 0x28 file 0x2BCC0 `yoff=1,width=11,rows=7,colour=0x0E`, cursor (6,7), bar x8..95 y=(13+1+sel)*8, Cancel row6, slot rows DS:0158='1'..'6' (DS:0154 `Game0`→Game1..6); missing GameN clears win3 + DS:640+GameN+DS:658 `06 0F` + key wait; invalid version DS:601 + key wait (original 34D3 fixups; C keeps pre-load state — U-SAVE-4 boundary); missing INFOCOM original 2913 retry loop HARNESS keeps menu open. `35D3` Save: gate `D34E == state[0x42]` before menu; refusal window7 `(14,10,25×5)` clear+frame0+DS:6D2+1F3D:086A 50-retrace/drain+key wait; normal window3 clear+DS:0673, menu 0x28, no frame, cursor (6,7), Cancel row6 no key wait; no overwrite confirmation; original opens INFOCOM then existing GameN write-only without truncation (new AH=3Ch), writes version 0x0C + 0xF44 body + cursor X/Y (2+2) with per-write checks; success no message/key wait/tail repaint; failure clear win3, window fg4 (2 adapter0), DS:6AD `06 0F` + key wait+tail. Persistent shared menu selection across reopen is faithful `0B5E` +8 (after Load Five next Save opens row4); `loop_menu_reset` resets tests. New group 65 `selftest_save_load_menus` 65 OK data/no-data: fresh/party rows all slots, exact text rows/cursors/menu records/frame ids/bar pixels, all action-row mappings, Load/Save geometry/cancel/wrap/ESC ignored, missing/invalid load UI, missing-INFOCOM HARNESS, Save failure + map-room refusal, temp write/reload/capture identity, real GAME5 menu load (57cr, holdings {0,13326,0}, cursor 0x0215/0xC035, CHAMELEON, flags/UI, RNG preserved), twins, unknown-byte preservation, guards/reset; 64 prior/26 BLD/fresh/HUD pins unchanged. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE exact 7 rows; Load Five GAME5→world 57cr Jason/Rex/Russ cursor; Save temp GAME3 3913 B differs GAME5 one byte (offset 3344 D323 0x58→0x44 live tick) proving unknown-byte preservation; tracked saves untouched. HARNESS/OPEN: non-Load/Save action rows close-clean stubs `action_unsupported` (3BD0/4D57/378D/1431:000A(0)/3D40); refusal delay/key drain collapsed; invalid save leaves pre-load state unchanged (U-SAVE-4); 1631:032F(0)/28CC(1) tail disk/flush side-effects HARNESS; existing-file truncation differs on longer files (`fopen wb` vs write-only no truncation); no overwrite confirm; MAP1 assumption/other-map saves and D346!=0 135D:0004 redraw OPEN.

**2026-12-25 M5.3b settings menu + Heal Characters wiring landed (`a8111a3`, 66 OK):** `loop.h/.c` adds `LOOP_MENU_SETTINGS`, `LOOP_MENU_SETTINGS_MOVE`, `LOOP_MENU_SETTINGS_SPEED`, `LOOP_MENU_SETTINGS_OUTTAKE`, `LOOP_MENU_QUIT`, `LOOP_MENU_HEAL`; `LoopSettingsKind`, `LoopHealResult`, audit fields/counters, `loop_menu_yesno_state`, `loop_settings_kind/speed_value/outtake_value/sound_value/outtake_mask`. Exact settings `0800:3BD0`: uses current window1 from `2C50` (no `0281`/`0004`), fresh (14,13,25×7)/party (14,12,25×8), clear+03F5; main DS:896 + DS:8C9 "ff"/DS:8CC "n" + DS:8CE, menu 0x21 yoff0 width25 rows6 col0x0E, cursor end (6,5); movement DS:8F9, menu 0x27 yoff1 rows3 selection [015A]-1 (extra `--` when 4), restored yoff0 cursor (10,3), results 0/1/2→[015A] 1/2/4, D34E state[0x42] forces1; speed DS:92F, menu 0x22 yoff0 width25 rows6 col0x0E cursor (8,5), [015E] result0..5 boot default2, calls 4CAC(1); outtake DS:95D, menu 0x26 yoff1 width25 rows3 col0x0E cursor (12,3), stores [015A]/[015E]/D35B, calls 4CAC(1); quit DS:993 then DS:9CF same cursor, wrapped rows13–17 incl Yes No, 1A13(0) default No, Y/y/Left=Yes, N/n/Right=No, Enter/Space confirm, ESC/other redraw, writes [0152]=1/0. Outtake correction: D35B = BldState.state[0x4F] inside 256-byte state block (`SAVEGAME_DS_OUTTAKE=0xD35B`, body 0xD47/file 0xD48); 0800:33FE copies to menu0x26 record+8 [53E6]:02F8; DS:AC4 masks 0x0003/0x000F/0x003F; 0800:48B7 takes outtake path when `(raw_draw & mask)==0`. Heal: 0800:2D72 pushes0 → 1431:000A → 2D9F 1F3D:06C3 border repaint; same free helper as BLD case0x18, no 1FDF. New public `bld_hospital_free(BldState*)` wraps exact helper (D335 cooldown/doctor C61E/nested 0x17/1D6 dice only RNG/C623 clamp/D335=0x3F); `BLD_STATE_35B=0x4F`; 4CAC(1) via loop_world_panel_draw(...,1); 4CAC(0) via heal event sink. New group 66 `selftest_action_settings_heal` 66 OK data/no-data: routing, exact settings strings/window/cursors/menu records/wrap/ESC, all options/submenus/values, movement live MAP1 repeat, speed 4CAC(1), sound XOR both ways/audio guard, outtake D35B/masks/save-body, quit default/Yes/No/w0152, heal nobody/cooldown/wounded/doctor/rejection/treat2/mult/cap/RNG end/D335/twins; 65 prior/26 BLD/fresh/HUD pins & BLD case0x18 pins unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: settings exact 6-row menu, dynamic sound On/Off, movement One/Two/Four, speed Fastest..Keypress, outtake Show/Very Frequently/Frequently/Infrequently, quit wrapped Yes/No default No (Yes exits w0152 at frame139/400); heal fresh/GAME5 Nobody is wounded window7 with action-menu frame; wounded temp GAME5 shows Russ Hospital Surgery/Field Surgery Kit/`Jason healing.`/`Press a key.`. HARNESS/OPEN: combat speed [015E] stored/audited, actual `0xC*[015E]` retrace/keywait delays not wired into combat presentation; outtake mask/helper exposed but full EA/48B7 presentation path not newly wired; heal 50-retrace counted/keywait any-key, D335/4CAC(0) execute before UI dismiss (original keywait precedes; final state exact, timing collapsed); 4CAC window select-back not reflected in menu accessor for heal (panel pixels drawn); Allocate 4D57/Inspect 378D/Overhead 3D40 remain `action_unsupported` stubs.

**2026-12-25 M5.3c Allocate + Inspect Character action rows landed (`4a01e8d`, 67 OK):** `loop.h/.c` wires Allocate (`4D57`) and Inspect Character (`378D`); Show Overhead Map (`3D40`) remained `action_unsupported` at M5.3c (wired M5.3d below). New menu kinds `LOOP_MENU_INSPECT_PROMPT/MECH/CHAR/CHAR_DETAIL/MECH_DETAIL`, `LoopMenuMessage::LOOP_MENU_MSG_ALLOCATE_DANGER`, audit fields/counters, accessors `loop_menu_inspect_detail/character`, `loop_world_block_codes[_set]`. `bld.h/.c` adds `BldState.heat[8]` runtime-only ([5458]:slot+0x6E, not save body), public `bld_assign_1467_0002(BldState*,u16)`, `bld_party_menu_candidates()`. **4D57:** gate exactly 9 bytes `ES:[0x7A4..0x7AC]&0x80` with `ES=[53C8]`=1DE9 render segment (Reko ~0x079A is display of cmp 9h; no 0x79A range; live GAME5 table at `live-capture4/ev028_03AB_map.bin` offset 0x7A4=`9d 9e 9f 3e 3c 26 3f 39 27` bit7 set => refusal). Pass tail `1467:0002(0)` -> `4CAC(1)` -> `0388` clear window4. Fail `1CD3:17C6` window7 clear/frame0 + `DS:0xACE` `It would be dangerous to dismount so close to a populated area.` + `1F3D:086A` delay + `1F3D:0259` key wait. **378D:** window6 (14,1,25×23) clear/frame0, prompt `DS:0x6FF` rows1–3 Yes/No row4; labels `DS:0x772/0x7A3` green 0A (CGA1), 2867 fields 0F; pilot/health line (0,4) overwrites Health: to `<pilot><health phrase>`; armor paragraph row8 `4DDB[type]-C622`; traitor tell `D333 && D331==slot` `DS:0x7FF` at (0,8) fg0E sets `[53EC]:374A=1` and skips armor; toggles MedKit (8,21)=D450, Mapper (20,21)=D33D(state[0x31]), Field Surgery Kit (19,22)=D451; mech roster 1CD3:0D rows D31A+1, extra row reads list[sel] zero -> slot0. **0DAB:1AFE detail:** header DS:127E, name/tons 0E, pilot 02, rider 03/Unknown/None, 3 skill bars, armament bar C74A+count(==0x22), armament rows weapon name index v-1 + loc bands LA..H + dim08 bit7, actuators low nibble legs/high arms vs +0x69/+0x6A, 11 armor/aux bars DS:131C/1332/1306, heat clamp0..30; 378D zeroes selected story slot heat before detail; BTSTATS.CMP load-once background via render_icn_load+scene_unpack; world_render_reset zeros block codes; panel/world repaint preserved. Group 67 `selftest_action_allocate_inspect`: accessors/guards, Allocate live-table/single-byte fail/pass mapping/4CAC/0388/refusal window7/keywait/state-RNG untouched; Inspect fresh char screen, armor uninjured/lost/partial, traitor tell+374A=1, flags, roster No/extra row/slot selection, party Yes path, mech roster, 1AFE detail fields/armament/actuators/armor/heat, no-bg font render, twins, invalid guard, GAME5 block codes/CHAMELEON/Jason/Russ slot2; 67 OK data/no-data; 66 prior/26 BLD/fresh pairs `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B` & BLD case0x18/M5.3a/b checks green. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE Inspect Character window6/character screen (Jason/Weapon Cudgel/Armor None/health/Skills/MedKit No Mapper No/Field Surgery Kit No); startup GAME5 party prompt/roster/detail with BTSTATS background (Jason/Inferno/Flak Suit, CHAMELEON/COMMANDO detail, actuators OK); Allocate live pass and refusal message staged via gdb (C real-play load does not refresh 1DE9 0x7A4 table yet); tracked saves untouched. HARNESS/OPEN: 1467:0002 interactive assignment loop remains delegated `BLD_UI_1467_0002`; 1AFE 16-pass palette cycling (`1F3D:0525`/`134C`/`1360`) + heat-bar blink timer OPEN; 086A delays counted; out-of-range signed story/unit/roster indices and arg>=12 detail fields guarded; real-play load needs 1DE9 0x7A4 refresh before SPACE (OPEN); Show Overhead Map 3D40 remains stub (M5.3d).

**2026-12-25 M5.3d Show Overhead Map action row + visibility mapping landed (`d92a227`, 68 OK):** `bld.h/.c` adds `BldState.visibility[2048]` (`BLD_VISIBILITY_BYTES`) mapped from/to save body visibility block (no longer opaque; `saveload.c` round-trips GAME5 fog bytes) and `bld_invoke_0800_2da8()` exit 3×3 refresh wrapper. `loop.h/.c` adds `LOOP_MENU_OVERHEAD`, `LoopMenuAudit.overhead_*`, `loop_visibility_reveal()`, full `3D40` cursor save/restore/arrows/SPACE/forced exit and deterministic `3FAE` screen. **Verified decode corrections:** center cell builds/loads `MAP<cellByte>.MTP` (`3B68/3BB6/3B22`, `28CC(1)`, conditional `28CC(2)`), not a text label; `<0x90` tile branch is TINYLAND source `[53FC:4588]+tile*0x20` seg `[53FC:458A]`, `>=0x90` is MAP chunk via `45C2/1F51` (old docs reversed); `1F04` row stride `0x28`; `0971` clears DX before direction-bit assembly; forced non-SPACE exit when `D346!=0 || D310==0`; GAME5 cursor `0x0215/0xC035`. Exit: 3×3 `2DA8` cells only when `D346==0`, queue clear, `1DA8`, `1314/18EF/051B/06C3/4CAC(1)/0388/014C=0` + world repaint. Group 68 `selftest_action_overhead_map` 68 OK data/no-data: row fresh/party, 014C set/clear, cursor save/restore/arrow clamps/SPACE/forced exit/key ignore, 3FAE geometry/tables/labels/hint branches, center cell descriptor/MAP load, 24×40 fog pass, cursor formula/blink/RNG exact, screen FNV, exit 3×3 2DA8/1DA8 + D346 gate, twins/guards, GAME5 data; all 67 prior/26 BLD pins/fresh `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B`/action-menu checks green. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: fresh Show Overhead Map hidden-map/cursor/hint `Press any key to return to game.`, Right/forced exit pixel-identical world; GAME5 map/cursor/hint `Arrows to move, space to exit.`, arrows change overhead view, SPACE exit 0-pixel-diff world/panel; tracked saves untouched. HARNESS/OPEN: timed blink redraws collapsed (one raw `207F:0BC0` draw per 3FAE render iff cursor on-screen); `135D:0327` table swap/`D178&=0x7F` counted no-ops; DOS drive-select `28CC/207F:014C` + missing-`MAPn.MTP` retry HARNESS; TINYLAND cells beyond loaded range/palette-cycle timing/live capture frames OPEN; visibility now mapped (D118/D138 open); all SPACE action rows now wired.
