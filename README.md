<p align="center">
  <img src="assets/icon_256.png" alt="God of War II Recompiled for Android" width="160">
</p>

<h1 align="center">God of War II Recompiled - Android</h1>

<p align="center">
  <b>God of War II (PS2) as a native Android game - translated and compiled from your own disc on your device.</b>
</p>

<p align="center">
  <a href="https://github.com/almost-drowned-rat/God-of-War-2-Recompiled-Android/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/almost-drowned-rat/God-of-War-2-Recompiled-Android?include_prereleases&label=release"></a>
  <a href="https://github.com/almost-drowned-rat/God-of-War-2-Recompiled/releases/latest"><img alt="PC" src="https://img.shields.io/github/v/release/almost-drowned-rat/God-of-War-2-Recompiled?include_prereleases&label=pc"></a>
  <img alt="Open beta" src="https://img.shields.io/badge/status-open%20beta-orange">
  <img alt="Android 10+ arm64" src="https://img.shields.io/badge/platform-Android%2010%2B%20arm64-informational">
  <img alt="Vulkan 1.1+" src="https://img.shields.io/badge/renderer-Vulkan%201.1%2B-red">
  <a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/licence-GPL--3.0-green"></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#play-in-three-steps">Play in three steps</a> ·
  <a href="#status">Download</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#building-from-source">Building</a> ·
  <a href="https://github.com/almost-drowned-rat/God-of-War-2-Recompiled">PC version</a>
</p>

The Android port of [God of War II Recompiled](https://github.com/almost-drowned-rat/God-of-War-2-Recompiled), the
static recompilation of *God of War II* (PlayStation 2, Europe/PAL, SCES-54206). One app: you choose your own disc
image, the game is translated and compiled **on your device** once, and then it plays - with a gamepad, a handheld's
own controls or touch buttons.

> **Open beta - 60 FPS is not possible yet.** The game runs, but not yet at a steady 60 FPS on Android: in heavy
> scenes it drops below full speed. Making it faster on ARM is the next big step. Expect bugs - reports are welcome.

> **A Turnip driver is required.** With the phone's own Adreno driver the screen stays black. Use the app with a
> **Turnip** driver (Mesa's open Vulkan driver for Adreno GPUs) - tested with **purple-turnip T30**
> ([`turnip_mrpurple_T30-toasted.adpkg.zip`](https://github.com/MrPurple666/purple-turnip/releases/tag/vturnip_mrpurple_T30-toasted.adpkg),
> Mesa Turnip 26.3.0, Vulkan 1.4.359, by MrPurple666). Download that file to your device and choose it in the setup
> or in the BACK menu. The driver is not part of the app.

> This project contains **no game data, no game code and no keys**. You need your own copy of the game (Europe/PAL
> disc image). The app never contains any of the game's code: it is built on your device from your own disc.

> **AI disclosure:**  AI assistance yes (Claude Code by Anthropic).

> **Tested on one device.** I have tested this port only on an AYN Odin 2 Portal (Snapdragon 8 Gen 2, Adreno 740).
> Other devices may work, but I could not test them; reports are welcome.

## Highlights

| | | |
|---|---|---|
| ⚙️ | **Native, no emulator** | - the PS2's program translated to C++<br>- its vector units and the sound processor translated too<br>- compiled for arm64<br>- the picture drawn with Vulkan |
| 💿 | **Built from your own disc** | - your Europe/PAL disc image, `.iso` or `.chd`<br>- translated and compiled on the device<br>- the app carries no game code<br>- the first start about 10 minutes on a Snapdragon 8 Gen 2, once<br>- every later start goes straight into the game<br>- your disc image is only read, never changed or deleted |
| 📱 | **Made for Android** | - always landscape<br>- one setup screen: disc image and graphics driver<br>- the screen stays on during the setup<br>- **Quit** asks first, then stops cleanly<br>- updates install over the previous version and keep your saves |
| 🖥️ | **Graphics driver** | - a Turnip package (`.adpkg.zip`) from a file<br>- up to 5 packages kept<br>- switched in the BACK menu<br>- no driver comes with the app |
| 🧰 | **RECOMP OPTIONS** | - the PC port's settings, in the game's own OPTIONS menu<br>- resolution, aspect ratio, antialiasing, upscaling<br>- V-sync, FPS, frame time, game speed<br>- BETTER SHADOWS, NATURAL SHADOWS, BLOOD STAYS |
| 🌍 | **Languages** | - English, French, German, Italian, Spanish and Russian (texts and voices)<br>- chosen in OPTIONS |
| 👆 | **Touch buttons** | - a full DualShock 2 on the screen<br>- move, resize (with snap to grid) or hide single buttons<br>- opacity, a floating or a fixed left stick, stick sensitivity<br>- they hide while a gamepad is used |
| 🎮 | **Gamepads** | - gamepads and a handheld's own controls out of the box<br>- as a DualShock 2<br>- with rumble |
| ⬅️ | **BACK menu** | - slides in from the left<br>- Controls, Graphics driver, About and licences<br>- Import / Export: saves, log, boot animation<br>- Exit game |

## Play in three steps

1. **Download** [`GoW2-Recompiled-Android.apk`](https://github.com/almost-drowned-rat/God-of-War-2-Recompiled-Android/releases/latest/download/GoW2-Recompiled-Android.apk) from the [latest release](https://github.com/almost-drowned-rat/God-of-War-2-Recompiled-Android/releases/latest) and install it.
2. **Start the app, pick your disc image** - *God of War II* (Europe/PAL, SCES-54206) as `.iso` or `.chd` - **and a Turnip driver**.
3. **Tap Install and wait once** - about 10 minutes on a Snapdragon 8 Gen 2 - then tap **Play**. Every later start goes straight into the game.

---

## Status

**v0.1.0 - open beta.** The first Android version. Based on
[God of War II Recompiled v0.5.2](https://github.com/almost-drowned-rat/God-of-War-2-Recompiled/releases/tag/v0.5.2)
(Windows / Linux) and the toolkit [ps2recomp-option-p](https://github.com/almost-drowned-rat/ps2recomp-option-p)
`acf8429`, plus the Android parts (setup screen, touch buttons, BACK menu, graphics driver). The app has its own
version numbers; every release names the PC version it is based on.

**60 FPS is not possible yet.** On ARM some of the PC port's fast paths are still missing, so the game drops below
full speed in heavy scenes. Lower the render resolution (RECOMP OPTIONS > DISPLAY) if the graphics chip is the limit.

Updates install over the previous version and keep your saves. To get them automatically, add this repository to
[Obtainium](https://github.com/ImranR98/Obtainium) (`https://github.com/almost-drowned-rat/God-of-War-2-Recompiled-Android`).

| Device | Chip / GPU | Driver | Result |
|---|---|---|---|
| AYN Odin 2 Portal (Android 13) | Snapdragon 8 Gen 2 / Adreno 740 | purple-turnip T30 | runs; first start ~10 min; not yet a steady 60 FPS |
| AYN Odin 2 Portal (Android 13) | Snapdragon 8 Gen 2 / Adreno 740 | the system driver | black screen |

## Requirements

| | Android |
|---|---|
| System | Android 10+, arm64 |
| Graphics | a **Turnip** driver on Snapdragon (Adreno); Vulkan 1.3, or 1.1 / 1.2 with dynamic rendering and extended dynamic state |
| Game | your *God of War II* (Europe/PAL, SCES-54206) disc image, `.iso` or `.chd` |
| Storage | about 26 GB free during the first start from a `.chd` (about 18 GB from an `.iso`), about 8 GB after it |
| First start | about 10 minutes on a Snapdragon 8 Gen 2, once |

During the first start the image is copied in, a `.chd` is turned into an `.iso`, and the disc is unpacked; the
copies are deleted again. The build uses as many processor cores as the memory allows (about 1.4 GB each): less RAM
only makes the first start slower.

## Controls

- **Gamepads** and a handheld's own controls work out of the box, as a DualShock 2, with rumble.
- **Touch:** DualShock 2 buttons on the screen (sticks, D-pad, the four face buttons, L1 / L2 / R1 / R2, START /
  SELECT). They hide while a gamepad is used (a box in BACK > Controls > Controllers).
- **BACK** opens a menu that slides in from the left:
  - **Back to the game**
  - **Controls** - **Controllers** (the connected ones, touch controls on / off and hidden while a controller is
    used), **Edit touch controls** (button size: move and resize single buttons, snap to grid, grid size, size of all
    buttons; opacity, show or hide single buttons, stick position floating / fixed, stick sensitivity), **Reset touch
    layout**
  - **Graphics driver** - the system driver or up to 5 kept Turnip packages
  - **About and licences**
  - **Import / Export** - **Saves** (export / import), **Export log**, **Boot animation**
  - **Exit game** (asks first)

## Your files

```
/storage/emulated/0/Android/data/io.github.almostdrownedrat.gow2/files/
  memcard/          your saves
  pc_settings.ini   your settings
  game/             your disc, unpacked
  data/logs/        the logs (setup.log: the first start) - please attach them to a bug report
```

**Uninstalling the app deletes this folder too** - back up your saves first (BACK > Import / Export > Saves > Export).

## Troubleshooting

| What you see | What to do |
|---|---|
| "App not installed" | the app needs Android 10+ on arm64 |
| "That image is not the God of War II (Europe) disc" | choose the Europe/PAL image (SCES-54206) |
| "Not enough free storage" | free the amount the message names, or use an `.iso` instead of a `.chd` (needs less room) |
| The setup stops with "... failed" | the message names the step; `files/data/logs/setup.log` (see *Your files*) has the details - please open an issue with it |
| Black screen in the game | choose a Turnip driver (BACK > Graphics driver); the system driver shows no picture |
| Slow in heavy scenes | expected in this beta; a lower render resolution helps when the graphics chip is the limit |

## Building from source

- The app: `packaging/android` (Gradle; `jni/` holds the app's native parts: the Vulkan driver loader shim, the touch
  pad, and the small launchers for the on-device Python, linker and the game's disc unpacker).
- The first-start kit inside the APK (`assets/setup`): made by `packaging/android/make_setup_assets.py` from the PC
  release's payload, the toolkit built for Android with the NDK (`games/gow2/port` with the NDK's CMake toolchain),
  an LLVM toolchain that runs on Android, the NDK's sysroot and libc++, and python.org's CPython for Android.

## Credits and licences

- Everything listed in the [PC port's credits](https://github.com/almost-drowned-rat/God-of-War-2-Recompiled#credits-and-licences).
- On Android also: LLVM / clang / lld (Apache-2.0 with LLVM exception), the Android NDK's sysroot and libc++
  (Apache-2.0 with LLVM exception / BSD), CPython (PSF License), libadrenotools (BSD-2-Clause). The licence texts are
  in the APK (`assets/licenses`) and in the app (BACK > About and licences).

This project is licensed under the GNU General Public License v3.0 (see `LICENSE`).

*God of War* is a trademark of its owners. This project is not affiliated with, endorsed by or sponsored by the
game's publisher or developer.
