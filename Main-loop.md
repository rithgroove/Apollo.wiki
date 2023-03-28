# Steps

Overall, the main loop of a turn-based tactics game using the Apollo Engine involves a continuous cycle of input, state change, and output. The game engine must constantly evaluate the current game state and make decisions based on the available options, whether it's a human player making a move or an AI unit deciding its next action.

## 1. Initialize the game 

This step involves loading all necessary game assets, setting up the game window, and creating any necessary game objects such as characters, units, maps, and UI elements.


## 2. Start the game loop

The game loop is a continuous loop that runs for the duration of the game, updating the game state and rendering the game graphics. The loop begins by waiting for a user input, such as a player clicking on a unit or selecting an action.

## 2. Apply buffs and debuffs

At this stage, the game engine applies any buffs or debuffs that are active on a character or unit. Buffs and debuffs can alter the stats, status effects, or other attributes of a unit, so they must be taken into account before the game engine proceeds to the next step.

## 3. Handle agents input

Once the active agents (player or AI) has made an input, the game engine needs to process it. This involves interpreting the input and deciding what action to take next. For example, if the user has clicked on a unit, the game engine might display a menu of available actions for that unit. 

## 4. Update game state

Once the game engine has determined the next action, it updates the game state to reflect the changes. This might involve moving a unit, changing its stats or status effects, or altering the terrain of the map.

## 5. Check for wincon 

At this point, the game engine checks to see if the game has ended. This might be because the player has achieved a certain objective, such as reaching a certain location on the map, or because all enemy units have been defeated.

## 6. Repeat the loop

If the game is not over, the loop returns to the beginning and waits for the next user input. If the game is over, the game engine displays the final score or other relevant information and allows the player to start a new game or exit.

