The Core is the main "link" of the library and the thing that makes it all work. When you start it, it will use internally requestAnimFrame to tick itself and update all other submodules.

The Core controls the state machine with the states for your game, loads assets for you, gives you helpers for accessing the local storage and is the main source for update and draw. It also has some helpers inside.

### Entity 

The base of the framework: an entity is just an empty container. It serves a simple purpose: hold children entities inside, help with instance re-usability (see "Pool"), cloning and of course updating and drawing.

Having so much freedom means that you can tackle your update and drawing in several ways: you can do it all manually, or you can let the entities handle it for you. When you add an entity to another entity or to the state, it means that it will be automatically updated and drawn for you. If you need to change the order - you can sort it by yourself in any way you want.

### Pool

An special type of entity, Pools are good for reusing game instances. Just please don't rely too much on them yet, since they are WIP. Kthx!

### State

A basic "game state". Your game states can be whatever you want: screens, stages... a good way to compartmentalize the logic for your game.
