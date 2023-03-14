# Stargate Network

## Addresses
There are 3 kinds of Addresses:
* `7-chevron Addresses` can be used to dial a Solar System inside the same galaxy. If a Solar System is a part of multiple Galaxies, it can have a different 7-chevron Address in each Galaxy.
* `8-chevron Addresses` can be used to dial any Solar System. Each Solar System has only one 8-chevron Address.
* `9-chevron Addresses` can be used to dial specific Stargates. Each Stargate has a unique 9-chevron Address, which can be used to dial it anywhere, even when it's moved to another Solar System where its 7 and 8-chevron Address changes.
### Getting an Address
To get an Address of a Dimension, simply use one of the following commands:
* `/sgjourney stargateNetwork address` to get the 7-chevron Address of a Dimension in the current Galaxy.
* `/sgjourney stargateNetwork extragalacticAddress` to get the 8-chevron Address of a Dimension anywhere.

## Connections
Estabilishing different connections requires energy (currently disabled by default, can be enabled in the config) and each type of connection has a different energy cost. There are 3 kinds of Connections you can estabilish when using a Stargate:
* `System-wide connection` is a connection between two Stargates which are either in the same Dimension, or in two Dimensions which are both part of the same Solar System. The only way to estabilish a System-wide connection is through a 9-chevron Address. Default energy cost of the connection is 50 000 FE.
* `Interstellar connection` is a connection between two Stargates in the same Galaxy. Default energy cost of the connection is 100 000 FE.
* `Intergalctic connection` is a connection between two Stargates in different Galaxies, or with a Stargate located outside of any Galaxy. Default energy cost of the connection is 100 000 000 000 FE.