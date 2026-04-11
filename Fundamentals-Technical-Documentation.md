This page will cover the creation and documentation of any foundational functionalities used throughout the game

## Player Character

### XR Grab: Sprint 2

*Owned by Sadie Ann*

The hands of the VR character were made to grab objects when in close proximity. This was done by attaching a sphere collider child to each hand and setting it to trigger. This trigger then invokes the XR Interaction Manager, and does an action based on what button was pressed. For example, when an object with XR Grab interactable is within the sphere collider and the grip is pressed, the object will stick to the sphere, appearing 'picked up.' When the grip is released, this object will disconnect from the collider. If the object has rigidbody affected by gravity, this means the object will experience it once again, and fall to the floor. Currently, the object has a fixed rotation when grabbed, and will always transform to that rotation on collision and button press. That is, an object currently does not retain its current rotation when picked up. 

### XR Ray Interactor: Sprint 2

_Owned by McKinley Humble_

The player's hands have raycast lines that will point further away from the player as if it were an extension of their pointer finger. It allows the player to have more range to pick up or manipulate objects. By pointing at an object that can be picked up, the player can press the trigger and the item will quickly move toward their hand without having to directly touch it with the hands of the VR character. It can do the same with fixed objects as well, however those will not be dragged into the player's hand; it will only move with the ray line as the player manipulates it. This is done by adding Ray Interactor components to each hand object, and setting the actions to the correct controller buttons. The setting that allows objects to fly into the hand when grab at a distance is Force Grab. Fixed objects will have a masking layer that allows them to be manipulated directly with the hand objects and the end of the ray line, but not be allowed to be Force Grabbed into the player's hands.

### Hand Posing: Sprint 3

_Owned by McKinley Humble_

When the player uses the grip button (the bumper button on the front of the handle of the controller) to grab something, the hands will now change their pose to a closed fist, showing a better visual indication of something being grabbed, but also enhancing the visual experience of the game. The process for this is unique to the hand asset we used from mikeNspired's XRI Starter Kit (https://github.com/mikeNspired/XRI-Starter-Kit). This creator made a custom Hand Poser that works separate from the given components that Unity's XR Interaction Toolkit uses. When using mikeNspired's LeftHand_Robot and RightHand_Robot prefabs, they automatically come with two scripts that we need: Hand Animator and XR Controller Buttons. We additionally need to add the Hand Poser script component. 

The given poses are from mikeNspired's premade pose scripts. The Default and Animation Poses are set to Pose_Relax and Pose_Fist, respectively. These can be made the default poses for the Hand Poser script by pressing Set Default Pose and Set Animation Pose. Additionally, Has Animation Pose in the Hand Poser must be checkmarked. In the XR Controller Buttons script, On Gripped Pressed () has two added actions: HandAnimator.StartAnimationPosing and HandAnimator.SetAnimationValue. They both are set to their respective Hand_Robot prefab and set to Runtime Only, but the latter has the value of 1. The On Grip Released () only has the action HandAnimator.ReturnToDefaultPosing, which is also set to its respective Hand_Robot prefab and set to Runtime Only. It returns the hands back to what their default pose is.

In order to be able to change the poses from the preset poses permanently, you must set these settings to one hand, and then go to the top of the Inspector window for the Hand_Robot prefab you are using. Then you click Overrides, and then click Apply All. This will make the changes not only permanent but mirror it all to the other hand automatically.
## Environment

## System

### SceneChanger: Sprint 1/2

_Owned by Isabella Breaux_

The SceneChanger script is written in C#. To use this script, create an object and add it to the scene. Click on the object in the Hierarchy tab, or inside the scene, and look at the Inspector tab. At the very bottom of the Inspector tab, click Add Component. Add the Box Collider and make sure there is a checkmark next to Is Trigger. Add another compenent and add the SceneChanger script. Rename your object to the level that you want the player to teleport to. When the player collides with your object, they will now teleport to the place that the object is named after.

### Points Tracker: Sprint 5

_Owned by Sadie Ann_

The PointsSystem script keeps a metric of the "goodness" of a user's time in the level. It starts off at a certain value, and diminishes this value by 1% every few ticks. As well as, any incorrect answers to a puzzle can invoke the isIncorrect() function to remove 2% of the total points. When the final flag of the level is reached, the stopScoring() function can be invoked to stop the diminishing or removal of points, and write these points to a JSON file, so as to keep a list of previous scores. 

### AutoDoor: Sprint 5

_Owned by Isabella Breaux_

The AutoDoor system is an event-driven physics trigger that automatically opens a door when the VR Player walks up to it. It works using an invisible TriggerZone with a collider that specifically listens for an object carrying a physical body and the "Player" tag, in this case, our VR character. Once it verifies the player has stepped inside, the script activates a time-based rotation to turn an invisible HingePivot object. Because the door model is set up as a child of this pivot, it swings open naturally along the hinge line. To set it up, create a HingePivot object at the door's edge to act as the parent for your door mesh, then attach the AutoDoor script to a TriggerZone and link that pivot in the Inspector. Make sure that the VR Player has the "Player" tag, a collider, and a Rigidbody set to "Is Kinematic" so the invisible trigger zone can detect the Player's presence.