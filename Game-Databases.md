# Game Databases
these are databases of resource files that define things from villagers, to items!

## Structure
each entry will have these categories:

* Data - the things this resource tracks
* Dependencies - other databases, enums, or resources the database might need


# Villager Database
a database created using a custom resource called "Villager" that contains all data for a villager

## Data
* name
* 3D model
* textures
* clothing
* personality
* catchphrase

## Dependencies
* Personality Enum
* Clothing Database

# Event Database
a simple custom resource called "Event", think of things such as Christmas, Halloween, etc..

## Data
* name
* time
* date
* weather
* town setup script - idk if I will keep this

## Dependencies
* None

# Item Database
(useful ref: https://docs.google.com/spreadsheets/d/14CdvRHy0Bpm5qkbBYSGRJAytu4UqOKXcatMTBOf3PAU/edit?gid=0#gid=0) a custom resource called "Item" extra features are added on when using subclasses: Furniture, RoomPaper, Clothing, Tool, Stationery, Fossil, Music, Critter, Food

## Data
* Name
* 3D model
* 2D icon
* Buy Price
* Sell Price
* Size (2x1, 1x1, etc..)
* Color
* Droppable_Indoors
* Droppable_Outdoors
* Surface
* Placeable_on_Surface
* interaction (Storage, Sit, Sleep, Music Player, Play, Toggle)
* Can_Donate - would the museum accept this? (registers into the Encyclopedia Database)

## Subclasses
* **Furniture:** Rotate?
* **RoomPaper:** Adds "Spread on Wall"/"Roll out on floor" option, Wall/Floor (bool), texture (the texture that goes on the wall/floor)
* **Clothing:** Adds "Wear" option, ClothingType(Hat, Mask, Long Shirt, T-Shirt, Pants, Shorts, Shoes, Dress), Texture. note: in the future, I can extend the class even further to add a 3D model slot for the various different types in New Leaf. for now, I want to stick with the GameCube approach
* **Tool:** Adds "Equip" option, 3D model, ToolType (Shovel, Net, Fishing Rod, Axe, Watering Can), Golden?
* **Stationary:** adds the "Write Letter"/"Read Letter"/"Toss away" option, texture, new?, read?, gift?, gift (path to the gift slot (since this is premade data))
* **Fossil:** Can make the item appraisable at the museum - this is disabled once appraised
* **Music:** can be inserted into a music player, song (path to song file)
* **Critter:** adds "Release" option, Type(Fish/Bug). the type determines the possibility of release
* **Food:** makes it so you can eat the item, does not add any extra effects

## Dependencies
* None

# Encyclopedia Database
A database with all of the bug, fish, and fossil entries. this is used to populate the player's encyclopedia.

for example, lets say the player downloads a few custom fossils, this database would find those and log them so they properly appear in the player's UI (Because this is the database that gets drawn from)

## Data
* Item Resource - the item resource file
* Type - enum Fossil, Fish, Bug

## Dependencies
* Item Database

# Animation Library
this is the default entries into the animation library - all villagers use this

## Default:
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

