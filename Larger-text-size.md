This feature can adjust text and/or UI elements' position, scale, width and height. It is toggled in [the Main Menu's larger text size toggle](https://github.com/vr4vet/Blue-Sector/wiki/Accessibility-settings-page) 
<img src="https://github.com/user-attachments/assets/6c9a5309-8674-4f5b-9aaf-ca17742053ef" alt="Default text size" width="900">
<img src="https://github.com/user-attachments/assets/f5ca19a8-3595-4544-a7d1-0b133b9a3061" alt="Larger text size" width="900">

### How to setup
Add MenuLargerTextModeApplier.cs as a component of the object, preferably of the topmost object, and either place text components in the "Larger Text Components Settings" list, or UI objects in the "Larger Unity UI Objects Settings". Set attributes as desired. Position and scale are set relative to the original values, e.g., a Scale value of 1.2 results in the object's scale being set to [original scale] * 1.2, and a position of (-1, 2, 3) in the position being ([original x] + (-1), [original y] + 2, [original z] + 3).

<img src="https://github.com/user-attachments/assets/0118256c-1e80-44b1-a69a-7abf7cea3705" alt="MenuLargerTextModeApplier.cs as component" width="900">