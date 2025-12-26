# Here are all notes from the game as discovered by TRAE AI with MCP connection to ghidra using GHidra assist MCP plugin

### How the Game Handles Movement & Collision
1. Coordinate System :
   The player's global coordinates are stored in memory at:
   
   - X-Coordinate : ES:[0xa44b] (Segment 0x5582 )
   - Y-Coordinate : ES:[0xa44d] (Segment 0x5584 )
2. Movement Logic ( EntityUpdate_Collision at 1000:160e ) :
   When you press an arrow key, the game calculates a "target" position based on the direction.
   
   - It uses a lookup table (e.g., 0x328a , 0x32aa ) to determine the delta (change) for X and Y.
   - It iteratively updates the potential next position:
     ```
     1000:16cf: MOV AX, word ptr 
     [SI + 0x328a] ; Load Delta X
     1000:16d3: ADD word ptr [BP + 
     -0x4], AX    ; Apply to Next X
     ```
3. Collision Logic ("House Border" Check) :
   Before moving the player to the new coordinates, the game checks the Tile Attribute at that location.
   
   - It calculates a map index BX based on the target coordinates.
   - It reads the tile value from the map data:
     ```
     1000:16a6: MOV AL, byte ptr ES:
     [BX + 0x7ad] ; Read Tile Value
     ```
   - It compares this value against a Collision Threshold :
     ```
     1000:16b4: CMP word ptr ES:
     [0x150], AX    ; Compare Tile 
     vs Limit
     1000:16b9: JLE 
     0x1000:16be                 ; 
     If Safe, Continue
     1000:16bb: JMP 
     0x1000:176c                 ; 
     If Blocked, Stop!
     ```
   - If the tile value is too high (representing a wall, house, or obstacle), the jump is taken, and the movement update is skipped. This is why the player "stops" when hitting a border.
4. Distance Calculation ( CalculateDistance at 1000:05c5 ) :
   The game also constantly calculates the distance between entities using a custom Manhattan-like distance function to trigger events or interactions.
You can verify this by observing 1000:160e in Ghidra. The CMP instruction at 1000:16b4 is the "gatekeeper" that prevents you from walking through walls.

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