# Game Systems
This section of the Wiki is documentation of the in-game systems, such as the Time Manager, Event Manager, and Input Manager.


## Heads up!
I plan on going into detail on every single system in the game, especially for this big reason:

**I cannot do all of this at once, so there will be stretches of time where progress for this game will stagnate.**

I will leave enough details that anyone with some basic Godot knowledge should be able to implement. Each system will contain a list of functions, and a bit of pseudo code to give a hint on how it was (or will be) implemented. real code will be provided when possible.

each entry will have these points:
* Listen Signals - listen for a specific signal
* Emit Signals - emit a specific signal
* Variables - a list of info this system will need to keep track of
* Functions - a list of functions provided
* Dependencies - a list of systems required for this system to work




# TimeManager
emits signals upon 1 minute, hour, day, or month change

## Listen Signals
None

## Emit Signals
* year_changed(time : Dictionary)
* month_changed(time : Dictionary)
* day_changed(time : Dictionary)
* hour_changed(time : Dictionary)
* minute_changed(time : Dictionary)

## Variables 
* old_time : Dictionary
* new_time : Dictionary
* time : Dictionary

## Functions
* set_time(year : int, month : int, day : int, hour : int, minute : int)

## Dependencies
None

# SoundManager
Responsible for hourly chimes, hourly music, and playing music from music players
Note: I might make music players play the music themselves, so when you walk away, the music gets quieter on them

## Listen Signals
* hour_changed(time : Dictionary)

## Emit Signals
None

## Variables 
None

## Functions
* _on_TimeManager_hour_changed(time : Dictionary) - used for initiating the bell chime, and queuing the next hourly theme
* play_music(song : Music) - might remove in favor of the note above
* stop_music() - this stops ambient music for things like cutscenes
* resume_music() - continues the music when requested

## Dependencies
TimeManager - needed for hourly updates

# SceneTransitionManager
This will be used for transitioning from various scenes in the game.
For example: entering your house, loading up your town, entering a building

These all need a new scene to either be:
Instanced: this is good if entering buildings, practically no load times, will have to define info such as the door position within the instanced scene to allow a seamless transfer between the rooms
Loaded into: for things such as loading into your town from the title screen

## Listen Signals
None

## Emit Signals
* loading_scene - for big gamemode changes
* instanced_scene - for quick transitions

## Variables 
* enum TransitionType = {
FADE_TO_BLACK,
FADE_TO_WHITE,
SHRINK_CIRCLE,
GROW_CIRCLE
}

## Functions
* load_scene(scene_path : String, transition : TransitionType = TransitionType.SHRINK_CIRCLE, new_state : StateManager.GameStates) - loads a whole new scene hierarchy from a file
* instance_scene(scene_path : String, transition : TransitionType = TransitionType.SHRINK_CIRCLE, door_position : Vector2i, new_state : StateManager.GameStates) - needs the next scene's door position for properly placing the scene relative to the player's position.

## Dependencies
* StateManager - grab the Enum for possible game states.

# State Manager 
This is what will keep track of if the player is in a menu, their town, in a building, in an editable building, etc…

This needs to get called before switching the Scene so the exit function can execute.
 Because each state has these functions:
Enter
Exit

(probably break these into a match statement since this is only ran when entering/exiting a scene)

States:


## Listen Signals

## Emit Signals


## Variables 
* current_state : GameStates
* enum GameStates = {
TITLE_SCREEN,
PLAYER_HOUSE,
VILLAGER_HOUSE,
SHOP,
TOWN,
MENU,
DIALOGUE
}
## Functions

## Dependencies

# Villager Database
a database created using a custom resource called "Villager" that contains all data for a villager (name, 3D model, textures, clothing, personality, catchphrase, etc..
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Villager Setup System
This is the system that sets up the villager's in the player's town. it is also called when a new villager moves in. it will create an entry for each villager, and give it variables for things such as: target_position, home location, last time talked to the player, friendship value (probably a list of friendships with all villagers, player included), mood, and what ever the villagers might need to move about. (if you have a better idea for implementing this, please tell me!)
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Villager Manager
allows for other systems to access and modify villagers
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Event Database
a simple custom resource called "Event", allows me to create a new event by defining the event name, time, date, weather, and potentially some form of setup script to set the town up.
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Task Scheduler
This is the system that gets called every day. the task Scheduler gives each villager a list of tasks based on the current day

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Internal Villager Schedule System
Each villager has an internal schedule database. Villagers will check every minute for a change in their schedule, and if found, pathfind to it.

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Town Manager
This is responsible for managing any special events in town, for example, an event could trigger some special NPCs to spawn, or a tent could appear. this system will also be used for things like Nunk's shop renovations  This System is also responsible for the trees growing, flowers, weeds, and rocks spawning 
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Save Manager
This is what gets the current town and saves it all to disk. instead of trying to fit 4 players into 1 save, it might be better to save player data separate from town data, allowing for as many players as you want! This system is also responsible for loading the down

## Player Data:
Inventory
Money
Packed Player Scene (pack the current 3D version of the player to keep all transformations)

## Town Data:
Town Layout
Town Map
Villager Houses
Player Houses
Town Grid Items (Buildings, trees, items, things that use the grid system)
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Quest Manager
this is a system solely for the player, it keeps track of any current quests
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Weather System
called by the Season Manager (could potentially crunch it down into the season manager) it is not the Weather System's job to determine what weather is called, it has a few different weather types: Rain, Thunder, Snow, Heavy Snow.
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Season Manager
called once a month (but can be used if going to the island) it updates the textures of the trees, world, and houses to match the season.

## Seasons: 
* Spring
* Summer
* Autumn
* Winter

## some things to consider:
The original game had the ability to set custom color palettes for the trees and grass, I am not sure if I should worry about that
Town Grid System
this is the system responsible for placing things such as buildings, rocks, trees, dropped player items, etc, this is overlaid on the town acre system
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Town Generation/Acre System
might be a bit outdated, but I certainly would like to include it in my game. it is responsible for creating the town map, and the town layout. this would be more like a function since I do not want this thing autoloaded after town creation. I will just save the town map and layout to memory
## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Item Database
(useful ref: https://docs.google.com/spreadsheets/d/14CdvRHy0Bpm5qkbBYSGRJAytu4UqOKXcatMTBOf3PAU/edit?gid=0#gid=0) a custom resource called "Item", it has the following data: Name, 3D model, 2D icon, Buy Price, Sell Price, Size (2x1, 1x1, etc..), Color, Droppable_Indoors, Droppable_Outdoors, Surface, Placeable_on_Surface, interaction (Storage, Sit, Sleep, Music Player, Play, Toggle), Can_Donate. extra features are added on when using subclasses: Furniture, RoomPaper, Clothing, Tool, Stationery, Fossil, Music, Critter, Food

Furniture: Rotate?
RoomPaper: Adds "Spread on Wall"/"Roll out on floor" option, Wall/Floor (bool), texture (the texture that goes on the wall/floor)
Clothing: Adds "Wear" option, ClothingType(Hat, Mask, Long Shirt, T-Shirt, Pants, Shorts, Shoes, Dress), Texture. note: in the future, I can extend the class even further to add a 3D model slot for the various different types in New Leaf. for now, I want to stick with the GameCube approach
Tool: Adds "Equip" option, 3D model, ToolType (Shovel, Net, Fishing Rod, Axe, Watering Can), Golden?
Stationary: adds the "Write Letter"/"Read Letter"/"Toss away" option, texture, new?, read?, gift?, gift (path to the gift slot (since this is premade data))
Fossil: Can make the item opprasable at the museum
Music: can be inserted into a music player, song (path to song file)
Critter: adds "Release" option, Type(Fish/Bug). the type determines the possibility of release
Food: makes it so you can eat the item, does not add any extra effects

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# UI Manager
the system that lets almost any function load up any kind of menu. the menu has to be premade, however, for some menus you can set different titles and backgrounds. each menu will be a scene in a menu directory. the scenes could either be cached on start, or I can hard code the lists of menus. better yet, I could make a menu resource and pass it into the menu loader instead of asking the Menu system to fetch it. I will do a deeper dive later

menu types: Inventory, NPC Dialog, Bulletin board, Mail, Mailbox, Storage item, Typing Dialog, Inventory multi select, Sell Dialog

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Inventory Menu
this is not really a system that would be autoloaded, but I still need to worry about how to manage the Inventory. First up, I need a cursor/hand to move around the various boxes in the inventory, from items, to the money counter, and secret background changer. I will need a dynamic select menu. (when you select an item, you can do a bunch of different things with it, from dropping, eating, burying, etc..)

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Encyclopedia Manager
I don't know if I want this to autoload, however, when catching fish or bugs, I would call a function on the EncyclopediaManager to mark the said critter as seen. I can probably get away with a simple array of booleans. I will worry about this later

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Transaction Manager
I only want this loaded for scenes that are gonna be doing a transaction
I should probably make some form of “Universal” manager that can easily do high level functions that require interaction with a lot of different systems… I will leave that for later

## This will have functions like:

Sell_Item(item : Item)
Buy_Item(item : Item)
Return_Item(item : Item)

Take_Money(amount : int)
Give_Money(amount : int)

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies

# Animations system
I will make an Animation Library with a list of animations that EVERY NPC will be able to use. The Skeleton for each NPC MUST BE IDENTICAL

## Basic:
* Walking
* WalkingSad
* WalkingHappy
* Running
* Sitting
* Laying
* OpenDoor
* CloseDoor
* TakeOutTool
* PickupItemGround
* PickupItemSurface
* Eat
* UseShovel
* UseFishingRod
* UseNet
* UseAxe
* UseWateringCan
* more to come

## Listen Signals

## Emit Signals


## Variables 

## Functions

## Dependencies
