
#Table of contents
- **1 Introduction**
    - 1.1 Purpose and coverage
    - 1.2 Product and environment
    - 1.3 References
- **2 System overview**
    - 2.1 Application domain
    - 2.2 Hardware environment
    - 2.3 Software environment
    - 2.4 Preconditions
- **3 Architecture description**
    - 3.1 Software architecture, modules, and processes
    - 3.2 Database architecture
        - 3.2.1 Drug database
        - 3.2.2 Save file
    - 3.3 Bug and exception procedures
- **4 Component descriptions**
    - 4.1 General components
    - 4.2 NPC components
    - 4.3 Minigame components
    - 4.4 UI components
    - 4.5 Tutorial components
- **5 Outside components and technical solutions**
- **6 Abandoned solutions**
- **7 Follow-up development**

***

## 1. Introduction
### 1.1    Purpose and coverage
This documentation is designed to be public documentation about the project and the product made during Summer 2016. 

Technical documentation is for those who might want to know something about the process and the product itself. It will also tell everything about the primary technologies used during the Turbo Nurse game production.

This document does not explain Unity3D game engine. It covers only scripting side from Unity components. 

### 1.2    Product and environment
The product name was decided to be Turbo Nurse. This product is designed to work as an education game for nursing students and graduates. The product will help these students in their endeavors to learn the basics and the advanced things of healthcare.

The game is designed to work on as a standalone game on Windows and android tablets.

More about the game design in game design document [here.](https://github.com/JAMK-IT/cf-game/wiki/gdd)

### 1.3    References

Game engine [Unity3D](https://unity3d.com/unity).

## 2 System overview

### 2.1    Application domain

Turbo Nurse is a standalone education game made for Need 4 Speed project at JAMK, Jyväskylä's university of applied sciences.   

The source code is found on this GitHub page.   
All files can be found [here.](https://www.dropbox.com/s/gxahkzfpqsqh0ay/TurboNurseFinalAll.zip?dl=0)
The zip files includes media files, built versions for windows 32/64bit and android 4.0+
Media files should be located at "gamefolder"/Assets/media

### 2.2    Hardware environment

PC:   
Windows 7/8/10 32&64bit.  
GPU with OpenGL 3.2 and/or directx9 support.   
External mouse or touchpad mouse.   
Keyboard.   

Tablet:   
Android 4.0 Ice Cream Sandwich or newer.

### 2.3    Software environment

Turbo Nurse is made with a game engine called [Unity3D](https://unity3d.com/).    
Unity games require:    
Operating system: Windows 7 SP1+, 8, 10.   
Software: DirectX9 (shader model 2.0).   


### 2.4    Preconditions

No strict conditions were specified, except the fact that game has to educate the player. 
Unity3D scripting uses C# or UnityScript (modified JavaScript).

## 3 Architecture description

### 3.1 Software architecture, modules, processes and design

The game engine Unity3D has closed source code.
Games with Unity are built with prefabs and instances of those prefabs. The prefabs are built from components like scripts, meshes, materials. The component scripts use JavaScript or C#. In this project, C# was used.
Some data like medicine and profile information are loaded from JSON files.    
Since Unity's entity system is based on components, the script components do not use rich object-orientation. Scripts components in Unity aim to take care of one task. However they can be used on a larger scale, but it is not recommended.
For example, in this project, an artificial intelligence was created for the patients in the game. This AI is not split into more than three components.    

Components are part of instances of prefabs, game objects which can be placed into the game world. Component scripts take use of game objects "tags" or names to find each other to communicate. However, since Unity is a closed source program, the search algorithm for this is unknown.  

### 3.2 Database architecture

The game uses JSON files to store data. There are two files which are loaded at the launch of the game. Player.json and Items.json.

#### 3.2.1 Drug database

Items.json file includes all the medicine information which is used in the game. The file is located in streaming assets folder in the game folder. The files structure is the following:    
    
    {
        "id": 0, 
        "title": "Ibuprofen",
        "desc": "Painkiller",
        "usage": "Fever",
        "defaultDos": 400,
        "dosages": {
            "small": 200,
            "medium": 400,
            "high": 800
        },
        "dosagesPerDay": 0,
        "canSplit": 1
    },    

"ID" is used to identify and fetch the drugs information.    
"Title" is the drug's effective agent.   
"Desc" is a short description of the drug.   
"Usage" is the name of a problem which this medicine can be used on.    
"DefaultDos" is default dosage used in the game.   
"Dosages" are different dosages which can appear in the game.   
"DosagesPerDay" is an indication if there is a default for how many times in a day this medicine should be administrated.    If this is 0, the game will randomize the number from one to four.   
"CanSplit" indicates if the drug is splittable.   

#### 3.2.2 Save file

Player.json is a save file for local profiles. At the current version of the game, only one profile will be saved here. This profile includes saved name, head model, high score and gender of the fictional character. This file is located in applications persistent data path, more information [here.](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).

### 3.3    Bug and exception procedures

The game engine Unity does all exception handling. If an exception is thrown it will not be shown to the player. The game engine skips the components tasks and moves on. This may cause bugs during further testing.
 
## 4 Component descriptions

Descriptions under this are for script components made for the game. Other components used in the game are made with Unity and this document is not going in-depth to make the reader understand Unity.        
The comments and the code itself document these script components better. This document will give only short description what the component is designed to do. 

## 4.1 General components

### 4.1.1 CameraMovement

Handles all camera-related functionality, like switching between different cameras and locking the camera to the certain object.

### 4.1.2 ClockTime + ChangeSprite

Handles all game time-related functionality, like switching time of day and checking that medicine has been administered at the correct time.

### 4.1.3 CombineMeshes

Combines children's meshes to one mesh for a performance boost.

### 4.1.4 Computer + ComputerButtons

Handles the in-game computer behavior, like displaying patient database and daily schedule.

### 4.1.5 CustomizeCharacter

Handles character customization related functionality, like changing gender or head model.

### 4.1.6 DoorOpen + SlidingDoors

Handles opening/closing the doors and animating them when someone is nearby.

### 4.1.7 GameController + DayChangeCanvas

Handles the general game flow, like changing day.

### 4.1.8 Inventory

Handles player's inventory-related functionality, like adding and removing items.

### 4.1.9 ItemData

Contains one single item's data and handles functionality related to clicking the item.

### 4.1.10 ItemDatabase

Contains all the items in the game and loads them from external JSON-file. Also, contains the Item-class.

### 4.1.11 PlayerControl

Handles player controlling related functionality, like walking and targeting.

### 4.1.12 SavedData

Handles saving and loading profile from external JSON-file.

### 4.1.13 SavedVariables

Contains variables that we don't want to lose when reloading the scene.

### 4.1.14 ScoringSystem

Handles player's score related functionality.

### 4.1.15 SkipTimeCanvas

Handles time skipping related functionality.

### 4.1.16 HeadChange + Heads

Handles loading and changing the head models.

### 4.1.17 IiroAnimBehavior + HoitsuAnimation

Handles animations like walking, sleeping and sitting.

## 4.2 NPC components

### 4.2.1 Dialog

Component used by NPCs to recognize close objects.

### 4.2.2 ObjectManager

Handles NPCs booking for objects, such as beds and chairs.

### 4.2.3 NPC

The NPC-component is huge, and it should've been separated into many smaller components. The component handles the AI of the patient NPCs. It is built with state machine design. Additionally, handles medicine administration and initialization for the patient.

### 4.2.4 NPCManager

Handles all the NPCs collective controlling like spawning them.

### 4.2.5 NurseAI

Handles the AI of the nurse NPCs.

### 4.2.6 ObjectInteraction

Handles NPCs interacting with objects.

## 4.3 Minigame components

### 4.3.1 BigMedCont

Handles the slingshot minigame's big medicine container which spawns pills.

### 4.3.2 KasiDesi

Handles hand disinfectant related functionality.

### 4.3.3 MedCabinet + MedCabInventory + MedContainer

Handles loading all medicines from the database, creating medicine containers from them and displaying them in the medicine cabinet.

### 4.3.4 MedCup

Handles functionality of the medicine cups in the slingshot minigame, like adding and removing pills.

### 4.3.5 Minigame1

Handles general minigame related functionality, such as starting/quitting the minigame.

### 4.3.6 MinigameManager

Handles general game flow of the slingshot minigame, like putting new pills to the slingshot when they spawn.

### 4.3.7 Pill

Handles functionality of the pills that are shot with the slingshot, like splitting them by mouse click.

### 4.3.8 ScaleCamera

Handles scaling the minigame camera to different aspect ratios.

### 4.3.9 SlingShot

Handles slingshot related functionality, like pulling, shooting and drawing trajectory line.

### 4.3.10 SplitPill

Handles splitting pills midair and starting/stopping slow motion via trigger.

## 4.4 UI components

### 4.4.1 FallingItem

Handles animations for the falling items in the main menu.

### 4.4.2 FloatTextCanvas + FloatTextNPC

Handles displaying the floating text ingame.

### 4.4.3 MouseOverIgnore

Component used to ignore mouse over test in PlayerControl.

### 4.4.4 PointerAnimation

Animates the pointer via sin wave.

### 4.4.5 Pulse

Animates pulsing effect.

### 4.4.6 TextBoxManager

Displays patient's information and medicine card.

### 4.4.7 Tooltip

Shows panel to display item's information on mouse hover.

### 4.4.8 UIManager

Handles general UI related functionality like displaying the game over screen as well as pausing the game for some reason...

## 4.5 Tutorial components 

### 4.5.1 Mascot

Handles animating the mascot according to its state.

### 4.5.2 Tutorial

Handles the complete flow of the tutorial, created with a state machine.

## 5 Outside components and technical solutions

GoKit is an API for 2D animations. https://github.com/prime31/GoKit

LitJson is JSON read/write API for C#. https://lbv.github.io/litjson/

## 6 Abandoned solutions

Game progression with unlockable rooms.   

## 7 Follow-up development

- More minigames
    - Casting
    - CPR
    - Liquid medicine administration
- Networking for high scores.
- NPC nurses to nurse patients who are not players responsibility
- Doctor walking around changing patients medicine (maybe finding new problems)
- More customization options:
    - Clothes
- Wheel chair patients

