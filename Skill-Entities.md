# Overview

The Skill class represents an action that a unit can take during a turn. Each Skill has a name, a description, an energy cost, a target type, a range, an effect, a magnitude, and a cooldown. Skills can be either active or passive, depending on whether they require energy to use or not. Active skills must be executed by a player or AI, while passive skills are always active.

The Skill class provides methods for calculating the effect of the skill, determining its target(s), applying the effect to the target(s), and updating its cooldown after use. The use() method executes the skill's effect on the target(s) if it can be used, and the can_use() method checks if the skill can be used based on its energy cost, cooldown, range, and other factors.

Skills can have different types of effects, such as dealing damage, healing, applying buffs or debuffs, or altering the state of the game in some other way. The magnitude of the effect determines how much damage is dealt, how much healing is given, how long the buff or debuff lasts, or the strength of any other effect.

Skill class have responsibilites for :
- Define the name, description, energy cost, target type, range, effect, magnitude, and cooldown of the skill.
- Determine the valid targets for the skill based on its target type and range.
- Calculate the effect of the skill on the target(s) based on its type and magnitude.
- Apply the effect of the skill to the target(s), such as dealing damage, healing, or applying a buff or debuff.
- Update the skill's cooldown after it is used, preventing it from being used again for a certain number of turns.
- Check if the skill can be used, based on factors such as the unit's energy level, the skill's cooldown, and any other relevant game state.
- Provide a method for executing the skill, either by a player or the game's AI, and triggering its effect on the target(s).



# Attributes

- Name

    The name of the skill.

- Description

    A description of what the skill does.

- Type

    The type of skill (e.g. active or passive).

- Element

    The element associated with the skill (e.g. fire, water, etc.).

- Energy Cost

    The amount of energy required to use the skill.
- Target Type

    The type of target that the skill can be used on (e.g. single unit, group of units, area of effect).

- Range

    The range of the skill.

- Effect

    The effect that the skill has on the target(s) (e.g. damage, healing, debuff, buff).

- Magnitude

    The magnitude of the effect (e.g. how much damage is dealt, how much healing is given, how long the debuff or buff lasts).

- Cooldown

    The number of turns that must pass before the skill can be used again.

# Methods

- use()

    Executes the skill's effect on the target(s).

- can_use()

    Determines if the skill can be used based on factors such as energy cost, cooldown, range, etc.

- calculate_effect()

    Calculates the effect of the skill based on its magnitude and any relevant modifiers.

- apply_effect()

    Applies the effect of the skill to the target(s), such as dealing damage, healing, or applying a buff or debuff.

- get_target()

    Determines the target(s) of the skill based on the target type and range.

- is_passive()

    Determines if the skill is a passive skill.

- get_cooldown()

    Returns the remaining cooldown for the skill.

- update()

    Updates the skill's cooldown after it has been used.

- get_description()

    Returns a string describing the skill and its effects.
