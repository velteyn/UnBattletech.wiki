# Technical Analysis of BattleTech: The Crescent Hawk's Inception

## Story State Logic & Plot Twist Trigger
The game's story progression is controlled by a state variable stored in a structure array, accessed via the instruction at `UNBTECH.exe` offset **0x12A76** (linear address).
- **Trigger Mechanism**: The key instruction is `INC byte ptr ES:[BX+0C79Bh]`, which increments the story state byte.
- **Location**: Offset `0x12A76` in `UNBTECH.exe`.
- **Logic**:
  - The code around `0x12A64` first checks the current state with `CMP byte ptr [BX+C79B], 2`.
  - If the state is below 2, it executes the increment at `0x12A76`.
- **States Identified** (empirical, still tied to this byte):
  - **0 (Training Mode)**: Initial state.
  - **1 (Flee/Attack Mode)**: Set by the citadel-attack training script that runs after the third training mission. That script is executed via the generic interpreter at `1E56:03F5`, displays the line "They're trying to actually kill you!  This is no training mission!" from the text bank at `3EDB:32F0` (see `ALL_BLD_STRINGS.txt`), and then triggers property `0x1F` so that `fn1631_11AB` increments this byte from 0 to 1. From this point on, world-map logic treats the game as live combat rather than safe training and begins the escape storyline.
  - **2 (Citadel Destroyed)**: Post-attack state.
- **Data Structure (reconciled with Reko/Ghidra)**:
  - In the decompiled code (`UNBTECH_1631.c`), this byte is part of `Eq_57354`:
    - `Eq_57354` contains an array field `aC744` of `Eq_107947`.
    - `Eq_107947` has size 125 bytes (`0x7D`), matching the stride seen in assembly (`wArg04 *s 0x7D`).
    - The field at offset `0x57` inside `Eq_107947` is named `b0057` and is treated as an unsigned 8-bit value.
  - The original `ES:[BX+0C79B]` expression maps to `es_357->aC744[0].b0057[wArg04]` in `fn1631_11AB`.
  - This confirms that `0xC79B` is not a flat array base but the specific offset of `b0057` inside the first `Eq_107947` element of `aC744`.
  - The per-story index is `wArg04`, with each story entry spaced by `0x7D` bytes.

### Kill-You Line And Citadel Attack Script
- The line "They're trying to actually kill you!  This is no training mission!" is stored in the main text bank segment at `3EDB:32F0` and appears in the extracted data in `ALL_BLD_STRINGS.txt`.
- It is not referenced directly by code; instead, a training-related BLD script is invoked through `1E56:03F5` (the script/text interpreter). That script both prints this line (by selecting the 3EDB string) and uses the story-property mechanism (property `0x1F`) to call `fn1631_11AB`, which increments the C79B-backed story byte.
- As a result, the moment this line is shown to the player is exactly when the story state transitions from `0` (Training) to `1` (Citadel under attack / escape), matching the plot twist where Kurita forces hit the citadel and Jason must flee.

### Neighbour Story Flags Around C79B (aC744 Slot Layout)
- The per-story records live in the `aC744` array of `Eq_57354`, where each element is an `Eq_107947` struct of size `0x7D` bytes. Relevant fields:
  - `b0000` (offset `0x00`): Generic per-story status byte. Cleared to `0` when certain multi-step conditions complete (see property `0x20`).
  - `b0004` / `b0005` (offsets `0x04`, `0x05`): Nibble-packed flag fields; other code masks these with `0x0F` and `0xF0` to extract sub-flags, but their exact story meaning is still open.
  - `b0006` (offset `0x06`): Small unsigned field used together with `b0004`/`b0005` in arithmetic; likely an additional timing/counter nibble.
  - `b0055` (offset `0x55`): A small counter associated with story property `0x20`. Incremented up to a cap of **3** and used, together with `b0056`, to decide when a story entry is fully completed and should be cleared.
  - `b0056` (offset `0x56`): Second counter tied to property `0x20`, capped at **2**. When `b0056` reaches 2 (or `b0055` reaches 3), the engine clears `b0000` for that story slot and sets a global flag `wE484` to `1`, signalling that the related multi-step story action is finished.
  - `b0057` (offset `0x57`): The **C79B-backed story state byte** described above; used by property `0x1F` for the citadel attack progression and limited to the range `0..2`.
  - `b0058` (offset `0x58`): A gate/marker byte used alongside property `0x1F`. When non-zero, the `ax_309 == 1`/`6` subcases of property `0x1F` will set it to `0xFF` and decrement the local update counter; if it is already `0`, the block is skipped. This effectively acts as a one-shot flag for additional effects tied to the citadel-attack story property.
- In C terms, the key update paths are:
  - **Property `0x1F` (citadel attack)** in `fn1631_11AB`:
    - Subcodes `2` and `5` increment `b0057[wArg04]` (C79B) up to `2`.
    - Subcodes `1` and `6` check `b0058[wArg04]` and, if non-zero, force it to `0xFF` as a latched marker.
  - **Property `0x20` (multi-step story counter)** in `fn1631_11AB`:
    - Uses two script parameters to decide whether to increment `b0056` (two-step counter) or `b0055` (three-step counter) for the given story slot.
    - When either `b0056 >= 2` or `b0055 >= 3`, the engine clears `b0000[wArg04]` and sets `wE484 = 1`, treating the story action as fully resolved for that slot.
- Practically, this means that the four neighbour bytes around C79B (`b0055`, `b0056`, `b0057`, `b0058`) form a small **state bundle** per story slot:
  - `b0057` holds the coarse story state (training → attack → post-attack).
  - `b0055`/`b0056` track progress through multi-step conditions driven by property `0x20`.
  - `b0058` provides a one-time latch for auxiliary effects of the citadel-attack property `0x1F`.

### C79B Update Function (fn1631_11AB)
- **Function**: `fn1631_11AB` in `UNBTECH_1631.c` (segment `1631:11AB`).
- **Core logic for this byte** (case `wArg06 == 0x1F`):
  - Load `es_357` from `Mem[ds:0x558E]` (pointer to `Eq_57354`).
  - Check `es_357->aC744[0].b0057[wArg04] >= 2`; if so, skip.
  - Otherwise, increment it: `es_357->aC744[0].b0057[wArg04].b0000++`.
  - Decrement a local counter `wLoc0C_836` which appears to track remaining actions/updates.
- **Effect**: This function is the structured equivalent of the `INC ES:[BX+0C79B]` sequence and enforces a maximum state value of 2 for this story flag.

### Callers and Trigger Conditions
- **Primary caller**: `fn1AE8_12C7` in `UNBTECH_1AE8.c`.
  - It iterates over some per-unit or per-story entries and, when `ss->*((word16) bp_3153 - 96)` (a property or event ID) is between `0x1C` and `0x23`, it calls `fn1631_11AB` with:
    - `wArg04 = ss->*((word16) bp_3153 - 0x0C)` (story index / unit index).
    - `wArg06 = ss->*((word16) bp_3153 - 96)` (property ID in the 0x1C–0x23 range).
  - When this property ID is `0x1F`, the `case 0x1F` path in `fn1631_11AB` runs and updates `b0057` (the C79B-backed story state byte).
- **Interpretation**:
  - The engine treats `wArg06` in `0x1C–0x23` as a family of story/quest-related properties.
  - `0x1F` is the specific property that progresses the "Citadel attack" story flag (our C79B byte).
  - The index `wArg04` selects which story/quest slot is being updated; it is multiplied by `0x7D` to step through `Eq_107947` entries.

## Combat Encounter Logic (World Map)

### Overview
- World map encounters are controlled by the same `Eq_57354` structure that holds the story state, plus several parallel arrays in related segments.
- The key combat setup logic lives in segment `183B`, around labels `l183B_09AD`, `l183B_0A0E`, `l183B_0A49`, `l183B_0B40`, `l183B_0AD4`, and `l183B_0CA1` in `UNBTECH_183B.asm`.
- High-level flow:
  - World map code scans nearby enemy mechs and uses RNG to choose a candidate slot.
  - If a valid enemy slot is selected, the code decides whether to:
    - Show "suspicious" flavour text and an "Engage in combat?" type prompt, or
    - Trigger an immediate ambush where the enemy attacks without player choice.
  - It then marks global encounter state and calls into the combat engine with parameters describing the battle.

### Key Data Fields in Eq_57354
- `C614` (byte array): Per-slot type index for enemies, used to select descriptive text and scripts.
- `C620` (byte array): Per-slot status; `0x08` is used to mark a slot as actively hostile/involved in an encounter.
- `C724` (byte array, stride `0x7D`): Per-unit/tile marker; `0xFF` marks tiles associated with active encounters.
- `C79D` (byte array, stride `0x7D`): Per-unit reference to which enemy slot attacked that unit.
- `C79E` (byte array, stride `0x7D`): Per-unit global attack flag; set to `0xFF` when a unit is involved in an attack event.
- Related arrays in other segments:
  - `[55D2h]:4004` / `[55D6h]:4036`: X/Y coordinates of mechs on the world map.
  - `[55E0h]:4072` / `[55E0h]:406A`: Per-slot flags tracking active encounter slots and cleanup state.

### Enemy Slot Selection and Validation
- A local variable `[bp-0Eh]` holds the current enemy slot index, or `0xFFFF` when there is no candidate.
- To check if a slot actually contains a valid enemy, the code uses:
  - `ax = 0x11 * [bp-0Eh]`, then `bx = ax`.
  - `es = [55D4h]` (pointer to `Eq_57354`).
  - `cmp byte ptr es:[bx+0C61Ch], 0`.
- If `[bp-0Eh] == 0xFFFF` or `C61C[slot] == 0`, the slot is treated as empty/invalid and the code takes a non-combat path.
- If `C61C[slot] != 0`, the slot is considered a live hostile and the encounter proceeds.

### Non-Combat / Flavour Text Path
- When `[bp-0Eh] == 0xFFFF`, the function prints two text strings (e.g. at offsets `0x3610` and `0x3653` in the text segment) and jumps to a cleanup path at `l183B_0AD4`.
- This corresponds to cases where nothing actually happens after a world map check (no enemy suitable for combat, or failed RNG conditions).

### "Suspicious" Encounter with Player Choice
- When there is a candidate slot but `C61C[slot]` does not force an ambush, the code enters `l183B_0A49`:
  - Uses `C614[slot]` to index into a table of text pointers at `[5600h]:1CCA/1CCCh` and prints a string describing the encountered mech or group.
  - Prints two additional strings at offsets such as `0x3666` and `0x36A9`, which align with messages like "looks very suspicious to you" and the "Engage in combat?" prompt.
  - Marks encounter state:
    - `C620[slot] = 0x08` (hostile/engaged status).
    - `[55E0h]:4072[slot] = 1` (slot is now active for the encounter and later cleanup).
    - Copies the current mech's X/Y coordinates from `[55D2h]:4004` and `[55D6h]:4036` into per-slot arrays at `[55E0h]:400C` and `[55E0h]:403E`.
- After this, control flows into the common battle setup at `l183B_0AD4`.

### Common Battle Setup and Combat Engine Call
- At `l183B_0AD4`, the code:
  - Computes `bx = 0x7D * mechIndex` and sets `C724[mechIndex] = 0xFF`, marking the tile associated with this mech as an active encounter tile.
  - Pushes the mech's map coordinates (Y then X) onto the stack.
  - Reads a flag from `[5602h]:D55E[mechIndex]`, and based on whether it equals `1`, computes a battle type code (`0x80` or `0x81`).
  - Calls `27C9h` in the current code segment with the battle type and coordinates, which is the entry point into the combat engine.
  - After the combat call, it clears the mech's map coordinates in `[55D2h]:4004` and `[55D6h]:4036` and resets related flags in `[55E0h]:406A` before jumping to the final cleanup.

### Ambush / Immediate Attack Path
- In some cases, the code bypasses the "Engage in combat?" prompt and goes directly to `l183B_0B40`, representing an ambush:
-  - As before, it prints a description based on `C614[slot]` and several additional text lines (e.g. around `0x36F6`, `0x3731`, `0x3774`) that describe an unexpectedly hostile engagement on the world map. These are separate from the training-hall "They're trying to actually kill you!" line in the 3EDB text bank, which is driven by the citadel-attack script described earlier.
-  - It sets two per-unit fields based on the current mech index:
    - `C79D[mechIndex] = slotIndex` (which enemy slot attacked this unit).
    - `C79E[mechIndex] = 0xFF` (global flag indicating an active attack event for this unit).
  - It then calls `27C9h` with battle type `0x7E`, which is distinct from the `0x80/0x81` codes used in the non-ambush encounter path.
- This branch represents cases where the player is forced into combat without a choice, typically an enemy initiating an attack.

### Post-Combat Report and Cleanup
- After combat returns, control passes through `l183B_0BD4` and then `l183B_0CA1`:
  - `C79E[mechIndex]` is set to `0xFF` again, confirming that this mech has gone through an attack event.
  - The code uses `C614` twice: once with an index based on `[bp-44h]` and once with an index based on `0x11 * C79D[mechIndex]`, to select text describing the outcome and the attacking slot.
  - It prints several post-combat strings in the `0x37B8`–`0x387A` range, which correspond to victory/defeat/aftermath messages.
  - At `l183B_0CA1`, it:
    - Calls `fn1F3D_086A` and `fn1F3D_0259` for timing and redraw.
    - Clears `C614` for the slot at `[bp-44h]` by writing `0xFF`.
    - Clears the corresponding active-slot flag in `[55E0h]:4072`.
    - Resets global control bytes at `0xD333` and `0xD330` (used as timers/flags for the encounter logic).
- The function then returns to the world map loop with all per-encounter state cleaned up or marked as consumed.

### RNG and Encounter Probability (High-Level)
- The actual probability of an encounter is controlled earlier in the same function and in helper functions in segment `1F3D`:
  - `fn1F3D_01FB` and `fn1F3D_049D` (in `UNBTECH_1F3D.dis`) call `fn207F_2FDC`, `fn207F_08A1`, and related routines to update random counters stored at `4FBA`, `4FBC`, and nearby addresses.
  - The combat function around `l183B_09AD` uses these RNG results and per-unit bytes analogous to `C79B` to select which enemy slot becomes the candidate `[bp-0Eh]`.
- Once a candidate slot is selected, the logic described above decides between no encounter, a "suspicious" encounter with player choice, or an immediate ambush, and then hands off to the combat engine.

## Combat Execution Logic (Internal)

### Entry Point and Initialization
- **Entry**: `fn183B_27C9` (in `UNBTECH_183B.c`) is the main entry point for combat.
  - Arguments: Battle type (byte), X/Y coordinates (words).
  - It initializes the `Eq_72109` structure (pointed to by `ds_20->ptr55D4`).
  - Sets up combatant data arrays:
    - `aD457`: Combatant status/type.
    - `aD497`: Combined ID/Team flags.
    - `aD4D7`: Initial position/state.
  - Calls `fn207F_2FDC` for stack/memory safety checks before proceeding.

### Combat Loop
- **Loop Controller**: `fn183B_28DB` handles the turn-based or real-time loop logic.
  - It iterates through active combatants (managed by `Eq_72109`'s index `tD557`).
  - Calls `fn1631_0006` for each entity to process movement and actions.
  - Checks for victory/defeat conditions (e.g., player death, all enemies defeated).

### Action and Movement Logic
- **Handler**: `fn1631_0006` (in `UNBTECH_1631.c`) processes individual entity actions.
  - **Pathfinding**: Calls `fn207F_0971` to calculate direction/distance to target.
    - `fn207F_0971` uses a coordinate difference algorithm and a lookup table to determine the best move direction.
  - **Movement Validation**: Checks terrain costs using map data (`Mem264[ds:0x5586:selector]->ptr09ED`).
  - **State Updates**: Updates entity position and status using `fn1631_16AB` and `fn1631_1DCC`.

### Utility Functions and RNG
- **PRNG**: `fn207F_0BC0` (in `UNBTECH_207F.c`) is the Pseudo-Random Number Generator.
  - **Algorithm**: Linear Feedback Shift Register (LFSR) using 3 state bytes (`t4FC0`, `t4FC1`, `t4FC2`).
  - **Usage**: Used in combat for:
    - Hit determination.
    - Damage variance (`0x00 - (rng & 3) < 1` logic).
    - AI decision making (random movement/targeting).
- **Direction Calculation**: `fn207F_0971`.
  - Calculates the vector between two points.
  - Returns a direction index used for sprite orientation and movement.
- **Safety**: `fn207F_2FDC`.
  - Performs stack pointer checks to prevent stack overflow during deep recursion or complex combat calculations.

## Map Format Analysis (.MTP Files)
- **Format Structure**:
  - Header: 541 bytes (0x21D).
  - Header Content:
    - Bytes 0-2: Header1, Header2, Header3 (Usually 0x00).
    - Byte 3: Map Width (e.g., 0x40 for 64).
    - Byte 4: Map Height (e.g., 0x40 for 64).
    - Offset 0x05 (128 bytes): Raw NPC Names (Null-separated or fixed).
    - Offset 0x85 (256 bytes): Raw Building Names (Null-separated).
    - Offset 0x185+: Variables/Metadata.
  - Map Data: Starts at offset 541 (0x21D).
  - Data Format: 8x8 Blocked Column-Major order (Sequence of 8x8 tiles).
  - Tile Size: 1 byte per tile (Tile ID).

- **Identified Maps**:
  - **Large Maps (64x64)**: 4637 bytes (Header + 4096 data).
    - `MAP1.MTP` (Training), `MAP2.MTP` (City), `MAP4.MTP`, `MAP11.MTP` (Destroyed Training), `MAP12.MTP`, `MAP14.MTP` (Cave).
  - **Medium Maps (32x32)**: 1565 bytes (Header + 1024 data).
    - `MAP3.MTP`, `MAP5.MTP`, `MAP6.MTP`, `MAP7.MTP`, `MAP8.MTP`, `MAP9.MTP` (Outpost), `MAP10.MTP`, `MAP13.MTP`.
  - **Small Map (Unknown)**: `MAP15.MTP` (768 bytes). Likely headerless or raw data (referenced explicitly in EXE).

- **World Map**: Not explicitly found as a single `.MTP`. References to `MAPIN.MAP` found in Building Names strings.

## World Map Location Triggers (Cities & Villages)

- The outdoor "world" where you drive the training Locust between settlements is stored directly inside the EXE, not as a separate `.MTP` file.
- The **visual terrain** for this world map is a raw tile grid embedded in `UNBTECH.EXE` at file offset `0x2B2C6`.
  - A helper script (`analyze_map_tiles.py`) reads this region as a **125×125** tile grid (15,625 bytes), a size derived from periodicity analysis of the data.
    - `0x00` = empty, `0x01` = grass, `0x02` = water, `0x18` = mountain, `0x20` = road.
    - `0x06` = city‑type tile; `0x04` = town/tree‑type tile.
  - Scanning the 125×125 grid currently identifies **74** city tiles (`0x06`) and **78** town/tree tiles (`0x04`), plus roughly **760** other non‑background terrain tiles of various types. Together these coordinates describe all candidate settlements and special terrain on the world map.

### World‑Map Location Inventory (Static Tile View)

- From the 125×125 terrain grid at `0x2B2C6` we can enumerate all tiles the engine can potentially treat as settlements:
  - **City tiles (`0x06`, 74 total)** – candidate major locations:
    - `(66, 1)`
    - `(66, 4), (72, 4), (81, 4), (103, 4)`
    - `(42, 5), (89, 5), (95, 5)`
    - `(33, 6), (75, 6), (78, 6), (80, 6), (89, 6), (106, 6), (107, 6)`
    - `(19, 7), (22, 7), (24, 7), (33, 7), (75, 7), (78, 7), (80, 7), (89, 7), (106, 7), (107, 7)`
    - `(19, 8), (22, 8), (24, 8), (33, 8), (74, 8), (75, 8), (77, 8), (79, 8), (80, 8), (86, 8), (87, 8), (91, 8), (92, 8), (95, 8), (106, 8)`
    - `(18, 9), (19, 9), (21, 9), (23, 9), (24, 9), (30, 9), (31, 9), (35, 9), (36, 9), (106, 9), (107, 9)`
    - `(76, 10), (81, 10), (85, 10), (90, 10)`
    - `(20, 11), (25, 11), (29, 11), (34, 11), (95, 11)`
    - `(33, 12)`
    - `(55, 13), (103, 13), (122, 13)`
    - `(1, 14)`
    - `(3, 17), (95, 17)`
    - `(6, 18), (18, 18), (102, 18)`
    - `(73, 19), (89, 19)`
    - `(98, 20), (122, 20)`
  - **Town / tree tiles (`0x04`, 78 total)** – candidate minor locations and wooded sites:
    - `(38, 1)`
    - `(64, 4), (74, 4), (83, 4), (87, 4)`
    - `(26, 5), (74, 5), (79, 5), (87, 5), (92, 5)`
    - `(18, 6), (23, 6), (31, 6), (36, 6), (74, 6), (77, 6), (79, 6), (83, 6), (87, 6), (92, 6), (95, 6)`
    - `(18, 7), (21, 7), (23, 7), (27, 7), (31, 7), (36, 7), (74, 7), (77, 7), (79, 7), (83, 7), (87, 7), (92, 7), (95, 7)`
    - `(18, 8), (21, 8), (23, 8), (27, 8), (31, 8), (36, 8), (83, 8), (85, 8), (90, 8)`
    - `(27, 9), (29, 9), (34, 9)`
    - `(74, 10), (79, 10), (82, 10), (84, 10)`
    - `(18, 11), (23, 11), (26, 11), (28, 11)`
    - `(18, 12), (23, 12), (31, 12), (36, 12), (82, 12), (84, 12)`
    - `(26, 13), (28, 13), (101, 13), (118, 13)`
    - `(5, 14), (11, 14)`
    - `(60, 16), (64, 16), (112, 16)`
    - `(35, 17), (67, 17)`
    - `(8, 20), (78, 20), (90, 20), (102, 20), (114, 20)`
    - `(1, 21), (13, 21)`

These coordinates are **purely static**: they describe all tiles in the on‑disk terrain grid that look like cities or towns/trees. Whether a given tile is actually enterable in a running game depends on the separate runtime `32C6h` property grid and story‑state‑driven region tables described below.
- Separately from this visual grid, **tile metadata and triggers** live in a linear array at offset `32C6h` within a segment pointed to by `[55DCh]` in many world‑map routines.
  - Code around `l183B_1E04` treats this as a `0x30`‑wide 2D grid:
    - `AX = 0x30 * row + column; BX = AX; AL = [ES:BX+32C6h]`.
    - A value of `0FFh` marks tiles that are currently blocked or reserved for special handling (encounters, scripted events, or location entry processing).
  - Other routines in `183B`, `1AE8`, `1631`, and `code_0000` read and write this `32C6h` map as they mark tiles for encounters or clear them after events. This map is **constructed at runtime**; in the on‑disk EXE the corresponding bytes are initialised to `0xFF`.
- When you move around the world map, the movement handler samples both the terrain grid and the `32C6h` property grid and chooses between:
  - Simple movement (plain terrain).
  - Movement blocked messages (e.g., deep water or off‑limits areas).
  - Location prompts: text of the form `"Will you enter the\r"` followed by a location name.
- The actual location name and destination map are not hard‑coded per tile. Instead, the engine resolves them indirectly via map and building metadata:
  - Each interior map (`MAPx.MTP`) contains a Building Names table (see `.MTP` analysis above).
  - When the player attempts to enter a settlement, code in segment `183B` computes a small location index from the tile and zone and passes it, together with a region index, into helper routines around `l183B_22BC`, `l183B_2474`, and `l183B_193B`.
  - Those helpers in turn set up parameters in the `56xxh` and `55EAh` structures that drive which building name string is printed after `"Will you enter the"`, and which `.MTP`/`.BLD` combination is loaded by the generic loader in segment `1FC5`.

### Identified Destination Maps
  
   274→- **MAP1.MTP**: Training Center (Start location).
   275→- **MAP2.MTP**: Main City (Chameleon training, Arena).
   276→- **MAP3.MTP**: Small outpost/village.
   277→- **MAP4.MTP**: Large industrial complex / city.
   278→- **MAP5.MTP**: Medium settlement.
   279→- **MAP6.MTP**: Medium settlement.
   280→- **MAP7.MTP**: Medium settlement.
   281→- **MAP8.MTP**: Medium settlement.
   282→- **MAP9.MTP**: Outpost.
   283→- **MAP10.MTP**: Medium settlement.
   284→- **MAP11.MTP**: Destroyed Training Center (Post-attack).
   285→- **MAP12.MTP**: Large city/base.
   286→- **MAP13.MTP**: Medium settlement.
   287→- **MAP14.MTP**: Cave / Underground complex.
   288→
   289→## Combat Data Structures (Reko Analysis)
   290→
   291→Based on decompiled C code (`UNBTECH_183B.c`, `UNBTECH_1631.c`), the combat engine uses a primary state structure `Eq_72109` (often pointed to by `ds_20->ptr55D4` or similar).
   292→
   293→### Key Arrays in Eq_72109
   294→- **aD457**: Array of bytes. Likely combatant status or type.
   295→- **aD497**: Array of bytes. Appears to hold ID or Team flags.
   296→- **aD4D7**: Array of bytes. Initial positions or movement state.
   297→- **tD557**: Index/Counter used to iterate through active combatants in the loop.
   298→
   299→### Combat Loop Functions
   300→- **fn183B_27C9**: **Combat Entry Point**. Initializes structures, sets up the battlefield.
   301→- **fn183B_28DB**: **Main Combat Loop**. Iterates through turns/ticks.
   302→- **fn1631_0006**: **Entity Action Handler**. Called for each combatant to process movement and attacks.
   303→- **fn207F_0BC0**: **RNG**. Linear Feedback Shift Register used for hit/damage rolls.
   304→- **fn207F_0971**: **Pathfinding/Direction**. Calculates vector between combatants.
   305→
   306→### Story & Encounter Flags
   307→- **Eq_57354.b0057**: Story state byte.
   308→  - 0: Training.
   309→  - 1: Citadel Attack / Flee.
   310→  - 2: Post-Attack.
   311→- **Eq_57354.C61C**: Per-slot enemy presence flag on world map.
   312→- **Eq_57354.C620**: Per-slot encounter status (0x08 = hostile).
