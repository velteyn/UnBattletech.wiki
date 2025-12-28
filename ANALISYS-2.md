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

## 2. Story Logic & State Machine

### Story Dispatcher (1000:0D10 / Linear 0x10D10)
The function at `1000:0D10` is the central story event handler. It switches on `AX`.

**Handler Table (Verified via Dump)**:
- **AX=1 (Flee Mode)** -> Jumps to `10D2D`.
  - Sets `ES:[BX+C79C]` to `0xFF`.
  - Marks "Flee" state active.
- **AX=2 (Citadel Destroyed)** -> Jumps to `10D57`.
  - Increments `ES:[BX+C79B]`.
  - Advances Main Story Chapter (0 -> 1 -> 2).
- **AX=3** -> Jumps to `10D7D`.
- **AX=4** -> Jumps to `10DA3` (Location Entry).

**Story State Variables (Segment ES)**:
- **`C79B`**: **Main Story Chapter**.
  - **0**: Training / Pre-Attack.
  - **1**: Flee Mode (Attack in progress).
  - **2**: Citadel Destroyed (Open World).
- **`C79C`**: **Story Sub-State / Flags**.
  - Set to `0xFF` during Flee Mode.

### Story Triggers
- **State 0 -> 1 (Attack)**: Triggered by `Story_Advancer` (calls `INC [C79B]`).
- **State 1 -> 2 (Open World)**: Triggered by `Story_Advancer` again.
- **Repair/Buy**: Code at `19536` checks money (`0D370h`), deducts 200, and restores Unit Status (`C748`).

## 3. Map Structure & Unit Logic

### Unit Array & Status
- **Stride**: 125 bytes (`0x7D`).
- **Access Pattern**: `MOV AX, 7D; IMUL [bp+6]` (Index * 125).

**Critical Offsets (Relative to Unit Base)**:
- **`+C748`**: **Unit Status / Collision Flags** (Low Byte).
  - **Bit 3 (0x08)**: **Collision / Destroyed Flag**.
  - If set, unit cannot move (checked at `13DDC`).
  - Written at `19536` during repair.
- **`+C749`**: **Unit Status** (High Byte).
  - Cleared lower 4 bits at `10CFE`.
- **`+C78D`**: **Max/Original Status** (Low Byte). Used to restore `C748`.
- **`+C78E`**: **Max/Original Status** (High Byte). Used to restore `C749`.

### Map Collision Logic
- **Collision Function**: `1000:3DDC` (Linear `0x13DDC`).
- **Logic**:
  - Reads `C748` (Status Low) and `C749` (Status High).
  - Checks **Bit 3 (0x08)** of the combined attributes.
  - `TEST AL, 08; JNZ ...` -> Collision detected (Unit blocked/destroyed).
  - **Note**: This check seems to be based on the *Unit's* status (e.g., Leg Damage) rather than just the map tile, OR `C748` holds the "Terrain under Unit" property. Given the repair logic, it's likely **Leg Status**.


## 4. Pending Analysis
- Confirm exact bitmask for "Water" vs "Wall" collision.
- Trace the "Citadel Destroyed" state transition (likely sets a global flag in Segment 2000).
- Analyze `TRAINING.BLD` loading to find the exact end-of-training trigger.

---------------------------------- VERIFIED
# Technical Analysis: BattleTech Crescent Hawk's Inception (Verified)

This document contains **verified** reverse-engineering findings. All information here has been confirmed via memory dumps, disassembly analysis, or hex patterns.

## 1. Global Memory Map
| Segment | Linear Start | Usage | Verified Content |
|---|---|---|---|
| **1000** | `0x10000` | **Code** | Main Game Loop, Story Dispatcher, Movement Logic |
| **3000** | `0x30000` | **Data** | Strings, Unit Data, Story State, File Lists |
| **2A02** | `0x2A020` | **Map Data** | Fog of War Array (at Offset `C724`) |

## 2. Story Logic

### Story Dispatcher
- **Location**: `1000:0D10` (Linear `0x10D10`)
- **Signature**: `3D 02 00 74 42` (CMP AX, 2; JZ ...)
- **Function**: Switches on the **Story Event ID** (passed in `AX`).
- **Verified Handlers**:
  - **ID 1 (Flee Mode)**: Jumps to `10D2C`. Sets Sub-State `C79C` to `0xFF`.
  - **ID 2 (Citadel Destroyed)**: Jumps to `10D54`. Increments Chapter `C79B`.

### Story State Variables
Located in Segment `3000` (Data).
- **`3000:C79B`**: **Main Chapter Index**
  - `0`: Training / Pre-Attack.
  - `1`: Flee Mode (Attack Started).
  - `2`: Citadel Destroyed (Open World).
- **`3000:C79C`**: **Sub-State Flag**
  - Used during Flee Mode (Set to `0xFF`).

### Story Strings
Verified locations in Segment `3000`:
- **Katrina**: `3000:A740`
- **Kurita Attack**: `3000:BA8C`
- **Citadel Destroyed**: `3000:B81D` ("You look around and see the citadel has been destroyed!")

## 3. Unit & Movement Logic

### Unit Data Structure
- **Base Address**: `3000:C748`
- **Content**: **Mech Parts / Component Status**
  - Strings found here: "Foot Casting", "Foot Actuator", "Shoulder Joint".
  - This area stores the health/status of specific mech components.

### Movement Blocking ("Collision")
- **Function**: `1000:3DDC` (Linear `0x13DDC`)
- **Logic**:
  - Reads `3000:C748` (Unit Parts).
  - Executes `TEST AL, 08` (Checks **Bit 3**).
  - **Verified Meaning**: This is a **Mechanical Failure Check**, not a map wall check. If a specific component (Leg/Actuator) has Bit 3 set (Destroyed/Broken), movement is blocked.

## 4. File Systems
- **Building List**: `3000:CC30`
  - Contains filenames: `TRAINING.BLD`, `CITADEL.BLD`, `KURITA.BLD`, etc.

