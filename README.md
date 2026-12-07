# sixmoon 2

**sixmoon 2** is **srmoon**'s compatibility layer that runs Xbox Series games on PC, from your own dump. It is the new generation of [sixmoon](https://github.com/srmooon/sixmoon): a new engine underneath, with everything from sixmoon on top.

This repository is the project's showcase and release page. The code lives on the project's own host:

- **Code:** https://git.gtahub.st/Srmoon/sixmoon
- **Download:** `sixmoon-setup.exe` from this repository's [Releases](https://github.com/srmooon/sixmoon2/releases/latest). It is only the installer: it fetches the newest sixmoon 2 from the project's own releases at https://git.gtahub.st/Srmoon/sixmoon/releases and installs it.
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): report bugs, ask for help, follow the news and talk to srmoon directly.

Each new version is listed in this repository's Releases with its notes.

![sixmoon 2 launcher](launcher.png)

## Numbers

Same save, RTX 5090 + Ryzen 9 9950X3D, NVIDIA only:

| | sixmoon 1.3 | sixmoon 2.0 |
|---|---|---|
| 1440p, DLSS Quality, no frame generation | 34 fps | **55 fps** |
| 4K output, DLSS Quality, no frame generation, ray tracing on | | **37.8 fps** |
| game RAM | 27 GB | **~10 GB** |
| video memory (4K) | | **~10 GB** |

## What it has

- **Much faster and much less memory** than sixmoon 1.x.
- **The game's own ray tracing:** shadows, reflections, light and water. The F1 LIGHT tab drives it.
- **Shaders are prepared before the game opens**, in a progress window, so the game never stops to make them. The first start of each version takes a while (33 min from scratch on the test PC); later ones, seconds.
- **In-game menu (F1)**, F3 performance panel, **cheats** on F4, **achievements** (the notification shows the achievement's name and picture), F8 to mark bugs, Send log, Discord status.
- **Launcher:** settings, modes (Quality, Balanced, Performance, Max performance, Portwatch test), controls with DualSense options, saves, mods, achievements and cheats pages, updates itself.
- **DLSS and frame generation** (NVIDIA).
- **Your saves:** on its first start, sixmoon 2 copies sixmoon 1.x's saves; 1.x keeps its own untouched. Both can be installed side by side.

## Requirements

- An NVIDIA graphics card (RTX recommended). AMD and Intel cards are not supported.
- Windows 10/11, 64-bit.
- Your own dump of the game.

## Process name

`sixmoon.exe`
