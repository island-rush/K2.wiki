# Piece Mechanics
* Each pieces has...
  * Cost
  * Moves
  * Terrain: **Air/Water/All**
  * FlagCapture: **True/False**
* Movement
  * All pieces are moved by dragging and dropping 1 space at a time with the mouse. You are only allowed to move 1 space at a time. Moving a piece within the same position does not count as a move. Moves are not counted when entering or exiting a container (Transport/Carrier), only when travelling to an adjacent position. To see which positions are adjacent, double clicking a position will highlight the positions next to it.
* General Info
  * Hovering the mouse over a piece will reveal more information about it. (Type, Moves, Attacked)
  * Pieces must be initially placed on the starting island or water positions surrounding it.
  * Undo's can be made (via the undo-button) until a piece gets removed (by combat) or another gameplay aspect changes the board.

## Transport
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/transport.png" alt="TransportPiece" height="170" width="170">

***

* Cost: **8** - - - - Moves: **2** - - - - Terrain: **Water** - - - - FlagCapture: **False**
* Description: This piece can hold several combinations of other pieces to move them from island to island. Click to open the piece to see its contents. An orange square should appear on top, containing 0-3 other pieces. This piece, similar to Islands and Aircraft Carriers, can also be opened and closed by dragging and holding another piece over it momentarily. 
  * Combinations of what it can hold.
    * Up to 3 units of either Army Company or Marine Platoon.
    * 1 unit of either Army Company/Marine Platoon alongside 1 machine unit.
      * Machine Units: Artillery Battery, Tank Platoon, Marine Convoy, Attack Helicopter, SAM
* Restrictions:
  * This piece can only be placed or moved onto water tiles.
  * This piece becomes blockaded by enemy Destroyers and Aircraft Carriers.
* Can Capture Flags: NO
* Terrain Type: Water

## Submarine
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/submarine.png" alt="Submarine" height="170" width="170">

***
* Cost: **8** - - - - Moves: **2** - - - - Terrain: **Water** - - - - FlagCapture: **False**
* Description: N/A
* Restrictions:
  * This piece becomes blockaded by enemy Submarines.

## Destroyer
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/destroyer.png" alt="Destroyer" height="170" width="170">

***
* Cost: **10** - - - - Moves: **2** - - - - Terrain: **Water** - - - - FlagCapture: **False**
* Description: N/A
* Restrictions:
  * This piece becomes blockaded by enemy Destroyers and Aircraft Carriers.

## Aircraft Carrier
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/aircraftCarrier.png" alt="Aircraft Carrier" height="170" width="170">

***

* Cost: **15** - - - - Moves: **2** - - - - Terrain: **Water** - - - - FlagCapture: **False**
* Description: This piece can hold 0-2 Fighter Squadrons. Click to open the piece to see its contents. A white rectangle should appear on top. This piece, similar to Islands and Transports, can also be opened and closed by dragging and holding another piece over it momentarily. 
* Restrictions:
  * This piece becomes blockaded by enemy Destroyers and Aircraft Carriers.

## Army Company
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/soldier.png" alt="Army Company" height="170" width="170">

***

* Cost: **4** - - - - Moves: **1** - - - - Terrain: **Land** - - - - FlagCapture: **True**
* Description: Can capture.
* Restrictions: ?

## Artillery Battery
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/artillery.png" alt="Artillery Battery" height="170" width="170">

***

* Cost: **5** - - - - Moves: **1** - - - - Terrain: **Land** - - - - FlagCapture: **True**
* Description: Can capture.
* Restrictions: ?

## Tank Platoon
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/tank.png" alt="Tank Platoon" height="170" width="170">

***

* Cost: **6** - - - - Moves: **1** - - - - Terrain: **Land** - - - - FlagCapture: **True**
* Description: Can capture.
* Restrictions: ?

## Marine Platoon
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/marine.png" alt="Marine Platoon" height="170" width="170">

***

* Cost: **5** - - - - Moves: **1** - - - - Terrain: **Land** - - - - FlagCapture: **True**
* Description: Can capture.
* Restrictions: ?

## Marine Convoy
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/lav.png" alt="Marine Convoy" height="170" width="170">

***

* Cost: **8** - - - - Moves: **2** - - - - Terrain: **Land** - - - - FlagCapture: **True**
* Description: Can capture.
* Restrictions: ?

## Attack Helicopter
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/attackHeli.png" alt="Attack Helicopter" height="170" width="170">

***

* Cost: **7** - - - - Moves: **3** - - - - Terrain: **All** - - - - FlagCapture: **False**
* Description: Can NOT capture.
* Restrictions: ?

## SAM
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/sam.png" alt="SAM" height="170" width="170">

***

* Cost: **8** - - - - Moves: **1** - - - - Terrain: **Land** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

## Fighter Squadron
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/fighter.png" alt="Fighter Squadron" height="170" width="170">

***

* Cost: **12** - - - - Moves: **4** - - - - Terrain: **All** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

## Bomber Squadron
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/bomber.png" alt="Bomber Squadron" height="170" width="170">

***

* Cost: **12** - - - - Moves: **6** - - - - Terrain: **All** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

## Stealth Bomber Squadron
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/stealthBomber.png" alt="Stealth Bomber Squadron" height="170" width="170">

***

* Cost: **15** - - - - Moves: **5** - - - - Terrain: **All** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

## Tanker
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/tanker.png" alt="Tanker" height="170" width="170">

***

* Cost: **11** - - - - Moves: **5** - - - - Terrain: **All** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

## Land Based Sea Missile
<img src="https://github.com/island-rush/K2/raw/master/frontend/images/unitImages/missile.png" alt="Land Based Sea Missile" height="170" width="170">

***

* Cost: **10** - - - - Moves: **N/A** - - - - Terrain: **MISSILE POSITION** - - - - FlagCapture: **False**
* Description: ?
* Restrictions: ?

# Other info (bugs, quirks)