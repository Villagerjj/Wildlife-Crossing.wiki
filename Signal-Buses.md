# Signal Buses

these are autoloaded scripts that are designed to be the middleman for most signals

for example:

if a node wanted to emit a `play_audio(song)` signal

this is what it would do:

`AudioBus.emit("play_audio", song)`


# AudioBus
the signal bus responsible for handling audio related signals

# GameStateBus
the signal bus responsible for handling  game state, time, and scene management related signals

# EntityBus
this is the bus that handles things about villagers, navigation agents, etc.

# UiBus
the signal bus responsible for handling the UI, such as Dialog, inventory, etc

# InputBus
this handles all input-related signals, internally, there are a few categories of input signals, all depending on the state of the game
I am still working on this system...

# NetworkingBus
this is NOT IMPLEMENTED - this is for future reference for when online multiplayer is added

# ResourceBus
this is for the signals related to items, databases, and the movement of resources like images, 3D models, and music

# EventBus
Manages miscellaneous game events, including quests, achievements, and special events

# MinecraftBus
the signal bus responsible for handling Minecraft related signals. probably a joke


