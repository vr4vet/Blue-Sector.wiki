FishFactory is a subsystem of blue-sector, which runs a simulation of several tasks at a Salmon processing facility. These tasks

## Project structure
The projects folder structure is as following:

## Unit tests
The project is unit-tested using Unity's own framework. The tests can be ran using unity test runner tool, and we recommend running them to ensure that nothing is broken after changes to the project assets. The tests are simplified by using our prefabs, and are loaded into the testfile using the `Resources.load()` which loads files such as sounds, and prefabs from the Resources folder - one should be careful about moving assets out of the Resources folder.

## Scenes
The project is divided into three different scenes, representing different sections of the factory
* Health security enviroment room, `HSEroom.unity`
* Bleeding station, `BleedingStation.unity`
* Quality Assurance station, `QAstation.unity`

Each scene uses the NPC prefab as guides to help the user understand what objectives there is to do, as well as why these steps are important in the factory. Each room has one main task, which can be divided into several subtasks
