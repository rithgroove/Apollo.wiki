# Description

A tile is a basic entity that represents a single cell on the game map. Each tile has a position on the map, represented by an x and y coordinate. Tiles can have different properties such as terrain type, cover value, and movement cost. Units can move onto tiles and take actions such as attacking or using skills.

# Attributes

- X position 

    the x-coordinate of the tile on the game map

- Y position

    the y-coordinate of the tile on the game map

- Height

    the height of the tile

- Terrain type

    the type of terrain that the tile represents, such as grass, dirt, or water

- Cover value (Tentative)

    a value indicating how much cover the tile provides, ranging from 0 (no cover) to 100 (full cover)

- Movement cost

    a value indicating how much movement it costs a unit to move onto the tile

- Units

    a reference to the unit that is currently occupying the tile (if any). Since we allow multiple units, this attributes needs to be an array

- Highlighted

    a flag indicating whether the tile is currently highlighted (e.g. to show a potential move or action)

- Obstacles

    a flag indicating whether the tile contains an obstacle that blocks movement or line of sight, such as a wall or a tree. Same as units, this needs to be an array.