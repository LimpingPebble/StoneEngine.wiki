# Log
Dependencies:
- Boost

Manage logs system.
Used by other modules

# Scene
Dependencies:
- Log
- glm
- assimp

Structuration of a 3d scene.

Definition of most resource objects.
- Texture
- Material
- Mesh

Implementation of the node hierarchy tree system with a parent-children relationship.
Each nodes have their relative transforms, references to resources objects, some metadatas and other informations used by other modules.

# Widgets
Dependencies:
- Log
- Scene

Manage creation and usage of 2d user interface widgets.
Has functions to recieve events about mouse and keyboards but expect another module to fetch them.

# Graphic (Vulkan)
Dependencies:
- Log
- Scene
- vulkan
- Widgets

Manage usage of vulkan objects.
Can render a given scene in a given framebuffer parsing object that have buffer generated.
Create metadata to scene objects that are parsed but not generated.

# Window (Glfw)
Dependencies:
- Log
- Graphic
- glfw

Management of windows creation/destruction and application environment.
Handle keyboard/mouse IO.
Gives framebuffer and a scene to the Graphic module to render it.

# Physic
Dependencies:
- Log
- Scene

Update physic elements from a scene and handle collisions.

# Sound
Dependencies:
- Log
- Scene
- Undefined yet

Manage the loading of sound effects and music in a scene.
Can play or stop sounds.
play sound in 3d and calculate sound location according to the camera or hearing point.
