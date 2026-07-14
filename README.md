# DadaAfkZone 1.0

<p align="center"><img src="assets/dadasmp-logo.png" alt="DadaSMP" width="180"></p>


> AFK zone manager with player controls, rewards and staff commands.

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-green?style=for-the-badge)
![Paper](https://img.shields.io/badge/Paper%20%2F%20Spigot-Compatible-blue?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0-purple?style=for-the-badge)

## Overview

**DadaAfkZone 1.0** is a custom Minecraft plugin for Paper/Spigot servers.

AFK zone manager with player controls, rewards and staff commands.

| Field | Value |
| --- | --- |
| Plugin | `DadaAfkZone` |
| Version | `1.0` |
| Category | Custom Server Tool |
| Main class | `it.dadasmp.afkzone.DadaAfkZone` |
| Dependencies | `depend: [Vault]` |

## Features

| Feature | Description |
| --- | --- |
| Clean package | Public jar name without server-specific labels. |
| Server ready | Designed for Paper/Spigot Minecraft servers. |
| Configurable | Uses Bukkit/Paper plugin configuration where supported. |
| Commands | Includes in-game commands documented below. |
| Permissions | Includes permission nodes documented below. |

## Commands

| Command | Description | Usage | Permission | Aliases |
| --- | --- | --- | --- | --- |
| `/afk` | Entra o esci dalla zona AFK DadaSMP. | `/afk [leave]` | `dadaafkzone.use` | `[ak]` |
| `/afkzone` | Gestisce la zona AFK DadaSMP. | `/afkzone <set|info|reload|send>` | `dadaafkzone.admin` | None |

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `dadaafkzone.use` | `true` | Permission node. |
| `dadaafkzone.admin` | `op` | Permission node. |
| `dadaafkzone.bypass` | `op` | Permission node. |

## Installation

1. Download the jar from the `release` folder.
2. Put it inside your server `plugins` folder.
3. Restart the server.
4. Configure the plugin if it creates a configuration folder.

Compiled jar:

`release/DadaAfkZone-1.0.jar`

## Support

For support, bug reports or setup help, join the Discord server:

https://discord.gg/yXrDpKCGAs

## License

All rights reserved. Redistribution, resale or modification is not allowed without written permission from DadaSMP.
