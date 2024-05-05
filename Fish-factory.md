
FishFactory is a subsystem of blue-sector, which runs a simulation of several tasks at a farmed Atlantic salmon processing facility. 

# Project Structure
The project structure is untidy at the moment, but it will be improved before cessation of the bachelor project spring 2024. Currently the folder structure is as following:
```
FishFactory
 ┣ Animations
 ┣ Materials
 ┣ Old project
 ┣ Prefabs
 ┣ Resources
 ┃ ┣ Materials
 ┃ ┃ ┣ Fish
 ┃ ┃ ┣ HSE
 ┃ ┃ ┣ Materials
 ┃ ┃ ┣ Old project material
 ┃ ┃ ┣ Physics
 ┃ ┃ ┣ Posters
 ┃ ┃ ┃ ┣ Materials
 ┃ ┃ ┣ RenderPipeline
 ┃ ┃ ┣ Rubber
 ┃ ┃ ┣ Shaders
 ┃ ┃ ┣ Task2
 ┃ ┣ Prefabs
 ┃ ┃ ┣ ChippedKnife
 ┃ ┃ ┣ Fish
 ┃ ┃ ┣ Knife
 ┃ ┃ ┣ NPC
 ┃ ┃ ┃ ┣ BleedingStation
 ┃ ┃ ┃ ┣ HSE
 ┃ ┃ ┃ ┣ QAStation
 ┃ ┃ ┃ ┃ ┣ Workers
 ┃ ┃ ┣ Old project
 ┃ ┃ ┃ ┣ CommonAssets
 ┃ ┃ ┃ ┃ ┣ Blender
 ┃ ┃ ┃ ┣ Factory
 ┃ ┃ ┃ ┃ ┣ Blender
 ┃ ┃ ┃ ┣ FactoryModels
 ┃ ┃ ┃ ┣ HSE
 ┃ ┃ ┃ ┣ Models
 ┃ ┃ ┃ ┣ Task1
 ┃ ┃ ┃ ┣ Task3
 ┃ ┃ ┣ RoomStructures
 ┣ Scenes
 ┣ ScriptableObjects
 ┃ ┣ Skills
 ┃ ┃ ┣ BleedingStation
 ┃ ┃ ┣ HSERoom
 ┃ ┣ SubTasks
 ┃ ┃ ┣ BleedingStation
 ┃ ┃ ┣ HSERoom
 ┃ ┣ Tasks
 ┃ ┃ ┣ BleedingStation
 ┃ ┃ ┣ HSERoom
 ┣ Scripts
 ┃ ┣ Common
 ┃ ┣ HSERoom
 ┃ ┣ SceneLogic
 ┣ Tests
 ┃ ┣ PlayMode
 ┣ Textures
 ┃ ┣ MetalStairs
 ┣ Videos
```

# Assets
The simulation is comprised of several assets, in multiple categories. These assets, except for scenes, are located in the Resources folder for quick access using the `Resources.load()`. Within the resources folder each category of assets has its own folder. The folders are named: *Prefabs*, *Sounds*, *Materials*.

## Scenes
The project is divided into three different scenes, representing different sections of the factory:

* Health Security and Enviroment room, `HSEroom.unity`
* Bleeding station, `BleedingStation.unity`
* Quality Assurance station, `QAstation.unity`

Each scene uses the NPC prefab as guides to help the user understand what objectives there is to do, as well as why these steps are important in the factory. Each room has one main objective, which can be divided into several subtasks.

### Bleeding
The bleeding station was the first scene to be implemented, and contains one main objective: Bleed fish in a humane way. Bleeding the fish is heavily reliant on the knife prefab. The main objective can be deconstructed into the following instructions: 
* You should cut the gills of unconscious fish.
* If the fish is alive it should be manually stunned and then cut.
* Fish unfit for human consumption should be discarded.

### Quality Assurance
The quality assurance station (hereby referred to as QA-Station), differs from the other scenes, as it is both larger, and has two separate working stations: quality sorting and gutting control. The main objective is to asses the quality of the fish. 

#### Quality Sorting Station
At the quality sorting station the user will operate a button based machine that electronically assigns a tag to the fish - indicating its quality. The fish models has a quality level assigned at the spawner, and will differ in texture and size. The machine itself is a core prefab for this task. The task can be deconstructed into the following instructions:
* The user should click a button at the machine, corresponding to the level of quality that the fish has.
* The user should then slide the fish into a slot in the machine
* Fish unfit for human consumption should be discarded.

#### Gutting Control Station
At the gutting control station the user will manually control fish after gutting. The user should be checking both sides of the fish for wounds and checking whether the fish is gutted or not. The station comprises of a platform equipped with a lever that toggles a barrier which guides the fish to a secondary conveyor belt at demand. The objective can be deconstructed into the following instructions:
* Correctly gutted fish shall follow the conveyor to the left
* Non-gutted fish should be guided by the lever-controlled barrier to another conveyor for manual gutting.
* Fish with cut wounds should be discarded.

### Health, Security and Environment
The HSE station is transferred to this project from the previous iteration of the FishFactory project, with some improvements related to usability. The objective of this station is to demonstrate the necessary HSE measures that a factory worker needs to take, prior to entering the factory. These measures are as following:
* Sanitizing hands.
* Equipping hearing protection.
* Equipping a steel glove on the non-dominant hand and a silicone glove on the dominant hand.
* Washing boots then equipping them.

At the moment this scene is the ideal starting point for the simulation.

## Prefabs

Most of the prefabs for this project, is collected from VR4VET core, such as the tablet, NPC, XR rig, etc. This section will only focus on prefabs specific to the project.  For more details about each prefab, see the documentation in code.

### `FishFactorySalmon`
This is the main fish prefab is the core of the application, and is involved in almost every task. You can manipulate the size, texture and animations to resemble different levels of quality, damage and consciousness. The process of generating a fish with different properties are simplified by another prefab called the `FishFactorySpawner`. 

### `FishFactoryBadFish`
This prefab resembles a salmon that is unfit for human consumption, and should be discarded. It uses a completely different fish model than the new `FishFactorySalmon`, which is the result of a 3D scan of a real salmon with salmon louse. The ratio between BadFish and Salmon is controlled by `FishFactorySpawner`. 

### `FishFactorySpawner`
`FishFactorySpawner` Is an adaptable fish spawner, that spawns salmon of varying quality and quantity based on given variables.

### `GameManager`
The `GameManager` prefab is an empty GameObject with a `GameManager` script component. To initialize the monobehaviour script it needs to be attached to a GameObject in scene, which is the purpose of the prefab. There exists one `GameManager` object in each scene.

## Scripts
All of the project scripts are monobehaviour, including our GameManager.

### `GameManager`
The GameManager keeps track of the player's progress and the state of the simulation throughout the Fish Factory.
Some important things to note:
- The GameManager is a Singleton, meaning that only one instance of the GameManager can exist at any given time.
- The GameManager is also a MonoBehaviour, meaning that it should be attached to a GameObject in the Unity Editor. This exists as the prefab `GameManager`.
- The GameManager should be present in every scene, and should not be destroyed when loading a new scene to ensure persistence of the player's progress.
- The GameManager is connected to the `AudioManager` prefab to play sound effects. The AudioManager prefab should therefore also be present in every scene.
- The GameManager will dynamically find the AudioManager object in the scene, as well as the game objects for the player's hands, to ensure that the player's gloves are set correctly.

### `FactoryFishSpawner`
The FactoryFishSpawner is used to spawn the fish prefab in varying sizes and with varying textures.
Some important things to note:
- The FactoryFishSpawner is made to use the `FishFactorySalmon` prefab.
- The FactoryFishSpawner contains a number of serialized fields that allows for the tweaking of spawning parameters in the Unity Editor.
- If the "alive fish percent" is set to 100% only alive fish will spawn regardless of what the "bad fish percent" is set to.
- Alive fish will move around, per the `AliveFish` method in `FactoryFishState` script.
- The "stunned fish percent" is set as 100% - ("bad fish percent" + "alive fish percent"), if the two latter are more than 100% no stunned fish will spawn.
- "Toggle fish tier" should be toggled on in the QA station, but only for the spawners spawning fish for the sorting machine. The "tier 1", "tier 2" and "tier 3" percentages works the same way as the "alive", "bad" and "stunned" percentages.
- The changing of fish tiers change the texture of the original FishFactorySalmon prefab, while the bad fish uses a different prefab (`FishFactoryBadFish`).
- "Toggle fish gutting chance" should only be toggled for the spawners spawning fish for the gutting station. The "successful gutting", "incomplete gutting" and "bad gutting" percentages works the same way as the "alive", "bad" and "stunned" percentages.
- Big variations in size does not work well with the FishFactorySalmon prefab, as the armature objects do not resize properly.

### `FactoryFishState`
The `FactoryFishState` is used to make and assign states to the fish as well as containing methods to change the states when needed and a function to move fish that are alive. Some improtant things to note:

- The script is attached to the `FishFactorySalmon` and the `FishFactoryBadFish` as a component.
- The function `CutFishGills` is used in the bleeding station to check if the user has cut the fish gills on a fish with the correct state and will give feedback and change the state accordingly. 
- The function `CutFishBody` is used to change the state of the fish to `"BadCut"` if the user miss the gill hitbox.
- The function `AliveFish` use a coroutine to move the fish that has the `"Alive"` state. This is done by applying a global transform force

### `FishSortingButton`
The `FishSortingButton` script is used on the buttons on the sorting machine prefab in order to change the active tier the fish gets put into. Some improtant things to note:

- The public variable `"currentFishTier"` is used in order to ensure only one instance of the active fish tier exists in the scene.
- The list `"sortedFish"` is used by the script `FishSortingTrigger` to allow a fish to be sorted only once.
- The tiers are saved as an enum `"FishTier"`, and there are three different tiers.
- The three functions `setTier1`, `setTier2` and `setTier3` each set the `"currentFishTier"` to its corresponding tier.

### `FishSortingTrigger`
The `FishSortingTrigger` script is used with the sorting machine prefab to check if the fish has been sorted correctly, and to open the correct door to let the fish slide down onto the conveyor. Some improtant things to note:

- The script check the list `"sortedFish"` from `FishSortingButton` to make sure the fish  has not yet been sorted. 
- The swich case and `OpenDoor` function are used in order to open the correct door corresponding to the slot the fish is placed in.
- There are eight swich cases as there are two sorting machines in the QA scene. This is in order to open the correct door in the correct sorting machine. 

### `GutFish`

### `GuttingFishSorting`

### `BarrierFishHandeling`

### `BarrierScript`

### `CutFishBody`
The script `CutFishBody` call the method `"cutEvent"` if the knife collides with the trigger box the script is a component of. This will be registered as a wrong cut.

### `CutFishGill`
The script `CutFishGill` call the method `"cutEvent"` if the knife collides with the trigger box the script is a component of. This will be registered as a correct cut.

### `StunFish`
The script `StunFish` is used on the `StunMachine` prefab to stun fish that are alive. Some improtant things to note:

- The `StunFish` script is attached to the trigger box on the `StunMachine` prefab.
- The script will compare the state of the fish and play a either a correct or incorrect sound

### `DiscardBadFish`
The `DiscardBadFish` script is used to allow the player to discard fish that has gone bad or are dead. Some improtant things to note:

- The `DiscardBadFish` script is placed as a component on an invisible trigger box inside the discard tub model. 
- The variable `"destroyFishTreshold"` alows the discard box to acumulate a set number of fish instead of deleting them instanty. This treshold can be adjusted in the editor.

### `KnifeState`
The `KnifeState` script determines if the knife should chip and changes the blade model to a chiped blade. Some improtant things to note:

- The `"durabilityCount"` is set to 5 as default but can be changed in the editor or can be assigned a random value.

## Videos
The project utilizes the 360-video prefab from VR4VET core, to display real-life footage of the scenes within the factory. We currently have two videos; one for the bleeding station and another video showcasing the quality assurance process.

## Sounds
The sound assets are mainly accessed by the AudioManager and the GameManager. The sounds are used to provide audio feedback on user tasks to indicate that an action was performed, or wether an action was the correct/incorrect choice.

#### `correct`
The `correct` sound plays whenever the player performs an action in the correct manner. 
#### `incorrect`
The `incorrect`sound plays whenever the player performs an action in an incorrect manner.
#### `door`
The `door` sound plays whenever the player interacts with a door. 

#### `taskComplete`
The `taskComplete` sound was intended to play after all tasks in a scene was complete. This feature is not implemented in the current iteration, but the file is kept in the folder. 

#### `click2` 
The `click2` sound plays when a fish is spawned and "gutted" in the gutting machine. This sound is located in the 'Assets/BNG Framework/Sounds' folder. 

## Animations

#### `aliveFish`
The `aliveFish` animation makes fish spawned with vaitable *current state* = "Alive" move and wiggle. 

## Materials

* Ulike materialer brukes på ulike deler

## Scriptable Objects
Scriptable Objects to save states in the hierarchy of **Tasks** < **Sub tasks** < **Skills**. 

### Skills
#### *Bleeding Station*
##### `Bad fish disposal`
Throw bad fish in the designated spot. 
##### `Cutting accuracy`
Accuracy of the gill cut.
##### `Slaughter overwiev`
How well the user has bled all the fish, stunned alive fish, stunned alive fish and disposed bad fish. 
#### *HSE Room*
##### `Health, safety and environment`
How well the user has prepared before entering the fish processing facility.

### SubTasks
#### *Bleeding Station*
##### `Bleed the fish`
Grab the knife and cut a wound at the gills of the stunned fish.
##### `Stun alive fish`
Alive fish should be stunned before bleeding. 
##### `Throw bad fish`
Throw fish not suitable for consumption in designated tub. 

#### *HSE Room*
##### `Clean shoes`
Clean boots by placing boots in sink and scrub with scrubber under the focet. 
##### `Get earprotection and shoes`
Get the earprotectors and shoes next to the hand cleaning machine. 
##### `Wash hands`
Wash hand by putting both hands in the automated washing machine. 

### Tasks
#### *Bleeding Station*
##### `Slaughter of the fish`
Stun alive fish, bleed stunned fish and throw bad fish in tub.
#### *HSE Room*
##### `Get ready`
Get earprotection and shoes, wash hands and clean shoes

## Textures


# Unit tests
The project is unit-tested using Unity's own framework. The tests can be ran using unity test runner tool, and we recommend running them to ensure that nothing is broken after changes to the project assets. The tests are simplified by using prefabs, which are loaded into the testfile using the `Resources.load()` method. This loads files such as sounds, and prefabs from the Resources folder, hence you should be careful about moving assets out of the Resources folder. The Test folder uses an assembler file to reference the scripts in the scripts folder. 

The goal of these unit tests is to ensure that core game logic is working as intended, and not broken by changes. Currently we have two test files; one for testing the GameManager script, and one for testing the discardFish logic. It is important to further write tests for core game logic scripts such as: `cutFishGill.cs` and `cutFishBody.cs`.

As the project only contains monobehaviour scripts we are currently only using PlayMode testing, which is scenebased testing. Hence, all tests are located in the playMode folder, however extending the testing to editMode in the future should be easy.
