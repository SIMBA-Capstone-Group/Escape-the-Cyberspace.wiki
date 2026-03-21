### Example : Sprint 0
*owned by OWNER*

This is what Example documentation looks like! Please order the documentation tidbits in the same order as the puzzle.
```
This is where you would put any code examples, IF YOU HAD ANY!!
```

## Environment
### Lab Tables + General Ambience: Sprint 1

*Owned by April Gauthreaux*

The room and furniture placed was all from multiple different assets. All assets were gathered from unity asset store, search by "low poly ___" and filtered by price "free."

-- will write more on how i decorated room

### 5-Flask Stand: Sprint 3

_Owned by Sadie Ann_

The flask asset comes from Fries and Seagull. The five flasks are set up with sticky notes that have a TextMeshPro and a separate liquid. This is so that the liquid color and sticky note text can be changed. The color of the flask changes to the color of the rubber duckies; this is described better under the CryptexUI.

---
### Filing Cabinet: Sprint 2/3

*Owned by Sadie Ann*

The filing cabinet is an asset from the Fries and Seagull pack, and came with 1 cabinet mesh and 4 drawer meshes. In order to get these drawers to move, collision, rigidbody, and a configurable joint were created per drawer. A collider is also in the back to stop the drawer from going into the wall. The configurable joint was made to only move in the Z-axis for only a certain distance, and have 0 rotation.
Within each drawer, there are 3 snap points with the paper filter. These snap points allow for a hint paper to snap into place and move with the drawer. That way, the cipher hints can be easily stored and retrieved by the player.
In sprint 2, the drawer had a bug where it bounced and jittered rapidly when pulled beyond bounds. However, this was fixed by tweaking the contact distance from 0 to 1. As well as, there was a second drawer added above the original, which is an exact copy of the original drawer. Currently, only the bottom two drawers of the cabinet can be pulled out; the others have no collision and cannot be messed with.


## Objects
### Rubber Ducks + Duck Stand: Sprint 2/3
*Owned by Sadie Ann*

Scattered about the room are 5 rubber ducks, each of varying color. They react to gravity and can be lifted up. They are also a part of the duck filter. Underneath is a text object that will be used later for a puzzle. 
On the lab table near the computer, there are 5 disks. These are snap points for the rubber ducks that turn them at a nearly 90 degree angle so as to show the bottom of the duck. This is for easier access to the text underneath.
In sprint 3, the duck's colors and binaries were set to be randomized by the cryptex UI listener. The color also matches the flasks by the duck stand.

### Cryptex Object: Sprint 1/2
*Owned by Sadie Ann*

The cryptex object was fabricated in Blender (by me) and consists of two main parts: the lid and the body. Originally, the rings were made to be articulated, but the team decided it was best to implement this with a UI. The cryptex also has another point inside of it that isn't local to the object, but is rather a fixed joint. This is to track the cryptex's location.

### Cryptex Reveal: Sprint 2/3/4
*Owned by April Gauthreaux*

The cryptex object will be reveal to users after inserting the correct code on the keypad on the wall. To do this create multiple Empty GameObjects with a box collider without Is Trigger clicked. Put enough of these to cover the roof and put the cryptex on the roof as well. One gameObject will have a script attached to it. The script will allow the cryptex to fall into the room after the correct code was entered. On the keypad asset, under the Keypad script, Events, and On Access Granted, drag the gameObject that has the script to the Object box, then click the function from the script.  
#### Disable Colliders on access
```
using UnityEngine;

public class DisableColliderOnAccess : MonoBehaviour
{
    private Collider col;
    
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Awake()
    {
        col = GetComponent<Collider>();
    }

    public void DisableCollision()
    {
        if (col != null)
            col.enabled = false;
    }
}
```
_Sprint 4: Owned by Sadie Ann_
In sprint 4, the keypad code was changed to be randomized by tweaking the original keypad code. The new code now generates a random n-length combo, sets it as the answer, and generates the atbashed message to put in the computer.

### Cryptex UI: Sprint 2/3/4
*Owned by Sadie Ann*

The cryptex UI is a worldspace-bound UI consisting of 11 buttons and 5 text meshes. For each text mesh, two buttons and one listener object are assigned. On button press, the text is incremented up or down, depending on the location of the button, by using a simple C# script. The last button is on the right side, and also has a listener object connected. On click, the five text meshes will be checked against the object's "CorrectAnswer." If they match, the listener will destroy the cryptex and spawn a key in the cryptex's location. 
In sprint 3, the UI listener was edited to fully initialize the puzzle. Here, all the target meshes (for coloring material) and text meshes are initialized and randomized so as to match the test tubes with the ducks, and the duck binary with the solution letter positioning. For future work, a random 5-letter string may be created instead of a hard-coded key.
In sprint 4, the 5-letter passphrase was also randomized on initialization.

### Lock Cryptex in hand: Sprint 3
*Owned by April Gauthreaux*

In sprint 3, a script was added to show the cryptex UI whenever the cryptex is grabbed and disappear when the cryptex is released. In this script a condition is also added to lock the cryptex in the hand that grabbed it. To release the cryptex the user has to pressed B / Y depending on what controller grabbed the cryptex. There is also an added message to tells the user what button to push to release the cryptex. Currently, when the left controller has the cryptex it is not allowed to grab anything else. However, if the right controller grabs it, it is able to grab more objects with the ray casting. This glitch will have to be fixed in a future sprint. 
The script is added as a component to the main cryptex object, under Ui popup drag Cryptex UI, for Unlock Button Action -> Add Binding -> SecondaryButton [XR Controller], Hand Interactors: Left Interactor -> LeftGrabInteractable, Right Interactor -> RightGrabInteractable, and for Interaction Manager -> XR Interaction Manager. 

### Check Cryptex Input: Sprint 3
*Owned by April Gauthreaux

In sprint 3, a script was added to check the input of th Cryptex UI. If the word inputted was incorrect the UI will flash red twice,show the word incorrect, and then go back the original frame. If the word inputted was correct the UI would flash green, show the word correct, and then the cryptex will disappear being replaced by a key. 

### Computer Wire + Plug: Sprint 2/3

_Sprint 2: Owned by Isabella Breaux_

The desktop computer underneath the desk has one wire and plug extending from it. There is a black outlet to the left of the computer desk for the plug to snap to. The wire functionality and physics were made using the WireBuilder 1.0.1 package by Nico Garcia. The player will grab the plug off of the ground and bring it close to the outlet on the wall. Once the plug intercepts with the outlet's collider, the plug will snap to the wall. Once plugged in, there is a conditional statement to turn on the leftmost computer screen, prompting the user to login with credentials.

_Sprint 3: Owned by Sadie Ann_

The wire was given proper collisions and no longer snakes in main. As well as, the wire properly snaps to the socket, and will "turn the computer on." For any future wire issues, make sure the wire objects minus the socket are on a layer that is not allowed to collide with itself; this is found in Project Settings under Physics > Settings. It was also discovered here that in order for a socket interactor to work, the object in question must be able to collide with the snap point: also something to do with physics settings. 

### Help Papers: Sprint 3/4

_Owned by Sadie Ann_

Paper objects were taken from Fries and Seagull and were sized according to the filing cabinet drawers. Then, they were given a text mesh object, and the parent was set to the HelpPapers filter. In this way, the papers can snap into the filing cabinet drawers that were previously created. There are a total of 6 help papers.
In sprint 4, the papers were changed again, this time to a plane and a cube. Then, a texture was added to each plane. These textures are general overviews and how-tos for each cipher or concept, plus some extra.

### Keyboard UI, VisualKeyboard.cs, LoginManager.cs: Sprint 3

_Sprint 3: Owned by Isabella Breaux_

The "Visual Keyboard" asset (created by Martysh on the Unity Asset Store) provides the UI Keyboard for the Level 1 computer desk. It supports alphabet, alphanumeric characters, numbers, and uppercase characters utilizing Shift or CapsLock functionality. The Keyboard UI and all child objects must be set to the UI layer. The Keyboard’s UI Canvas must include both a Graphic Raycaster and a Tracked Device Graphic Raycaster to properly register keystrokes made with the VR controller’s main trigger and raycasting input.

VisualKeyboard.cs is a script for the visual keyboard asset to manage keystroke inputs and feedback. It has the following input fields:
* Is Shift Hold: Toggles isShiftHold and enables the shiftIndicator UI image for CapsLock.
* Input Text Label: Sends typed characters and backspace commands directly to the assigned textbox.

LoginManager.cs is a script that handles password validation conditional logic for the Login Monitor. It has the following input fields: 
* Password Input Field: The UI input field where the typed characters are stored and checked.
* Atbash Canvas: The hidden canvas GameObject that activates to reveal the Atbash cipher PNG when the password is correct.
* Correct Password: Compares the string in Password Input Field against this string. If there is a perfect match, it unlocks the computer, hides the keyboard, and reveals the Atbash UI on the second monitor.
* Keyboard Listener: Once the puzzle is solved, the user can no longer trigger the virtual keyboard UI via the KeyboardPlacementCheck.cs script.

_Sprint 4: Owned by Sadie Ann_
For sprint 4, the atbash canvas was changed to reflect a plain google doc, and a Text Mesh Pro GUI object was used for the atbashed message. This is so that the message can be dynamically changed, and was done for puzzle randomization.