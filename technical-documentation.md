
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
- **4 Module, class and process descriptions**
- **5 Outside components and technical solutions**
- **6 Abandoned solutions**
- **7 Follow-up development**

***

## 1. Introduction
### 1.1    Purpose and coverage
This documentation is designed to be public documentation about the project and the product made during Summer 2016. 

Technical documentation is for those who might want to know something about the process and the product itself. It will also tell everything about the primary technologies used during the Turbo Nurse game production.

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
Media files can be found here.
Media files should be placed into assets folder. As in /assets/media.

### 2.2    Hardware environment

PC:   
Windows 7/8/10 32&64bit.  
GPU with OpenGL 3.2 support.   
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

Components are part of instances of prefabs, game objects which can be placed into the game world. Component scripts take use of game objects "tags" or names to find each other to communicate. However since Unity is a closed source program, the search algorithm for this is unknown.  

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
"DosagesPerDay" is an indication if there is a default for how many times in a day this medicine should be administrated. If this is 0, the game will randomize the number from one to four.
"CanSplit" indicates if the drug is splittable.

#### 3.2.2 Save file

Player.json is a save file for local profiles. At the current version of the game, only one profile will be saved here. This profile includes saved name, head model, high score and gender of the fictional character. This file is located in applications persistent data path, more information [here.](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).

### 3.3    Bug and exception procedures

The game engine Unity does all exception handling. If an exception is thrown it will not be shown to the player. The game engine skips the components tasks and moves on. This may cause bugs during further testing.
 
## 4 Module/class/process descriptions

### 4.1 Overview

Descriptions under this are for script components made for the game. Other components used in game are made with Unity and this document is not going in-depth to make the reader understand Unity.     
The comments and the code itself document these components better. This document will give only short description what the component is designed to do.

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

