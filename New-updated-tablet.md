## New updated tablet
The new updated tablet prefab is an updated version of the "Updated tablet". this tablet uses a different task list loader and a different panel manager that is better suited for the fiewer screens and the progressbar. These new scripts (UpdatedTabletPanelManager.cs and UpdatedTaskListLoader.cs) can be found on the "Feedback Tablet" object. There is no serialized fields that needs to be changed for them to work.
On the updated tablet pannel manager there is a dropdown that can be used to select between norwegian and english. The default is english. Thsi will only change the static text on the tablet. Tasks will have to be created for the intended language.
![Skjermbilde 2024-08-13 125314](https://github.com/user-attachments/assets/77967c4c-7db8-43ff-bf3a-71c7e86c735d)

On the root object "NewUpdatedTablet" there is a script (Watch manager.cs) here you will need to assign the task holder along with the first subtask that should be presented on the tablet.
![Skjermbilde 2024-08-13 124915](https://github.com/user-attachments/assets/92ac7708-e671-4d9c-9d5c-22676d3c341a)

The tablet contains two main pages; skills and tasks. The skills page shows all avaleable skills in a scene. The tasks page shows the current steps that needs to be taken to complete the current subtask.
![Skjermbilde 2024-08-13 130203](https://github.com/user-attachments/assets/f398d154-01e0-4319-a7b3-702decee710b)
![Skjermbilde 2024-08-13 130117](https://github.com/user-attachments/assets/4c84930a-925f-4a82-b306-08d6164e9300)

There is also two small popup pages (all tasks and all subtasks) that can be accessed from the tasks page. These can be used to get an overview of the tasks and subtasks for each scene and can also be used to switch to a different task or view a different subtask.
![Skjermbilde 2024-08-13 130408](https://github.com/user-attachments/assets/9cbe17e7-cf6a-40cc-a88d-e606f705eed3)
![Skjermbilde 2024-08-13 130515](https://github.com/user-attachments/assets/91e11d29-61ee-4d61-ba4d-9ceb0823e3cb)

The tablet use unity events in order to mark a step as complete or to mark a skill as unlocked. Any object that the player can interact with in order to complete a skill or a step will need a unity event that are invoked once the step is complete or the skill should be unlocked. The unity event needs to look like the following if a step should be completed:
![Skjermbilde 2024-08-13 132116](https://github.com/user-attachments/assets/583d7cb9-aab5-43c1-8bf5-d7c08834bfa6)

If a skill should be invoked the unity event should look like this:
![Skjermbilde 2024-08-13 132341](https://github.com/user-attachments/assets/1a15639e-0e29-48f0-a66a-98f9bccb8549)
