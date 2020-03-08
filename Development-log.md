### 08 March 2020
* video of walkthrough of the project -- **[link](https://drive.google.com/file/d/1G5YpDDT6UFFHzv0pkmZcaP1kpZ9v_Fgy/view)** -- (Unity Editor version)
* updated script for orbit player so that the position of the player from first scene is used 
* cleaned Unity project (removed unused assets and GameObjects from the scenes)
* tested in VR
* made room room darker (post processing)
* Built final version 🎉

### 06 March 2020
* wrote script for ending game when grip button is pressed 
* interaction tutorial at the beginning of the experience 
* audio for Sphere interaction + functionality 
* added text for the end of experience

* **to do:**
  * test in Vive headset 
  * test the build 

* **things to change for the build:**
  * change player position for fallback objects 
  * Application.Quit has to be used for the build in GameEnd script and GripInput script
  * test script for grip button input 
  * disable player in the second scene

<img src= "https://github.com/zainab-tariq/Orientation_Project/blob/master/img/spheretut.PNG" width="300" height="300">

<img src= "https://github.com/zainab-tariq/Orientation_Project/blob/master/img/spherertut1.PNG" width="300" height="300">

### 05 March 2020
* finished audio for the second animation
* fixed audio for the second animation
* wrote script for playing the beginning audio for the second room 
* wrote script for fading out background audio when the first animation starts

* **to do:**
  * audio for spheres
  * end game at any moment 
  * make room darker 
 
### 04 March 2020
* Added tutorial 
* improved interaction script so that animation starts a few second after the interaction + bug fix
* **to do:** 
  * exit game when grip button is pressed
  * Application.Quit has to be used for the build
  * fade into scene could be nice 
  * audio at the start of the second scene
  * audio

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/Tutorial.PNG)

### 03 March 2020
* implemented logic how the game should end 
* improved ontouchInteraction script so that the user can only interact with the spheres once
* **problem:** 
  * how to get the number of interactions
  * couldn't use update method to compare the interaction with the intractable number to see if all sphere have been touched because it calls the function every frame 
  * first try was to increment a variable value whenever an interaction has been true but intractable script is loaded for each script 
  * tried using event delegate which didn't work 
  * Application.Quit doesn't work for unity editor.
  * fade to black didn't work
* **solution**
  * for incrementing the value of a variable if interaction was done a new public variable with a getter and setter on another script worked and event delegate was used in the setter to execute code whenever variable value changes 
  * for quitting the application (UnityEditor.isPlaying = false) worked
  * for the screen to fade to black to work VR_fade script had to be used for NoSteamVRFallbackObjects
* **to do:** 
  * add audio component for the floating spheres 
  * tutorial
  * room should be darker
  * wait a few second before starting the second animation
  * Application.Quit has to be used for the build

### 02 March 2020
* sphere orbit around the player 
* audio is specialized in the first scene
* sphere interaction (They disappear on touch)
* tested in VR
* changed scale and sphere orbit properties
* bug fixes 
* added audio for second animation
* **problem:** 
  * some sphere can't translate and keep vibrating at the same spot 
  * Same player prefab has to be used for all scenes because of DoNotDestroy in Steam VR_Behaviour script under player> SteamVRObjects > [SteamVR]
* **to do:** 
  * add audio component for the floating spheres 
  * tutorial
  * script for ending of the experience 
  * room should be darker
  * wait a few second before starting the second animation

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/secondAnimStart.PNG)

### 01 March 2020
* updated script for orbiting the sphere around the player. The spheres translate towards the player and starts orbiting around 
* added light animation for the hallway
* updated second animation 
* started working on the second audio sample 

### 29 February 2020
* added smoke using particle system
* wrote script for playing sound for the pulse 
* finished first draft of the second animation

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/smoke.PNG)

### 28 February 2020
* started doing the next animation 
* tried changing the orbit script for sphere to translate toward the player before orbiting 
* **problem:** Sphere translates away from the user 

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/progress-28.02.2020.PNG)

### 27 February 2020
* optimised script for interaction with spheres (option to choose if the interaction should happen on hover or on button press)
* changed highlight color for intractable objects to white so that it's consistent 
* updated script for the spheres to orbit around player (The distance from the player and the y position can be set manually for each sphere)

* **to do**: translate the spheres near the player before orbiting 
 
### 26 February 2020
* wrote script for interaction with door 
* wrote script for changing from the first scene to the next
* build fade-in to the new scene 
* colliders added to the first scene 
* updated storyline
* updated timeline

### 25 February 2020
* finished modeling and texturing the hallway
* assets from unity store and other sources were used and changed 
* **to do** for the next day: 
   - update storyline
   - update timeline
   - add colliders to everything
   - add background sound
   - interaction with the door, i.e load next scene upon touching door and pressing the trigger 

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/progress_25.02.2020.PNG)

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/hallway_spotlight.PNG)

### 24 February 2020
* PostProcessing antialiasing fixed
* first room (hallway) assembled

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/hallway%2024.02.2020.png)

### 23 February 2020
* first animation with audio done [link](https://drive.google.com/file/d/19e5lDh6st-4vtpOgM7Spw3ZoIkyEpdlW/view?usp=drive_web)
* tested in VR
* changed scale 
* changed scale of lights at the side 
* side lights change color after the first animation is done 
* teleportation color changed (script)
* Problem: The lineRendere looked glitchy in VR
* solution: Turned on anti aliasing to the highest value 

![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/progress%2024.02.2020.png)

### 19 - 21 February 2020
* finished 1min of Animation with audio 
* interaction script modified to play the right track 
* lighting 

### 17 February 2020
* solved problem with interaction script. instead of disabling the mesh renderer a coroutine is added and gameObject is disabled after the audio is played 
* first animation is played when the player interacts with the sphere 

### 15 February 2020
* tried changing color by script
* Problem: If single material is used for multiple game objects the color changes for all of them
* solution: create separate materials for all of the gameObjects (Sphere and Lasers)

### 12 February 2020
* add more laser and Spheres
* Script for spheres to orbit around the player 
* Script for sphere interaction

### 03 February 2020
* add more animations for laser and spheres
* add color animations 

### 17 January 2020
* installed and tested Unity Steam audio asset for spatial sound

**task breakdown**
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/taskBreakdown1.png)
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/taskBreakdown2.png)

### 13 January 2020
* wrote rough storyline of the whole experience 

**Storyline**

The experience starts with the user being in a long hallway with lights on the walls leading toward the back of the hallway. At the end of the hallway the user finds an entry or a doorway which leads to a huge room that looks like a warehouse. There are some transparent spheres floating high in the middle of the room. After sometime there comes a sound with a lot of bass and some red lasers appear that shine on the spheres and the sphere start to shine red too. The sound changes and the laser and spheres start to move making different patterns. The color of the lasers and spheres change from time to time and also the sound changes. After a few of these pattern the lasers disappear but the sphere still stay shinning and start to float around the space and come toward the user. Upon touching the sphere, they make a sound and disappear. 

After a few moments of silence another sounds start to appear and with it certain box like illuminations appear in the room. These get illuminated one after another and pulse like sound can be heard. These illuminations appear to move from the front of the room to the back. The sound also appear to be moving from the front to the back, creating a spacial feeling. The user is then led toward the back of the room. where there is another entry and the user finds herself/himself in a smaller room with light objects like shinning ropes and sphere and upon touching them different sound come out of them and they disappear after you touch them. When all of these objects disappear the room gets dark and the experience ends. 

### 9 January 2020
* modelled and textured another room 

**Date: 09.01.2019**
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/09.01.2020.png)

### 5 January 2020
* Completed two more animations

**Date: 07.01.2019**
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/07.01.2020.png)

### 3 January 2020
* Completed one animation of the spheres

**Problem still to solve**
* Volumetric light in VR

### 22 December 2019
* Applied textures to the room

**Date: 20.12.2019**  
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/20.12.2019.png)

### 20 - 21 December 2019
* Used line renderer to create laser 
* Used asset [laser machine](https://assetstore.unity.com/packages/tools/particles-effects/laser-machine-138230)
* Set up the scene with the glowing light spheres
* Animation of the spheres 

### 19 December 2019
* Test the project in Vive Headset 
* Adapt the size according to scale in VR
* Set Github Desktop 

**Problem** 
* Volumetric light can only be seen through one lens of the headset

### Volumetric Light
**Date: 17.12.2019**  
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/VolumetricLight_V1.png)
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/Lasers_V1.png)

### 17 December 2019
* Aura Volumetric light was deleted because it didn't work with Steam VR player 
* Created 2 types of laser one with Volumetric light asset and the other one with Steam plugin example prefab
* Updated room 3D asset

**Problem** 
* Project still couldn't be uploaded on Github 

### 14 December 2019
* Tried using different Volumetric light asset which also didn't work

**Problem** 
* Volumetric lights don't work in LWRP 
* Some Volumetric lights still weren't shown right
 
**Solution** 
* Load Volumetric Light scripts in the camera

**to do:**
* Aura volumetric lights not shown right 
* Possible solution: Steam player prefab Camera setup wrong? 

### 13 December 2019
* Tried uploading the project to git hub
 
**Problem** 
* Files too large hence the project couldn’t be uploaded

**Solution** 
* Tried using Git LFS (Large File Storage) which also didn’t work

### 12 December 2019
* Auro Volumetric Light asset installed 

**Problem** 
* All Shaders were shown pink
 
**Solution**  
* changed all shaders to LWRP 
* Volumetric Lights still didn't show 

### 10 December 2019: 
* Tried making another laser material that glows and is static 

**Problem** 
* There was no hollow around the light and neither shadows casted by the light

**Solution**
* One possible solution would be to use volumetric light 

### 4 December 2019: 

* Fixed the speed of the time for the grid shader by using multiplier node since boolean only has an input in Shader Graph

### Grid Shader
**Date: 26.11.2019**  
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/Room%20with%20gridshader.png)
### Grid Shader Shader Graph Nodes 
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/Gridshader%20nodes%20.png)

### 26 November 2019: 
* Created Grid shader for the Room in Shader Graph 
* The UV translate in X and Y Axis by using time node 

**Problem** 
* The animations/ translation of UV is an infinite loop

**Solution** 
* Possible solution would be to change the speed by setting the time to 0 instead of 1 

### Laser Shader 
**Date: 20.11.2019**
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/Laser_Shadergraph.png)
### Laser Shader Shader Graph Nodes 
![](https://github.com/zainab-tariq/Orientation_Project/blob/master/img/LaserShader%20nodes.png)

### 20 November 2019: 
* Created shader for Laser in using Unity Shader graph

**Problem** 

* Shaders were shown pink 

**Solution** 

* Shader Graph only works with either LWRP (Lightweight Render Pipeline) or HDRP (High Definition Render Pipeline) of Unity 
* For VR LWRP is better!

### 14 November 2019:
* Set up Unity project
* Steam VR Plug-in installed 

### 12 November 2019: 
* Defined worst and best case 