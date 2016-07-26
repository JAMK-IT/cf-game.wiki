# Turbo Nurse - Game Design Document

## Overview
Turbo Nurse is an education-centric game for healthcare students. While not aiming to be true-to-life simulation, it seeks to teach the player necessary skills in a humorous and entertaining manner. The game is built entirely with Unity3D, with the 3D assets made with MagicaVoxel, Blender, and the UI and other 2D elements made with Adobe Illustrator. The aesthetics of the game consist of voxel models for the environments, presented from an isometric angle, and a light pastel colour scheme for the UI and other menu elements. The game is made up of the core game and minigames.

## Theme / Setting / Genre
Turbo Nurse falls somewhere between a simulation and a tycoon game, as it attempts to simulate the everyday duties of a nurse, while including a lot of micro-management of the patients and other tasks, much akin to a tycoon game. The game is situated in a hospital, in which the player has access to all the patient wards, waiting room, cafeteria, bathrooms, office, and the medicine storeroom. 

## Targeted platforms
Primarily, Turbo Nurse is targeted towards PC users. However, it is also available on Android devices, the optimal experience achieved on tablets, as opposed to smart phones. Currently, there's no plan to bring Turbo Nurse to additional platforms.

## Project Description and Scope
The project was brought to the finish line with very limited resources, as it was completed in a mere two and a half months, by a team of four people. These limitations were well known from the start, and thus the scale of the project had to be limited accordingly. The original plan consisted of multiple minigames, but as the finished product is more a proof of concept or demo than anything else, the final build included only one minigame. It was the intention of the team to make the core game and the remaining minigame as polished and bug-free as possible, so that any future developer could have a fine core product to star building additional features upon, thus increasing the chances of further development. 

## Core Gameplay Mechanics
### Core Game
The core game consists of a daily cycle, during which the player has to administer drugs to all their patients. The drugs are obtained from the medicine cabinet, and clicking it will initiate the Angry Pills -minigame. Completing the minigame will add the drugs to the player's inventory. The player must then administer the correct drugs at the correct time to all of their patients. The player's performance is monitored by the bar on the bottom of the screen. Performing actions flawlessly (administering correct drug at a correct time) will raise the player's performance percentage. If either condition (time or drug) is incorrect when administering medicine, the player's performance percentage will lower. If a patient is taken to the ER due to their status falling to zero, the player will receive a significant drop in their performance percentage. 
### Minigame: Angry Pills
The minigame is initiated by clicking the medicine cabinet within the core game. The first screen contains all the available drugs, patient cards for all of the player's patients, and hand disinfectant, which must be used before performing any other actions on the screen. The patient cards are present, so that the player doesn't have to remember every drug a certain patient needs to be given, and as such, streamline the process. After using the hand disinfectant, the player can select a drug from the shelf. This will initiate the actual minigame, in which the player flings the needed amount of pills to the required cups, set down in a chronological row on the screen, next to the pill bottle or box. The player sends the pill flying by pulling back a rubber band, in a slingshot-like fashion. The estimated trajectory of the pill is displayed at all times. The colour of the cups indicate the time of day on which their contents need to be given to the patient: red for morning, clear for day, yellow for evening, and blue for night. Once a player flings a pill into the air, it will slow down mid flight, giving the player a chance to split it if the dosage so requires. The slowdown will only happen with drugs that are splittable. If a player misfires, and a pill ends up in an undesired cup, the player can remove the pill last placed in the cup, by pressing the emptying button on the cup itself. If the emptying button is pressed twice in succession, the cup will be completely emptied. Once the player has successfully filled the cups with the required dosage, they can simply exit the minigame by pressing the 'x'-button on the top left corner. This will return the player to the shelf screen, where they can select another medicine to be placed in a cup. Once all the cups are filled with the desired contents, the player can exit the game by pressing the 'x'-button on the top left corner on the shelf screen. This will place the cups into the player's inventory. 

## Story
The game isn't story-driven in its current state, as its function is to teach instead of telling a story. However, it's not impossible to add some form of narrative to the game in the future, but this will not make the initial release build. 

## Gameplay
The game is made up of the core game and minigames. Upon starting the game, the player will be prompted to play through the tutorial, which they can choose to skip. In the tutorial, the player is walked through the basics of the game mechanics at a relaxed pace. The tutorial is narrated by the unofficial mascot of the game, Heartsy the Heart. The patients under the care of the player are marked by a red cross above their heads. The day cycle is split between morning, day, evening and night, during which patients will be needing their medicine. By clicking a patient, the player can check their status, name and ID. A patient's status will go up when given the correct drug at a correct time, and down if either the drug or administering time is incorrect. Additionally, a patient's status will decay over time, so the player can't leave them unattended for elongated periods of time. If a patient's status falls to zero, they will be taken to the ER, and as such, are not the player's responsibility any longer. If a patient's status reaches 100%, they've become completely healthy and as such, will leave the hospital, and are not the player's responsibility any longer. The player can check the patient card of any patient using the computer located in the office. The player must then place the correct dosages of each drug into the color-coded cups with the Angry Pills-minigame, and finally administer the drugs to the patients at correct times of the day. 
## Assets Needed
### 2D
Main menu
* Start button
* Exit button
* Options button
* Customize button
* Logo
* Heart-shaped cursor
* Tutorial prompt X button
* Tutorial prompt V button
* Character creation gender buttons
* Save button
* Cancel button
* Stethoscope background graphic
* Bandaid background graphic
* Syringe background graphic

HUD
* Patient status window
* Drug card
* Time of day -icons (morning, day, evening, night)
* Exit button
* Settings button
* Performance bar
* Inventory
* Inventory icons of drug cups (4)

Pause Screen
* "PAUSED" text
* Back to menu button 
* Resume button
* Exit button

Game Over Screen
* Game Over text + splatter & bandaid
* Replay button
* Back to menu button

Tutorial
* Heartsy the Heart (Spritesheet of 25 variations and a scaleable speech bubble)
* Tutorial complete text

Minigame
* Drug cabinet shelf
* Hand disinfectant
* Hand disinfectant particle 
* Surface of a table
* Background
* Drug cups (4)
* Empty cup button
* Exit button

Drugs
* Ibuprofen - Box, pill and half a pill
* Warfarin - Bottle, pill and half a pill
* Simvastatin Box and pill
* Trimethroprim - Box, pill and half a pill
* Amoxillin - Box and pill
* Phenoxymethylpenicillin - Box and pill
* Simvastatin - Box and pill
* Cetirizin - Box, pill and half a pill
* Metformin - Box and pill
* Ezomeprasol - Box and pill
* Thyroxine - Box, pill and half a pill
* Lisinopril - Box and pill
* Furosemide - Box, pill and half a pill
* Prednisone - Box, pill and half a pill

Computer 
* 2D-render of the ingame model of the computer
* Desktop view
* Skeduler window
* Patient database window
* Patient database patient card
* Up button
* Down button

Icon

### 3D
#### Heads
Heads have numbers of different variations.
#### Arms
Player's and patient's styles differ from each other.
#### Torsos
Player's and patient's styles differ from each other.
#### Leg parts
Feet, lower legs and upper legs are separated. Player's and patient's styles differ from each other.
#### Cross
The patients under the care of the player are marked by a red cross above their heads.
#### Pointer
Indicates the area that is clicked by the player

#### Structure
* Wall
* Window
* Door
* Sliding door

#### Furniture
* Chair
* Bed
* Bulletin board
* Counter
* Cafeteria counter
* Cafeteria showcase 1
* Cafeteria showcase 2
* Countertop sink
* Garden table
* IV drip stand
* Low Table
* Medicine cabinet - doors are separated objects
* Medicine Tray
* Trash can
* Stretcher
* Sink
* Table
* Toilet
* Towel dispenser
* Wall cabinet
* Wardrobe - doors are separated objects

#### Plants
* Tree 1
* Tree 2
* Tree 3
* Plant 1
* Plant 2
* Bush

#### Miscellaneous
* Ambulance
* Cash register
* Clutter 1
* Clutter 2
* Clutter 3
* Coffee cup
* Coffee maker
* Computer
* Cookie tray
* Dishes 1
* Dishes 2
* Disinfectant
* Drinking glasses
* Folder
* Medicine tray
* Pen holder
* Piece of cake
* Tray
* Trays


### Sound
* Boo - Plays after completed day if performance was lower than 30% 
* Clap - Plays after completed day if performance was better than 90% 
* Die - Plays if a patient's status falls to zero 
* Ding - Plays when player flings a medicine successfully into a cup 
* Game over - Plays if players performance falls to zero
* Kukko - Plays at 7:00 every morning 
* Main music - Plays at backround at all times
* Pop1 - Plays when a pill hits the back wall in Angry Pills minigame
* Pop2 - Plays when a pill hits the table in Angry Pills minigame
* Roskis - Plays when player throws away the medicine
* Rubber band - Plays when player pulls back the slingshot in Angry Pills minigame 
* Split - Plays when player splits a pill in Angry Pills minigame
* Squish - Plays when player uses disinfectant
* Success low - Plays when player gives correct medicine to a patient
* Woosh - Plays when player flings a medicine in Agnry Pills minigame 
* Wrong med - Plays when player gives incorrect medicine to a patient

### Code
Refer to [technical documentation.](https://github.com/JAMK-IT/cf-game/wiki/technical-documentation)

### Animation
* Walking
* Falling
* Sitting
* Sit and rotate
* Sleeping
* Pick up