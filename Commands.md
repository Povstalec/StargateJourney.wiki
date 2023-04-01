Every command added by Stargate Journey starts with **/sgjourney**
For example: **/sgjourney stargateNetwork forceStellarUpdate**

# Stargate Network Commands

## /sgjourney stargateNetwork address [dimension]
Returns the Address of the selected Dimension in the Galaxy the Dimension the player located in. For example, if [End Solar System](https://github.com/Povstalec/StargateJourney/wiki/Solar-System#end) is registered under both the [Milky Way](https://github.com/Povstalec/StargateJourney/wiki/Galaxy#milky-way) and [Pegasus](https://github.com/Povstalec/StargateJourney/wiki/Galaxy#pegasus) Galaxies, the output of the command will look as follows:

Player is in the `minecraft:overworld` Dimension, which is only in the Milky Way Galaxy
> /sgjourney stargateNetwork address minecraft:the_end
> * The address of minecraft:the_end in sgjourney:milky_way is:
> * -13-24-2-19-3-30-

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

## /sgjourney stargateNetwork forceStellarUpdate

## /sgjourney stargateNetwork getAllStargates [dimension]

## /sgjourney stargateNetwork version

# Transport Rings Network Commands

## /sgjourney ringsNetwork getAllRings [dimension]
Returns all Transport Rings that have been registered to the Transport Rings Network in the selected Dimension.