# Overview

Obstacles are similar to units but most of them will not be owned by a player. The main idea is an objects. But since Objects are common things in programming, we use obstacle as the class name. There are variety of obstacle in this game with  different characteristic for each one. These obstacles will provides mission objectives, spawning points, energy source, and many more. 

# 1. Obstacle characteristic

Here are some of the characteristics :
> - Some obstacle have HP 

    These means that there will be an event triggered when the HP reach a certain point. (either destroyed or spawn something)

- Some obstacle have skills

    These means that an event can be triggered by the skills. for example a certain obstacle can trigger a recoil effect when hit. 

- some obstacle can be passed 

    These means that some obstacle can be passed and can trigger abilities if passed. 

- some obstacle have auras 

    The means that some obstacle provide buff to other players

- some obstacle can be interacted with

    This means that some units can interact with the obstacle. 

- all obstacle have size

    by default is 1x1

# 2. Obstacle list

## 2.1 Main Spawning Gate

**Characteristic:**
- Owned by player
- Have HP
- Can be destroyed 
- Will give Conquest point to opponents once destroyed
- when player summon a creature, tiles around this gate can be targeted as spawning points. 

## 2.2 Secondary Spawning Gate

**Characteristic:** 
- Owned by player
- Have HP
- Can be destroyed 
- Will give Conquest point to opponents once destroyed
- when player summon a creature, tiles around this gate can be targeted as spawning points. 
