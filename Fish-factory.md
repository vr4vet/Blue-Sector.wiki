
FishFactory is a subsystem of blue-sector, which runs a simulation of several tasks at a farmed Atlantic salmon processing facility. 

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

## Scriptable Objects
Scriptable Objects to save states in the hierarchy of **Tasks** < **Sub tasks** < **Skills**. 

### Skills

#### *Bleeding Station*

##### `Bad fish disposal`

Throw bad fish in the designated spot. 


##### `Cutting accuracy`

Accuracy of the gill cut.


##### `Slaughter overview`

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

Clean boots by placing boots in sink and scrub with scrubber under the faucet. 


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


# Unit tests
The project is unit-tested using Unity's own framework. The tests can be ran using unity test runner tool, and we recommend running them to ensure that nothing is broken after changes to the project assets. The tests are simplified by using prefabs, which are loaded into the testfile using the `Resources.load()` method. This loads files such as sounds, and prefabs from the Resources folder, hence you should be careful about moving assets out of the Resources folder. The Test folder uses an assembler file to reference the scripts in the scripts folder. 

The goal of these unit tests is to ensure that core game logic is working as intended, and not broken by changes. Currently we have two test files; one for testing the GameManager script, and one for testing the discardFish logic. It is important to further write tests for core game logic scripts such as: `cutFishGill.cs` and `cutFishBody.cs`.

As the project only contains monobehaviour scripts we are currently only using PlayMode testing, which is scenebased testing. Hence, all tests are located in the playMode folder, however extending the testing to editMode in the future should be easy.
