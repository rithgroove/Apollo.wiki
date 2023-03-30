# Overview

The Buff class in a turn-based tactics game engine would typically be responsible for defining and managing the various buffs and debuffs that can be applied to game units.

The Buff class would typically have the following functions:

- Defining Buff Effects

    The Buff class would define the various types of buffs and debuffs that can be applied to game units, including the name of the effect, the duration of the effect, and the impact of the effect on game statistics (such as health, attack power, and defense).

- Applying Buffs and Debuffs

    The Buff class would be responsible for applying the effects of a buff or debuff to a game unit. This would involve modifying the unit's statistics and potentially changing the unit's behavior in the game.

- Managing Buff Duration

    The Buff class would manage the duration of each buff, counting down the number of turns until the buff expires and removing the buff once its duration is up.

- Supporting Buff and Debuff Stacking

    The Buff class would support the ability to stack multiple buffs and debuffs on a single game unit, ensuring that the effects of each buff are correctly applied and tracked.

- Supporting Buff and Debuff Removal

    The Buff class would support the ability to remove buffs and debuffs from game units. This might occur if a unit is healed, if a debuff is cleansed, or if a buff's duration expires.

- Icon

    The Icon is the image used to be shown in the screen.

# Attributes
- name

    A string representing the name of the buff.

- description

    A string describing the effect of the buff.
- type

    An enumeration or string indicating whether the buff is a positive effect (e.g. "Buff") or a negative effect (e.g. "Debuff").

- duration

    An integer indicating how many turns the buff will last before expiring.

- statModifiers

    A dictionary or list of pairs, where each pair contains a string representing the name of a game statistic (such as attack power, defense, etc.) and a float representing the amount that the statistic will be modified while the buff is active.

- isActive

    A boolean indicating whether the buff is currently active or not.

# Methods

- activate()

    This method is called when the buff is first applied to a unit. It sets the isActive attribute to True and applies any associated statModifiers.

- deactivate()

    This method is called when the buff's duration expires or is otherwise removed. It sets the isActive attribute to False and removes any associated statModifiers.

- update()

    This method is called at the start of each turn while the buff is active. It reduces the duration attribute by 1 and may perform other actions as needed (such as updating the visuals on the game board).

- applyModifiers(target)

    This method applies the buff's statModifiers to a given set of game statistics (e.g. attack power, defense, etc.). It returns the modified statistics.

- getRemainingDuration()

    This method returns the number of turns remaining for the buff.