[The Main Menu's higher contrast toggle](https://github.com/vr4vet/Blue-Sector/wiki/Accessibility-settings-page) invokes an event that all ContrastModifier.cs scripts listen to. The script assumes that the canvas elements follow VR4VET's colour palette.

  
<img src="https://github.com/user-attachments/assets/a09f1a6c-808d-4a1e-bb1f-9523f1537bb7" alt="Default contrast" height="300">
<img src="https://github.com/user-attachments/assets/c08db141-42e7-4516-8535-7e33b3399f57" alt="High contrast" height="300">

### How to setup
Add ContrastModifier.cs as a component of the gameobject containing the canvas. All VR4VET colours (downwards in the hierarchy) are automatically changed when toggling the setting from the Main Menu. Optionally, place objects one wishes to exclude in the "Exclude Objects" list.

<img src="https://github.com/user-attachments/assets/36704e60-d212-4d82-8010-198b8ce9e236" alt="ContrastModifier.cs" width="1200">