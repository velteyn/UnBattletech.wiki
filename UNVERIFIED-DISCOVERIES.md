# Unverified Discoveries & Working Theories

## 1. World Map Data Location
- **Hypothesis**: Map data (125x125 tiles) should be in Segment `2A02`.
- **Status**: The dump at `0x2A020` (Linear) was all zeros.
- **Investigation Needed**: 
  - Find the code that writes to `2A02`.
  - Is the map loaded dynamically from disk (`MAP.DAT`?) or decompressed into memory?
  - Check `1000:0BBB` (Fog of War update) to see where it reads the *actual* tile ID to determine visibility blocking.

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

## 4. Event Source (`19EF:0BC0`)
- **Hypothesis**: `0170:19F3` calls `19EF:0BC0` to get the Story Index.
- **Status**: We saw the call in disassembly.
- **Investigation Needed**:
  - What does `19EF:0BC0` do? Does it check a global variable? Does it run a script?
  - This is the key to finding the *exact* condition for the Plot Twist.

## 5. Story Images
- **Hypothesis**: `1656:03F5` draws story images.
- **Status**: Inferred from previous analysis, but needs verified dump/trace.
