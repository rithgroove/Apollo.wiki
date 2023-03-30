
# Attributes

- name

    a string representing the name of the obstacle (e.g. "boulder", "wall", "tree")

- description

    a string describing the obstacle and its properties (e.g. "A large, immovable boulder that blocks movement.")

- position

    a tuple representing the (x, y) coordinates of the obstacle on the game map

- health

    an integer representing the health or durability of the obstacle

- max_health

    an integer representing the maximum health or durability of the obstacle

- is_destroyable

    a boolean indicating whether the obstacle can be destroyed or removed by player actions

# Methods

- take_damage(damage)

    reduces the obstacle's health by the given amount of damage. If the health drops to zero or below, the obstacle is destroyed or removed from the game map.

- is_passable()

    returns a boolean indicating whether the obstacle can be passed through by units or not.

- is_blocking()

    returns a boolean indicating whether the obstacle is blocking line of sight for ranged attacks or not.

- can_be_destroyed()

    returns a boolean indicating whether the obstacle can be destroyed or not.

- destroy()

    removes the obstacle from the game map. This method is called when the obstacle's health drops to zero or below.