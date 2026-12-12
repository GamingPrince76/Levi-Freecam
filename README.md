# ⚡ Levi Freecam

**BREAK FREE. LEAVE YOUR BODY. EXPLORE EVERYTHING.**

A standalone native Freecam mod for Minecraft Bedrock 1.26.70 (the 26.70 update) on Android (ARM64), built for LeviLauncher and LeviLaunchroid.

## Introduction

Levi Freecam lets you detach your camera and explore the Minecraft world from a different perspective, without normally moving your player away from their original position.

No ordinary perspective. No ordinary exploration.

Just you, your camera, and the world beyond your character.

## Features

- 👻 **Detached Camera** — Explore the world independently of your player.
- 🕹️ **Free Movement** — Move the camera using directional controls.
- ⬆️ **Vertical Movement** — Move the camera up and down.
- 📍 **Player Position Preservation** — Keep your player at their original position while Freecam is active.
- 🛡️ **Packet Blocking** — Block selected gameplay packets while Freecam is enabled.
- 📦 **Standalone Native Mod** — Distributed as a `.mcmod` for the LeviMC Resources catalog and compatible Android launcher setups.

## System Requirements

| Component | Details |
| --- | --- |
| Platform | Android |
| Architecture | ARM64 / AArch64 (`android-arm64`) |
| Minecraft | Bedrock 1.26.70 (the 26.70 update) |
| Side | Client only |
| Launchers | LeviLauncher / LeviLaunchroid (LeviLauncher Android) |
| Package format | `.mcmod` (catalog install) |

### Solo and multiplayer limits

- **Solo worlds:** full functionality.
- **Multiplayer servers:** usable with caution. Your player stays at its original position and selected gameplay packets are blocked, but attack and interaction suppression is not complete, and server anti-cheat plugins may flag freecam movement. Use at your own risk on servers.

### Not supported

- Bedrock versions other than 1.26.70 (the 26.70 update)
- Anything except Android ARM64 (no Windows DLL, no x64, no iOS)
- Server-side installation
- Launchers other than LeviLauncher / LeviLaunchroid
- Complete attack / interaction suppression while Freecam is active (planned)

## Installation

1. Download `Freecam.mcmod` from the [Releases](https://github.com/GamingPrince76/Levi-Freecam/releases) section — or use **Install → Install with LeviLauncher** from the mod's LeviMC Resources page.
2. Import the package into a compatible LeviLauncher or LeviLaunchroid setup and enable the mod.
3. Launch Minecraft Bedrock 1.26.70 and enter a test world.
4. Activate Freecam and try your controls.

## Settings & Controls

- Enable or disable the mod in the launcher's mod list before launching the game.
- Move the freed camera with the directional controls; move it up and down with the vertical controls.
- While Freecam is active, your player stays at its original position and selected gameplay packets are blocked.
- This release has no configuration file.

## Troubleshooting

- **The package imports but nothing changes in game:** make sure the game build is Bedrock 1.26.70 on Android ARM64 and that the mod shows as enabled in your launcher.
- **The camera does not move:** enter a world first, then activate Freecam, and check that another camera or rendering mod is not conflicting.
- **Multiplayer oddities (rubber-banding, wrong player position):** only selected gameplay packets are blocked — see the solo and multiplayer limits above.
- **Crashes on launch:** disable other native mods to find a conflict, then re-enable them one by one.

## The Road Ahead

This is only the beginning. Future improvements may include:

- 🎯 Improved attack and interaction suppression
- 🎥 Smoother camera control
- 👤 Player dummy or replica at the original position
- 🧭 Further camera and rotation refinements
- ✨ Additional Freecam features

## Credits

- Designed and developed by **GamingPrince76**.
- Built for the Levi ecosystem — LeviLauncher and LeviLaunchroid.

## Contact

- GitHub Issues: https://github.com/GamingPrince76/Levi-Freecam/issues

## License

All rights reserved. Copyright © 2026 GamingPrince76. No redistribution without permission — see the [LICENSE](LICENSE) file.

---

**Levi Freecam** — Your player stays. Your perspective escapes. Explore beyond the limits.
