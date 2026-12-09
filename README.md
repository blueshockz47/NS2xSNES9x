# NS2xSNES9x

<p align="center">
  <img src="icon.jpg" alt="NS2xSNES9x app icon" width="192" />
</p>

A Super Nintendo emulator for Nintendo Switch 2, powered by Snes9x. Runs from hbmenu under kaiHEN.

[**Download v1.3.0 (ZIP)**](https://github.com/blueshockz47/NS2xSNES9x/releases/download/v1.3.0/NS2xSNES9x-v1.3.0.zip) · [Source ZIP](https://github.com/blueshockz47/NS2xSNES9x/releases/download/v1.3.0/NS2xSNES9x-v1.3.0-SOURCE.zip) · [Release notes](https://github.com/blueshockz47/NS2xSNES9x/releases/tag/v1.3.0) · [Install](#install) · [Report an issue](https://github.com/blueshockz47/NS2xSNES9x/issues)

## What's new in v1.3.0

- Faster library navigation and persistent selection.
- Asynchronous cover loading and more responsive NAS browsing.
- Liquid Glass interface, offline cheats and existing save support retained.
- Version synchronized in Credits, launcher metadata and release source.

Native compilation and host checks passed according to the release notes. Hardware validation of the rebuilt app is still pending.

## Install

1. Download the install ZIP above and copy its `switch` folder to the SD card root. The app goes at `/switch/NS2xSNES9x/NS2xSNES9x.nro`.
2. Put your own SNES games in `/roms/snes/` or add a custom folder in the app. Supported local formats: `.sfc`, `.smc`, `.fig`, `.swc` and compatible ZIP archives.
3. Launch **NS2xSNES9x** from hbmenu. Press **A** to play, **Y** for Settings, and **ZL + ZR** in-game for the emulator menu on a full controller.

**Updating?** Back up the app folder and replace only the NRO. Keep your saves, settings and cover art.

## Features and controls

| Feature | How to use it |
| --- | --- |
| **Liquid Glass-inspired library** | Press **+** to switch between List and Grid. Tap the search bar for the native keyboard. Other menus use the controller. |
| **NAS library (SMB 2/3)** | Open **Settings → SMB**, enter your NAS IPv4 address, share and read-only account, then select **Save and connect**. **SD** and **SMB** badges identify the source. |
| **Two players, two sideways Joy-Con** | Choose **Settings → Pair two Joy-Con** and press **SL + SR** on each separately, in player order. Then select a game's local two-player mode. If needed, pair through **HOME → Controllers → Change Grip/Order** instead. |
| **Offline cheats and Game Genie** | Open **Cheats** in the in-game menu. Choose a built-in cheat matched to your ROM or enter a Game Genie code manually. Cheats start off. |
| **Steadier playback defaults** | Native game timing, 48 kHz stereo output and a larger audio buffer. Demanding optional settings are off by default. |
| **Cleaner header** | The version is shown in **Settings → Credits**, not at the top of the library. |

For a quick two-player check, try **Super Mario Kart → 2 Player Game → Battle Mode**. On a single sideways Joy-Con, **SL + SR + stick click** opens the in-game menu.

SMB is optional and read-only. It browses standalone games in one folder; remote ZIPs are not supported. Use a dedicated account on a trusted LAN. Its password is stored in `smb.conf` on your SD card, so keep that file private.

## Cover art and saves

Put PNG or JPEG covers (up to 1024 × 1024) in `/switch/NS2xSNES9x/covers/`, then use **Settings → Cover Art → Scan Cover Art**. Match the filename to the game if automatic matching misses it.

The emulator includes save states, SRAM backups, favourites, recent games and per-game settings. No games or commercial artwork are bundled.

## Feedback and credits

For a bug report, include the app version, game, settings and steps to reproduce it in a [GitHub issue](https://github.com/blueshockz47/NS2xSNES9x/issues).

Developed by **blueshockz47**, based on [Rodpad's SW2SNES](https://github.com/Rodpad/SW2SNES). Thanks to the Snes9x, devkitPro, ouncebrew and kaiHEN contributors.

The frontend is [MIT-licensed](LICENSE). The [Snes9x core license](licenses/snes9x-LICENSE.txt) restricts use and distribution to non-commercial purposes. See [licenses/](licenses/) for third-party notices.

## Support and other projects

Check out [NS2xPCSX](https://github.com/blueshockz47/NS2xPCSX-Enhanced) for PlayStation games on Switch 2.

NS2xSNES9x is distributed for non-commercial use under the applicable core license.

If you’d like to support future development and Switch 2 hardware testing, you can buy me a coffee.

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/blueshockz47)
