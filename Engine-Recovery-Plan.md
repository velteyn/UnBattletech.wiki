# Engine Recovery Plan (Westwood engine-first)

> Strategy: recover the **shared Westwood engine** as a coherent, subsystem-ordered spec
> *first*, then treat BattleTech as data + game logic on top — instead of ad-hoc clue-scattering.

## Premise

BattleTech: The Crescent Hawk's Inception (1988) is a **Westwood Associates** game built on the
same in-house engine as **Mars Saga** (1988) and **Mines of Titan** (1989), related to later
Westwood titles (Eye of the Beholder, Kyrandia, Lands of Lore). Same-era programmers: Louis
Castle, Barry Green, Michael Goldberg. The engine's subsystems can be recovered once and
cross-checked against sibling binaries.

## Method

1. Acquire sibling binaries (DOS **Mars Saga**, **Mines of Titan**) for cross-reference (local only).
2. **Fingerprint the engine**: match shared code by byte signatures, constants, table layouts and
   call patterns → a "shared vs game-specific" function map.
3. Reverse in dependency order, validating with Spice86 traces + the MCP harness.
4. Write the engine spec under `docs/engine/`.
5. Then map BattleTech-specific content (story/combat/economy/maps) on top.

## Subsystems (dependency order)

| # | Subsystem | Key questions |
|---|-----------|---------------|
| A | Memory model / startup | PSP/segment layout; **which segment holds game state (DS `0x1DE9` vs ES `0x2A0F`)**; protection screen |
| B | Resource system | `.CMP/.ICN/.MTP/.ANM/.BLD` formats + loader; the Westwood RLE |
| C | Rendering / viewport | viewport struct + set/clip + page; 3-pass pipeline; palette/DAC; `tB764`; seg `0x246C` config |
| D | Input | keyboard/mouse, menu/cursor loop |
| E | Text | font, renderer, word-wrap, markers |
| F | Sound / music | driver + format (WONT_DO — modern replacement) |
| G | Timing / animation | frame counter, ANM page swap, economy tick |
| H | Script / event system | BLD bytecode + `fn1CD3` dispatch (game-specific layer) |

## Immediate first steps

1. ~~**Resolve the memory model (A)**~~ — **DONE (2026-09-28)**: the [ES-vs-DS game-state
   segment](Open-Questions) issue is resolved (`0x2A0F` = game state; `0x1DE9` = map data; `0x3858`
   = UI/viewport).
2. **Recover the viewport workflow (C)** — trace `fn207F_24D7` callers and the seg-`0x246C`
   config struct; decide whether a canonical viewport struct/set-clip exists.
   See [`docs/engine/viewport.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/viewport.md).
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
  shared renderer is **VGA mode-13h with write-mode-2 plotting**.
- **Shared-function map (25 functions)**: mapped every shared byte-run to its Reko function.
  25 functions are shared with Mines of Titan, concentrated in the **graphics/text subsystem** —
  segment `207F` (renderer + text/char cluster), the text renderer (`1E56`), and border/config
  (`1F3D`). This is the first concrete **engine-vs-game-specific** split.
- **Scope of the shared core**: lowering the match threshold found no new segments — the shared
  surface is the graphics/text core + a coordinate-ordering primitive (`1F6F`) + data tables.
  **Loader / RLE / input are NOT shared** (Mines of Titan packs resources into `DISK*.DAT` archives
  vs BattleTech's individual files), i.e. Mines of Titan kept the renderer but evolved the loader.
- **Combat encounter flow documented** (`docs/engine/combat-flow.md`): world-map random encounter →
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
  **Runtime segment RESOLVED**: the game switches `DS` — `0x1DE9` = map data, **`0x3858` = UI/viewport
  struct**. Captured live (breakpoint on `fn1F3D_031C` @ `0x18EBC`): `w4FBA=3`, `w4FBC=1`,
  `a4FC4=[3,1,7,0]`, `a4FCC=[0x1FC,0x1FE,0x1F8,0x1FF]`, `a4FD4=[2,0,1,0]`. Also derived the
  reko↔runtime mapping: `runtime_linear = reko_linear − 0x6830` (Reko base `0x800`, runtime `0x17D`).
