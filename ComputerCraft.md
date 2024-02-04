Interfaces are blocks through which you can send energy to Stargates.
They also allow the Stargates to be dialed with computers from [ComputerCraft](https://www.curseforge.com/minecraft/mc-mods/cc-tweaked).

# Basic Interface
* Peripheral name: `basic_interface`
* Can interface with Milky Way Stargate

# Crystal Interface
* Peripheral name: `crystal_interface`
* Can interface with Universe Stargate, Milky Way Stargate, Pegasus Stargate and Tollan Stargate

# Advanced Crystal Interface
* Peripheral name: `advanced_crystal_interface`
* Can interface with Universe Stargate, Milky Way Stargate, Pegasus Stargate and Tollan Stargate

# Interface tutorial
A very basic tutorial on how to use the Basic Interface can be found here:
https://www.youtube.com/watch?v=qNi9NUAmOJM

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

### Universe / Pegasus / Tollan Stargate Commands

* `engageSymbol()`
Directly encodes the symbol specified in function argument.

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

## Events
### `stargate_chevron_engaged` Chevron Engaged, Symbol Encoded, Incoming
> Fired whenever a Chevron is engaged
1. `Chevron Engaged` - `Int` value of the Chevron that was engaged
2. `Symbol Encoded` - `Int` value of the Symbol that was encoded
3. `Incoming` - `Boolean` value whether or not the Chevron was engaged during an incoming Connection

### `stargate_incoming_wormhole` Dialing Address
> Fired whenever an incoming Wormhole forms (right as the Kawoosh starts)
1. `Dialing Address` - `Int` array of the address that dialed the Stargate

### `stargate_outgoing_wormhole` Dialed Address
> Fired whenever an outgoing Wormhole forms (right as the Kawoosh starts)
1. `Dialed Address` - `Int` array of the address the Stargate is dialing to

### `stargate_disconnected` Feedback Code
> Fired whenever a Connection is ended
1. `Feedback Code` - `Int` value of the [Feedback Code](https://github.com/Povstalec/StargateJourney/wiki/Stargate#feedback-codes) with the details of how the Connection was ended

### `stargate_deconstructing_entity` Traveler Type, Display Name, UUID, Disintegrated
> Fired whenever an Entity enters the Wormhole
1. `Traveler Type` - `String` type of the deconstructed Entity (e.g., "minecraft:pig")
2. `Display Name` - `String` name of the deconstructed Entity, can be a Player name, Nametag name or a default Mob name
3. `UUID` - `String` UUID of the deconstructed Entity
4. `Disintegrated` - `Boolean` value wether or not the entity was destroyed when passing through (by stepping through the wrong end)

### `stargate_reconstructing_entity` Traveler Type, Display Name, UUID
> Fired whenever an entity exits the Wormhole
1. `Traveler Type` - `String` type of the deconstructed Entity (e.g., "minecraft:pig")
2. `Display Name` - `String` name of the deconstructed Entity, can be a Player name, Nametag name or a default Mob name
3. `UUID` - `String` UUID of the deconstructed Entity

### `stargate_reset` Traveler Type, Display Name, UUID
> Fired whenever a Stargate resets (v0.6.20+)
1. `Traveler Type` - `String` type of the deconstructed Entity (e.g., "minecraft:pig")
2. `Display Name` - `String` name of the deconstructed Entity, can be a Player name, Nametag name or a default Mob name
3. `UUID` - `String` UUID of the deconstructed Entity
