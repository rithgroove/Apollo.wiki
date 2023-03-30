Overview:
The Orb entity represents the magical energy that each player has access to during the game. Players can use this energy to cast spells and perform other actions in the game.

Features:

The Orb entity has a set amount of energy at the beginning of each turn.
The amount of energy can be increased or decreased by various game mechanics.
The energy can be used to perform various actions, such as casting spells or using special abilities.
Responsibilities:

To keep track of the amount of energy available to each player.
To update the amount of energy at the beginning of each turn.
To handle any changes to the amount of energy due to game mechanics.
To provide a way for players to use the energy to perform actions.
Attributes:

energy: An integer representing the amount of energy available to the player.
Methods:

__init__(self, energy): Constructor method that initializes the energy attribute.
get_energy(self): Returns the current amount of energy.
add_energy(self, amount): Adds the specified amount of energy to the current amount.
subtract_energy(self, amount): Subtracts the specified amount of energy from the current amount.
use_energy(self, amount): Uses the specified amount of energy to perform an action. This method should check if the player has enough energy before using it.