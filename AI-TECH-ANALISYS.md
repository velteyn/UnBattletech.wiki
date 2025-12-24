# BattleTech: The Crescent Hawk's Inception - Reverse Engineering Analysis

## 1. Executive Summary
This document details the reverse engineering findings for *BattleTech: The Crescent Hawk's Inception* (1988). The analysis focuses on the game's core loop, player movement system, collision detection, and data structures.

**Key Findings:**
- **Code Architecture**: 16-bit Real Mode x86. The game uses a split-segment architecture (Code in `1000`, Data in `2000`/`3000`).
- **Player Coordinates**: Stored as split-byte values (High Byte = Map Chunk, Low Byte = Local Tile).
- **Movement**: Logic handles local tile updates and map chunk switching (scrolling) seamlessly.
- **Collision**: Tile-based collision detection using a global threshold value.
- **Strings**: Packed null-terminated string lists without explicit index tables in the immediate vicinity.

---

## 2. Memory Map & Global Variables

### Segment Map
| Segment | Type | Description |
| :--- | :--- | :--- |
| **`1000`** | Code | Main game logic, movement functions, collision checks. |
| **`2000`** | Data | Global state variables (Player X/Y, Flags). |
| **`3000`** | Data | Strings, UI text, Script data. |
| **`ES`** | Varies | Frequently switched to access Map Data, Video Memory, or Data Segments. |

### Global Variables
| Address | Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **`2000:820b`** | `g_PlayerPosX` | `uint16` | **Player X Coordinate**.<br>• **High Byte**: Map Chunk X (Screen Index).<br>• **Low Byte**: Tile Offset X (0-127). |
| **`2000:820d`** | `g_PlayerPosY` | `uint16` | **Player Y Coordinate**.<br>• **High Byte**: Map Chunk Y (Screen Index).<br>• **Low Byte**: Tile Offset Y (0-127). |
| **`1000:0150`** | `g_CollisionThreshold` | `uint16` | Tile ID threshold. Tiles > this value are solid/blocking. |

---

## 3. Movement System

The game uses a **split-coordinate system** to handle large maps. The world is divided into "Chunks" (screens), and the player's position is local to the current chunk until they cross a border.

### Coordinate Logic
When the player moves, the game updates the **Low Byte** of the coordinate.
- **Move Right**: Increment Low Byte. If `> 127`, Increment High Byte (Next Chunk) & Reset Low Byte.
- **Move Left**: Decrement Low Byte. If `< 0`, Decrement High Byte (Prev Chunk) & Set Low Byte to 127.

### Code Analysis: `Player_MoveRight_UpdateMap` (`1000:b6b5`)
This function handles moving the player East.

```asm
1000:b6b5: PUSH BP
1000:b6b6: MOV BP, SP
...
1000:b6c0: MOV AX, [0xa44b]        ; Read g_PlayerPosX (DS:A44B -> 2000:820B)
1000:b6c3: INC AL                  ; Increment Local Tile X (Low Byte)
1000:b6c5: JS 0x1000:b6cd          ; Check Sign (Overflow > 127 interpreted as neg)
1000:b6c7: MOV [0xa44b], AX        ; Update Pos if still in chunk
1000:b6ca: JMP 0x1000:b771         ; Done
1000:b6cd: CMP AH, 0xf             ; Check Map Limit (Max Chunk X = 15)
1000:b6d0: JZ 0x1000:b6ca          ; If at edge, don't move
1000:b6d2: INC AH                  ; Increment Map Chunk X (High Byte)
1000:b6d4: XOR AL, AL              ; Reset Local Tile X to 0
1000:b6d6: MOV [0xa44b], AX        ; Update Global Pos
1000:b6d9: PUSH ES                 ; Begin Map Scroll Logic...
...
```

---

## 4. Collision Detection

Collision is checked **before** the movement update function is called. The game calculates the target tile address and compares its ID against a "solid" threshold.

### Logic Flow
1. **Input**: Player presses Direction Key.
2. **Calculate Target**: `Map_CalculateTileAddress` (`1000:bce8`) computes the memory address of the target tile.
3. **Check Tile**: `Entity_MoveAndCheckCollision` (`1000:160e`) reads the tile value.
4. **Compare**: `CMP TileValue, [CollisionThreshold]`.
5. **Result**: If TileValue > Threshold, movement is blocked (Logic branches to stop animation).

### Code Analysis: `Entity_MoveAndCheckCollision` (`1000:160e`)
```asm
1000:16a6: MOV AL, byte ptr ES:[BX + 0x7ad]  ; Read Tile ID from Map Memory
...
1000:16b4: CMP word ptr ES:[0x150], AX       ; Compare vs Collision Threshold
1000:16b9: JLE 0x1000:16be                   ; If Threshold <= Tile, BLOCK (JLE logic varies)
1000:16bb: JMP 0x1000:176c                   ; Handle Collision (Stop)
```

---

## 5. String Data Analysis

The string data located at **`3000:cb30`** consists of a sequential list of **null-terminated strings**.

**Structure:**
- Strings are packed one after another.
- Terminator: `00` (Null Byte).
- Some strings include `0D` (Carriage Return) before the null.

**Dump (`3000:cb30`):**
```text
Offset  Bytes                   ASCII
3cb30   63 6b 20 68... 00       "ck here!\0"
3cb39   44 65 66 48 65 73 0d 00 "DefHes\r\0"  (Defiance Hespherus)
3cb41   4e 61 73 44 69 76 0d 00 "NasDiv\r\0"  (Nashan Diversified)
3cb49   42 61 6b 50 68 61 72... "BakPhar\r\0" (Baker Pharmaceuticals)
```

---

## 6. Function Table

| Address (Seg:Off) | Renamed Name | Purpose |
| :--- | :--- | :--- |
| `1000:b6b5` | `Player_MoveRight_UpdateMap` | Updates Player X (East), handles map scrolling. |
| `1000:b5d3` | `Player_MoveLeft_UpdateMap` | Updates Player X (West), handles map scrolling. |
| `1000:bce8` | `Map_CalculateTileAddress` | Converts Player X/Y to a memory offset for tile lookup. |
| `1000:160e` | `Entity_MoveAndCheckCollision`| Generic entity update loop with collision checks. |
| `1000:05c5` | `Math_ManhattanDistance` | Calculates distance between two points (likely for AI). |
| `1000:398c` | `Input_Dispatch_Table` | Main input/game state switch (JMP Table at `1000:2049`). |
