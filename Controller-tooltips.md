The controller tooltips feature makes the player's hands turn into Quest hand controllers when within grabbing distance of a configured object. The buttons that are used to interact with the object are then labelled with the corresponding action. Each hand's vicinity is scanned for such objects several times a second, and the closest object determines which buttons and actions to label. This feature is toggled from [the Main Menu's controller tooltip toggle](https://github.com/vr4vet/Blue-Sector/wiki/Accessibility-settings-page)

<img src="https://github.com/user-attachments/assets/04cf37dd-95be-4abc-b335-3e3bc1fb0743" alt="Tooltip labelling the grab button on the left hand controller" width="600">

### Settings
 - **Always label teleport:** Toggles whether the left hand controller's stick will be labelled as "teleport" when not intersecting with objects. See [Main Menu accessibility page](https://github.com/vr4vet/Blue-Sector/wiki/Accessibility-settings-page).

### How to set up
First place the prefab ControllerToolTipManager into the scene, then drag the scene's Main Menu instance into the Main Menu field:

<img src="https://github.com/user-attachments/assets/45ce3c2b-ff8e-45c4-8a79-46f318d14572" alt="Hierarchy showing ControllerToolTipManager" height="400">
<img src="https://github.com/user-attachments/assets/8ce032c9-0c4f-45d4-bfdd-5cbec9936920" alt="Components of ControllerToolTipManager" height="400">  

To make tooltips appear, add the script ControllerTooltipActivator.cs as a component of the object, and map an action to the desired buttons:
<img src="https://github.com/user-attachments/assets/46dbc6ed-b8a2-4cf4-a9a4-5b1b35b243f5" alt="ControllerTooltipActivator placed on object as component" height="300">

To make an object hide an intersecting hand's tooltips, give it the tag "ControllerTooltipDeactivator":
<img src="https://github.com/user-attachments/assets/6061e9dd-926f-424f-9917-bd79a60e43e3" alt="Object with ControllerTooltipDeactivator" height="300">
