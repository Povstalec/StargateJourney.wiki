# Gameplay:
* [Finding the Stargate](https://github.com/Povstalec/StargateJourney/wiki/Guides#finding-the-stargate)
* [Dialing](https://github.com/Povstalec/StargateJourney/wiki/Guides#dialing)
# Datapacks:
* [Adding a custom Point of Origin](https://github.com/Povstalec/StargateJourney/wiki/Guides#creating-custom-points-of-origin-poo)
* [Adding custom Symbols](https://github.com/Povstalec/StargateJourney/wiki/Guides#creating-custom-symbols)
* [Adding a dimension to the Stargate Network](https://github.com/Povstalec/StargateJourney/wiki/Guides/#adding-a-dimension-to-stargate-network)

## Finding the Stargate
* If you're playing Creative mode, you can simply use the `/locate structure #sgjourney:has_stargate` command to find the nearest structure which has a Stargate (#sgjourney:stargate_pedestal if you want to finda Stargate Pedestal and #sgjourney:buried_stargate if you want to find a Buried Stargate).

* [If you're playing Survival mode](https://github.com/Povstalec/StargateJourney/wiki/Getting-Started#finding-the-stargate).


## Dialing
To connect your Stargate to another one, you first need to dial your Stargate. There are currently two ways to dial. Directly or indirectly. First one is through the use of a DHD or a Computer (only with some Stargates). To dial with a DHD, simply click on the buttons representing the Symbols of an Address in a specific order, then once you've encoded the whole Address appropriate for the desired [connection type](https://github.com/Povstalec/StargateJourney/wiki/Stargate-Network#connections), press the big round button in the center to automatically input the Point of Origin, which confirms the Address and starts the connection. 

### Dialing (and Manual Dialing) with Computers:
Based on the type of Stargate, Computers can directly or indirectly dial the Stargate. Direct dialing involves only the [engageSymbol()](https://github.com/Povstalec/StargateJourney/wiki/Interfaces#universe--pegasus--tollan-stargate-commands) method and works similar to how a DHD would input Symbols.  
Only Manual Dialing counts as indirect dialing and is described further below.  
Connect a Basic Interface to the Stargate by placing it to face any of the blocks that form the Stargate. Connect the Interface to a computer as a [peripheral](https://tweaked.cc/module/peripheral.html). List of commands you can use can be found [here](https://github.com/Povstalec/StargateJourney/wiki/Interfaces#basic-interface-commands).

### Manual Dialing
The other way to dial is manually. During manual dialing, the ring of the Stargate will rotate. The topmost Symbol is the one which will be encoded. Once you've encoded the whole Address, you must lock the Point of Origin to confirm the Address and start the connection. Only some Stargates can be dialed manually (currently only Milky Way Stargate). You can dial manually with either:
* Redstone
* Basic Interface + Computer (Must have CC:Tweaked)

### Manual Dialing with Redstone:
Depends on the strongest Redstone Signal the Stargate is receiving:
* `Strength 15`: Stargate will raise its Chevron and prepare to encode the current Symbol
* `Strength 14 - 8`: Stargate will rotate anti-clockwise
* `Strength 7 - 1`: Stargate will rotate clockwise
* `Strength 0`: Stargate will attempt to lower its chevron and encode the current Symbol

# Datapack Guides
* [Adding a custom Point of Origin](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#creating-custom-points-of-origin-poo)
* [Adding custom Symbols](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#creating-custom-symbol_sets)
* [Adding custom Symbol Sets](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#creating-custom-symbols)
* [Adding a Dimension to the Stargate Network](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#adding-a-dimension-to-stargate-network)
  * [Making Stargate Pedestals generate inside a Dimension](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#making-stargate-pedestals-generate-inside-a-dimension)
  * [Creating a custom Solar System for your Dimension(s)](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#creating-a-custom-solar-system-for-your-dimensions)
  * [Creating a custom Galaxy](https://github.com/Povstalec/StargateJourney/wiki/Datapacks/#creating-a-custom-galaxy)