# Life Jacket Physics
This prefab spawns a life jacket with a fully rigged skeleton and physics-based movement, allowing it to react naturally to collisions and external forces. The jacket bends and wiggles against objects, behaving similarly to cloth when grabbed, pushed, or dragged. (Putting it on it's still not working as it uses each bone individually making the model to break)
## Behaviour
The life jacket uses a skeleton consisting of 19 bones. Each bone contains its own non-overlapping box collider, rigidbody, and joint setup. The primary bones are connected using Configurable Joints, while secondary bones use Character Joints to remain properly attached to their parent bones. The prefab can be grabbed and dragged from any point, causing the entire object to move naturally regardless of which part is interacted with.
## Object
The live jacket was used from (https://sketchfab.com/3d-models/life-vest-life-jacket-low-poly-f1e8b0bb85dd4abe866e2c8de7a91e95), being tweaked in Blender to make it look more to the ones from Norway.

<img width="617" height="418" alt="Life Jackets Physics" src="https://github.com/user-attachments/assets/5699981d-8844-4f2e-b1d7-270a83a4fa6f" />
