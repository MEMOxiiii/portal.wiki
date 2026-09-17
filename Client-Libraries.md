# Client Libraries

Backend servers integrate with Portal's [[Socket Protocol]] through a client library for their platform, rather than implementing the wire protocol by hand.

| Library | Language | Backend software | Install |
|:---|:---|:---|:---|
| [PortalPM](https://github.com/MEMOxiiii/PortalPM) | PHP | [PocketMine-MP](https://github.com/pmmp/PocketMine-MP) | Drop plugin into `plugins/` |
| [PortalDF](https://github.com/MEMOxiiii/PortalDF) | Go | [Dragonfly](https://github.com/df-mc/dragonfly) | `go get github.com/MEMOxiiii/PortalDF` |
| [Portal-GeyserMC](https://github.com/MEMOxiiii/Portal-GeyserMC) | Java | [GeyserMC](https://geysermc.org/) 2.9.5+ | Drop JAR into Geyser `extensions/` |

**NukkitX / PowerNukkitX** support is planned; **EndstoneMC (BDS)** is experimental and not guaranteed due to BDS limitations — use [Portal-GeyserMC](https://github.com/MEMOxiiii/Portal-GeyserMC) as a workaround to connect BDS-based servers in the meantime.

All of the above (and any custom integration) must speak socket protocol version `3` to register with a current Portal — see [[Socket Protocol]]. PortalDF `v0.0.8`+ additionally supports registering as a NetherNet backend (`Config.Transport`), with local validation that catches a mismatched `ServerAddress` before it ever reaches Portal — see [[Backend Transports]].

## No library for your platform?

If your server software isn't listed, implement the [[Socket Protocol]] directly — it's a small binary TCP protocol (auth, register, transfer, player info, server list, find-player, latency, draining). Each library above is a reference implementation of the same protocol in a different language, so they're a good starting point to read if you're writing a new one.

Whichever path you take, the library/integration needs `network.communication.address` and `network.communication.secret` from Portal's [[Configuration]] to connect.
