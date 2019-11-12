![FullGameboard](https://github.com/island-rush/Images/blob/master/K3/fullGameboard.PNG)

# Island Rush Gameboard
* This web-page serves as the tool for interacting with the game. It has several key components.
  * [Main Map](https://github.com/island-rush/K3/wiki/Gameboard#main-map)
    * Displays Terrain (Land or Sea)
    * Select locations
    * Pop Ups
    * Special Symbols
  * [Zoom Box](https://github.com/island-rush/K3/wiki/Gameboard#zoom-box)
    * Shows units on selected location
  * [Side Bar](https://github.com/island-rush/K3/wiki/Gameboard#side-bar)
    * Reinforcement Shop
    * Inventory
    * Game Info
  * [Bottom Bar](https://github.com/island-rush/K3/wiki/Gameboard#bottom-bar)
    * Start Plan
    * Cancel Plan
    * Undo Last Selection in Plan
    * Action Button
    * Confirm Plan
    * Next Phase Button

## Main Map

* Islands
  * Each island gives the owner reinforcement points for owning it. 
  * Hover a mouse over each island to see how much it is worth.
* Select Locations
  * Click on the desired location to view stationed pieces
  * Once a plan has been started for a piece, select adjacent locations for it to move
* Pop Ups
  * News, the shop, inventory, and other functions of the game will be shown as pop ups over the main gameboard
* Symbols 

Symbol|Meaning|Properties
------|-------|----------
Yellow Diamond|Airfield|Aircraft must end their turn on an airfield or carrier controlled by their team.
Star|Flag/Capture Point|Color determined by control (Black = Neutral)
Purple Explosion|Missle Location|Must be owned by the team in order to place missiles there. Built missiles will change ownership.
Triangles|Air Pieces|Indicates air pieces are located at that location. Color is determined by team.
Squares|Land Pieces|Indicates land pieces are located at that location. Color is determined by team.

## Zoom Box
* Here each piece on a selected location is visible.
* Hover the mouse over each to see the cost and moves.
* Click a piece to select it in order to see/make its plan.

## Side Bar
### Reinforcement Shop
* Here each piece is available for purchase with reinforcement points.
  * Hover the mouse over each to see the cost and moves.
### Inventory
* Purchasing a piece will place it into the inventory. Click a piece in the shop to purchase, it will then appear.
* During the 'Buy Reinforcements' Phase, pieces can be dragged from here and into the recycle bin to refund the purchase.
* During the 'Place Reinforcements' Phase, pieces can be dragged onto the map. They may only be placed on the main island and surrounding waters.
* Note: Pieces will get deleted if they remain in the inventory at the end of the turn.
### Game Info
* Current Phase
  * This will display what phase of gameplay is underway.
* Points
  * RP indicates Reinforcement Points. These are earned by owning islands.
  * HWP indicates Hybrid Warfare Points. These are earned by capturing islands.

## Bottom Bar
### Start Plan
* Once a piece is selected this can be used to make its plan
### Cancel Plan
* Cancels a previously made plan for the selected piece
### Undo Last Selection in Plan
* Undoes the last position selected while marking the locations for the plan
### Action Button
* This button can be pressed during Combat phase to start a battle between pieces.
* This can also be pressed during Hybrid Warfare phase to open the Hybrid Warfare menu.
### Confirm Plan
* Confirms the plan after it's been started
### Next Phase Button
* Click this button to end the phase. A popup will appear to confirm.
