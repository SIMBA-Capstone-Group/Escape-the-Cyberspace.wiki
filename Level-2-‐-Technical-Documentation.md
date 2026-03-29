## Environment
### Main Office Space
_Owned by McKinley Humble_

This is the main room of Level 2 and where the player spawns in. It contains 5 computer setups that will each serve a different function in the level. There are additional divider walls and decorations such as bookshelves, air vents, and trinkets to make the room look like a lived-in office space. All additional rooms branch off of this main room. The main layout and skeleton (walls, floor, and roof) assets was taken from iPoly3D - LowPolyy Server Room Props found on the Unity Asset Store. All room prefabs come from Fries and Seagull's Ultimate Interior Furniture Pack (Low Poly) – Household & Kitchen Props pack on the Unity Asset Store. 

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

For one of the puzzles, we decided on an RFID cloner. To get this whole system working, 4 different scripts are constantly communicating with each other. To begin, there is an overarching bridge, known as the RFIDListener, that controls communication between the devices. It also sets up the computer database by dynamically creating an entry for each item in the JSON file by cloning a prefab of a textbox and a button on the main computer UI. Each entry comes with a button that should assign that entry as the "selected employee." Also on start, it searches for the network security entry, and sets that as the correct ID. 
Next, the RFIDReader is in charge of writing the chosen employee's ID to the RFID tag object. It has a spherical collider trigger that checks the object entered into it for the RFIDTag parent. If it's present, it will start a "scan sequence," and will cancel the sequence if the parent leaves its collider zone. If the device stays for the whole period, the selected employee's ID from the listener will be written to the parent's RFIDTagStorage. The RFIDTagStorage only has this storage variable in it.
Finally, the GateAccessMachine holds the logic to open the doors to the vestibule. The script is on a cube collider trigger attached to the Gate Access parent. When it detects an RFID tag object parent within its collider, it will grab the tag's stored ID and grab the correct ID from the RFID listener. If the two match, the gate access will send a call to the doors to open. If not, nothing will happen currently.
The doors, when this is received, will first check if they're already open. If not, they will, on update, change their vector position in relation to the speed in which the door is set to open.
 