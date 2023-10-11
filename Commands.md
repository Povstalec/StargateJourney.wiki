Every command added by Stargate Journey starts with **/sgjourney**
For example: **/sgjourney stargateNetwork forceStellarUpdate**

# Stargate Network Commands

## /sgjourney stargateNetwork address [dimension]
* Accessible in Survival: `False`
* Returns the Address of the selected Dimension in the Galaxy the Dimension the player located in. For example, if [End Solar System](https://github.com/Povstalec/StargateJourney/wiki/Solar-System#end) is registered under both the [Milky Way](https://github.com/Povstalec/StargateJourney/wiki/Galaxy#milky-way) and [Pegasus](https://github.com/Povstalec/StargateJourney/wiki/Galaxy#pegasus) Galaxies, the output of the command will look as follows:

Player is in the `minecraft:overworld` Dimension, which is only in the Milky Way Galaxy
> /sgjourney stargateNetwork address minecraft:the_end
> * The address of minecraft:the_end in sgjourney:milky_way is:
> * -13-24-2-19-3-30-

Player is in the `minecraft:overworld` Dimension, which is only in the Milky Way Galaxy
> /sgjourney stargateNetwork address sgjourney:lantea
> * sgjourney:lantea is not located in sgjourney:milky_way

Player is in the `sgjourney:lantea` Dimension, which is only in the Pegasus Galaxy
> /sgjourney stargateNetwork address minecraft:the_end
> * The address of minecraft:the_end in sgjourney:pegasus is:
> * -19-30-6-13-3-24-

Player is in the `minecraft:the_end` Dimension, which is in both Milky Way and Pegasus Galaxy
> /sgjourney stargateNetwork address minecraft:the_end
> * The address of minecraft:the_end in sgjourney:milky_way is:
> * -13-24-2-19-3-30-
> * The address of minecraft:the_end in sgjourney:pegasus is:
> * -19-30-6-13-3-24-


## /sgjourney stargateNetwork extragalacticAddress [dimension]
* Accessible in Survival: `False`
* Returns the 8-Chevron Address of the selected Dimension.
Player is in the `minecraft:overworld` Dimension, which is only in the Milky Way Galaxy
> /sgjourney stargateNetwork address minecraft:the_end
> * The extragalactic address of sgjourney:lantea is:
> * -18-20-1-15-14-7-19-

## /sgjourney stargateNetwork forceStellarUpdate
* Accessible in Survival: `False`
* Forces the Stargate Network to perform a [Stellar Update](https://github.com/Povstalec/StargateJourney/wiki/Stargate-Network/stellar-update).

## /sgjourney stargateNetwork getAllStargates [dimension]
* Accessible in Survival: `False`
* Returns the 9-Chevron Addresses and positions of all Stargates that have been registered to the Stargate Network in the selected Dimension.

## /sgjourney stargateNetwork version
* Accessible in Survival: `False`
* Returns the current [Version of the Stargate Network](https://github.com/Povstalec/StargateJourney/wiki/Stargate-Network#versions).

# Transport Rings Network Commands

## /sgjourney ringsNetwork getAllRings [dimension]
* Accessible in Survival: `False`
* Returns the positions of all Transport Rings that have been registered to the Transport Rings Network in the selected Dimension.