## Environment
### Main Office Space
_Owned by McKinley Humble_

This is the main room of Level 2 and where the player spawns in. It contains 5 computer setups that will each serve a different function in the level. There are additional divider walls and decorations such as bookshelves, air vents, and trinkets to make the room look like a lived-in office space. All additional rooms branch off of this main room. The main layout and skeleton (walls, floor, and roof) assets were taken from iPoly3D - LowPolyy Server Room Props found on the Unity Asset Store. All room prefabs come from Fries and Seagull's Ultimate Interior Furniture Pack (Low Poly) – Household & Kitchen Props pack on the Unity Asset Store. There is an elevator door asset with additional walls on its other side, the asset from the Futuristic Security Door pack by Dantesly. This is where the player will need to enter to finish the level.

### Break Room
_Owned by McKinley Humble_

The break room is directly connected to the main office space through a door. Access is available from the start of the level. It contains items such as counters, refrigerators, and various food items. The water dispenser and water gallon prefabs with their respective textures come from Pandazole's Pandazole - Home interior low poly pack, and the rest of the prefabs come from Fries and Seagull's Ultimate Interior Furniture Pack (Low Poly) – Household & Kitchen Props pack. The walls, floors, and roof are assets from iPoly3D - LowPolyy Server Room Props. All packs come from the Unity Asset Store

### Bathroom

### Server Room
_Owned by April Gauthreaux_

To enter the server room a vestibule was made from the main office space to the server room. Added two sci-fi doors at the ends of the vestibule. This asset was from MASH Virtual - Sci Fi Doors. 


## Functionalities

### RFID Cloner System: Sprint 5
_Owned by Sadie Ann_

The card cloning device, found on SketchFab, is from user Vesty. The RFID tag, also found on SketchFab, is from Stichting Consortium Beroepsonderwijs. The gate access machine is the Sci Fi Access Machine from MASH Virtual, found on the Unity Asset store.
For one of the puzzles, we decided on an RFID cloner. To get this whole system working, 4 different scripts are constantly communicating with each other. To begin, there is an overarching bridge, known as the RFIDListener, that controls communication between the devices. It also sets up the computer database by dynamically creating an entry for each item in the JSON file by cloning a prefab of a textbox and a button on the main computer UI. Each entry comes with a button that should assign that entry as the "selected employee." Also on start, it searches for the network security entry, and sets that as the correct ID. 
Next, the RFIDReader is in charge of writing the chosen employee's ID to the RFID tag object. It has a spherical collider trigger that checks the object entered into it for the RFIDTag parent. If it's present, it will start a "scan sequence," and will cancel the sequence if the parent leaves its collider zone. If the device stays for the whole period, the selected employee's ID from the listener will be written to the parent's RFIDTagStorage. The RFIDTagStorage only has this storage variable in it.
Finally, the GateAccessMachine holds the logic to open the doors to the vestibule. The script is on a cube collider trigger attached to the Gate Access parent. When it detects an RFID tag object parent within its collider, it will grab the tag's stored ID and grab the correct ID from the RFID listener. If the two match, the gate access will send a call to the doors to open. If not, nothing will happen currently.
The doors, when this is received, will first check if they're already open. If not, they will, on update, change their vector position in relation to the speed in which the door is set to open.

### Computer Login System: Sprint 5
_Owned by Sadie Ann_

On the 5 computers in the office area, each desktop can be logged into using the same visual keyboard and login manager as level 1. However, for this to work, the code was slightly updated for both: now, the visual keys on the keyboard must have a parent so it knows if it's target should be updated. As well as, the login manager's powered-on screens have been changed to an optional array, and a new option for a login-specific screen was added to disable the login screen after authentication. 

### Network Schema Puzzle: Sprint 5
_Schema and screen setup owned by Sadie Ann_

The network schema seen in the game was created in Cisco Packet Tracer to reflect a realistic topology while still remaining as simple as possible. This schema was then placed as a computer screen for the network engineer's desktop, and a paper with fillable textboxes for dynamic IP assignments was also created.
In sprint 6, the script for the dynamic IPs was created. This script maintains each area as its own subnet as well. The IP generation for the services (green circle) are also carried over to sticky notes in the server room.

### Rat Trader Puzzle: Sprint 5
_Owned by McKinley Humble_

One puzzle in this level is that you have to find sticky notes around the level to log in to the computers. One sticky note can only be obtained in the server room after it has been unlocked. In the room there is an open air vent with a rat inside. To get the sticky note, you will have to take a slice of cheese from the Break Room and bring it to the rat, and it will give you the sticky note in return.

This is done by first creating an enclosed box area in the server room wall, and then putting the airvent Object from Fries and Seagull's Ultimate Interior Package in a way that looks like its an open vent, and then coloring the walls of the inside of the box darker colors to look shadowed. The rat is an Object from the Origami Animals Pack by Runemark Studio. There is a short, cylinder Object called Cheese Circle that acts as the place to put the cheese object, which is also from the Ultimate Interior Pack, which is uses XR Socket Interactor to snap into place. When the cheese is snapped to the circle the first time, it triggers a script called SocketTeleporter. This is the script that teleports the sticky note to the Rat Note Location (which is right in front of the rat). The sticky note has the password on it with the TextMesh-Pro Object. The sticky note is an Object from the Low Poly Office Set #1 by VBN Productions. Before the sticky note is teleported, it sits on top of the vent ceiling right outside of the wall, unable to be seen by the player. 

### Wire Puzzle: Sprint 6
_Wire setup owned by Isabella Breaux_

_Backend logic owned by Sadie Ann_

To get the wires to communicate, three scripts were created. First, the male socket stores an ID. Then, the female plug stores a matching ID, and, on socket snap, compares the male socket that was snapped in with it's personal ID. If these match, the correct boolean is set to true. It will be set to false on disconnect or non-matching IDs. A third script, wire listener, checks on every plugin if all the female sockets show correct is true. When this happens, it will send a signal to the Admin login computer to swap powered on screens. This is done by either swapping what canvas should be set on if the computer hasn't been logged into, or immediately swapping the canvas if the computer has been logged into.
### Elevator Puzzle: Sprint 6
_Owned by McKinley Humble_

The elevator door also use the RFID scanner puzzle, and requires the Project Manager credentials to open. However, power first needs to be directed to the elevator to allow the Elevator Access Machine to read any fob scans, which comes from the Admin computer. The doors will slide open when the correct credentials are used, using the Doors script that is used for the vestibule doors. In the back half of the elevator, there is a trigger collider that detects when the player enters the back half of the elevator, and triggers the ElevatorZoneTrigger script, which makes the doors close back again. They won't reopen, and the level ends.
 