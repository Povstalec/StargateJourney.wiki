**If you can't find a solution to your problem on this page or one of the below provided solutions doesn't work, you can visit the [Discord Server](https://discord.gg/VDSqzdBqRd) and ask there.**

* [Stargate is not dialing/not disconnecting/causing any kind of trouble](https://github.com/Povstalec/StargateJourney/wiki/Troubleshooting#stargate-is-not-dialingnot-disconnectingcausing-any-kind-of-trouble)
* [Addresses are randomized after updating my world's sgjourney to 0.6.6 even though they weren't before](https://github.com/Povstalec/StargateJourney/wiki/Troubleshooting#addresses-are-randomized-after-updating-my-worlds-sgjourney-to-066-even-though-they-werent-before)

# Stargate is not dialing/not disconnecting/causing any kind of trouble
If you're on version below 0.6.0
*  Use the `/sgjourney stargateNetwork reload` or `/sgjourney stargateNetwork regenerate`
If you're on version 0.6.0 and above
* Use the `/sgjourney stargateNetwork forceStellarUpdate`
> As of 0.6.6 this command can no longer be used in Survival
If you can't use the command:
1. Go to your `saves/<world name here>/data` folder
2. Delete `sgjourney-stargate_network.dat`
> **UNDER NO CIRCUMSTANCES EVER DELETE `sgjourney-block_enties.dat`** it holds info with locations of all the block entities, like Stargates and Transport Rings and deleting it means Stargate Network won't be able to find the Stargates anymore.
3. After all that, simply log in to your world again to let the Stargate Network regenerate and everything should be fine

# Addresses are randomized after updating my world's sgjourney to 0.6.6 even though they weren't before
1. Either:
- Change use_datapack_addresses int your config to true
- Delete your config altogether and let it regenerate
2. Open your `saves/<world name here>/data` folder
3. Delete `sgjourney-stargate_network_settings.dat`, `sgjourney-stargate_network.dat` and `sgjourney-universe.dat`
> **UNDER NO CIRCUMSTANCES EVER DELETE `sgjourney-block_enties.dat`** it holds info with locations of all the block entities, like Stargates and Transport Rings and deleting it means Stargate Network won't be able to find the Stargates anymore.
4. After all that, simply log in to your world again to let the Stargate Network regenerate and everything should be fine