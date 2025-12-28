# Technical Analysis: BattleTech Crescent Hawk's Inception (Verified)

This document contains **verified** reverse-engineering findings. All information here has been confirmed via memory dumps, disassembly analysis, or hex patterns.

## 1. Global Memory Map
| Segment | Linear Start | Usage | Verified Content |
|---|---|---|---|
| **1000** | `0x10000` | **Code** | Main Game Loop, Story Dispatcher, Movement Logic |
| **3000** | `0x30000` | **Data** | Strings, Unit Data, Story State, File Lists |
| **2A02** | `0x2A020` | **Map Data** | Fog of War Array (at Offset `C724`) |
| **384B** | `0x384B0` | **Script/Heap** | Global Flags / Script State (e.g., `4FC0`) |

## 2. Story Logic

### Story Dispatcher
- **Location**: `1000:0D10` (Linear `0x10D10`)
- **Signature**: `3D 02 00 74 42` (CMP AX, 2; JZ ...)
- **Function**: Switches on the **Story Event ID** (passed in `AX`).
- **Verified Handlers**:
  - **ID 1 (Flee Mode)**: Jumps to `10D2C`. Sets Sub-State `C79C` to `0xFF`.
  - **ID 2 (Citadel Destroyed)**: Jumps to `10D54`. Increments Chapter `C79B`.

### Story Trigger Mechanism ("Plot Twist")
The transition from Training (State 0) to Flee Mode (State 1) is controlled by a specific flag.
1.  **Story Index Getter**: `0170:19F3` (Linear `0x30F3`) calls `19EF:0BC0`.
2.  **Flag Check**: `19EF:0BC0` reads `384B:4FC0`.
    - It extracts **Bit 2** (via two `SHR` instructions).
3.  **Result**: If Bit 2 is set, `0170:19F3` returns `1`.
4.  **Outcome**: Story Dispatcher sees ID 1 and activates Flee Mode.
5.  **Conclusion**: The "Trigger" is the script (likely `TRAINING.BLD`) setting Bit 2 of `384B:4FC0` upon completion.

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
- **Kurita Attack**: `3000:BA8C` ("He's a Kurita double agent!")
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
- **File Open Wrapper**: `1000:D2C0` (Linear `0x1D2C0`)
  - Called via `FAR CALL 19EF:33D0` (at `0000:4A1A`).
  - Takes Filename Pointer in `DS:DX` (passed via stack).
