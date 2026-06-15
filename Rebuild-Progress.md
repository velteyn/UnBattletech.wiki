# Godot Rebuild Progress

The rebuild uses **Godot 4.4 (.NET SDK)** with C#. Project in [`BattleTechCHI/`](https://github.com/velteyn/UnBattletech/tree/master/BattleTechCHI).

## Current State: Phase 4 — Combat System

```
BattleTechCHI/
├── Scripts/
│   ├── Core/       # GameLoop, StateManager, InputHandler, SaveManager
│   ├── Data/       # GameEnums, GameState, DataModels, WeaponData, CipherDecoder
│   ├── Maps/       # MapLoader, RleDecompressor, TileManager, WorldMapView, LocalMapView
│   ├── BLD/        # BldLoader, BldInterpreter, Fn1CD3Dispatcher
│   ├── Combat/     # CombatManager, CombatResolver, CombatState, CombatTypes, AiController
│   ├── UI/         # EgaPalette, BorderPanel, StartupSequence, ShopScreen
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

### Phase 0-1: Core Engine ✅
- Godot 4 C# project scaffold
- Data models (weapons, mechs, items, map headers)
- Asset pipeline (MTP/BLD loaders)
- Game loop (init → input → update → render)
- State manager (world/local/combat/text/building modes)
- Input handler (WASD, space, F-keys)
- EGA palette (16 colors, swappable per asset)
- Border compositing (80px left panel + viewport)
- Save/load (original binary format)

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
- Opcode dispatch (26 opcodes)
- Narrative markers
- Dialogue UI
- fn1CD3_0004 dispatch (all 47 cases, real implementations)
- Conditional system (RNG, state, credit checks)
- Shop system (display/buy/sell/heal)
- Room handlers (fn11B8 dispatch)
- All 26 BLD files supported

### Phase 4: Combat System ✅
Complete (June 2026):

**Core combat (5 files, 540+ lines):**
- **CombatTypes.cs**: `MechState` class with full 11-location armour/structure arrays, 10 ammo bins, heat, crit flags; `HitLocation` enum (11 body parts); `AmmoBin` struct; `CombatInputState` enum
- **CombatState.cs**: Twin 12×24 fog grids, 24 unit slots, phase tracking, kill chain state management, player input state tracking
- **CombatManager.cs**: 12-phase state machine — Init → UnitLoop → Movement → Targeting → ToHit → Fire → PostFire → HeatDissipation → Complete. Features: movement approach toward target, collision/bounds checks, full 2D6 to-hit formula (skill popcount + terrain + heat thresholds + story state), hit location table, armour→structure damage flow, critical hits, cluster weapons (LRM/SRM per-missile via cluster hits table), ammo decrement, kill chain, combat→world transition with story state update. Player input methods: `MovePlayerCursor`, `SelectNextWeapon`, `SelectWeaponByNumber`, `ConfirmPlayerAction`, `CancelPlayerAction`
- **CombatResolver.cs**: 24-bit LFSR RNG, Bresenham ray-cast LoS, to-hit computation, heat dissipation (pool→penalty→clear), hit location via `RNG & 0x0A` front table, criticals via `2D6 ≥ 8`, ammo explosion, kill chain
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

**World map random encounters** — EVERY frame while in WorldMap mode, `(RNG & EncounterMask) == 0` triggers a combat encounter with 63-frame cooldown (`bD335`). EncounterMask starts at `0x1F` (1/32 frames ≈ 2/sec) and reduces to `0x7F` (1/128 ≈ 0.5/sec) after first victory. View visibility properly restored on combat → world transition.

## Next: Phase 5+ — Economy, Animations, Story Integration
Pending. All 47 Fn1CD3Dispatcher cases are real. Combat has full player input + visual grid + random encounters.
