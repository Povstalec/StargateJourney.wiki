# Gameplay:
* [Finding the Stargate](https://github.com/Povstalec/StargateJourney/wiki/Tutorials/finding-the-stargate)
* [Dialing](https://github.com/Povstalec/StargateJourney/wiki/Tutorials#dialing)
# Datapacks:
* [Adding a custom Point of Origin](https://github.com/Povstalec/StargateJourney/wiki/Tutorials#creating-custom-points-of-origin-poo)
* [Adding custom Symbols](https://github.com/Povstalec/StargateJourney/wiki/Tutorials#creating-custom-symbols)
* [Adding a dimension to the Stargate Network](https://github.com/Povstalec/StargateJourney/wiki/Tutorials/#adding-a-dimension-to-stargate-network)

## Finding the Stargate
* If you're playing Creative mode, you can simply use the `/locate structure #sgjourney:has_stargate` command to find the nearest structure which has a Stargate (#sgjourney:stargate_pedestal if you want to finda Stargate Pedestal and #sgjourney:buried_stargate if you want to find a Buried Stargate).

* If you're playing Survival mode, you will need to find a Goa'uld Temple. You must then take the Golden Idol from the Goa'uld Temple and use it to craft an Archeology Table. Place the Archeology Table near a Villager who will become an Archeologist. Trade with the Archeologist Villager until you unlock the final Master Level trade, Map to the Ring of Gods. X marks the spot, dig down and find a Buried Stargate.


## Dialing
To connect your Stargate to another one, you first need to dial your Stargate. There are currently two ways to dial. First one is through the use of a DHD. To dial with a DHD, simply click on the buttons representing the Symbols of an Address in a specific order, then once you've encoded the whole Address appropriate for the desired [connection type](https://github.com/Povstalec/StargateJourney/wiki/Stargate-Network#connections), press the big round button in the center to automatically input the Point of Origin, which confirms the Address and starts the connection. The other way to dial is manually. During manual dialing, the ring of the Stargate will rotate. The topmost Symbol is the one which will be encoded. Once you've encoded the whole Address, you must lock the Point of Origin to confirm the Address and start the connection. Only some Stargates can be dialed manually (currently only Milky Way Stargate). You can dial manually with either:
* Redstone
* Basic Interface + Computer (Must have CC:Tweaked)

### Manual Dialing with Redstone:
Depends on the strongest Redstone Signal the Stargate is receiving:
* `Strength 15`: Stargate will raise its Chevron and prepare to encode the current Symbol
* `Strength 14 - 8`: Stargate will rotate anti-clockwise
* `Strength 7 - 1`: Stargate will rotate clockwise
* `Strength 0`: Stargate will attempt to lower its chevron and encode the current Symbol

### Manual Dialing with Computers:
Connect a Basic Interface to the Stargate by placing it to face any of the block that form the Stargate. Connect a Computer to the Basic Interface (the Peripheral is called `basic_interface`). The following commands are at your disposal:
* `isConnectedToStargate()` returns true if the Basic Interface is connected to a Stargate, otherwise returns false
* `getStargateEnergy()` returns the energy (in FE) the Stargate has stored
* `getOpenTime()` returns the number of Ticks the Stargate has been active for, returns 0 if it's inactive
* `isCurrentSymbol(int symbol)` returns true if the current Symbol is the same as `symbol`
* `getChevronsEngaged()` returns the number of chevrons that have been engaged
* `rotateClockwise(int symbol)` rotates the Stargate to the desired `symbol` clockwise (will stop if the Basic Interface is destroyed)
* `rotateAntiClockwise(int symbol)` rotates the Stargate to the desired `symbol` anti-clockwise (will stop if the Basic Interface is destroyed)
* `raiseChevron()` raises the chevron, if it can be raised (can't be raised if it's already raised or if the current Symbol has already been encoded)
* `lowerChevron()` lowers the chevron, if it can be lowered (can't be lowered, it it's not raised)

## Creating Custom Points of Origin (PoO)
1. Create a new folder called **point_of_origin** in `/data/<namespace>/sgjourney`
2. Create a new .json file with the name of your PoO (e.g. **terra.json**)
3. The contents of your .json file should look like this:
```
{
	"name": "Abydos",
	"texture": "sgjourney:points_of_origin/abydos.png",
	"generates_randomly": false
}
```
* `name` is the name of the PoO.
* `texture` refers to the texture path. By default, the texture path starts in `assets/<namespace>/textures/symbols`.
* `generates_randomly` if set to `true`, any randomly generated Planet has a chance of having this Point of Origin.

## Creating Custom Symbols
1. Create a new folder called **symbols** in `/data/<namespace>/sgjourney`
2. Create a new .json file with the name of your Symbols (e.g. **milky_way.json**)
3. The contents of your .json file should look like this:
```
{
	"name": "Milky Way",
	"textures":
	[
		"sgjourney:milky_way/crater.png",
		"sgjourney:milky_way/virgo.png",
		"sgjourney:milky_way/bootes.png",
		"sgjourney:milky_way/centaurus.png",
		"sgjourney:milky_way/libra.png",
		"sgjourney:milky_way/serpens_caput.png",
		"sgjourney:milky_way/norma.png",
		"sgjourney:milky_way/scorpio.png",
		"sgjourney:milky_way/cra.png",
		"sgjourney:milky_way/scutum.png",
		"sgjourney:milky_way/sagittarius.png",
		"sgjourney:milky_way/aquila.png",
		"sgjourney:milky_way/mic.png",
		"sgjourney:milky_way/capricorn.png",
		"sgjourney:milky_way/pisces_austrinus.png",
		"sgjourney:milky_way/equuleus.png",
		"sgjourney:milky_way/aquarius.png",
		"sgjourney:milky_way/pegasus.png",
		"sgjourney:milky_way/sculptor.png",
		"sgjourney:milky_way/pisces.png",
		"sgjourney:milky_way/andromeda.png",
		"sgjourney:milky_way/triangulum.png",
		"sgjourney:milky_way/aries.png",
		"sgjourney:milky_way/perseus.png",
		"sgjourney:milky_way/cetus.png",
		"sgjourney:milky_way/taurus.png",
		"sgjourney:milky_way/auriga.png",
		"sgjourney:milky_way/eridanus.png",
		"sgjourney:milky_way/orion.png",
		"sgjourney:milky_way/canis_minor.png",
		"sgjourney:milky_way/monoceros.png",
		"sgjourney:milky_way/gemini.png",
		"sgjourney:milky_way/hydra.png",
		"sgjourney:milky_way/lynx.png",
		"sgjourney:milky_way/cancer.png",
		"sgjourney:milky_way/sextans.png",
		"sgjourney:milky_way/leo_minor.png",
		"sgjourney:milky_way/leo.png"
	]
}
```
* `name` is the common name for the Symbols.
* `textures` is a list of paths referring to the texture of each symbol. By default, the texture path starts in `assets/<namespace>/textures/symbols/`. If there are fewer Symbols than there are Symbols on the Stargate, they will appear as a checkerboard texture on the Stargate.

## Adding a dimension to Stargate Network
Stargate Network will automatically add any dimension to a randomly generated Solar System, so there is no need to go out of your way to create a new Solar System for each dimension you wish to play with. However, these dimensions won't have Stargates generated inside them and thus, you will need to bring your own Stargate with you.

### Making Stargate Pedestals generate inside a Dimension
To make a Stargate Pedestal generate inside your chosen Dimension, you must add ALL of the Biomes that generate in said Dimension to a list of Biomes in which the Stargate Pedestals generate. There are multiple Stargate Pedestal variants and to have them generate, you will need to add one or more of these files inside `/data/sgjourney/tags/worldgen/biome/has_structure/stargate_pedestal`:

* `stargate_pedestal_biomes.json` - The default look of the Stargate Pedestal, made out of stone
* `stargate_pedestal_badlands_biomes.json` - Stargate Pedestal made out of red sandstone
* `stargate_pedestal_deep_dark_biomes.json` - Stargate Pedestal made out of deepslate
* `stargate_pedestal_desert_biomes.json` - Stargate Pedestal made out of sandstone
* `stargate_pedestal_jungle_biomes.json` - Stargate Pedestal made out of stone with vines hanging on it
* `stargate_pedestal_mushroom_biomes.json` - Stargate Pedestal made out of mycelium
* `stargate_pedestal_snow_biomes.json` - Stargate Pedestal made out of stone, snow and ice
* `stargate_pedestal_chulak_biomes.json` - Stargate Pedestal variation seen on Chulak

The structure inside each of the files should look like this:
```
{
	"replace": false,
	"values":
	[
		"<namespace_1>:name_of_your_biome_1",
		"<namespace_2>:name_of_your_biome_2"
	]
}
```

### Creating a custom Solar System for your Dimension(s)
1. Create a new folder called **solar_system** in `/data/<namespace>/sgjourney`
2. Create a new .json file with the name of your Solar System (e.g. **terra.json**)
3. The contents of your .json file should look like this:
```
{
	"name": "Terra",
	"symbols": "sgjourney:milky_way",
	"extragalactic_address": [1, 35, 4, 31, 15, 30, 32],
	"point_of_origin": "sgjourney:terra",
	"dimensions":
	[
		"minecraft:overworld",
		"minecraft:the_nether"
	]
}
```
* `name` is the name of the Solar System.
* `symbols` refers to the Symbols used by this Solar System.
* `extragalactic_address` is an array consisting of 7 numbers with the lowest allowed value being 1. It represents the Solar System's 8-chevron Address.
* `point_of_origin` refers to the Point of Origin of the Solar System.
* `dimensions` is a list of Dimensions in the Solar System. These Dimensions will all share one address.

## Creating Custom Galaxies
1. Create a new folder called **galaxy** in `/data/<namespace>/sgjourney`
2. Create a new .json file with the name of your Galaxy (e.g. **milky_way.json**)
3. The contents of your .json file should look like this:
```
{
	"name": "Milky Way",
	"type": "sgjourney:medium_galaxy",
	"default_symbols": "sgjourney:milky_way",
	"solar_systems":
	[
		{
			"solar_system": "sgjourney:terra",
			"address": [27, 25, 4, 35, 10, 28]
		},
		{
			"solar_system": "sgjourney:abydos",
			"address": [26, 6, 14, 31, 11, 29]
		}
	]
}
```
* `name` is the name of the Galaxy.
* `type` currently specifies the [size of the Galaxy](https://github.com/Povstalec/StargateJourney/wiki/Galaxies#galaxy-size).
* `default_symbols` refers to the Symbols which are used by randomly generated Solar Systems inside this galaxy.
* `solar_systems` is a list of Solar Systems you wish to include in the Galaxy. Each Solar System is created with a pair consisting of `solar_system`, which holds the registry name of the system and `address`, which is an array consisting of 6 numbers, with the lowest allowed value being 1.