# Godot Rebuild Progress

The rebuild uses **Godot 4.4 (.NET SDK)** with C#. Project in [`BattleTechCHI/`](https://github.com/velteyn/UnBattletech/tree/master/BattleTechCHI).

## Current State: Phase 3.2

```
BattleTechCHI/
├── Scripts/
│   ├── Core/       # GameLoop, StateManager, InputHandler, SaveManager
│   ├── Data/       # GameEnums, GameState, DataModels, WeaponData, CipherDecoder
│   ├── Maps/       # MapLoader, RleDecompressor, TileManager, WorldMapView, LocalMapView
│   ├── BLD/        # BldLoader, BldInterpreter, Fn1CD3Dispatcher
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

### Phase 3: BLD Interpreter 🔄
- ✅ BLD loader with decryption
- ✅ Cipher decoder
- ✅ Opcode dispatch (26 opcodes)
- ✅ Narrative markers
- ✅ Dialogue UI
- ✅ fn1CD3_0004 dispatch (47 cases)
- ✅ Conditional system (RNG, state, credit checks)
- ✅ Shop system (display/buy/sell/heal)
- 🔄 Room handlers (fn11B8 dispatch)
- ✅ All 26 BLD files supported

## Next: Phase 4 — Combat System
Not started. All mechanics documented in [`docs/TECHNICAL_ANALYSIS.md`](https://github.com/velteyn/UnBattletech/blob/master/docs/TECHNICAL_ANALYSIS.md).
