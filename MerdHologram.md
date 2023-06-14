# MerdHologram 
This is a hologram that shows the position of the selected fish cage camera in real time. 

### Usage
1. Place the MerdHologram prefab in the scene.
2. Place said MerdHologram game object in **MerdCameraHost's "Hologram" field**.

If set up properly, the hologram's camera will move and rotate like the selected FishSystem GameObject's camera, providing an easy way to see what is happening and recover if the player is lost.

### Variables
There are two variables for adjusting the hologram camera's positioning. This is useful when it is not centered properly in proportion to the cameras in the fish cages: 
- **OffsetZ:** Adjusts the hologram camera's Z-position.  
- **OffsetY:** Adjusts the hologram camera's Y-position.