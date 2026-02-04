This page will cover the creation and documentation of any foundational functionalities used throughout the game

## Player Character

### XR Grab: Sprint 2

*Owned by Sadie Ann*

The hands of the VR character were made to grab objects when in close proximity. This was done by attaching a sphere collider child to each hand and setting it to trigger. This trigger then invokes the XR Interaction Manager, and does an action based on what button was pressed. For example, when an object with XR Grab interactable is within the sphere collider and the grip is pressed, the object will stick to the sphere, appearing 'picked up.' When the grip is released, this object will disconnect from the collider. If the object has rigidbody affected by gravity, this means the object will experience it once again, and fall to the floor. Currently, the object has a fixed rotation when grabbed, and will always transform to that rotation on collision and button press. That is, an object currently does not retain its current rotation when picked up. 
## Environment

## System

### SceneChanger: Sprint 1/2

_Owned by Isabella Breaux_

The SceneChanger script is written in C#. To use this script, create an object and add it to the scene. Click on the object in the Hierarchy tab, or inside the scene, and look at the Inspector tab. At the very bottom of the Inspector tab, click Add Component. Add the Box Collider and make sure there is a checkmark next to Is Trigger. Add another compenent and add the SceneChanger script. Rename your object to the level that you want the player to teleport to. When the player collides with your object, they will now teleport to the place that the object is named after.