# Addresses
There are 3 kinds of Addresses:
* `7-chevron Addresses` can be used to dial a Solar System inside the same galaxy. If a Solar System is a part of multiple Galaxies, it can have a different 7-chevron Address in each Galaxy.
* `8-chevron Addresses` can be used to dial any Solar System. Each Solar System has only one 8-chevron Address.
* `9-chevron Addresses` can be used to dial specific Stargates. Each Stargate has a unique 9-chevron Address, which can be used to dial it anywhere, even when it's moved to another Solar System where its 7 and 8-chevron Address changes.
### Getting an Address
To get an Address of a Dimension, simply use one of the following commands:
* `/sgjourney stargateNetwork address` to get the 7-chevron Address of a Dimension in the current Galaxy.
* `/sgjourney stargateNetwork extragalacticAddress` to get the 8-chevron Address of a Dimension anywhere.

# Connections
Estabilishing different connections requires energy (currently disabled by default, can be enabled in the config) and each type of connection has a different energy cost. There are 3 kinds of Connections you can estabilish when using a Stargate:
* `System-wide connection` is a connection between two Stargates which are either in the same Dimension, or in two Dimensions which are both part of the same Solar System. The only way to estabilish a System-wide connection is through a 9-chevron Address. Default energy cost of the connection is 50 000 FE.
* Address will always take the form of -A-B-C-D-E-F-G-H-
> * An example of this would be using a Stargate that's on Abydos to dial another Stargate on Abydos
> * (Example Address: -32-14-5-19-6-18-31-35)

* `Interstellar connection` is a connection between two Stargates in the same Galaxy. Default energy cost of the connection is 100 000 FE.
* Address can take the form of -A-B-C-D-E-F-G-H-,  -A-B-C-D-E-F-G- or  -A-B-C-D-E-F-
> * An example of this would be dialing Abydos from Earth
> * (Example Address: -26-6-14-31-11-29-)

* `Intergalctic connection` is a connection between two Stargates in different Galaxies, or with a Stargate located outside of any Galaxy. Default energy cost of the connection is 100 000 000 000 FE.
* Address can take a form that looks like this -A-B-C-D-E-F-G- or this -A-B-C-D-E-F-G-H-
> * An example of this would be dialing Lantea from Earth 
> * (Example Address: -18-20-1-15-14-7-19-)

# Stellar Update
TODO

# Versions
Stargate Network has gone through multiple versions, each with different mechanics.

## Version 0
* **First used in:** `Stargate Journey 0.4.0`
* **Last used in:** `Stargate Journey 0.5.1`
> * Version 0 used a Primary Stargate system, which would designate the oldest Stargate in a given Solar System as the Primary Stargate, which would receive all incoming connections.

## Version 1
* **First used in:** `Stargate Journey 0.5.2`
* **Last used in:** `Stargate Journey 0.5.4`
* Changes:

## Version 2
* **First used in:** `Stargate Journey 0.6.0`
* **Last used in:** `Stargate Journey 0.6.0`
* Changes:

## Version 3
* **First used in:** `Stargate Journey 0.6.1`
* **Last used in:** Still used as of the newest version (Stargate Journey 0.6.1)
* Changes:
> * Nether Address in Milky Way is changed from -8-7-6-5-4-3- to -27-23-4-34-12-28-
> * End Address in Milky Way is changed from -1-2-3-4-5-6- to -13-24-2-19-3-30-
> * End Address in Pegasus is changed from -1-2-3-4-5-6- to -19-30-6-13-3-24-