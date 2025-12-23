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