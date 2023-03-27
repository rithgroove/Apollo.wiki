# Overview

This page  will explain about units and all the documentation from the conceptual side.

# 1 Definition and list of features for units

Unit is a representation of a character in the game. This means if a player wanted to spawn two of the same unit, the player needs to have two of the unit. For example, If a player wanted to deploy two assassins, they will need to own two assassins characters. Character can be recruited using in game currency. 

## 1.1 Unit Type

There are two types of units by their type:
- Leader Unit
- Follower Unit

### 1.1.1 Leader Unit

Leader unit represent the leader of the warband, each warband can only have 1 leader. This leader is very strong and will define how the warbands are played. Leader units also will define what kind of units can be included in their warbands. Hopefully this limitation will help for the balancing of the game. Leader unit will start inside the game

### 1.1.2 Follower Unit

Follower unit is the meat and bones of the game. Each unit will have characteristic and skills, also requirements for inclusion inside the warbands. Different type of units fills different type of roles inside the game. I'm considering mercenary units that can be included in any warbands. Follower units starts outside the game and can be summoned into the map next to the player's gateway.

## 1.2 Unit Cost

Each unit will have 2 different cost:
- Army cost
- Summoning cost

### 1.2.1 Army Cost

Army cost is the cost for including this unit into a warbands. By default usually it cost 1-2 points for a units to be included in a warbands. This cost will raise if the unit is upgraded. F

### 1.2.2 Summoning Cost

Each unit will have a certain summoning cost to be spawned into the map. If a unit is killed, it can be summoned back usign the summoning cost. Usually it will have a certain elemental type energy that needs to be spent. For example goblins will have green color or something like that.

### 1.3 Unit tags

Each units will have tags. Tags can be anything, but the main points is that each tags will have a label and value. While these tags aren't going to affect directly, some skill react to these tags. 

For example:

| Label   | Value    |
|---------|----------|
| Class   | Knight   |
| Race    | Human    |
| Faction | Morhaven |

### 1.4 Unit Stats

There are several stats that the units have. This will diferent from one characters to another characters but most of the stats will be under 100 points. 

Basic stats that all units will have:
| Stats name | Type     |
|------------|----------|
| Name       | String   |
| HP         | Int      |
| Move Speed | Int      |
| Armor      | Int      |
|            | Int      |
| HP         | Int      |
| HP         | Int      |
| HP         | Int      |


### 1.5 Unit Upgrades

 Unit have skills
- Unit have stats 
- Unit have sprites
- Unit can level up / upgraded
