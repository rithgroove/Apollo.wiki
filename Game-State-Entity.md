Tentative

The game state entity is responsible for storing and managing the current state of the game. It keeps track of all the game objects and their current properties, such as the current turn, the current player, the current map, and the current status of all units, obstacles, and orbs on the map.

The attributes of the state entity include:

current_turn: an integer representing the current turn number
current_player: a reference to the player entity representing the current player
map: a reference to the map entity containing the current map layout and objects
units: a list of references to all the unit entities on the map
obstacles: a list of references to all the obstacle entities on the map
orbs: a list of references to all the orb entities on the map
game_over: a boolean flag indicating whether the game has ended
The methods of the state entity include:

get_unit_at(tile): returns the unit entity located at the specified tile on the map
get_orb_at(tile): returns the orb entity located at the specified tile on the map
get_obstacle_at(tile): returns the obstacle entity located at the specified tile on the map
get_all_units(): returns a list of all the unit entities on the map
get_all_orbs(): returns a list of all the orb entities on the map
get_all_obstacles(): returns a list of all the obstacle entities on the map
end_game(winning_player): sets the game_over flag to True and sets the winning player of the game
is_game_over(): returns the current value of the game_over flag
get_current_turn(): returns the current turn number
get_current_player(): returns the current player entity
set_current_player(player): sets the current player to the specified player entity
get_map(): returns the current map entity
set_map(map): sets the current map entity to the specified map entity.