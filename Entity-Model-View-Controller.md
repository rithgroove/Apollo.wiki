# Overview 

The Model-View-Controller (MVC) design pattern is a popular architecture for building applications that separates the application into three distinct components: the model, the view, and the controller. In this context, the model refers to the data and logic of the game, the view refers to the user interface and graphical elements of the game, and the controller refers to the intermediary between the model and the view, handling user input and updating the game state accordingly. 


## Entity

_Main article : [[Link|Entity]]_

One thing that people often forgot in MVC is Entity. Entity is a representation of the in game objects. Tile, Units, Skills, Buff, Debuff are all Entities. All of this entities will be contained inside a model.

## Model

The model component would be responsible for managing the game state and logic. This would include managing the game map, units, skills, buffs and debuffs, as well as game rules and logic. The model would also be responsible for updating the game state in response to agent's inputs. For research purposes models must have a step function.

## Controller

The controller component would be responsible for handling user input and updating the game state accordingly. This would include interpreting user input and translating it into commands that the model can understand. The controller would also handle updates from the model and use them to update the view and the game state.

## View 

The view component would be responsible for displaying the game graphics and user interface to the player. This would include rendering the game map, units, and UI elements such as menus, buttons, and information panels. The view would also be responsible for displaying any visual feedback such as animations, effects, or messages.

By separating the game into these three components, the MVC pattern allows for a more organized and modular code structure, making the game **HOPEFULLY** easier to develop, test, and maintain. Since it's allows for greater flexibility and extensibility, as each component can be modified or replaced without affecting the others.