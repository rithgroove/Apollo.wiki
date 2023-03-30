Overview:

The Player class represents a player in the game, whether it is a human player or an agent-based system. It is responsible for maintaining the state of the player, including their name, score, and available actions. It also handles input and output related to the player, such as selecting a unit to move or displaying the available skills.

The player entities maintains the state of the player, including name, score, and available actions. It also Handles input and output related to the player and keeps track of the player's units, skills, and other attributes.

# Attributes

- Name

    the name of the player.

- Score

    the player's current score.

- Units

    a list of the player's units.

- Skills 

    a list of the player's available skills.

- Orbs

    The list of orbs the player have. 

- Energy

    The list of floating energy the player have. 

#Methods:

- __init__(self, name): 

    Constructor for the Player class that initializes the player's name and other attributes.

- get_name(self)

    Returns the name of the player.

- get_score(self)

    Returns the player's current score.

- set_score(self, score)

    Sets the player's score to the given value.

- get_units(self)

    Returns a list of the player's units.

- add_unit(self, unit)

    Adds a unit to the player's list of units.

- remove_unit(self, unit)

    Removes a unit from the player's list of units.

- get_skills(self)

    Returns a list of the player's available skills.

- add_skill(self, skill)

    Adds a skill to the player's list of skills.

- remove_skill(self, skill)

     Removes a skill from the player's list of skills.

- add_orb(orbs)

    Add orbs to the orbs list

- remove_orb(orb)

    remove orbs to the orbs list

- extract_orb(orb)

    gain energy from the orb and change the status to "spent" 

- get_energy(self)

    Returns the list of energy 

- add_energy(list_of_energy)

    Add energies to the energy pool

- spend_energy(list_of_energy)

    Remove the energy from mana pool, if there's not enough energy, we will automatically expends the mana from the orbs. 

- select_unit(self)

    Allows the player to select a unit to move or perform an action.

- select_skill(self)

    Allows the player to select a skill to use.

- move_unit(self, unit, destination)

    Moves the specified unit to the given destination.

- use_skill(self, skill, target)

    Uses the specified skill on the given target.