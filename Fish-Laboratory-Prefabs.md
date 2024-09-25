Some of the prefabs in this scene is collected from VR4VET core, such as the tablet, NPC, XR rig, etc. Many prefabs are custom, but are purely aesthetic. This section will only focus on prefabs specific to the scene with functionality relevant for the tasks.

## `LaboratoryFish`
This is the fish which is involved in the condition factor and (upcoming) dissection tasks. It uses the same model and rigging as those in the Welfare and Factory scenarios.

## `MicroscopeComplete`
This is the microscope which the player uses to analyse the plankton sample. A microscope slide must be placed onto its snap zone in order for it to display an image. It has a touchscreen interface (the MicroscopeMonitor prefab), which also responds to the player's laser pointers, which can pan and magnify the plankton sample, and adjust the panning speed.

## `MicroscopeSlide`
This is a standard microscope slide, which either contains one or several images. To explain very briefly: If it contains one image, the microscope will simply magnify this image - if it contains multiple images, the microscope will swap image when magnifying.

## `MicroscopeSlideWithGrid`
This is the kind of microscope slide which is typically used to count plankton. It displays a grid where each cell is a different image. The microscope treats this like a MicroscopeSlide with one image; it magnifies the entire grid without changing anything. 

## `MicroscopeGrid`
This is the grid that a MicroscopeSlideWithGrid contains. Each cell is a MicroscopeSlideCell, which allows for fetching the total amount of plankton in the sample.

## `MicroscopeSlideCell`
This is a cell of the grid in the MicroscopeGrid prefab. It has attributes for its amount of plankton.

## `MicroscopeMonitor`
This is the canvas that functions as the microscope's monitor. It scales and offsets its source image/grid as the player interacts with its buttons.

## `MicroscopeOverlay`
This is the screen space overlay that is triggered triggers when the player attempts to see into MicroscopeComplete's eye pieces.It detects if the player's head intersects with itself and "activates" its canvas elements by setting the correct culling masks on the player's camera.

## `counter_handheld`
This is the handheld counter that is used to count plankton in the sample. It has two buttons. The one on its side is operated by pressing the index finger button on the controller while holding it. The one on its top is operated by pushing it down physically with the other hand.

## `basket_plastic`
This is the basket that is placed on top of the scale prior to measuring the fish's weight.

## `scale`
This is the scale that is used for weighing the fish.

## `ruler`
This is the ruler that is used for measuring the fish's length.