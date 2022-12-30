# Datapacks

## Creating Custom Points of Origin (PoO)
1. Create a new folder called **point_of_origin** under `/data/<namespace>/sgjourney`
2. Create a new .json file with the name of your PoO (e.g. **terra.json**)
3. The contents of your .json file should look like this:
```
{
	"name": "Abydos",
	"texture": "sgjourney:abydos.png",
	"generates_randomly": false
}
```
* `name` is the name of the PoO, there are no limitations to what it can be.
* `texture` refers to the texture path. By default, the texture path starts in `assets/<namespace>/textures/symbols/points_of_origin`.
* `generates_randomly` if set to `true`, any randomly generated Planet has a chance of having this Point of Origin.

## Creating Custom Symbols

## Creating Custom Planets

## Creating Custom Galaxies
