# Overview 

The Map class represents the game map or battlefield. It contains information about the terrain, obstacles, units, and other entities present on the battlefield. It serves as the main reference for determining the position and state of each entity in the game.

## Features

- Stores a two-dimensional grid of tiles that represent the battlefield
- Keeps track of the positions of units, obstacles, and other entities on the battlefield
- Allows for the creation and removal of units and obstacles on the battlefield
- Provides methods for checking the terrain type of a given tile
- Provides methods for checking if a tile is occupied by a unit or an obstacle
- Provides methods for calculating the distance between two points on the battlefield
- Provides methods for getting a list of all units or obstacles on the battlefield

## Responsibilities

- Keeping track of the state of the battlefield
- Providing methods for accessing and modifying the state of the battlefield
- Ensuring the consistency and validity of the state of the battlefield
- Providing information to the AI system to make decisions

## Attributes

- tiles: a two-dimensional list of Tile objects that represent the terrain of the battlefield
- units: a list of Unit objects that represent the units on the battlefield
- obstacles: a list of Obstacle objects that represent the obstacles on the battlefield
- width: an integer representing the width of the battlefield in tiles
- height: an integer representing the height of the battlefield in tiles

## Methods:

- add_unit(unit, position): adds a unit to the battlefield at the specified position
- remove_unit(unit): removes the specified unit from the battlefield
- add_obstacle(obstacle, position): adds an obstacle to the battlefield at the specified position
- remove_obstacle(obstacle): removes the specified obstacle from the battlefield
- get_tile(x, y): returns the Tile object at the specified position on the battlefield
- is_occupied(x, y): returns True if the specified tile is occupied by a unit or an obstacle, False otherwise
- get_units(): returns a list of all units on the battlefield
- get_obstacles(): returns a list of all obstacles on the battlefield
- get_distance(start_pos, end_pos): calculates the distance between two positions on the battlefield
- is_within_bounds(x, y): checks if the specified position is within the bounds of the battlefield.