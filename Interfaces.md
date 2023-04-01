Interfaces are blocks through which you can send energy to Stargates.
They also allow the Stargates to be dialed with computers from [ComputerCraft](https://www.curseforge.com/minecraft/mc-mods/cc-tweaked).

# Basic Interface
* Peripheral name: `basic_interface`
## Basic Interface Commands
* `disconnectStargate()` If the Stargate is connected, the command disconnects it. If it isn't connected, the Stargate will be reset.
* `isConnectedToStargate()` Returns true if the Basic Interface is connected to a Stargate, otherwise returns false
* `getStargateEnergy()` Returns the energy (in FE) the Stargate has stored
* `getOpenTime()` Returns the number of Ticks the Stargate has been active for, returns 0 if it's inactive
* `isCurrentSymbol(int symbol)` Returns true if the current Symbol is the same as `symbol`
* `getChevronsEngaged()` Returns the number of chevrons that have been engaged
* `rotateClockwise(int symbol)` Rotates the Stargate to the desired `symbol` clockwise (will stop if the Basic Interface is destroyed)
* `rotateAntiClockwise(int symbol)` Rotates the Stargate to the desired `symbol` anti-clockwise (will stop if the Basic Interface is destroyed)
* `raiseChevron()` Raises the chevron, if it can be raised (can't be raised if it's already raised or if the current Symbol has already been encoded)
* `lowerChevron()` Lowers the chevron, if it can be lowered (can't be lowered, it it's not raised)

# Crystal Interface
* Peripheral name: `crystal_interface`

# Advanced Crystal Interface
* Peripheral name: `advanced_crystal_interface`