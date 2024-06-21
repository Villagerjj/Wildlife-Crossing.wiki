# Naming conventions
these are the naming conventions that godot uses for various thingies, make sure to follow them! 

## Autoloads (Singletons)
Autoloads in Godot are usually named in PascalCase. This helps distinguish them from local variables and makes it clear that they are globally accessible singleton instances.

**Examples:**
* StateManager
* SceneManager
* InputManager

## Variables
For variables, Godot generally follows the snake_case convention, which is common in GDScript and helps improve readability.

**Examples:**
* current_state
* player_position
* npc_list

## Member Variables
as a reminder A member variable is the variable you declare in a class definition. this would be used in the Item Resource Class, or Event Resource Class

Member variables use snake_case, often prefixed with an underscore to differentiate them from local variables within methods.

**Examples:**
* _current_scene
* _inventory_items
* _is_jumping

## Constants
Constants are usually written in all uppercase with words separated by underscores.

**Examples:**
* MAX_HEALTH
* GAME_STATE_TITLE
* ITEM_TYPE_WEAPON

## Enums
Enums use PascalCase for the enum name itself and all uppercase with underscores for the individual enum values.

**Example:**
`enum GameState {`
    `TITLE_SCREEN,`
    `MAIN_MENU,`
    `IN_GAME,`
    `PAUSE_MENU,`
    `GAME_OVER`
`}`

## Functions
Function names use snake_case.

**Examples:**
* get_player_position()
* move_npc()
* load_scene()

## Signals
Signal names also use snake_case to remain consistent with function and variable naming.

**Examples:**
* state_changed
* item_picked_up
* npc_interacted

## Signal Functions
When connecting functions to signals in Godot, it's common to use the naming convention that clearly indicates the purpose of the function and its relationship to the signal. A typical pattern is to use the _on_SenderName_SignalName format. This helps make the code self-documenting, showing which node emitted the signal and what signal was emitted.

**Examples:**
* _on_TimeManager_TimePassed()
* _on_EventManager_UpdateNPCs()
* _on_SuperMario_Jump()

## Class Names
Class names use PascalCase, similar to autoloads.

**Examples:**
* PlayerCharacter
* InventoryItem
* DialogueSystem