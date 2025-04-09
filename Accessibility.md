The VR4VET Blue Sector application has multiple accessibility features created with the intention of making the application accessible for more people. These settings are stored when set by the player, and are loaded when the application starts. It is not necessary to set the desired configuration every time.

<img src="https://github.com/user-attachments/assets/1b7b3d09-97fb-4f22-b8c5-d4251ad4515b" alt="The pause menu's accessibility page" width="600">

# Controller tooltips
<img src="https://github.com/user-attachments/assets/04cf37dd-95be-4abc-b335-3e3bc1fb0743" alt="Tooltip labelling the grab button on the left hand controller" width="600">

The controller tooltips feature makes the player's hands turn into Quest hand controllers when within grabbing distance of a configured object. The buttons that are used to interact with the object are then labelled with the corresponding action. Each hand's vicinity is scanned for such objects several times a second, and the closest object determines which buttons and actions to label.

### Settings
 - **Always label teleport:** Toggles whether the left hand controller's stick will be labelled as "teleport" when not intersecting with objects.

### How to set up
First place the prefab ControllerToolTipManager into the scene, then drag the scene's Main Menu instance into the Main Menu field:

<img src="https://github.com/user-attachments/assets/45ce3c2b-ff8e-45c4-8a79-46f318d14572" alt="Hierarchy showing ControllerToolTipManager" height="400">
<img src="https://github.com/user-attachments/assets/8ce032c9-0c4f-45d4-bfdd-5cbec9936920" alt="Components of ControllerToolTipManager" height="400">  

To make tooltips appear, add the script ControllerTooltipActivator.cs as a component of the object, and map an action to the desired buttons:
<img src="https://github.com/user-attachments/assets/46dbc6ed-b8a2-4cf4-a9a4-5b1b35b243f5" alt="ControllerTooltipActivator placed on object as component" height="300">

To make an object hide an intersecting hand's tooltips, give it the tag "ControllerTooltipDeactivator":
<img src="https://github.com/user-attachments/assets/6061e9dd-926f-424f-9917-bd79a60e43e3" alt="Object with ControllerTooltipDeactivator" height="300">


# Higher contrast
The higher contrast toggle invokes an event that all ContrastModifier.cs scripts listen to. The script assumes that the canvas elements follow VR4VET's colour palette.
<img src="https://github.com/user-attachments/assets/a09f1a6c-808d-4a1e-bb1f-9523f1537bb7" alt="Default contrast" height="300">
<img src="https://github.com/user-attachments/assets/c08db141-42e7-4516-8535-7e33b3399f57" alt="High contrast" height="300">

### How to setup
Add ContrastModifier.cs as a component of the gameobject containing the canvas. All VR4VET colours (downwards in the hierarchy) are automatically changed when toggling the setting from the Main Menu. Optionally, place objects one wishes to exclude in the "Exclude Objects" list.

<img src="https://github.com/user-attachments/assets/36704e60-d212-4d82-8010-198b8ce9e236" alt="ContrastModifier.cs" width="1200">


# Larger text size
The larger text size toggle invokes an event that all MenuLargerTextModeApplier.cs scripts listen to.
<img src="https://github.com/user-attachments/assets/6c9a5309-8674-4f5b-9aaf-ca17742053ef" alt="Default text size" width="900">
<img src="https://github.com/user-attachments/assets/f5ca19a8-3595-4544-a7d1-0b133b9a3061" alt="Larger text size" width="900">

### How to setup
Add MenuLargerTextModeApplier.cs as a component of the object, preferably of the topmost object, and either place text components in the "Larger Text Components Settings" list, or UI objects in the "Larger Unity UI Objects Settings". Set attributes as desired. Position and scale are set relative to the original values, e.g., a Scale value of 1.2 results in the object's scale being set to [original scale] * 1.2, and a position of (-1, 2, 3) in the position being ([original x] + (-1), [original y] + 2, [original z] + 3).

<img src="https://github.com/user-attachments/assets/0118256c-1e80-44b1-a69a-7abf7cea3705" alt="MenuLargerTextModeApplier.cs as component" width="900">

