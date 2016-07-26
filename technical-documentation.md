
#Table of contents
- **1 Introduction**
    - 1.1 Purpose and coverage
    - 1.2 Product and environment
    - 1.3 References
    - 1.4 Overview 
- **2 System overview**
    - 2.1 Application domain
    - 2.2 Hardware environment
    - 2.3 Software environment
    - 2.4 Preconditions
- **3 Architecture description**
    - 3.1 Software architecture, modules, and processes
    - 3.2 Database architecture
        - 3.2.1 Application database
        - 3.2.2 Drug database
    - 3.3 Bug and exception procedures
- **4 Module, class and process descriptions**
- **5 Outside components and technical solutions**
- **6 Abandoned solutions**
- **7 Follow-up development**
- **8 Anything else worth of notice**

***

## 1. Introduction
### 1.1	Purpose and coverage
This documentation is designed to be public documentation about the project and the product made during Summer 2016. 

Technical documentation is for those who might want to know something about the process and the product itself. It will also tell everything about the primary technologies used during the Turbo Nurse game production.

### 1.2	Product and environment
The product name was decided to be Turbo Nurse. This product is designed to work as an education game for nursing students and graduates. The product will help these students in their endeavours to learn the basics and the advanced things of healthcare.

The game is designed to work on as a standalone game on Windows and android tablets.

### 1.3	References

Game engine [Unity3D](https://unity3d.com/unity).

## 2 System overview

### 2.1	Application domain

Turbo Nurse is a standalone education game made for Need 4 Speed project at JAMK, Jyväskylä's university of applied sciences. 
Add site for download. 

### 2.2	Hardware environment

PC:   
Windows 7/8/10 32&64bit.  
GPU with OpenGL 3.2 support.   
External mouse or touchpad mouse.   
Keyboard.   

Tablet:   
Android 4.0 Ice Cream Sandwich or newer.

### 2.3	Software environment

Turbo Nurse is made with a game engine called [Unity3D](https://unity3d.com/). 
Unity games require:
Operating system: Windows 7 SP1+, 8, 10.
Software: DirectX9 (shader model 2.0).


### 2.4	Preconditions

The client didn't specify strict conditions, except the fact that game has to educate the player. 
Unity3D scripting uses C# or UnityScript (modified JavaScript).

## 3 Architecture description

### 3.1 Software architecture, modules, processes and design

The game engine Unity3D has closed source code.
Games with Unity are built with prefabs and instances of those prefabs. The prefabs are built from components like scripts, meshes, materials. The component scripts use JavaScript or C#. In this project we used C#.
Some data like medicine and profile information are loaded from JSON files.   
Since Unity's entity system is based on components, the script components do not use rich object-orientation. Scripts components in Unity aim to take care of one task. However they can be used on a larger scale, but it is not recommended.
For example, in this project, we created an artificial intelligence for the patients in the game. This AI is not split into more than three components.   
Components are part of instances of prefabs, game objects which can be placed into the game world. Component scripts take use of game objects "tags" or names to find each other to communicate.    

#### 3.2.2 Drug database

The drug information in the game is listed in a JSON file. This JSON file is placed in StreamingAssets folder inside the game folder and is called Items.json. The file's structure is following:    
    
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

The drug database is hosted on a VPS provided by Digital Ocean
and uses MySQL. It contains medicine data that is queried from 
the application and used to populate the game with real world
data.

The Drug database is shared by other teams working on the same
project.

[[https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/druq.png|alt=DB diagram]]

The drug database data was imported from Fimea.
See [Fimea's page](http://www.fimea.fi/laakehaut_ja_luettelot/perusrekisteri)
for more detailed information about the database and its fields.

	
### 3.3	Bug and exception procedures

The exception protocols observed within JavaScript code are mostly absent. If modules or classes throw exceptions, no message is displayed to the user. Sometimes only feedback to the user is the apparent inoperability of certain functionalities, UI elements or the whole application. However, if a game object causes errors, the Engine catches them and redirects the message to browsers debugging log.

The backend uses return value validation to control for errors.
 
## 4 Module/class/process descriptions

### 4.1 Engine

### 4.1.1 Description 
The engine operates and updates all the **GameObject**s. It also manages input processing, depth sorting and drawing the objects. These functionalities are located within the module Engine and are described further in the comments. While the Engine might be considered a separate module, it is highly interwoven with other, static components like the HTML5 canvas.

### 4.1.2 Interface
The Engine operates outwards with HTML5 2d canvas drawing. The game uses HTML5 2d canvas for rendering the game. Management of this context occurs within canvas.js script. Engine updates and performs some necessary functionalities for all GameObjects added to it's updated queue.

### 4.1.3 Interface functions
The functions used for Engine functionality may be described within the source code. 


### 4.2 Backend

The backend is responsible for keeping track of users, such as
processing login requests and creating new users. It also presents
AJAX interfaces to fetch data from both databases used by the application.

It uses Data Access Objects to interface with databases. Lib/dao/DrugDAO.php
is used for fetching data from the drug database, and lib/dao/UserDAO.php
is used for interfacing with the application database that is responsible
for storing user data.

All PHP files are documented meticulously with PHP-doc, and the generated
PHP-doc documentation is included with the project in doc/php/.

Furthermore, there is a description of each AJAX API in the public/api/ folder
within the comments for each file.


## 5 Outside components and technical solutions
The [W3.CSS](http://www.w3schools.com/w3css/) style definition is used for the interface of the login and register forms.

Google's [reCAPTCHA](https://www.google.com/recaptcha/intro/index.html) is used to prevent harmful account creation.

The application uses [Doorbell](https://doorbell.io/) to gather user feedback within the application.

## 6 Abandoned solutions
The project did have some bad solutions which were ironed out in order to proceed in creating a perfect product.
The game was supposed to work on mobile devices, yet we didn't have the resources to make the game engine scale all assets to smaller resolutions.
Complete object-oriented programming was abandoned because Javascript isn't the best language for it. Some of the software is OOP'ish. 

## 7 Follow-up development

* Voice acting
* Optimize random drug API
* Make game and login/register interface more appealing
* Make UI scalable
* More assets
* Game over should be more exciting
* Calculations should make sense
* Achievements
* More dialogue
* Balance scoring and queue speed
* Random game events, special objectives
* Difficulties: Normal, Hard, Ludicrous
* Different type of drugs and calculations, for example, liquids
* Music and sounds more diverse