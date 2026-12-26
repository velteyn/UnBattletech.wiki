# Godot Rebuild Progress (historical)

> **FROZEN TRACK (2026-12-16).** The Godot 4 / C# prototype is frozen until the active C99 recreation
> (`btech-c/`) is green. Live ring status and gates are in
> [`btech-c/README.md`](https://github.com/velteyn/UnBattletech/blob/main/btech-c/README.md); open items
> in [`docs/WIP.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/WIP.md). This page is a
> record of Godot code present, not verified behaviour.

The rebuild uses **Godot 4.4 (.NET SDK)** with C#. Project in [`BattleTechCHI/`](https://github.com/velteyn/UnBattletech/tree/main/BattleTechCHI).

> ⚠️ **HONESTY BANNER (2026-09-28).** Everything below describes **code present in the tree**, not
> **verified behaviour**. The rebuild reads original data files but **re-implements** engine logic
> (BLD interpreter, dispatch, combat); it has **never been validated end-to-end**. Combat, viewport and
> parts of story state are approximations; unknown BLD opcodes are silently skipped;
> `Assets/Tilesets|Animations|Fonts` are empty. Authoritative baseline:
> [README status matrix](https://github.com/velteyn/UnBattletech#2-honest-status-matrix) and
> [true roadmap](https://github.com/velteyn/UnBattletech/blob/main/docs/rebuild/roadmap.md).
> Read every "✅/done/complete" below as **"implemented, unverified"**.

## Current State: Phase 6 — Combat Mech Panel ANM + Map Cursor ANM (code present, unverified)

```
BattleTechCHI/
├── Scripts/
│   ├── Core/       # GameLoop, StateManager, InputHandler, SaveManager
│   ├── Data/       # GameEnums, GameState, DataModels, WeaponData, CipherDecoder
│   ├── Maps/       # MapLoader, RleDecompressor, TileManager, WorldMapView, LocalMapView, DispatchTables
│   ├── BLD/        # BldLoader, BldInterpreter, Fn1CD3Dispatcher
│   ├── Combat/     # CombatManager, CombatResolver, CombatState, CombatTypes, AiController
│   ├── UI/         # EgaPalette, BorderPanel, StartupSequence, ShopScreen, AnmPlayer, ViewportManager, ViewportRegion, ViewportLayout
│   └── Main.cs     # Entry point
├── Scenes/
│   ├── Main.tscn
│   └── UI/
├── Data/           # Game data files
├── Assets/         # Converted PNG assets
└── Tests/          # Unit tests (33/33 passing)
```

## Build & Run

```bash
cd BattleTechCHI
dotnet build
bash build.sh      # Build script
bash run.sh        # Run via xvfb-run godot
```

## Completed Phases

> **New direction (2026-12-11): C recreation.** Alongside Godot, `btech-c/` starts a
> C99+SDL2 port built the way the original authors built it — main loop first
> (`fn0800_0000` mirror: input → dispatch → timer → economy → render+border → BLD),
> then outward in rings (timer/economy → tiles → borders → BLD → combat → sound),
> each gated by T3 differential. Rationale: the original is MS C 5.0, so Reko C
> transliterates almost directly and `stdint.h` reproduces 16-bit wraparound
> exactly; SDL2 replaces Godot's unused scene-graph weight. Ring 0 builds clean,
> selftest green, runs headless + under X. **Ring 1 DONE** (timer decrements +
> encounter roll + allowance +15 + credit format + tickers; T3-gated port, ~30
> selftest assertions green, reviewed: tables byte-verified in EXE, threshold
> directions ASM-checked). **Ring 2 DONE** (RLE row/col-major decoders + 16x16
> tile blit to 1bpp comp buffer; byte-identical to Python extractor on
> BTBORDER.CMP/MAP.ICN/BTTITLE.CMP, ICN strip layout proven). **Ring 3 DONE**
> (06C3 dispatch + 1CB8/24D7 blitters; trapped finals SI=0xA17F/DI=0x1F74,
> synthetic full-geometry + no-stray checks, perturbation-verified). See repo `btech-c/README.md`.
> **Ring 5a/5b DONE** (combat resolution core + battle scaffold, `combat_diff.py`
> vs live corpus green), **A1 TN bench** in place, **Phase-B static renders**
> accepted 2026-12-13 (03F5 font renderer, scene nibble/DAC pipeline,
> `render_diff.py` EMPTY on 10 static captures; live 256-glyph IBM 8x8 table
> vendored + verified 2026-12-14, `--render-text` C-vs-Python EMPTY, 00D5 arg
> frame + 2251 call shape wired with live-string verifier (11/11 EMPTY);
> SPACE-menu is 7 rows fresh and **8 rows with party (Allocate inserted;
> Load always present)** — window/menu UI engine verified 2026-12-17; glyph fill mechanism still open; A1 TN follow-ups
> ported 2026-12-14 (INC ladder, popcount, terrain sign, slot scope, zero
> clamp — tn_bench 72/72 + 9/9). Draw-order bench accepted 2026-12-14
> (07D9/0971/09D9/0A1A/0A42/1E52 executed + hook-counted; two-path census
> corrected; X1/X2 corpus compositions land exact; miss-round tail ambiguity
> + live composition open). **dr5 battle closed 2026-12-15** (fresh auto-pilot
> GAME5 battle, 51 paired `0971`+`0A47` trips: pairing shot N = qN hitloc-site
> + aN+1 tohit-site, TN=`[BP-0x30]`, hit ⟺ roll ≥ TN 25/25; 20 corpus records,
> `combat_diff.py` 107/107 green; full per-shot table in repo
> `docs/combat-system.md` §22). **dr6 battle closed 2026-12-15** (second
> auto-pilot GAME5 battle, `2 Mechs + 5 humans`, Verbose+graphics, 79
> paired trips + C614/unit records + full transcript: arrival pairing
> forced by 2 q-less 0A47-only Jason-ML shots, constancy 38/38,
> hit ⟺ roll ≥ TN 38/38; 35 corpus records, `combat_diff.py` 142/142
> green). Closes: C614 is the wrong array (party pilot records, all
> zero all battle — enemy-human HP lives in the combat-state segment),
> struct-only = depleted-armor class (anti-infantry disfavored),
> last-shot restore exclusion rule, SI@0A47 = weapon × 0x11
> (SL255/ML272/LL289/MGm391/SRM6-527/Kick544), TN=0 ×5 (Rex ML),
> No-graphics = zero-trip quick-resolve. Dossier §22.) **dr7 battle
> closed 2026-12-15** (4-breakpoint rig E/Q/C/A, manual setup +
> per-unit Computer handoff, `2 Mechs + 5 humans`, 72 trips: orphans =
> 0x81-class silent shots CLOSED (14 cases, live table-bit proof, dr2
> t01 retro-explained); `[BP-0x28]` = target combat slot (12→4, 13→5);
> q-less ×2 more (Jason ML, 4 total, mechanism open); Path A never
> taken; 25 corpus records, `combat_diff.py` 167/167 green). **dr8
> battle closed 2026-12-15** (5-breakpoint rig E/Q/C/A + shipped-19DD
> entry R-trap, full-computer, `1 Mech + 4 humans`, 299 trips: every
> 2D6 attributable by retaddr). CLOSED: q-less = trap flake PROVEN
> (a22: full R-trail, no Q-trip; ~1–2%); E-runs = Path-A anti-infantry
> fire found live (12 trips, prologue-verified kills, silent on mech
> arrays; dispatch is by target class); depleted-absorption universal
> (hit ⟺ roll≥TN, 130+ shots, 0 exceptions); 42 corpus records,
> `combat_diff.py` 209/209 green).

### Phase 0-1: Core Engine ✅
- Godot 4 C# project scaffold
- Data models (weapons, mechs, items, map headers)
- Asset pipeline (MTP/BLD loaders)
- Game loop (init → input → update → render)
- State manager (world/local/combat/text/building modes)
- Input handler (WASD, space, F-keys)
- EGA palette (16 colors, swappable per asset)
- Border compositing (80px left panel + viewport)
- Save/load (original binary format; shipped `GAME1–6` are **3913 B = 0xF49**: version `0x0C` + 0xF44 body `[0x2A0F]:C614..D557 (runtime game-state seg; selector static 0x2892 + 0x17D)` + cursor X `A44B` + cursor Y `A44D` LE, verified 2026-12-19 — the frozen 4096-byte `SaveManager` parser is broken; C6a landed (`8216daa`: savegame.c/.h 3913-byte parse/write/anchors, GAME1..6 byte-exact round-trip; group 28); BLD UI small slice (`cb0b264`: menu17 selection sync, 11B8:1441 ledger, 2DA8 state subset, internal 0CDE editor; group 29); L-AI-1 `phase_combat` optional AI plan (`42681e1`: formation deltas file 0x3DBC6, positions/records staging, battle_run_round_ai+battle_post_round_rout, credits sync, combat before economy; group 30; audit probe 1/7/f88978 unreproduced OPEN); BLD outer 0FDC:0008 cleanup (`7234fbc`: deferred post-FF windows/UI + slot14 D342/135D:0004 state subset; group 31); L-AI-2 combat map/props staging (`558a5ad`: 1DF8 col/row_off, LoopCombatMap host-staged 1DE9 segment, formation mapping fix, GAME5 staging; group 32); BLD roster W1 capacity/active split (`2722d41`: cap 16/8/24 vs active 8/4/4; group 33); 11B8:104E prefix+party generation (`1b08411`: record1/D456, COMMANDO template, slot4 alias, 24-slot arrays, RNG 3 base + 6&1+19DD+%8, tail `BLD_UI_183B_000A`/0xFFFF; group 34); L-AI-3a post-combat state subset (`6f74ce4`: PARTY_WIPE, loot 094B N draws/floor2, D335=0, heal sum/cb, traitor cleanup, story_out/result; group 35); world render W0/W1 (`aa362d1`: 64K map_window core, 18EF composer/commit/chunky `tile=prop`; group 36); W1a ICN load + 0260 expander (`ffc9157`: render_icn_load 063B/049D fmt1/2 + exact decode_col_major_2368, render_expand_0260, live BTTLTECH vs A400 diff 0/9/4/2 bytes; group 37); L-AI-3b1 death prompt + 0800:4DC7 restart state subset (`41e85fc`: loop_death_prompt gate/Jason-Rex/Yes-No + restart vector/8 raw draws/rng_draw_from; group 38; loop_run wiring/HARNESS UI OPEN); C1a enemy spawner library (`a12fb6d`: spawner.c/.h battle_spawn_enemies 0DAB:0D3D stages 1-6 + placement, static LOCUST/WASP/STINGER, cap 0x10000; group 39; C1b integration/28DB OPEN); L-AI-3b2 salvage/swap subset (`bbcb104`: battle_salvage_gate + battle_salvage_wrecks 04F9 grant, BattleLootResult weapons_flag, battle_loot_apply_swaps/battle_weapon_swap_15e6, literal C6EB walk correction; group 40; UI/loop wiring OPEN)

### Phase 2: Maps & Navigation ✅
- Tile system (ICN tileset, 16×16 tiles, EGA palette)
- MTP map loader (header + tile data)
- World map (64×64 rendering, viewport)
- Local maps (MAP1-14, scrollable viewport)
- Cursor movement (collision, tile cost)
- Location→BLD mapping (22 entries)
- World/local/ interior transitions

### Phase 3: BLD Interpreter ✅
- BLD loader with decryption
- Cipher decoder
- Opcode dispatch (28 opcodes; `ED` = idx/threshold/LE-target, match→jump — the rebuild still reads 2 bytes and skips the check)
- Narrative markers
- Dialogue UI
- fn1CD3_0004 dispatch (all 47 cases, real implementations — **except `0x23`, which the rebuild implements as new-game init but the binary implements as arena/room combat setup** `1CD3:1062 → fn0FDC_0629(8)`; entering an arena bout in the rebuild would wipe the run)
- Conditional system (RNG, state, credit checks)
- Shop system (display/buy/sell/heal)
- Room handlers (fn11B8 dispatch)
- All 26 BLD files supported

### Phase 4: Combat System ✅
Complete (June 2026):

**Core combat (5 files, 540+ lines):**
- **CombatTypes.cs**: `MechState` class with full 11-location armour/structure arrays, 10 ammo bins, heat, crit flags; `HitLocation` enum (11 body parts); `AmmoBin` struct; `CombatInputState` enum
- **CombatState.cs**: Twin 12×24 fog grids (legacy rebuild model — original has a per-unit path-step array at `0x40B4`, not fog; see docs/combat-system.md), 24 unit slots, phase tracking, kill chain state management, player input state tracking
- **CombatManager.cs**: 12-phase state machine — Init → UnitLoop → Movement → Targeting → ToHit → Fire → PostFire → HeatDissipation → Complete. Features: movement approach toward target, collision/bounds checks, full 2D6 to-hit formula (skill popcount + terrain + heat thresholds + story state), hit location table, armour→structure damage flow, critical hits, cluster weapons (LRM/SRM per-missile via cluster hits table), ammo decrement, kill chain, combat→world transition with story state update. Player input methods: `MovePlayerCursor`, `SelectNextWeapon`, `SelectWeaponByNumber`, `ConfirmPlayerAction`, `CancelPlayerAction`
- **CombatResolver.cs**: exact 3-byte rotate RNG port (`CombatRng`, source `19FC:0BC0`), Bresenham ray-cast LoS, to-hit computation, heat dissipation (pool→penalty→clear), hit location via 2D6 into 11-wide rows (kick-only `RNG & 0x08` override), criticals via `2D6 ≥ 8`, ammo explosion, kill chain
- **AiController.cs**: AI targeting from story state properties (offsets 0x33-0x55), action code by distance (short ≤3 / medium ≤6 / long ≤10), weapon selection by best range+damage with ammo check

**Combat UI (2 files, 400+ lines):**
- **CombatView.cs**: TileMap-based 24×12 grid renderer with 15×12 viewport, unit sprites (player/enemy/infantry), fog overlay, green cursor box, red target reticle
- **CombatHUD.cs**: Left panel (80px) info overlay with unit stats, weapon list (with ammo counts and selection marker), target info, combat message log, input prompts in all states

**Input integration:**
- `GameLoop._Input()` handles arrow/WASD (cursor movement), Space/Enter (confirm), Escape (cancel), 1-9 (weapon select) during combat mode
- `InputHandler` defers to GameLoop during combat mode
- Two-step confirm flow: target select → weapon select → fire
- `BorderPanel` shows combat grid coordinates during combat

**Entry**: BLD `SHOP_DISPATCH 0x2D` → `Fn1CD3Dispatcher.CombatEncounter()` → `GameMode.Combat` → `GameLoop.StartCombatEncounter()` → `CombatManager.StartCombat()`

**World map random encounters** — EVERY frame while in WorldMap mode, `(RNG & EncounterMask) == 0` triggers a combat encounter. EncounterMask is `0x1F` (≈1/32) while the traitor is aboard, restored to `0x7F` (≈1/128) after his cleanup (S1); uniform purchase also sets `0x7F` (S2). The new-game baseline is still OPEN (new game zeroes `D30C`, and mask `0` would fire every frame — something must set it; unmapped). `bD335` is the heal cooldown (63 ticks), not an encounter cooldown. View visibility properly restored on combat → world transition.

## Remaining Gaps (Closed June 2026)

Three blockers to end-to-end playability were fixed in the June 15 session:

| Gap | Fix |
|-----|-----|
| **BLD path resolution** | Replaced `ProjectSettings.GlobalizePath("../original/bld/...")` with `GetBldPath()` — resolves `res://` to absolute path, then `Path.Combine` to `original/bld/`. Works regardless of CWD. |
| **Room interactions (0x21/0x22)** | Push/pop state: `StorySlots[0]` ↔ `RoomStateBackup[125]`, clear unit slots 1-7, toggle `RoomActive`. BLD interpreter continues after dispatch (no mode change). Maps to original `fn0FDC_1C9B` / `fn0FDC_1A26`. |
| **ENDMECH/WINSCENE dispatch** | Tile (26,5) map 1 hosts 4 BLDs (TRAINING, CITADEL, ENDMECH, WINSCENE). `SelectBldForTile()` picks based on game state: `Milestone+[0x53]`→WINSCENE, `TrainingComplete+[0x52]`→ENDMECH, `TrainingComplete`→CITADEL, else TRAINING. |

All 26 BLD files are now loadable and the full story flow is wired. **The engine is ready for end-to-end playtesting.**

### Phase 5: ANM Animation & ViewportManager ✅

Completed June 2026:

**ANM Runtime Decompression:**
- `RleDecompressor.DecompressAnimationFrames()` — XOR-delta RLE decompression of raw .ANM files (3872 byte buffer → 88×88 frame)
- `AnmPlayer.LoadRaw()` — loads .ANM binary with PNG fallback, timer-based playback at configurable FPS
- `AnmFramesToImage()` — converts decompressed nibble frames to PNG Image

**Dispatch Tables:**
- `DispatchTables.cs` — `PositionInteractionTable` (33-entry static, from DGROUP:0x21CE) + `AnimationDispatchTable` (12-entry runtime, from LocationMapper)
- `GameLoop.DispatchCursorMove()` — wired for cursor-hover building name display

**ViewportManager:**
- `ViewportLayout.cs` — enum with 6 values (WorldMap, LocalTiles, TextScreen, BuildingName, Combat, Stats)
- `ViewportRegion.cs` — `Control` wrapper with `SetRegionRect()`, clipping, background
- `ViewportManager.cs` — `Node2D` managing 3 regions per layout (LeftPanel 80×200, Viewport 240×192, BottomBar 320×8), layout switching, EGA-style border drawing, content reparenting
- `BorderPanel` refactored — content only (AnmPlayer, labels), no layout elements
- `GameLoop` wired — creates ViewportManager, assigns views to regions, calls `SetLayout()` in `OnGameModeChanged()`

**Border decode (Dec 2026, live-verified, r2 + Reko + Ghidra agree):**
- Dispatch `fn1F3D_06C3` (file `0x1AE93`): `==2→245C(args 0,0xAC00,0,0xA000,0xD,0,0x1B,200)`, `==3→1D3A`, else `1CB8` — single call sites each (note: earlier docs had 245C/1D3A mode numbers swapped; fixed)
- `fn207F_1CB8` (file `0x1D8A8`): `cmp [tB764],0` → CGA text-row branch vs 4-plane branch (`DI/+8084/+16276/+24468`), live `tB764=0x0002` took planar; `BTBORDER.CMP` (DS `0x0CAE`) loads via `063B`→`049D` to render seg (`0x2471` strip, 44 px rows × 176, 1 Bpp EGA) — old `BTBORDER.TIL`/`0x1A58` cache claim retired (no such file/segment)
- Tile strip reference (44×176 screen-derived pixels: gray/blue edges, corner miters/ornaments, multicolor band — fuzzy-matches live screen; NOT a loader-buffer product — see repo `docs/engine/viewport.md`)
- Pass-1 content pipeline trapped live: `18EF` (entry `0x1B8AF`) → `1AA8` painters (`DH`=prop, tile atlas `0xA400` for `tB764==2`, `0x2A0F` table is the CGA/low path); property buffer is recomposed from map data per frame (writes don't stick). **2026-12-17:** painters read the 256×16×16 4bpp atlas from `A400` and copy all 4 planes into `AC00` via latches (GC `0x0205` write mode 2 + `GC[8]=0`).
- Composition buffer **CORRECTED 2026-12-17**: seg `0xAC00` is a **4-plane** composition page (8KB/plane, 40 B/row), not 1-bpp; live plane-select dump shows all four planes and reconstructs the 320×200 screenshot 64000/64000 (the old "1-bpp plane / planes 1–3 zero at +0x2000" read only the selected VGA plane). VRAM pages: `A000` visible, `A400` tile atlas, `A800` staged image, `AC00` composition; geometry map cols 13..39 (27 B), left panel 104 px (not 80). `w4FBA` = boot adapter index at `0x3858:0x4FBA` (3 writes, all in `0D27` boot). Commit `06C3→245C(0,AC00,0,A000,0x0D,0,0x1B,200)→24D7` mode 2 sets GC `0x0105` = **write mode 1** 4-plane latch copy (old "write mode 2" wrong). No viewport struct/push-pop; `fn207F_1B80` does not exist. `w4FBC` is read only in `1F3D:049D`'s CGA decode tail, not a global panel-width switch. Composer `2A93` remains the object layer (64-entry table all-zero on peaceful maps; `0377`/`28EB` routing). Painters share ONE ES per pass (position variants); `ES=0x3858` anomaly closed. Canonical: `docs/engine/viewport.md`.
- Rebuild note (superseded 2026-12-17): the old narrow-panel `16→4 px` fix was based on reading `0x50`/`0x04` in `fn1F3D_049D` as panel width. Verified: `w4FBC` is read only there and selects the **CGA `0163` decode width** when `w4FBA==0`; live EGA `w4FBC=1` still has a 104-px left panel. Godot frozen; C99 canonical model in `docs/engine/viewport.md`.

**w4FBA Documentation Corrected:**
- 4 docs (AGENTS.md, context.md, BLD bytecode spec, combat/analysis docs): corrected from "set once at startup" / "NEVER modified" to describe 3 writes (startup keycode, render toggle 0→1, restore to 0), normalization via `-= 0x31` at pseudocode L5961, protection screen as custom pre-loop text I/O; w4FBA is boot adapter only (w4FBC is CGA decode tail, 183B:000A writes neither)

**w4FBA Truth (corrected Dec 2026 — it is the boot adapter index, not a screen mode):**
- 3 writes total, ALL in the `0D27` boot chain (exhaustive write-grep): raw ASCII keycode with `0x31–0x34` range check, in-place `-= 0x31` normalize, then a `1→0` pair around the *title display only* (the old "render-pass toggle" mistook boot code for the main loop)
- Values: 0=CGA/64K EGA, 1=Tandy, 2=256K EGA/VGA, 3=MCGA — never changes during gameplay (live constant `2` on EGA boot); the old 0=WorldMap… table is retired
- `06C3` dispatch = per-frame *adapter-appropriate* painter (0/1→`1CB8` B800, 2→`245C` render-seg, 3→`1D3A` A000); dynamic layout = `w4FBC` + direct painter calls
- w4FBC (0x3858:0x4FBC) is a transition flag read only in `1F3D:049D`'s CGA decode tail — NOT a global panel-width switch and NOT w4FBA (corrected 2026-12-17)
- 3-pass pipeline: fn207F_18EF → fn1F3D_06C3 → fn1E56_03F5 (unchanged by mode)
- Protection screen is custom pre-loop text I/O via `fn1F3D_0259`, NOT a viewport mode

### Phase 6: Combat Mech Panel ANM & Map Cursor ANM ✅

Completed June 2026:

**Map cursor animation** — Frame-based spritesheet with RegionRect cycling replaces old Modulate-toggle blink.

**Combat mech panel ANM** (`MechPortrait.cs` — **invented UI, not a port**: the original has no persistent 80 px portrait):
- Uses MECHSHAP 24×24 Locust/Commando sprites scaled to 48×48
- Builds runtime spritesheet, cycles frames on timer
- State mapping: Idle (4fps), Moving (8fps), Firing (yellow overlay 300ms), TakingDamage (red overlay 400ms)
- Integrated into CombatHUD at top of 80px panel, labels shifted down

**StorySlots fix** — Corrected array size from 16 to 8 (original game has exactly 8 mech/story slots at 0xC724, stride 0x7D). All evidence: Reko, save format, combat ammo logic, Spice86 MCP tools.

**Emulator A:/B: drive fix** — Game runs with DOS default drive = A: but only C: was mounted, so `INFOCOM.CMP` failed to resolve. Fixed by mounting A: and B: to the C: game-data folder via the public `Dos.MountFolderAsFloppy()` API, called from `BattleTechOverrideSupplier.MountGameDataOnFloppyDrives()` (moved out of Spice86's `DosDriveManager` so upstream PRs stay generic). Full startup sequence now completes end-to-end.

**Stock market (RE + dispatcher)** — `StockEntry` class (26 bytes, stride `0x1A`, DS:0xD390) with 6 fields; holdings at `D374/D378/D37C` (uint32, buy/sell-tested live 2026-10-14, full matrix re-verified 2026-12-14: all @1 cr/share exact, overbuy clamps to credits, broke-buy and wrong-stock-sell gates); three tickers: DefHes, NasDiv, BakPhar. ⚠️ Live findings vs old model: F5 `0x2A` fires only in THEATER (position-save + scratch seed), `0x2B` only in TRAINING (entry0 refresh) — neither is Comstar-specific; COMSTAR.BLD uses shop cases `0x06/0x07/0x08`; trend bytes are RNG-seeded, not `0x77`/`0x70` visit markers; `Price`-field values ~3100 are **not** share prices (shares trade flat 1 cr, no per-share price shown). Full live memory map in `docs/economy.md`. Stock UI is driven by `COMSTAR.BLD` bytecode; a dedicated Godot stock UI is still pending.

**Spice86 `master` sync** — the emulator stack now builds against upstream Spice86 `master` (2026-10-13: `28a877fc`, 0 errors, no API breaks). Upstream replaced `ILoggerService` with `Microsoft.Extensions.Logging.ILogger` and bumped ModelContextProtocol to `2.2.0`; the MCP transport fix lives upstream as PR #2246.

**MCP screen capture tools** — `bt_screenshot` + `bt_read_video_mode` let the AI visually orient inside the emulated game:
- Text modes (0x03 boot prompts) read char/attr pairs from `B800:0000` → 80×25 readable text
- Graphics modes (0x13/0x0D/0x0E) sample `A000:0000` pixels 4×4 → 80×50 luminance grid via the standard VGA 16-color palette
- Validated end-to-end: adapter prompt → drive prompt → mode 13h intro → world map navigation, all guided by screenshots
- Also fixed `DsAddr` to use the fixed game data segment `0x1DE9` (runtime DS varies per scene: 0x1DE9=world map, 0x3858=building interiors)

## Next: Phase 7 — Polish & Migration
- Godot stock-market UI on the live-verified holdings/table model (`docs/economy.md`) — not the old 0x2A/0x2B attribution
- ViewportManager refactor to w4FBC-style narrow-flag model
- TileMapLayer migration (TileMap → TileMapLayer for Godot 4.4 compat)
- End-to-end playtest & bugfixing

## Emulator tooling notes

- **Playtest harness**: `tools/playtest/bt.py` drives the original game via the MCP endpoint (8086) + HTTP memory API (20000): BDA keyboard injection (head/tail at `0x0040:0x001A/0x001C` = decimal 1050/1052), state reads, and true-colour PNG rendering.
- **`bt_screenshot` palette fix (2026-09-27)**: it previously mapped mode-13h pixels through a 16-colour table, so custom-palette screens rendered blank. It now uses the live DAC palette; a new `bt_read_palette` tool exposes the palette.
- **Game-state segment question (CRITICAL)**: live state (credits/state/story/units) was observed at `ES:0x2A0F` while `DS:0x1DE9` reads zero. See [Open Questions](Open-Questions) — this blocks state-driven playtesting until resolved.
- **"Freeze" is usually a BIOS key wait**: when the emulated game looks stuck it is normally spinning in the BIOS `int 16h` wait wrapper at `19FC:B57` inside a building/dialog (cycles still advancing), not an `w014A=2` main-loop stall. Deliver a key via the BIOS buffer to resume.
- **Keyboard injection address**: the BIOS head/tail live at `0x0040:0x001A`/`0x001C` = decimal **1050**/**1052** (an off-by-one reads a garbage pointer).

**2026-12-22 C slice 1A (`2bb1041`, group 41):** exact new-game startup on MAP1 in `btech-c` (`loop_new_game_state`/`loop_new_game`, `LoopWorldRuntime` dither/block_grid/stock rows, 273-draw cold boot end `AA 81 50`, cursor `C45/C019`), default SDL startup + live font load; 41 OK data+no-data, gates green. Next: slice 1B Training written quiz + TRAINING opening user play; boot title/ANIM/music + first-time/load prompt + original save load slice queued.

**2026-12-22 C slice 1B (`737b084`, group 42) + pacing (`cecc79e`):** `btech-c` training.c/.h
written quiz `1467:08A8` + TRAINING.BLD opening through `F5 01`; persistent new-game BldState
into staged BLD; default pristine + `--quiz-cracked`; real Xvfb/SDL user-play verified
(walk prompt, quiz fail/cooldown/re-entry, cracked pass, greeting Yes/No, decline, briefing,
mech menu, Wasp, mission fail text, back). SDL loop paced ~70 Hz retrace (`plat_wait_retrace`).
42 OK data/no-data; all gates green. Next: startup title/INFOCOM/BTTITLE/WWOODBT music/
first-time+load prompt/O15 presentation + live original-save load wiring; world render W2/W3;
`0FDC:0629` mission engine (later landed M4.1 `e03ac64`, 52 OK).

**2026-12-24 M4.1 mission engine (`e03ac64`, group 52):** `mission.c/.h` exact `0FDC:0629` args 0..9 + `0D49`/`134B`/`19F3`/`19DD`/grading/epilogue + `TRAINING.BLD` routing after F5 01; `BldLink.mission` yield/resume; loop `loop_mission_*` host wiring; 52 OK data/no-data, 26 BLD pins/51 prior groups unchanged; real SDL arg0 mission to pass `MISSION DONE arg=0 ticks=201 pass=1`; residual host callbacks/HARNESS documented.

**2026-12-24 M4.2a BLD helpers (`2a8b323`, 53 OK):** `137F`/`1441` `[54EC]` writes + ledger corrected **0/5/10/7** (value3 7 draws, file 0xE3C2); `152F` save/restore + STINGER `2965:3EA`; `1762` ammo-purchase screen; `1467:0002` modes; `17B9` contract + 0B5E initial wrap; `0CDE` geometry; `183B:000A` conditional rules/host callback; `text_menu_set_top` +2; `4CAC(1)` body + `135D:0004` tail. Group 53 `selftest_bld_helpers`; 52 prior groups/26 BLD pins unchanged; fresh pins unchanged; real SDL regression clean; residual HARNESS/OPEN documented.

**2026-12-24 M4.2b BLD runtime hardening + sound hooks (`54bbcbc`, 54 OK):** strict dispatch pause HARNESS APIs + `BldState.yield_dispatch_case` (default auto-resume/pins unchanged); wait phase `BldLink.wait_phase`/`frames_phase0/1` + loop APIs (`[32AC]` 0/1); `[56F2]:458C` demo recorder `key_record` + counters; correction `'h'(0x68)→'H'(0x48)` (F10=`0xFFBC`) and 0259/`[0152]` paths; `audio_set_cue_cb`/`audio_set_enabled`/`audio_last_cue` + `BattleSoundCb`/`battle_set_sound_cb`, E4/19BF guard `[015C]`, bridge+direct play, hit cue 4; group 54 `selftest_bld_runtime_m42b`, 53 prior groups/26 BLD pins unchanged; real SDL regression clean; HARNESS/OPEN documented.

**2026-12-24 M4.3a story-hub buildings + post-raid branches (`42e2687`, 55 OK):** E9/EA opt-in host hooks (`BldRoomHandlerCb`/`BldCondActionCb`, `0FDC:04CC/0494`, `[5462]:3938==0`); `D30C[0x0E]` corrected to F5 case 0x0E occupied unit-slot count 1..7 (not raid flag); full interactive branches for CITADEL/BARRACKS/BARRACK2/COMSTAR/LOUNGE/PARTY/MAYOR/JAIL (38 real-BLD scenarios, deterministic twice); group 55 `selftest_story_hub_buildings` 55 OK data/no-data; real SDL title→prompt→MAP1+loop and `--map/--enter` all eight hubs; residual HARNESS/OPEN documented.

**2026-12-24 M4.3b service/amenity buildings (`7c1e262`, 56 OK):** weapon price table 11 entries (`...250,1500,1500`; entry10 inferno `DS:0x4F6C`=1500); 81 real-BLD scenarios across ARMOR/WEAPON/WEAPON2/CLOTHES/REPAIR/GARAGE/HOSPITAL/ARENA/THEATER, deterministic twice; group 56 `selftest_service_buildings`; all nine entered from real map slots in SDL/CLI; 55 prior groups/26 BLD pins/fresh pins unchanged; HARNESS/OPEN unchanged.

**2026-12-24 M4.3c cache/endgame buildings + story transitions (`c79055b`, 57 OK):** no bld.c changes; HUT/FINDIT/FROB/ENTRANCE/INSTRUCT/VIEWDISK/ENDMECH/WINSCENE 26 real-BLD scenarios + carried flag chain (group 57 selftest_cache_endgame); HUT gauntlet passable correction (Q2 0xDBE RENDER_TEXT success, F4 35=1/F4 36=1), FROB ends 0xDD9, TRAINING leave path F4 0D 00+F5 0C@0x1BE6 not raid; map-number [53D0]:0x00FC/b0057 findings, loader consumer OPEN; 56 prior groups/26 BLD pins/fresh pins unchanged; real SDL/CLI entries verified.

**2026-12-24 M4.4a map transition + story-state closure (`59275a0`, 58 OK):** new story.c/.h; map-number `[53D0]:0xFC`/`[5604]:0xFC` write-only no reader; MAP11 explicit `2DA8(0x0B,4)` + MTP differs; DESTRUCT.ICN latch; no runtime tile-property writer; 1631:11AB budget loop/prop20 b0055/b0056 corrections; marker D517 never cleared; D333/D335 refs; NPC 24C2 helpers; group 58 58 OK; real SDL/CLI regression clean; OPEN list documented.

**2026-12-24 M3.1 natural encounters + spawner integration (`b74b749`, 59 OK):** exact encounter gate `(RNG&(s16)D330)==0 && D310!=0 && D346==0` (one unconditional draw/0800 iteration), `D310` corrected to `D30C[4]` invasion flag (only writer 0FDC:0629 mission grading; pristine no random encounters until invasion), 28DB/183B arg0/spawner integration, loop NATURAL source, arena HARNESS; natural pin 92 draws/records 10/13/15/active {15,18,21,23}; GAME5 captured-map seed 10 03 02 battle 3 rounds/credits 57→60; real SDL natural encounter 9 rounds/49 shots returned cursor preserved; group 59 `selftest_encounter_spawn`; 58 prior/26 BLD pins/fresh pins unchanged; HARNESS/OPEN documented.

**2026-12-24 M3.2a combat integration closure (`cd21f72`, 60 OK):** unified 24-slot views/pos_409a 24, staging/mirrors 409A/D55E/40A2, 183B args; live-world prop-0x0F root cause `--world` origin (0,2) dither tail (real cursor 576/576 passable; natural encounters now place/run); group 60 60 OK; real SDL live MAP1 natural encounter 9 rounds/49 shots returned cursor preserved; M3.2b residual (183B presentation, arena auto-wire, 40A2 consumer, death prompt/restart) OPEN.

**2026-12-25 M3.2b combat engine residual closure (`0a531c5`, 61 OK):** arena `0629(8)` synchronous auto-wire via BldLink.mission/scene_setup(2)/loop_combat_arena + D32D verdict, 3992 shared word/writers/readers, 4014/4024 +0x10 view sync, 40A2 write-only/no consumer, [569A]:0x65B=URBANMECH template (0x2965:0x65B, file 0x2B8DB FNV 0824F0ED), marker 0x7C pack/unpack/bit0 toggle; group 61 `selftest_combat_residual` 61 OK; 60 prior/26 BLD/fresh pins unchanged; residual D55E live clip/C620/dummy/16AB/tail scratch/AI f88978/turn order/183B presentation/party-wipe death prompt OPEN.

**2026-12-25 M3.3a combat loop wiring + battle presentation bridge landed (`4964d7b`, 62 OK):** `loop.h/.c` adds `LoopBattleMessage` (`SETUP/ROUND/HIT/MISS/KILL/VICTORY/ELUDE/WIPE`), `LoopBattlePresentFn`/`loop_set_battle_present_cb`, `loop_battle_view_draw` + `LoopBattleViewAudit` (frames/units_drawn/last_fnv/panel_fnv/last_message/panel_unit/armor/structure/heat bar values) + `loop_battle_view_reset`, `loop_set_battle_shot_path` (HARNESS PPM capture), `loop_stage_combat_salvage_cb`/`swap_cb`, `loop_combat_death_pending`/`loop_combat_aftermath_reset`/`LoopCombatDeathAudit`/`loop_combat_death_restart`/`loop_set_death_prompt_cb`; `LoopCombatResult` salvage/loot-swap fields; `battle.h/.c` `BATTLE_MSG_*` + `BattleState.last_shot_msg`. **Victory order:** `04F9` salvage gate/body (`183B:117C..124C`) runs BEFORE wrap-up/scrap and the `1251` tail (`094B` cash → swap tail → `D335=0` → heal sum/`1431:000A(0)`); a salvage grant consumes the wreck marker so wrap-up scrap sees none. **Death/restart:** `[014A]` is the party-wipe finish; battle clears it on party death (`1631:1A9F/1AE8:1BD7/1CD3:139A`); natural/arena drivers clear `w014A`/`w014a` and latch the `0800:0496` prompt (staged HARNESS keeps old gate); `loop_run` runs the prompt after the synchronous BLD/combat stack returns, live Yes/No (default Yes), Yes → `0800:4DC7` + world render invalidation, No → `[0152]=1`. **M3.3a correction (M3.3c `23dd7e4`):** `0800:4DC7` DOES call `2DA8(4,1)` at `0800:4FF8` (8 draws/map staging) and `051B` at `0800:5094` (unit projection); full restart = pre-vector + 8 inline draws + 2DA8 8 draws/map state + 051B (the M3.3a "no 2DA8/no map re-stage" claim was wrong). **Presentation:** battle map + units `(rel & 0x7F) << 3` (`051B`/`2A93` formula) with `0E4B` windows, M3.3a panel bars (half armor 6, full 14, heat `0x1E`→14, `0x0F`→7, empty structure 0) were audit-only HARNESS, not the real HUD; `PARTY WIPED` was a HARNESS string absent from `UNBTECH.exe`; M3.3a pins `0x1200A640`/`0x04B9A7F9` were refreshed by M3.3b to `0x19FE7E9E`/`0x55A6723B`; exact HUD landed M3.3b below. New group 62 `selftest_combat_presentation`: view draw/units/bars/twins/perturb/NULL/C620 fallback/shot message; sink order `SETUP→ROUND n→outcome` + no-side-effect twins; death prompt Yes/No/Jason/Rex/`[01A8]` gate/closed/NULL default Yes/pending; salvage order gate 0xF/2 draws/marker consumed/No 0 draws/scrap-before-loot/credits/15E6 swap tail; data MAP1 battle frame; **62 OK** data/no-data; 61 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` unchanged. Real SDL: `--frames 120` title→INFOCOM; `--new-game --frames 120 --dump-fb` MAP1; `--encounter 0x1F` natural encounter presented map+units+panel+messages, party wipe at frame 37; `--death-answer no` exits, `--death-answer yes` restarts 200 frames back on world map (MAP1 `4DC7` cursor); deterministic reruns. HARNESS/OPEN at M3.3a (status after M3.3b): exact HUD/text/engage/fire stream/marker/path API closed M3.3b; still OPEN: interactive player turns/orders, per-class sprite-id composition beyond stream+base, beam/missile steppers, movement-path visuals, ammo/heat text, LoS display, combat ANM clips, `24F0/2556` outcome enum, room/dummy FX, arena death prompt while BLD active, weapon-swap menu geometry/`C6EB`, `183B:0660` raw RNG draw + invasion-edge. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live shots 141/141, fixture/bld_tools, diff-check).

**2026-12-25 M3.3b combat presentation HUD/effects landed (`771aa10`, 63 OK):** exact combat HUD windows from pinned 1E56 descriptor table (EXE `0x2B9B0`): window 4 = char (1,1) 11×11 → 88×88 px at `(8,8)..(95,95)`, window 3 = char (1,13) 11×11 → 88×88 at `(8,104)..(95,191)`, confirmed vs real capture `live-capture2/battle_menu.png` (two stacked boxes; top "Jason's / CHAMELEON", bottom command menu). `183B:000A` fills window 4 with force text then window 3 with engage prompt; `183B:14C3` fills window 4 via `0DAB:18E8` and window 3 with command menu. `loop_battle_view_draw` now draws exact windows through existing text-window engine (clear + `1E56:03F5` + frame), exact 10/8-item menu with `0B5E` XOR bar (record 3 colour `0x0E`), shot/crit messages, fire-FX sprite from exact stream; audit adds `hud_fnv`, window rects, `hud_windows`, `hud_menu_items` (10 for party mech slots 0..3 else 8), `hud_menu_sel`, `fx_sprite`; bars remain audit-only (not drawn; M3.3a HARNESS bars). New `battle.h/.c` APIs: `battle_setup_force_text` (`"Attacking force:\r"` + `"<n> 'Mech[s] and\r"` only n>0 with `0800:2A69`/DS:0x51B `s` + `"<m> human[s]."` with `0800:2A7E`/DS:0x51D `.`), `battle_setup_text` (`BATTLE_TEXT_ENGAGE/EVADE_FAIL/UNEASY/PRESS_KEY/ELUDED/NO_ESCAPE/ENGAGED` = DS 0x3428/0x343A/0x3452/0x050D/0x3936/0x3497/0x34B8), `battle_setup_engage` (exact `183B:048A..04BE`; Yes 0 draws; No exactly 1 raw draw, `(draw&3)!=0` evaded else fight + did-not-evade; independent ref draws `0x88`/`0x7E`), `battle_shot_text`/`battle_critical_text` (`"\rMissed!"`, `"\r\x06\rHit "`, `"\rKilled him!"`, `"\rCritical!"`; crit shown while `0x4586` set), `battle_weapon_name` (DS:0x2ED8 33×0x11 incl `"Kick      "`), `battle_armor_type_name/max/hud_armor_text` (DS:0x4DDB/0x4E8A, `"Ruined"` DS:0x1257), `battle_hud_party_text` (`pilot+"'s\r"+mech`, DS:0x121E); effects `battle_fire_stream` (DS:0x41D8 `7C 7D 7C FF`, re-arm `1F6[0x18]` at `1000:5FBB`), `battle_unit_blit_id` (stream + `0x68` acting `5E8F` / `0xFA` target `601E`), `battle_walk_draw_pass` (`TEST [bp-4],3` Tandy-only `w4FBA==1`; EGA every pass), `battle_marker_frame` (`(id&0x7E)==0x7C` XOR bit0 — only 0x7C/0x7D toggle), `battle_path_glyph`/`_run`/`_marker_width` (DS:0x3B06; `183B:1774` width 3 slots 0-3/12-15 else 1). No engine RNG/state changed (`battle_setup_engage` is library-only, not wired into `loop_run`); screen pins refreshed `S62_PANEL_FNV 0x1200A640 → 0x19FE7E9E`, `S62_REAL_FNV 0x04B9A7F9 → 0x55A6723B`; group 63 uses `S63_PANEL_FNV 0x19FE7E9E`, `S63_REAL_FNV 0x55A6723B`; fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B`, all 62 prior groups and 26 BLD replay pins unchanged. New group 63 `selftest_combat_hud`: 63 OK data/no-data. Real SDL: exact windows + command menu + `Killed him!` in window 4, party wipe frame 37, `--death-answer no` exits/`yes` restarts world map (`Jason`, `C-Bills: 20`), two reruns byte-identical. HARNESS/OPEN: background outside windows/frame shape id0/menu default selection/pilot-mech name source/force count mapping/FX art+placement/path glyph screen placement/walk stream runtime; interactive turns, ammo/heat text, LoS, ANM clips, `24F0/2556` enum, room dummy FX, arena death prompt, swap menu/`C6EB`, `183B:0660` raw RNG draw + invasion-edge OPEN. Gates green. **Corrections:** `PARTY WIPED` not in `UNBTECH.exe` (M3.3a HARNESS label); 0x7E/0x7F do not toggle under `(id&0x7E)==0x7C`; walk 4th-pass gate Tandy-only (`w4FBA==1`).

**2026-12-25 M3.3c full 0800:4DC7 restart correction landed (`23dd7e4`, 64 OK):** verified in `reko/segments/UNBTECH_0800.asm`/`.c`: `fn0800_4DC7` spans `0800:4DC7..5135`, calls **`2DA8(4,1)` at `0800:4FF8`** (8 raw NPC stock draws + map state: `[0150]=0x55`, `D346=0`, block-grid ramp, names/tables) and **`051B` at `0800:5094`** (unit projection), then flags 5094. M3.3a's "does not call `2DA8(4,1)`/no map re-stage" was false; caught by the free bulk-evidence A/B test (Muse Ember flagged the doc-vs-Reko contradiction; Nemotron repeated the stale doc claim). `loop_restart_new_game` kept as pre-2DA8 helper; new `loop_restart_new_game_full(gs,bs)` runs pre-vector + 2DA8 tail + 051B via `loop_new_game_map` against loaded map/runtime (missing map/NULL bs guard); `loop_death_prompt` Yes uses full; `loop_world_runtime()` returns mutable pointer. Startup `loop_new_game_state` exact 273-draw pin preserved (no double 2DA8). New group 64 `selftest_restart_4dc7`: NULL guard, missing-map pre-only/twin, MAP1 full restart 16 restart draws (state `2A D1 C0` after pre, `54 C0 A8` after 2DA8), w0150/D346, block-grid base 0x664/len64, pos_rec/pos_save/pos_397c/pos_40aa from independent draws/tail, 051B unit0 at 4004/4036/406A, twins, startup 273 pins, death prompt Yes staged 2DA8 rows/block grid; 64 OK data/no-data; 63 prior groups/26 BLD pins/fresh pins `85A1485E/6508C370/2D44F422/7DF2D70B` and HUD pins `0x19FE7E9E`/`0x55A6723B` unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL (Xvfb): `--new-game --encounter 0x1F --death-answer yes --frames 200` returns MAP1 world C45/C019; `--death-answer no` exits frame37. Pipeline note: free `flint-v1.1-free` built/committed the fix then hit free usage limit; general default moved to `opencode/deepseek-v4.1-flash-free`.

**2026-12-25 M5.3a SPACE action menu + Save/Load menus landed (`b467e49`, 65 OK):** `loop.h/.c` exact incremental `0800:2C50` action menu + `0800:32B3` Load menu + `0800:35D3` Save menu/messages in `loop_dispatch_key`/live loop. New loop APIs `loop_menu_reset`, `loop_menu_active`, `loop_menu_kind`, `loop_menu_audit`, `loop_menu_window`, `loop_menu_state`, `loop_menu_open_action`; `LoopMenuKind`, `LoopMenuMessage`, `LoopMenuAudit`. Menu suspends encounter/timer loop and blocks `phase_render` from overwriting; close repaints world+panel via `loop_world_paint_full` (or clears no map); successful Load replays `saveload_apply` and refreshes live cursor/unit/render/panel. `saveload.c/.h` adds `saveload_load_slot_status` (`OK/NO_FILE/NO_INFOCOM/BAD_SAVE`, existing `saveload_load_slot` preserved), `saveload_set_load_override` (test-only), `saveload_set_save_override`, `saveload_save_slot_path`, `saveload_save_slot`; `world.c/.h` adds `world_write_file` (HARNESS under --workdir/CWD); `--dump-fb` also saves final frame after loop_run exits. **Exact ASM:** `2C50` mutates window-1 top/height not x/w: fresh `(14,13,25×7)`, party `(14,12,25×8)`; menu 1 rows 7/8 `yoff=0,width=25,colour=0x0E`; draws frame id 1; chunks DS:051F/0543/055B/0592; cursor fresh (17,6)/party (17,7); party gate any story slot 0..3 byte0!=FF, Allocate row2 (Load 4/5, Save 5/6, Show 6/7). `32B3` Load: window3 `(1,13,11×11)` at (8,104) 88×88, no frame, DS:05C7, menu 0x28 file 0x2BCC0 `yoff=1,width=11,rows=7,colour=0x0E`, cursor (6,7), bar x8..95 y=(13+1+sel)*8, Cancel row6, slot rows DS:0158='1'..'6' (DS:0154 `Game0`→Game1..6); missing GameN clears win3 + DS:640+GameN+DS:658 `06 0F` + key wait; invalid version DS:601 + key wait (original 34D3 fixups; C keeps pre-load state — U-SAVE-4 boundary); missing INFOCOM original 2913 retry loop HARNESS keeps menu open. `35D3` Save: gate `D34E == state[0x42]` before menu; refusal window7 `(14,10,25×5)` clear+frame0+DS:6D2+1F3D:086A 50-retrace/drain+key wait; normal window3 clear+DS:0673, menu 0x28, no frame, cursor (6,7), Cancel row6 no key wait; no overwrite confirmation; original opens INFOCOM then existing GameN write-only without truncation (new AH=3Ch), writes version 0x0C + 0xF44 body + cursor X/Y (2+2) with per-write checks; success no message/key wait/tail repaint; failure clear win3, window fg4 (2 adapter0), DS:6AD `06 0F` + key wait+tail. Persistent shared menu selection across reopen is faithful `0B5E` +8 (after Load Five next Save opens row4); `loop_menu_reset` resets tests. New group 65 `selftest_save_load_menus` 65 OK data/no-data: fresh/party rows all slots, exact text rows/cursors/menu records/frame ids/bar pixels, all action-row mappings, Load/Save geometry/cancel/wrap/ESC ignored, missing/invalid load UI, missing-INFOCOM HARNESS, Save failure + map-room refusal, temp write/reload/capture identity, real GAME5 menu load (57cr, holdings {0,13326,0}, cursor 0x0215/0xC035, CHAMELEON, flags/UI, RNG preserved), twins, unknown-byte preservation, guards/reset; 64 prior/26 BLD/fresh/HUD pins unchanged. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE exact 7 rows; Load Five GAME5→world 57cr Jason/Rex/Russ cursor; Save temp GAME3 3913 B differs GAME5 one byte (offset 3344 D323 0x58→0x44 live tick) proving unknown-byte preservation; tracked saves untouched. HARNESS/OPEN: non-Load/Save action rows close-clean stubs `action_unsupported` (3BD0/4D57/378D/1431:000A(0)/3D40); refusal delay/key drain collapsed; invalid save leaves pre-load state unchanged (U-SAVE-4); 1631:032F(0)/28CC(1) tail disk/flush side-effects HARNESS; existing-file truncation differs on longer files (`fopen wb` vs write-only no truncation); no overwrite confirm; MAP1 assumption/other-map saves and D346!=0 135D:0004 redraw OPEN.

**2026-12-25 M5.3b settings menu + Heal Characters wiring landed (`a8111a3`, 66 OK):** `loop.h/.c` adds `LOOP_MENU_SETTINGS`, `LOOP_MENU_SETTINGS_MOVE`, `LOOP_MENU_SETTINGS_SPEED`, `LOOP_MENU_SETTINGS_OUTTAKE`, `LOOP_MENU_QUIT`, `LOOP_MENU_HEAL`; `LoopSettingsKind`, `LoopHealResult`, audit fields/counters, `loop_menu_yesno_state`, `loop_settings_kind/speed_value/outtake_value/sound_value/outtake_mask`. Exact settings `0800:3BD0`: uses current window1 from `2C50` (no `0281`/`0004`), fresh (14,13,25×7)/party (14,12,25×8), clear+03F5; main DS:896 + DS:8C9 "ff"/DS:8CC "n" + DS:8CE, menu 0x21 yoff0 width25 rows6 col0x0E, cursor end (6,5); movement DS:8F9, menu 0x27 yoff1 rows3 selection [015A]-1 (extra `--` when 4), restored yoff0 cursor (10,3), results 0/1/2→[015A] 1/2/4, D34E state[0x42] forces1; speed DS:92F, menu 0x22 yoff0 width25 rows6 col0x0E cursor (8,5), [015E] result0..5 boot default2, calls 4CAC(1); outtake DS:95D, menu 0x26 yoff1 width25 rows3 col0x0E cursor (12,3), stores [015A]/[015E]/D35B, calls 4CAC(1); quit DS:993 then DS:9CF same cursor, wrapped rows13–17 incl Yes No, 1A13(0) default No, Y/y/Left=Yes, N/n/Right=No, Enter/Space confirm, ESC/other redraw, writes [0152]=1/0. Outtake correction: D35B = BldState.state[0x4F] inside 256-byte state block (`SAVEGAME_DS_OUTTAKE=0xD35B`, body 0xD47/file 0xD48); 0800:33FE copies to menu0x26 record+8 [53E6]:02F8; DS:AC4 masks 0x0003/0x000F/0x003F; 0800:48B7 takes outtake path when `(raw_draw & mask)==0`. Heal: 0800:2D72 pushes0 → 1431:000A → 2D9F 1F3D:06C3 border repaint; same free helper as BLD case0x18, no 1FDF. New public `bld_hospital_free(BldState*)` wraps exact helper (D335 cooldown/doctor C61E/nested 0x17/1D6 dice only RNG/C623 clamp/D335=0x3F); `BLD_STATE_35B=0x4F`; 4CAC(1) via loop_world_panel_draw(...,1); 4CAC(0) via heal event sink. New group 66 `selftest_action_settings_heal` 66 OK data/no-data: routing, exact settings strings/window/cursors/menu records/wrap/ESC, all options/submenus/values, movement live MAP1 repeat, speed 4CAC(1), sound XOR both ways/audio guard, outtake D35B/masks/save-body, quit default/Yes/No/w0152, heal nobody/cooldown/wounded/doctor/rejection/treat2/mult/cap/RNG end/D335/twins; 65 prior/26 BLD/fresh/HUD pins & BLD case0x18 pins unchanged. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: settings exact 6-row menu, dynamic sound On/Off, movement One/Two/Four, speed Fastest..Keypress, outtake Show/Very Frequently/Frequently/Infrequently, quit wrapped Yes/No default No (Yes exits w0152 at frame139/400); heal fresh/GAME5 Nobody is wounded window7 with action-menu frame; wounded temp GAME5 shows Russ Hospital Surgery/Field Surgery Kit/`Jason healing.`/`Press a key.`. HARNESS/OPEN: combat speed [015E] stored/audited, actual `0xC*[015E]` retrace/keywait delays not wired into combat presentation; outtake mask/helper exposed but full EA/48B7 presentation path not newly wired; heal 50-retrace counted/keywait any-key, D335/4CAC(0) execute before UI dismiss (original keywait precedes; final state exact, timing collapsed); 4CAC window select-back not reflected in menu accessor for heal (panel pixels drawn); Allocate 4D57/Inspect 378D/Overhead 3D40 remain `action_unsupported` stubs.

**2026-12-25 M5.3c Allocate + Inspect Character action rows landed (`4a01e8d`, 67 OK):** `loop.h/.c` wires Allocate (`4D57`) and Inspect Character (`378D`); Show Overhead Map (`3D40`) remained `action_unsupported` at M5.3c (wired M5.3d below). New menu kinds `LOOP_MENU_INSPECT_PROMPT/MECH/CHAR/CHAR_DETAIL/MECH_DETAIL`, `LoopMenuMessage::LOOP_MENU_MSG_ALLOCATE_DANGER`, audit fields/counters, accessors `loop_menu_inspect_detail/character`, `loop_world_block_codes[_set]`. `bld.h/.c` adds `BldState.heat[8]` runtime-only ([5458]:slot+0x6E, not save body), public `bld_assign_1467_0002(BldState*,u16)`, `bld_party_menu_candidates()`. **4D57:** gate exactly 9 bytes `ES:[0x7A4..0x7AC]&0x80` with `ES=[53C8]`=1DE9 render segment (Reko ~0x079A is display of cmp 9h; no 0x79A range; live GAME5 table at `live-capture4/ev028_03AB_map.bin` offset 0x7A4=`9d 9e 9f 3e 3c 26 3f 39 27` bit7 set => refusal). Pass tail `1467:0002(0)` -> `4CAC(1)` -> `0388` clear window4. Fail `1CD3:17C6` window7 clear/frame0 + `DS:0xACE` `It would be dangerous to dismount so close to a populated area.` + `1F3D:086A` delay + `1F3D:0259` key wait. **378D:** window6 (14,1,25×23) clear/frame0, prompt `DS:0x6FF` rows1–3 Yes/No row4; labels `DS:0x772/0x7A3` green 0A (CGA1), 2867 fields 0F; pilot/health line (0,4) overwrites Health: to `<pilot><health phrase>`; armor paragraph row8 `4DDB[type]-C622`; traitor tell `D333 && D331==slot` `DS:0x7FF` at (0,8) fg0E sets `[53EC]:374A=1` and skips armor; toggles MedKit (8,21)=D450, Mapper (20,21)=D33D(state[0x31]), Field Surgery Kit (19,22)=D451; mech roster 1CD3:0D rows D31A+1, extra row reads list[sel] zero -> slot0. **0DAB:1AFE detail:** header DS:127E, name/tons 0E, pilot 02, rider 03/Unknown/None, 3 skill bars, armament bar C74A+count(==0x22), armament rows weapon name index v-1 + loc bands LA..H + dim08 bit7, actuators low nibble legs/high arms vs +0x69/+0x6A, 11 armor/aux bars DS:131C/1332/1306, heat clamp0..30; 378D zeroes selected story slot heat before detail; BTSTATS.CMP load-once background via render_icn_load+scene_unpack; world_render_reset zeros block codes; panel/world repaint preserved. Group 67 `selftest_action_allocate_inspect`: accessors/guards, Allocate live-table/single-byte fail/pass mapping/4CAC/0388/refusal window7/keywait/state-RNG untouched; Inspect fresh char screen, armor uninjured/lost/partial, traitor tell+374A=1, flags, roster No/extra row/slot selection, party Yes path, mech roster, 1AFE detail fields/armament/actuators/armor/heat, no-bg font render, twins, invalid guard, GAME5 block codes/CHAMELEON/Jason/Russ slot2; 67 OK data/no-data; 66 prior/26 BLD/fresh pairs `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B` & BLD case0x18/M5.3a/b checks green. Gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL temp workdir: fresh SPACE Inspect Character window6/character screen (Jason/Weapon Cudgel/Armor None/health/Skills/MedKit No Mapper No/Field Surgery Kit No); startup GAME5 party prompt/roster/detail with BTSTATS background (Jason/Inferno/Flak Suit, CHAMELEON/COMMANDO detail, actuators OK); Allocate live pass and refusal message staged via gdb (C real-play load does not refresh 1DE9 0x7A4 table yet); tracked saves untouched. HARNESS/OPEN: 1467:0002 interactive assignment loop remains delegated `BLD_UI_1467_0002`; 1AFE 16-pass palette cycling (`1F3D:0525`/`134C`/`1360`) + heat-bar blink timer OPEN; 086A delays counted; out-of-range signed story/unit/roster indices and arg>=12 detail fields guarded; real-play load needs 1DE9 0x7A4 refresh before SPACE (OPEN); Show Overhead Map 3D40 remains stub (M5.3d).

**2026-12-25 M5.3d Show Overhead Map action row + visibility mapping landed (`d92a227`, 68 OK):** `bld.h/.c` adds `BldState.visibility[2048]` (`BLD_VISIBILITY_BYTES`) mapped from/to save body visibility block (no longer opaque; `saveload.c` round-trips GAME5 fog bytes) and `bld_invoke_0800_2da8()` exit 3×3 refresh wrapper. `loop.h/.c` adds `LOOP_MENU_OVERHEAD`, `LoopMenuAudit.overhead_*`, `loop_visibility_reveal()`, full `3D40` cursor save/restore/arrows/SPACE/forced exit and deterministic `3FAE` screen. **Verified decode corrections:** center cell builds/loads `MAP<cellByte>.MTP` (`3B68/3BB6/3B22`, `28CC(1)`, conditional `28CC(2)`), not a text label; `<0x90` tile branch is TINYLAND source `[53FC:4588]+tile*0x20` seg `[53FC:458A]`, `>=0x90` is MAP chunk via `45C2/1F51` (old docs reversed); `1F04` row stride `0x28`; `0971` clears DX before direction-bit assembly; forced non-SPACE exit when `D346!=0 || D310==0`; GAME5 cursor `0x0215/0xC035`. Exit: 3×3 `2DA8` cells only when `D346==0`, queue clear, `1DA8`, `1314/18EF/051B/06C3/4CAC(1)/0388/014C=0` + world repaint. Group 68 `selftest_action_overhead_map` 68 OK data/no-data: row fresh/party, 014C set/clear, cursor save/restore/arrow clamps/SPACE/forced exit/key ignore, 3FAE geometry/tables/labels/hint branches, center cell descriptor/MAP load, 24×40 fog pass, cursor formula/blink/RNG exact, screen FNV, exit 3×3 2DA8/1DA8 + D346 gate, twins/guards, GAME5 data; all 67 prior/26 BLD pins/fresh `85A1485E/6508C370/2D44F422/7DF2D70B`/HUD `0x19FE7E9E`/`0x55A6723B`/action-menu checks green. Gates green: make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check. Real SDL temp workdir: fresh Show Overhead Map hidden-map/cursor/hint `Press any key to return to game.`, Right/forced exit pixel-identical world; GAME5 map/cursor/hint `Arrows to move, space to exit.`, arrows change overhead view, SPACE exit 0-pixel-diff world/panel; tracked saves untouched. HARNESS/OPEN: timed blink redraws collapsed (one raw `207F:0BC0` draw per 3FAE render iff cursor on-screen); `135D:0327` table swap/`D178&=0x7F` counted no-ops; DOS drive-select `28CC/207F:014C` + missing-`MAPn.MTP` retry HARNESS; TINYLAND cells beyond loaded range/palette-cycle timing/live capture frames OPEN; visibility now mapped (D118/D138 open); all SPACE action rows now wired.

**2026-12-26 M4.4b1 full `0800:2DA8` refresh + block-grid/codes landed (`743530c`, 69 OK):** `bld.h/.c` adds `Bld2da8Host` (`read_mtp`, `icn_load`, `grid_ramp`, `drive_select`), `BldLink.host_2da8/host_2da8_ctx`, `BldState.alt_x_table[16]`/`alt_y_table[16]`, map2da8_*/drive_select_*/icn_*/d1_2da8 audit fields, public `bld_invoke_0800_2da8_host`/`bld_invoke_0800_4621`; full `fn0800_2DA8` body (MAP filename, 28CC sequence, n==0x0B DESTRUCT/latch, `0800:4621` restore, MTP reads/tables, DS:170 cell ramp host call, `[014C]` gate, signed args, headless missing/truncated MTP break). `loop.c/.h` parallel exact 1DE9 model (0x3000): `loop_world_exact_prepare/reset/segment_mut`, `loop_world_invoke_2da8`, `loop_world_refresh_after_load`; host callbacks for MTP read/DESTRUCT+BTTLTECH ICN/DS:170 ramp/drive-select; `loop_world_block_codes` exact 1DE9:7A4..7AC; 32B3 3×3 refresh in `menu_after_load`; 3D40 exit exact refresh; 4DC7/new-game build exact model without extra draws; startup_load_slot_cb promotes dither + refresh after real GAME5 load. **Corrections:** args `[bp+6]`=cell index `DS:0x170[arg6]` (world4; 3×3 grid 3*row+col), `[bp+8]`=signed map-number word; filename signed decimal `MAP<decimal>.MTP` (0x80→MAP-128.MTP); MTP read NOT skipped for n=1/0xB/≥0xE (old docs wrong); only trailing `28CC(2)` conditional on n==1||n==0x0B||signed n≥0x0E; `0800:28CC` = DOS drive-select INT21h AH=0Eh, not sound (map7 2,1; map1/0xB/0x0E 2,1,2; restore adds 2,2,1,...). MTP offsets: 5 header; 0x80 NPC names; 0x100 building names; 4×0x20 X/Y/altX/altY; 0x10 slot map; 0x08 tail8; 0x1000 raw tiles at +0x21D; ramp 0x90++ DS:170[cell] at `(header[2]<<3)+header[1]`, rows=height>>3, cols=width>>3, stride8. Static caller cell table 2965:0030/EXE 0x2B2B0 sparse 256B nonzero 0x28,4B,62,66,7D,8A,A6,B9,C2,CC,D5. GAME5 MAP5.MTP 32×32 0x400 tiles: cursor 0x0215/0xC035 exact codes `98 99 9a 9c 9d 9e 3e 3e 3c` (cells/prop 576/576 vs tracked json, shadow centre 64/64, B0B intact); captured ev028 codes `9d 9e 9f 3e 3c 26 3f 39 27` = cursor 0x0220/0xC041 (block 2,4), not save cursor; reproduced. Exact 4DC7 order 104E(0xCC)→2DA8(4,1) ramp→1DA8/1886→1314 gives fresh MAP1 codes `93 94 95 9b 9c 9d a3 a4 a5`; pinned legacy paint uses inverted staging so prior fresh pins unchanged. Group 69 `selftest_bld_2da8_full` 69 OK data/no-data; all 68 prior/26 BLD/fresh/HUD/save/action pins unchanged; gates green (make/CMake 0 warnings, ASan/UBSan/LSan, combat_diff 209/209, ai_diff OK, full-loop strict 0/10, ledger 0/4, live_shots 141/141, fixture/BLD tools, diff-check). Real SDL+Xvfb+xdotool temp workdir: fresh SPACE/overhead/exit/inspect; GAME5 load menu/startup → 8 rows 57cr; Allocate natural refusal without gdb/setter; Inspect prompt/roster/detail; GAME5 overhead; tracked saves untouched. HARNESS/OPEN: 32B3 load refresh runs full 2DA8 on mirror so M5.3a save/RNG pins preserved (ledger 8 draws; original would advance shared RNG/rewrite D390 rows); legacy paint/pins retain inverted 104E/ramp staging; GAME5 s_world_map paint still stages MAP1 not MAP5; 207F:00D1 EGA path counted only; 0800:2913 missing-file UI/retry headless break; non-EGA graphics paths OPEN.
