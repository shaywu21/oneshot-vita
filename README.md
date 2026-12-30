# OneShot (2014) for PS Vita

A PS Vita release of the 2014 freeware edition of OneShot, originally developed using RPG Maker 2003.

This release runs as a standalone LiveArea application using the official EasyRPG Player 0.8.1 Vita executable. It is based on the original [BlackCatRepo Vita port](https://github.com/BlackCatRepo/Oneshot-2014-PS-Vita), with an updated engine and changes to the package and audio files.

## Download

Get the latest VPK from the [Releases page](../../releases/latest).

**File:** `Oneshot-Vita-0.8.1.vpk`

| Property | Value |
|---|---|
| Title ID | `ONESHOT04` |
| App version | `02.01` |
| Engine | EasyRPG Player 0.8.1 |
| Engine release date | 2025-04-15 |
| Save location | `ux0:/data/ONESHOT04` |
| Status | Boots and playable. Full playthrough not yet tested. |

### Package details

| Property | Value |
|---|---:|
| Compressed size | 31.73 MB (33,274,560 bytes) |
| Uncompressed size | 34.33 MB (36,002,554 bytes) |
| Files | 336 |
| VPK SHA-256 | `b463ae9a6d8e961f5c910c961b8dce99f26e9709b3c6cf56c91065025da2459e` |
| `eboot.bin` SHA-256 | `7f19aa15bc2d7a5eeda1e2e347a64e8f1968f22fc2873ec5a985df8e12e01b99` |

## Changes

Compared with the May 2024 Vita release:

- Updated EasyRPG Player to the official 0.8.1 release.
- Removed the unused Windows `RPG_RT.exe`.
- Optimized oversized WAV sound effects.
- Reduced the VPK size from 202.30 MB to 31.73 MB, an 84.3% reduction.

The original package was 212,122,146 bytes. This release is approximately 170.56 MB smaller.

### Audio

The package contains 19 OGG music tracks and 72 WAV sound effects.

71 WAV files use 44.1 kHz, 16-bit mono PCM. `Sound/pc_granted.wav` uses 22.05 kHz, 16-bit mono PCM.

## Requirements

- PlayStation Vita or PlayStation TV
- Custom firmware, such as HENkaku or Ensō
- VitaShell
- Approximately 80 MB of free space on `ux0:` during installation

PSVshell is optional. Setting the CPU clock to 500 MHz may help with performance.

## Installation

1. Download the VPK from the [Releases page](../../releases/latest).
2. Transfer the VPK to your PS Vita.
3. Open VitaShell, locate the VPK, and press Cross to install it.

### Updating

The application uses the Title ID `ONESHOT04`, which is also used by the original Vita port. You can install this release over an existing installation.

Save data is stored at:

`ux0:/data/ONESHOT04`

Back up your saves before uninstalling or replacing an existing installation. Save compatibility has not been fully tested.

## Controls

| Input | Action |
|---|---|
| D-pad / Left Stick | Move |
| Cross | Confirm / Interact |
| Circle | Cancel / Open inventory |
| Square | Remove item from hand |
| Triangle / Right Stick | Fast travel |
| R1 | Cycle screen stretch modes |
| L1 | Toggle FPS counter |

## Performance and troubleshooting

If you experience frame drops or audio stuttering, try setting the CPU clock to 500 MHz using PSVshell.

EasyRPG Player logs are stored at:

`ux0:/data/easyrpg-player/EasyRPG-Player.log`

Crash dumps may be found in:

`ux0:/data/`

## Bug reports

Please open a GitHub Issue if you encounter a problem. Include the following information when possible:

- What happened and where it happened
- Steps to reproduce the issue
- What you expected to happen
- Vita or PSTV model and firmware version
- Installed plugins and overclock settings
- EasyRPG Player log
- Save file, if relevant
- `psp2core` crash dump, if one was generated

GitHub Issues supports file attachments. You can drag and drop logs, screenshots, save files, and crash dumps into the issue. If a file is rejected, try putting it in a ZIP archive.

Please only attach files relevant to the problem. There is no need to upload your entire `ux0:/data` directory.

## Build information

The package was assembled using the original OneShot 2014 game data and the packaging structure from the original Vita port.

The following changes were made:

1. Extracted the game data, artwork, `titleid.txt`, `RPG_RT.ini`, and `touch_ui.png`.
2. Replaced the original engine executable with the official EasyRPG Player 0.8.1 Vita `eboot.bin`, downloaded from the [official release](https://github.com/EasyRPG/Player/releases/tag/0.8.1).
3. Removed `RPG_RT.exe`.
4. Converted 43 oversized stereo and 88.2/48 kHz WAV sound effects to 44.1 kHz, 16-bit mono PCM using FFmpeg.
5. Kept all 19 OGG tracks, game maps, database files, graphics, and `touch_ui.png`.
6. Updated `param.sfo`.
7. Repacked the VPK using DEFLATE level 9.
8. Checked ZIP CRCs and SHA-256 hashes.

The game data contains 65 map files, with filenames ranging from `Map0001.lmu` to `Map0066.lmu`. It also includes `RPG_RT.ldb` and `RPG_RT.lmt`.

The application metadata is configured as follows:

| Field | Value |
|---|---|
| `TITLE_ID` | `ONESHOT04` |
| `TITLE` | `Oneshot` |
| `APP_VER` | `02.01` |

Save data is stored at `ux0:/data/ONESHOT04`, with a 1 MB save-data quota.

The included `touch_ui.png` is byte-identical to the version included with official EasyRPG Player 0.8.1.

## Licenses

### EasyRPG Player

This release uses the official EasyRPG Player 0.8.1 Vita executable.

- [EasyRPG Player repository](https://github.com/EasyRPG/Player)
- [Official 0.8.1 release](https://github.com/EasyRPG/Player/releases/tag/0.8.1)
- [Version 0.8.1 source code](https://github.com/EasyRPG/Player/tree/0.8.1)
- [GPL-3.0 license](https://github.com/EasyRPG/Player/blob/0.8.1/COPYING)

EasyRPG Player is licensed under GPL-3.0. Refer to the official repository for its source code and applicable build materials.

### Other tools

- **FFmpeg:** Audio conversion
- **VitaSDK:** PS Vita homebrew development
- **VitaShell:** File management, by TheFlow

These tools remain subject to their respective licenses.

## Credits

- **OneShot (2014):** Eliza Velasquez and NightMargin (Casey Gu), with original concept involvement from GIRakaCHEEZER.
- **Newko Mod Niko sprites:** Portability base by foxfan-e and cmaster25.
- **Original PS Vita port:** BlackCatRepo.
- **EasyRPG Player:** EasyRPG Team.
- **VitaSDK:** VitaSDK contributors.
- **VitaShell:** TheFlow.
- **FFmpeg:** FFmpeg contributors.

## Disclaimer

OneShot and its associated intellectual property belong to their respective rights holders. This is an unofficial, non-commercial community release and is not affiliated with or endorsed by the original creators.

This repository contains the Vita package and related packaging work. It does not claim ownership of the original game or third-party assets. No commercial Steam or World Machine Edition assets are included.

The original 2014 freeware edition's assets remain the property of their respective rights holders. Its freeware status does not automatically grant permission to redistribute those assets.

## License

My own packaging scripts and documentation are released under the MIT License.

Third-party software, binaries, and game assets remain subject to their respective licenses and rights holders' terms. EasyRPG Player is licensed under GPL-3.0.
