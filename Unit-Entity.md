Overview:
The Unit entity represents a character or creature that can be placed on the game board and interact with other entities in the game. Units can move, attack, use skills, and be affected by buffs and debuffs.

Features:

Can move around the game board
Can attack other units
Can use skills
Can be affected by buffs and debuffs
Has attributes such as health, attack power, defense, and speed
Responsibilities:

Represent a character or creature in the game
Move around the game board
Attack other units
Use skills
Be affected by buffs and debuffs
Keep track of attributes such as health, attack power, defense, and speed
Attributes:

name: a string representing the name of the unit
health: an integer representing the current health of the unit
max_health: an integer representing the maximum health of the unit
attack_power: an integer representing the unit's attack power
defense: an integer representing the unit's defense
speed: an integer representing the unit's speed, which determines its turn order
energy: an integer representing the amount of energy the unit has available to use skills
max_energy: an integer representing the maximum amount of energy the unit can have
position: a tuple representing the current position of the unit on the game board
faction: a string representing the faction the unit belongs to (e.g. "player", "enemy")
skills: a list of Skill entities representing the skills the unit can use
buffs: a list of Buff entities representing the buffs currently affecting the unit
debuffs: a list of Debuff entities representing the debuffs currently affecting the unit
Methods:

move_to(position): moves the unit to the specified position on the game board
attack(target): attacks the specified target unit
use_skill(skill, target): uses the specified skill on the specified target unit
take_damage(damage): reduces the unit's health by the specified amount of damage
heal(amount): increases the unit's health by the specified amount
add_buff(buff): adds the specified buff to the unit's list of buffs
remove_buff(buff): removes the specified buff from the unit's list of buffs
add_debuff(debuff): adds the specified debuff to the unit's list of debuffs
remove_debuff(debuff): removes the specified debuff from the unit's list of debuffs