# Overview
This is an example game that I've built in Unity that encompasses many of my preferred methods for solving problems. I will be documenting these problems in a way that I can use this as a guideline/example for implementing them in other games.

***

# Script Structure:
_Data, logic, and configuration are managed in separate scripts._ This results in very modular scripting logic. Modularity helps avoid a spiderweb of connections between components and game objects. A downside to this decoupling is the loss of linear logic. In other words, it is more cumbersome to ensure scripts run in a specific order. In most cases, however, it is an indicator of poor design to have significant amounts of linear logic. This is not a strict pattern, and some cross-contamination of categories will occur. However, I find it most helpful to try adhere to this pattern during development.

Scripts are organized into 3 categories to meet the above rule:  [**Data**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Data), [**Controllers**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Controllers), and [**Templates**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Templates)

## Data Scripts:
[**Data**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Data) holds, saves, and structures game data. All critical information about the current state of the game can be found in these scripts. These are considered the "source of truth" about the current state of the game.

## Controller Scripts:
[**Controllers**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Controllers) manage game logic. A controller can read from Data scripts and control physics and interactions in game. Modifying data should only happen through exposed public methods on the Data scripts themselves.

## Template Scripts:
[**Templates**](https://github.com/ErikOverflow/YardDefender/tree/master/YardDefender/Assets/Scripts/Templates) contain configuration logic or scriptable objects. Scripts for generating Enemy, Item, or Level assets can be found here.


***

# Patterns with examples

- [Saving Game Data using SQLite4Unity3d](https://github.com/ErikOverflow/YardDefender/wiki/Saving-Game-Data-to-SQLite)

- Managing an inventory
- Leveling/stats
- Separating audio channels
- Writing platform-specific code
- Handling touch input
- Singletons
- Screen capturing
- Scriptable objects for mobs/items
- Player movement via Unity's input system
- Time-based coroutines
- Modifying script execution order
- Object pooling
- Pausing
- A* movement
- Dynamic UI
- Abstract classes
- Generic methods