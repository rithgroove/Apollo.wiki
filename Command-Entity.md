Overview:
The Command entity represents an action that a player can take during their turn in the game. It encapsulates information about the action, such as the type of action, the player who initiated the action, and any targets or parameters associated with the action.

Features:

Type of action: The Command entity stores the type of action that the player is taking, such as moving a unit or using a skill.
Player: The Command entity stores a reference to the player who initiated the action.
Targets: If the action requires a target (such as attacking an enemy unit), the Command entity stores a reference to the target.
Parameters: The Command entity may also store any additional parameters required for the action, such as the location to move to or the amount of damage to deal.
Responsibilities:

Encapsulating information: The Command entity encapsulates information about the action being taken, such as the type of action, the player initiating the action, and any associated targets or parameters.
Passing information to the controller: When a player initiates an action, the Command entity is responsible for passing the relevant information to the controller so that the action can be executed.
Recording command history: The Command entity can be used to keep a record of all actions taken during the game, which can be useful for debugging and analysis.
Attributes:

type: The type of action being taken, such as "move" or "attack".
player: A reference to the player initiating the action.
target: A reference to the target of the action (if applicable).
parameters: Any additional parameters required for the action.
Methods:

getType(): Returns the type of action.
getPlayer(): Returns the player initiating the action.
getTarget(): Returns the target of the action (if applicable).
getParameters(): Returns any additional parameters required for the action.
execute(): Executes the action represented by the Command entity.