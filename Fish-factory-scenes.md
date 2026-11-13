The project is divided into three different scenes, representing different sections of the factory:

* Health Security and Enviroment room, `HSEroom.unity`
* Bleeding station, `BleedingStation.unity`
* Quality Assurance station, `QAstation.unity`

Each scene uses the NPC prefab as guides to help the user understand what objectives there is to do, as well as why these steps are important in the factory. Each room has one main objective, which can be divided into several subtasks.

# Bleeding
The bleeding station was the first scene to be implemented, and contains one main objective: Bleed fish in a humane way. Bleeding the fish is heavily reliant on the knife prefab. The main objective can be deconstructed into the following instructions: 
* You should cut the gills of unconscious fish.
* If the fish is alive it should be manually stunned and then cut.
* Fish unfit for human consumption should be discarded.

# Quality Assurance
The quality assurance station (hereby referred to as QA-Station), differs from the other scenes, as it is both larger, and has two separate working stations: quality sorting and gutting control. The main objective is to asses the quality of the fish. 

## Quality Sorting Station
At the quality sorting station the user will operate a button based machine that electronically assigns a tag to the fish - indicating its quality. The fish models has a quality level assigned at the spawner, and will differ in texture and size. The machine itself is a core prefab for this task. The task can be deconstructed into the following instructions:
* The user should click a button at the machine, corresponding to the level of quality that the fish has.
* The user should then slide the fish into a slot in the machine
* Fish unfit for human consumption should be discarded.

## Gutting Control Station
At the gutting control station the user will manually control fish after gutting. The user should be checking both sides of the fish for wounds and checking whether the fish is gutted or not. The station comprises of a platform equipped with a lever that toggles a barrier which guides the fish to a secondary conveyor belt at demand. The objective can be deconstructed into the following instructions:
* Correctly gutted fish shall follow the conveyor to the left
* Non-gutted fish should be guided by the lever-controlled barrier to another conveyor for manual gutting.
* Fish with cut wounds should be discarded.

# Health, Security and Environment
The HSE station is transferred to this project from the previous iteration of the FishFactory project, with some improvements related to usability. The objective of this station is to demonstrate the necessary HSE measures that a factory worker needs to take, prior to entering the factory. These measures are as following:
* Sanitizing hands.
* Equipping hearing protection.
* Equipping a steel glove on the non-dominant hand and a silicone glove on the dominant hand.
* Washing boots then equipping them.

## Hose
The hose has been added to this scene. It is located in Sink_Functions and is named Hose. Inside the empty Hose GameObject, you can find all the components required for it to function.

It uses the _Obi Rope 7.2_ library, which is **not available** in the public repository.

A custom script has also been written to define the maximum distance the hose can stretch before it is released from the player's hands. To adjust this distance, locate the Hose Distance Release component on the HoseGrab GameObject.




At the moment this scene is the ideal starting point for the simulation.

