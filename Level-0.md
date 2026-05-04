### Main Menu
_Sprint 5: April Gauthreaux_

The game opens on a main menu screen that was made on Canva and exported as an image. The buttons (play, levels, and exit) were made on separate pages so when they are exported as images it can be placed on a button object on unity. 

To create the Main Menu UI, right click under the hierarchy go to UI -> Canvas. 

#### Main Menu
<img width="200" height="200" alt="1" src="https://github.com/user-attachments/assets/c08307a8-240f-41d7-8a97-cf719c6c2a8f" />

#### Buttons 

<img width="500" height="100" alt="playbutton" src="https://github.com/user-attachments/assets/9eec3942-4cd1-4244-aedb-4451cf6ccbba" />

_Sprint 6: Sadie Ann_

The level button was given functionality by attaching a group of canvases to a script that would toggle them as active or inactive. To remember what level page the user was on, the script uses an index to iterate over all the level canvases available. Each level screen also has its own leaderboard, and it is populated by using each level's JSON file of scores stored in the local low. The top three from this file are selected and displayed in order of greatest to least.
A help button and UI was also added. It is toggled on and off per button press. This UI was created in Canva and pulled over as a PNG. It displays the controls to the game. 

## Opening Scene
_Owner: April Gauthreaux_

Our opening scene is a demo asset called "Low Poly Wooden House In The Snow" by Poly Ronin. Replaced the cabin in the demo with a cabin we made. The door is propped opened and a trap door to change the scene to the first level (laboratory), is placed somewhere in the cabin. 
A night skybox was added to this scene as well for ambience. 

To add audio to this scene: Either right-click or select GameObject -> Audio -> Audio Source
Once the audio source is added to the hierarchy (rename it), in inspector -> audio source -> audio generator, ambiance_wind_calm_loop was added. Added another component of audio source and added audio of ambiance_firecamp_small_loop. 

There are 4 Cube GameObjects that create walls around the area to act as invisible boundaries to prevent the player from leaving the area. They have a Box Collider so they cannot be walked through, and the Mesh Renderer has been turned off to make them invisible, so outside of the boundaries can be seen to keep the illusion of the scene. 

