# Inventory manager
The inventory manager is a prefab containing a script with the same name and enables the player to transfer game objects between scenes. 
![inv](https://github.com/user-attachments/assets/35104ca5-a6d7-443a-9994-3c3202f77fce)
This prefab will need to be in all scenes where you would want to transfer game objects to and from. The manager will, if enabled, transfer items from the pockets, hands and the popup inventory. If game objects should be transferable by hand between scenes the setting "Parent Hand Model" on the grabbable script may need to be turned off.

There may also be an issue with transferring game objects where the grabbable is not attached to the root game object.
![hm](https://github.com/user-attachments/assets/0bd9e349-e258-4d73-bc25-9ef0e357d5ae)

A unity event like the one shown below will need to be placed on the object/script that changes the scene in order to save the inventory of the player before leaving. An example of this can be found on the door handles in the fish factory scenes.
![event](https://github.com/user-attachments/assets/7f1b71b9-fcbd-44e1-9978-456250121ee6)
