# Overview

In the Model-View-Controller (MVC) design pattern, an entity typically refers to an object in the application that contains data and behavior. An entity is essentially a representation of some real-world concept or idea that needs to be modeled and managed within the application.

Entities are often used in the model component of the MVC architecture, where they represent the various data elements and business logic of the application. For example, in a turn-based tactics game using the Apollo Engine, entities might include the game map, units, skills, buffs, debuffs, and other game objects.

Entities typically have attributes, which are the data elements that define their properties and characteristics, as well as methods, which are the behaviors and actions that the entity can perform. In the context of a turn-based tactics game, for example, a unit entity might have attributes such as health, attack power, and movement range, as well as methods such as move, attack, and use skill. Which means skills is also an entity. 


# List of Entity

## Map

The game map is a grid of tiles that represents the game world. Have array of Units, Tiles, and Obstacle. 

## Tile

_Main article : [[link|Tile Entity]]_

Each tile on the map has properties such as terrain type, is_passable, and movement cost.

## Unit

A unit is a game object that can be moved around the map and take actions such as attacking or using skills.

## Player

A player entity represents a player in the game, and may have attributes such as a name, a score, and a list of owned units.

## Skill

_Main article : [[link|Skill Entity]]_

A skill is a type of action that a unit can perform, such as an attack or a healing ability.

## Buff 

_Main article : [[link|Buff Entity]]_

A buff is a temporary status effect that modifies a unit's attributes, such as increasing their attack power or movement speed. A debuff is a buff that provides a negative status effect that impairs a unit's attributes, such as reducing their accuracy or preventing them from moving.

## Item

An item is an object that can be picked up by a unit and used to modify their attributes or perform a specific action. (I'm not sure whether implementing it or not, but it's sensible for extra orbs)

## Obstacle


_Main article : [[link|Obstacle Entity]]_

An obstacle is an object on the map that blocks movement or line of sight, such as a wall or a tree.

## Player Agent

Player Agent is the class that represent the agents. There will be 2 types of player Human and AI. 

## Turn

A turn is a game state in which one player takes their actions, followed by the other player, and so on. This is a recommendation by ChatGPT I'm currently considering how to implement it. It makes sense because this means you can undo your actions. 
