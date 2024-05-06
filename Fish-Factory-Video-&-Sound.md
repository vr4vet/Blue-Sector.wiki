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