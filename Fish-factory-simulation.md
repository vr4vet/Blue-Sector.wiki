FishFactory is a subsystem of blue-sector, which runs a simulation of several tasks at a Salmon processing facility. These tasks

# Project structure
The projects folder structure is as following:

# Unit tests
The project is unit-tested using Unity's own framework. The tests can be ran using unity test runner tool, and we recommend running them to ensure that nothing is broken after changes to the project assets. The tests are simplified by using prefabs, which are loaded into the testfile using the `Resources.load()` method. This loads files such as sounds, and prefabs from the Resources folder, hence you should be careful about moving assets out of the Resources folder. The Test folder uses an assembler file to reference the scripts in the scripts folder. 

The goal of these unit tests is to ensure that core game logic is working as intended, and not broken by changes. Currently we have two test files; one for testing the GameManager script, and one for testing the discardFish logic. It is important to further write tests for core game logic scripts such as: `cutFishGill.cs` and `cutFishBody.cs`.

# Assets
The simulation is comprised of several assets, in multiple categories. These assets, except for scenes are located in the Resources folder for quick access using the `Resources.load()`. Within the resources folder each category of assets has its own folder. The folders are named: Prefabs, Sounds, Materials.

## Scenes
The project is divided into three different scenes, representing different sections of the factory:

* Health security enviroment room, `HSEroom.unity`
* Bleeding station, `BleedingStation.unity`
* Quality Assurance station, `QAstation.unity`

### Bleeding Station
The bleeding station was the first scene to be implemented, and contains one main objective: Bleed fish in a humane way. This task can be deconstructed into subtasks: 

* You should cut the gills of unconcious fish.
* If the fish is alive it should be manually stunned and then cut.
* If the fish is unfit for human consumption, it should be discarded.


## Prefabs

## Sounds
The sound assets are mainly accessed by the AudioManager and the GameManager. The sounds are used to provide audio feedback on user tasks to indicate that an action was performed, or wether an action was the correct/incorrect choice.

Each scene uses the NPC prefab as guides to help the user understand what objectives there is to do, as well as why these steps are important in the factory. Each room has one main task, which can be divided into several subtasks
