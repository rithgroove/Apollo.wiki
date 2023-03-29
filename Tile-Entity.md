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

# Methods

- constructor __init__(self, x, y, terrainType,  movementCost, passable)

    Construct the Tile with empty Units and Obstacle. 

- GetPosition()

    Returns the x and y coordinates of the tile.

- SetTerrainType(terrainType)

    Sets the terrain type of the tile to the specified value.

- GetTerrainType(): 

    Returns the terrain type of the tile.

- SetCoverValue(coverValue) [Tentative]
    
    Sets the cover value of the tile to the specified value.

- GetCoverValue() [Tentative]

    Returns the cover value of the tile.

- SetMovementCost(movementCost)

    Sets the movement cost of the tile to the specified value.

- GetMovementCost()

    Returns the movement cost of the tile.

- AddOccupant(unit)

    Add the unit as one of the occupant of the tile.

- GetOccupants()

    Returns the list of occupants of the tile.

- ClearOccupant()

    Removes the current occupant of the tile.

- IsVisible():

    Returns whether the tile is currently visible to the player or not.

- SetHighlighted(isHighlighted)

    Sets the highlighted flag for the tile to the specified value (true = highlighted, false = not highlighted).

- IsHighlighted()

    Returns whether the tile is currently highlighted or not.

- SetObstacle(isObstacle)

    Sets the obstacle flag for the tile to the specified value (true = obstacle, false = no obstacle).

- IsPassable(Unit)

    Returns whether the tile can be passed by unit or not.

