Interfaces are blocks through which you can send energy to Stargates.
They also allow the Stargates to be dialed with computers from [ComputerCraft](https://www.curseforge.com/minecraft/mc-mods/cc-tweaked).

# Basic Interface
* Peripheral name: `basic_interface`
* Can interface with Universe Stargate and Milky Way Stargate

# Crystal Interface
* Peripheral name: `crystal_interface`
* Can interface with Universe Stargate, Milky Way Stargate and Pegasus Stargate

# Advanced Crystal Interface
* Peripheral name: `advanced_crystal_interface`
* Not yet added

# Interface Commands
Different commands will be available based on the kind of Interface and the block it's connected to.

* `getEnergy()` 
Returns the energy (in FE) the Interface has stored.

## Stargate Exclusive Commands

* `disconnectStargate()` 
If the Stargate is connected, the command disconnects it. If it isn't connected, the Stargate will be reset.

* `getChevronsEngaged()` 
Returns the number of chevrons that have been engaged.

* `getOpenTime()` 
Returns the number of Ticks the Stargate has been active for, returns 0 if it's inactive.

* `getStargateEnergy()` 
Returns the energy (in FE) the Stargate has stored.

* `isStargateConnected()` 
Returns true if the Stargate is currently connected, otherwise returns false.

### Milky Way Stargate Exclusive Commands

* `endRotation()` 
If the Stargate is rotating, it will stop.

* `getRotation()` 
Returns current rotation in degrees.

* `getCurrentSymbol()` 
Returns the current symbol.

* `isCurrentSymbol(int symbol)` 
Returns true if the current Symbol is the same as `symbol`.

* `lowerChevron()` 
Lowers the chevron, if it can be lowered (can't be lowered, it it's not raised).

* `raiseChevron()` 
Raises the chevron, if it can be raised (can't be raised if it's already raised or if the current Symbol has already been encoded).

* `rotateAntiClockwise(int symbol)` 
Rotates the Stargate to the desired `symbol` anti-clockwise (will stop if the Basic Interface is destroyed). Will rotate indefinitely if `symbol` is -1.

* `rotateClockwise(int symbol)` 
Rotates the Stargate to the desired `symbol` clockwise (will stop if the Basic Interface is destroyed). Will rotate indefinitely if `symbol` is -1.