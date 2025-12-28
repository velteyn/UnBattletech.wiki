 # Technical Analysis: BattleTech Crescent Hawk's Inception

## 1. Memory Map & Segments
- **Segment 1000**: Main Code Segment. Contains the game loop, movement logic, and event handling.
- **Segment 3000**: Data Segment (Story, Strings, Map Data).
  - `3000:a740`: "Katrina" Strings.
  - `3000:b86c`: "Pacifica" Strings.
  - `3000:b81d`: "Citadel Destroyed" Strings.
  - `3000:bf50`: Combat Menu Strings (Flee, Fight).
  - `3000:cc30`: Building List (.BLD files).
    - `TRAINING.BLD`, `CITADEL.BLD`, `COMSTAR.BLD`, `WEAPON.BLD`, `ARMOR.BLD`
    - `REPAIR.BLD`, `BARRACKS.BLD`, `LOUNGE.BLD`, `GARAGE.BLD`, `HOSPITAL.BLD`
    - `ARENA.BLD`, `PARTY.BLD`, `CLOTHES.BLD`, `JAIL.BLD`, `MAYOR.BLD`
    - `WEAPON2.BLD`, `THEATER.BLD`, `FROB.BLD`, `VIEWDISK.BLD`, `BARRACK2.BLD`
    - `ENTRANCE.BLD`, `HUT.BLD`, `ENDMECH.BLD`, `INSTRUCT.BLD`, `FINDIT.BLD`, `WINSCENE.BLD`
- **Segment 2000**: Game State / Variables.
  - `2000:820b`: Player X Coordinate.
  - `2000:8220`: Character Names.
- **Segment 2A02**: Map Data.
  - `2a02:c724`: Fog of War Array (125x125 bytes).
  - `2a02:32c6`: Tile Attribute Table (30 bytes per tile).

## 2. Story Logic & Triggers

### Story Dispatcher (1000:0D10 / Linear 0x10D10)
The function at `1000:0D10` acts as the central dispatcher for story events. It switches on `AX` (Story Index).

#### Dispatcher Logic (Dump Verification)
- **Entry**: `10D10: 3d 02 00 74 42 ...` (CMP AX, 2; JZ 10D54)
- **Index 2 & 5 (State Advance)**:
  - **Jump Target**: `10D54` (Linear `0x10D54`).
  - **Instruction**: `26 80 bf 9b c7 02` (CMP ES:[BX+C79B], 2).
  - **Logic**: If `State < 2`, it executes `INC byte ptr ES:[BX+C79B]`.
  - **Transitions**:
    - **0 -> 1**: Triggers "Flee" Mode (Plot Twist).
    - **1 -> 2**: Triggers "Citadel Destroyed" Mode (Open World).

- **Index 1 & 6 (Event Done)**:
  - **Jump Target**: `10D2C` (Linear `0x10D2C`).
  - **Logic**: Checks `ES:[BX+C79C]`. If 0, sets to 0xFF.

- **Index 3 (Reset)**:
  - **Jump Target**: `10D7D` (Linear `0x10D7D`).

- **Index 4 (Location Entry)**:
  - **Jump Target**: `10DA3` (Linear `0x10DA3`).
  - **Logic**: Calls Location Handler (likely `1104F`).

### Map Structure & Collision
- **Collision Function**: `1000:3D6C` (Linear `0x13D6C`).
- **Critical Check**:
  - Address `0x13DDC`: `a8 08` (TEST AL, 0x08).
  - Address `0x13DDE`: `75 19` (JNZ ...).
  - **Meaning**: If **Bit 3** (0x08) of the Tile Attribute is set, the tile is impassable (Water, Walls).
  - **Patch Opportunity**: NOP out the jump at `0x13DDE` to walk through walls/water.

### Story Images & Strings
- **Image/Message Display**: Function `1656:03F5`.
- **State 1 (Flee)**: Uses ID `292D` (Graphics/Message data at `3000:292D`).
- **State 2 (Citadel Destroyed)**: Uses ID `2964` (Graphics/Message data at `3000:2964`).
- **"You look around..." String**: Located at `3000:B81D` (Linear `0x3B81D`). This text is likely displayed in conjunction with the State 2 image.

### Building List (.BLD Files)
Located at `3000:CC30` (Linear `0x3CC30`). Contains 26 entries including `TRAINING.BLD`, `CITY.BLD`, `STINER.BLD` (Steiner?), `KURITA.BLD`. These likely contain the script logic that returns the Story Index to the Dispatcher.

### Story Strings
Strings are stored in Segment 3000 as null-terminated text. The exact pointer table appears to be dynamic or calculated, but the strings are persistent.
- **Katrina**: `3000:a740` ("You want to radio Katrina...").
- **Kurita Attack**: `3000:ba8c` ("Kurita 'Mechs!").
- **Flee/Fight**: `3000:bf2d` ("Flee", "Fight").
- **Citadel Destroyed**: `3000:b81d` ("You look around and see the citadel has been destroyed!").

### Story Indices
The game uses a Story Index (likely in `AX`) to trigger events.
- **Index 21 (0x15)**: Kurita Double Agent / Attack trigger.
- **Index 69 (0x45)**: Flee/Fight sequence. Checks at `1000:8a5e`.
- **Index 87 (0x57)**: Linked to Flee/Fight logic.

### Building List
Located at `3000:cc30`. Contains filenames for buildings loaded during the game.
- `TRAINING.BLD`
- `CITADEL.BLD`
- `ENTRANCE.BLD`
- `COMSTAR.BLD`
- `WEAPON.BLD`, `ARMOR.BLD`, `REPAIR.BLD`, `BARRACKS.BLD`, `LOUNGE.BLD`, `GARAGE.BLD`, `HOSPITAL.BLD`.

## 3. Map Structure & Logic
### World Map
- **Dimensions**: 125x125 tiles.
- **Fog of War**: Stored at `2a02:c724`.
  - Bit 7 (`0x80`) indicates "Discovered/Visible".
  - Updated by function `Map_UpdateDiscovery` (`1000:0bbb`).
  - Logic: As the player moves, surrounding tiles have their `0x80` bit set in this array.

### Collision & Tile Attributes
- **Tile Properties**: Stored at `2a02:32c6` (in Map Segment).
- **Structure**: Each tile ID has a 30-byte entry.
- **Collision Check**: Function `1000:2205`.
  - Calculates address: `Base + (TileID * 30)`.
  - Reads the first byte.
  - Calls `1000:3d4a` to check properties.
- **Boundaries**: Water and City Walls are defined by specific Tile IDs with collision bits set in this table.

## 4. Pending Analysis
- Confirm exact bitmask for "Water" vs "Wall" collision.
- Trace the "Citadel Destroyed" state transition (likely sets a global flag in Segment 2000).
- Analyze `TRAINING.BLD` loading to find the exact end-of-training trigger.
