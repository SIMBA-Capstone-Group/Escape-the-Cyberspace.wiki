This page will cover the creation and documentation of any foundational functionalities used throughout the game

## Player Character

### XR Grab: Sprint 2

*Owned by Sadie Ann*

The hands of the VR character were made to grab objects when in close proximity. This was done by attaching a sphere collider child to each hand and setting it to trigger. This trigger then invokes the XR Interaction Manager, and does an action based on what button was pressed. For example, when an object with XR Grab interactable is within the sphere collider and the grip is pressed, the object will stick to the sphere, appearing 'picked up.' When the grip is released, this object will disconnect from the collider. If the object has rigidbody affected by gravity, this means the object will experience it once again, and fall to the floor. Currently, the object has a fixed rotation when grabbed, and will always transform to that rotation on collision and button press. That is, an object currently does not retain its current rotation when picked up. 

### XR Ray Interactor: Sprint 2

_Owned by McKinley Humble_

The player's hands have raycast lines that will point further away from the player as if it were an extension of their pointer finger. It allows the player to have more range to pick up or manipulate objects. By pointing at an object that can be picked up, the player can press the trigger and the item will quickly move toward their hand without having to directly touch it with the hands of the VR character. It can do the same with fixed objects as well, however those will not be dragged into the player's hand; it will only move with the ray line as the player manipulates it. This is done by adding Ray Interactor components to each hand object, and setting the actions to the correct controller buttons. The setting that allows objects to fly into the hand when grab at a distance is Force Grab. Fixed objects will have a masking layer that allows them to be manipulated directly with the hand objects and the end of the ray line, but not be allowed to be Force Grabbed into the player's hands.
## Environment

## System

### SceneChanger: Sprint 1/2

_Owned by Isabella Breaux_

The SceneChanger script is written in C#. To use this script, create an object and add it to the scene. Click on the object in the Hierarchy tab, or inside the scene, and look at the Inspector tab. At the very bottom of the Inspector tab, click Add Component. Add the Box Collider and make sure there is a checkmark next to Is Trigger. Add another compenent and add the SceneChanger script. Rename your object to the level that you want the player to teleport to. When the player collides with your object, they will now teleport to the place that the object is named after.