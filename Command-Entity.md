# Overview

The Command entity represents an action that a player can take during their turn in the game. It encapsulates information about the action, such as the type of action, the player who initiated the action, and any targets or parameters associated with the action. The implementation will be as a superclass that have different types of command under it. 

## Responsibilities

- Encapsulating information

    The Command entity encapsulates information about the action being taken, such as the type of action, the player initiating the action, and any associated targets or parameters.

- Passing information to the controller

    When a player initiates an action, the Command entity is responsible for passing the relevant information to the controller so that the action can be executed.

- Recording command history

    The Command entity can be used to keep a record of all actions taken during the game, which can be useful for debugging and analysis.

## Attributes

- name: The name of action being taken, such as "move" or "attack".
- status : The status of the action
- duration: duration of the action in milliseconds.
- elapsed: how many time spent on this command

## Methods

execute(elapsed_time): Executes the action represented by the Command entity.