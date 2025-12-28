# Unverified Discoveries & Working Theories

## 1. World Map Data Location
- **Hypothesis**: Map data (125x125 tiles) should be in Segment `2A02`.
- **Status**: Fog of War is at `2A02:C724`. The tile data itself might be loaded dynamically into `384B` (Heap) or exist in `2A02` (but dump was zero).
- **Investigation Needed**: 
  - Trace `19EF:0BC0` deeper to see if other bits of `384B:4FC0` relate to map tiles.
  - Locate where `TRAINING.BLD` or `MAP.DAT` is loaded into memory.

## 2. Tile Attributes & Terrain Collision
- **Hypothesis**: `3000:32C6` contains tile properties (Movement cost, blocking).
- **Observation**: Pattern `4C 04 C0` repeats.
- **To Verify**:
  - Which bit corresponds to "Water" (needs boat/hover)?
  - Which bit corresponds to "Wall" (impassable)?
  - Find the function that reads `3000:32C6` during movement (distinct from the Unit Damage check at `13DDC`).

## 3. .BLD File Internals (Scripting)
- **Hypothesis**: `.BLD` files (TRAINING.BLD, etc.) contain bytecode or data structures that define room triggers.
- **Status**: We know the filename list is at `3000:CC30`.
- **Investigation Needed**:
  - Locate the "Loader" function that reads these files.
  - Analyze the file header/format.
  - Determine how `TRAINING.BLD` signals "Training Complete" to the engine (likely setting a flag that `19EF:0BC0` reads).

## 4. "Palace" Dialogue
- **Hypothesis**: The "Palace" mentioned by the user is the "Citadel".
- **Status**: Found "Citadel" strings. Did not find "Palace" string in memory.
- **Theory**: The specific text might be in `CITADEL.BLD` or compressed.
