❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗
***
**THIS SHOULD PROBABLY REPLACE THE NPC AI IN THE VR4VET WIKI WHEN APPROPRIATE** [VR4VET wiki](https://github.com/vr4vet/vr4vet/wiki/NPC-AI), however I will have it here as of now since I lack permission to post it there.
***
❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗

NPC AI is a prefab variant of the existing [NPC prefab](https://github.com/vr4vet/vr4vet/wiki/NPC) that adds the ability for a user to converse with set NPCs in the game world. It adheres to look and feel of the existing dialogue box, and since it is a prefab variant it will update along with new features. The prefab variant allows spoken conversations in-between scripted dialogue. Here the user can ask the NPC AI about various questions regarding the environment around them, the tasks at hand and whatever else is tracked by the [ActionManager](https://github.com/vr4vet/Blue-Sector/wiki/ActionManager), or other information in the [RAG](https://github.com/vr4vet/chat-service/wiki/RAG-Service).

The NPC AI prefab variant makes the scripted dialogues dynamic, by allowing the user to converse with the NPC at any point where there is an interruptible element set, and to continue the conversation after they are done asking questions. The **TranscriptionManager GameObject** handles the transcription, either by sending the query to a backend ([Chat-Service](https://github.com/vr4vet/chat-service/wiki)) to be transcribed, or by transcribing it locally. *which is very slow*.

![NPC telling the user to press B to converse](https://github.com/user-attachments/assets/542939d7-ecbf-4975-8791-1df357da2f0c)

In the image above we can see an example of a scripted conversation that allows the user to converse. Pressing the arrow button will continue the scripted conversation. The user can keep talking for as long as they like, and redo the entire scripted conversation after going through all the parts.

![NPC listening to the user](https://github.com/user-attachments/assets/b73a1175-ce02-4542-88ce-007e885feb29)

Upon pressing the 'B' button as instructed (or 'E' on the keyboard if running it in unity editor), a microphone icon will be animated in the top middle of the dialogue box. The NPC AI is scripted to play a thinking animation, however this does not work as of 07.05.2025 as there is some work to be done with the animation handling.

![NPC replying to the user](https://github.com/user-attachments/assets/f419dcc0-416f-441a-a58e-c707c2c5e5b2)

After receiving a response from [Chat-Service](https://github.com/vr4vet/chat-service/wiki) based on what the user said, the response will be shown in the dialogue box and spoken via Wit, as the rest of the NPCs use. Here the NPC AI has been given context about their specific role, in addition to the [Chat-Service](https://github.com/vr4vet/chat-service/wiki) Base-Prompt and other relevant information about their environment.

![Transcript of user speech](https://github.com/user-attachments/assets/cd481628-fb0c-42f4-b78a-2e0371816268)

While awaiting the response, the dialogue box will show a loading animation, and the user can see a transcript of what they said as subtitles via the `SubtitlesUI GameObject` after receiving it back from the [Chat-Service](https://github.com/vr4vet/chat-service/wiki) backend.

# How to import NPC AI to other projects
To be updated..
<!--
1. Download the NPC AI.unitypackage and Whisper .zip files from [releases](https://github.com/vr4vet/vr4vet/releases/tag/npcai-v1.0).
2. In Unity, go to Assets -> Import Package -> Custom Package, then select the .unitypackage file you downloaded.
3. Unzip the Whisper folder you downloaded.
4. In Unity, go to Window -> Package Manager -> + -> Add package from disk, then select the .json file within the Whisper folder.
5. As the NPC uses OpenAI, it is neccesary to include an OpenAI key in the project. To do this, create a new .env file at root level. Then write "OPENAI_API_KEY = your key" without the quotation marks and hit save. It will look something like pictured below.
![ENV](https://github.com/user-attachments/assets/07b3a8a8-c163-4560-8c54-0b92d946cff7) 
6. That's it. In the event of any errors, the "How to setup NPC AI from scratch" section prove helpful.
-->

## Importing to Blue Sector
~~As changes have been made to assets the NPCs rely on within both the VR4VET and Blue Sector repositories, importing to Blue Sector requires careful consideration. At the time of writing this, a PR has been created from the _npcai-unitypackage_ branch. "Tasks" under Assets/VR4VET/Components/Tasks has been toggled when importing the .unitypackage file to this branch, but otherwise things have been left as-is. The PR should showcase which assets have been changed. We reccommend someone with experience working on Blue Sector reviews these changes and only imports the neccesary assets when importing the package.~~

The revised NPC AI has been built to adhere to the newest development build as of [Commit da51e4e](https://github.com/vr4vet/Blue-Sector/tree/da51e4e1bd490d838524782a907476100859a13a). However, it might be that some of the newest features implemented have broke other parts of the codebase, as such it is recommend take a look at the [Known problems](#known-problems) section to get an idea of what needs extra consideration.

# How to add NPC AI features to your scene
_Assumes you are on a non-deprecated branch or in [the branch](https://github.com/vr4vet/Blue-Sector/tree/NPC-Prefab-Improvements) ._
1. In the scene you want to add an NPC AI prefab to, add the ![SubtitleUI Prefab](https://github.com/user-attachments/assets/3d334554-2657-489f-b2d4-4ffe69128bda) prefab located in `Assets/VR4VET/Components/NPC/Prefabs`
2.  In the same scene, add the ![Transcription Manager Prefab](https://github.com/user-attachments/assets/1d3b9d1b-a76f-4229-ba4c-9de2dcd4f61a) prefab located in the same folder. 
	![Transcribe Component](https://github.com/user-attachments/assets/11f49c38-b4a7-49e5-9114-1b12e240e5c6)
	- Drag the `Panel` and `Subtitle` GameObjects from the `SubtitleUI Prefab` into their respective slots in the `Transcribe.cs` component located on the `TranscriptionManager Prefab`
	- Uncheck the "Use Server Transcription" Boolean if you wish to use local transcription.
	![Server Transcription Manager Component](https://github.com/user-attachments/assets/5e762a27-0505-418e-904b-311c526124a8)
	- You should change the "Transcription API Url" settings, depending on what the IP-Address to the [Chat-Service](https://github.com/vr4vet/chat-service/wiki) transcription endpoint. This IP also has to be reflected in the `AIRequest.cs` file, which has to be set manually. Due to time constraints and uncertainty around server hosting, this was the best approach at the time.
3. You now have the required Prefabs in the scene in order to make NPC AIs work. All that is needed now is to change the `NPCScriptable` object for the NPC you wish to have AI features. For this example I will make Larry in the Laboratory into an NPC AI. ![NPCSpawner Component](https://github.com/user-attachments/assets/da8b862d-e3fc-4398-987d-4d8d59aa0699)
	- Navigate to the ![NPCSpawnerGameObject](https://github.com/user-attachments/assets/bdeee793-97be-40bf-8907-3dcba109fb34) prefab in your scene and click on the `NPC Spawner` Component. Here you can add a Global Context Prompt for the NPC AIs in the scene. Which is behavior you want to apply to just the NPCs in this scene. 
	![NpcScriptableObject](https://github.com/user-attachments/assets/0b48be8e-4913-4bb4-b240-071461b5fbed)
	- Replace the `Npc Prefab` with the `NEW NPC AI` prefab.
	- Choose if you want the chatlog with this NPC to be written into the global chat memory, making scripted and unscripted dialogue be a part of the "global memory" of NPC AIs
	- Check `Is NPC AI` to enable this NPC as a NPC AI, turning it into an NPC you can communicate with
	- Add whatever Context Prompt this single NPC should have; In this example I gave the NPC its name and what the specific tasks it has in the Laboratory.
	- Leave the Max Response Tokens be, as it is unused.
4. The NPC AI will respond in the same Voice Preset Id you have set on the ScriptableObject
5. Now you have an NPC AI in your scene. To see how to set which parts of the dialogue the player can talk to the NPC AI, look to the [Control when users can talk](#control-when-users-can-talk) section of the wiki.

## Control when users can talk
The "Interruptable" toggle on dialogue tree elements (in the editor) will enable or disable the ability for users to speak to the NPC AI on each item. This will display "Press B to talk" in the dialogue box, and show an animated microphone icon while the user is holding 'B' in VR or 'E' on desktop.

![Interruptable elements](https://github.com/user-attachments/assets/b663e288-c7dd-4256-8317-b447515867ff)

## How to change the transcription weights
Whisper offers a wide variety of model weights for transcription. The "tiny" model is the largest one that can be committed directly to GitHub. Using larger models is entirely possible, but will require keeping these files on your local drive (or alternatively splitting the binary files). We have tested a multitude of the available weights, and do not recommend using larger weights than "base". In other words, the "tiny" and "base" perform well, but larger models may take a long time to produce transcripts. 

You can download other model weights from https://huggingface.co/ggerganov/whisper.cpp/tree/main. Simply place the binary file at Assets/StreamingAssets/Whisper, and change "Model Path" accordingly on the TranscriptionManager's Whisper Manager component in the editor.

![Whisper path](https://github.com/user-attachments/assets/46aaa19d-ed1d-4552-aacc-919fb583cb9c)

## How to add more languages
OpenAI's Whisper offers a wide variety of languages, depending on which model you choose. Adding a new language is as simple as including one more language code in the _Transcribe_ class' _languages_ array, given that the chosen Whisper model supports it. The Server based transcription sends the language option along with the sound file, which can be used to further optimize transcription times by choosing the right model, however in our testing it is accurate most of the time. Please note that Wit.ai might not support the same additional languages as Whisper model can. In the image below, Danish has been added as an additional language option.

![Skjermbilde 2024-11-16 192230](https://github.com/user-attachments/assets/fb66b400-c25e-4dfc-abec-d40c96880607)

<!--
## How to add more "No internet connection" audio files
Currently when the user loses internet connection and attempts to converse with the NPC AIs, the audio "You do not have internet connection" will be played in the currently used language. Only one voice preset is used for this - which might not be the same as the one currently used by the NPC. To ensure all presets are covered, a total of 92 audio files will need to be downloaded and put in the Resources folder. Naturally, we felt this was excessive, but the possibility is still there. Some logic within the _AIRequest_ class will also need to be updated to allow this.
-->

# Known problems
* ~~Clicking the microphone button will briefly stutter the game. This is a know input issue in Unity 2019, and is patched in later versions. If the microphone is active constantly (say if the user happens to be on a video call while playing the game), the game will not stutter.~~ Seems as though this is not an issue anymore if you choose to do server transcription, there is a small, but fairly unnoticeable stutter when the microphone is first used.
* ~~If the microphone button is not held down sufficiently long enough, Whisper will not be able to produce a transcript. The NPC AI will let the user know it did not understand them in this case. We recommend informing users to hold down the microphone button for at least a second before speaking. Alternatively, the "Please check your microphone" response could be replaced by "Please ensure you are holding down the microphone button for a few seconds".~~ As with the problem before, it is not an issue here, however the user can send requests at a very fast phase. It is recommended that a check or a timeout function is implemented in order to mitigate spam.
* Whisper's "tiny" and "base" weights work well with English and German, but they are not great at interpreting Norwegian or Dutch. The accuracy can be improved by using larger weights, but this will come at the cost of processing time.
- Some specialized scripts rely on the dialogue box and some strings, this might cause a problem if a string that is checked for is included in a LLM response.
- The NPC AI can hallucinate and mistakenly refer to the player as the NPCs name. This can be fixed by having a more robust system in [**ActionManager**](ActionManager) to send context of the request given from that NPC, and to do some prompt engineering for the base-prompt in [Chat-Service](https://github.com/vr4vet/chat-service/wiki)
- After interrupting the NPCs scripted dialogue the only option is to restart the whole dialogue tree, which can disrupt dialogue that depends on task progression and vice versa.

# Coding conventions
The [vr4vet coding conventions](https://github.com/vr4vet/vr4vet/wiki/Coding-Conventions) have mostly been followed~~, with the exception of variable names. Variable names in this package generally use camelCase, but references to the package's AI classes (i. e. AIConversationController.cs) are PascalCase and prepended with an underscore.~~ The names for variables which the old version used has mostly been refabricated to adhere to the coding conventions.