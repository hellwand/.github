<p align="center">
  <a href="https://hellwand.github.io/"><img src="https://hellwand.github.io/assets/hellwand.svg" width="112" height="112" alt="hellwand"></a>
</p>

<h1 align="center">hellwand</h1>

<p align="center">
  <strong>Open source tools for Linux desktops and home labs.</strong><br>
  Self-hosted, no cloud, tested on real hardware.
</p>

<p align="center">
  <a href="https://hellwand.github.io/">Website</a> ·
  <a href="#how-we-build">How we build</a> ·
  <a href="#tasmofleet">TasmoFleet</a> ·
  <a href="#nova">NOVA</a> ·
  <a href="#obsbot-on-linux">OBSBOT on Linux</a> ·
  <a href="#8bitdo4linux">8bitdo4linux</a>
</p>

---

## How we build

- **Your network, your data.** No cloud accounts and no relays: the tools talk to your own devices and servers.
- **Nothing changes on its own.** Background work only reads. A setting, an update or a flash happens when you start it.
- **Tested on real hardware.** Support levels say what was checked on a real unit, and the evidence is written down.
- **Verifiable releases.** Signed commits, checksums and pinned signing keys tie every download to its source.

---

## <img src="https://hellwand.github.io/tasmofleet/assets/favicon.svg" width="28" height="28" alt=""> TasmoFleet

**Back up, check and update your [Tasmota](https://tasmota.github.io/) devices from one place, on your own server.**
Backups with diff and restore, a settings policy with one-click compliance, guarded bulk firmware updates, MQTT,
notifications and single sign-on. One Go binary, self-hosted, no cloud.

[![Release](https://img.shields.io/github/v/release/hellwand/tasmofleet?sort=semver&label=release&color=1f63a8)](https://github.com/hellwand/tasmofleet/releases)
[![Docker Hub pulls](https://img.shields.io/docker/pulls/nofuturekid/tasmofleet?logo=docker&logoColor=white&color=1f63a8)](https://hub.docker.com/r/nofuturekid/tasmofleet)
[![License: AGPL-3.0-or-later](https://img.shields.io/github/license/hellwand/tasmofleet?color=1f63a8)](https://github.com/hellwand/tasmofleet/blob/main/LICENSE)

<a href="https://hellwand.github.io/tasmofleet/"><img src="https://hellwand.github.io/tasmofleet/assets/dashboard.png" width="760" alt="The TasmoFleet dashboard: fleet state, devices that need attention and recent transactions"></a>

Optional: **tasmofleet-builder**, a container that builds your own Tasmota images from your build files
(`user_config_override.h`, PlatformIO settings, CA headers) and hands them to TasmoFleet for the update. Off unless you set it up
([builder docs](https://github.com/hellwand/tasmofleet/blob/main/docs/firmware-builder.md)).

**[Website](https://hellwand.github.io/tasmofleet/)** · [Live demo](https://hellwand.github.io/tasmofleet/demo/) ·
[Repository](https://github.com/hellwand/tasmofleet) · [Releases](https://github.com/hellwand/tasmofleet/releases) ·
[Discussions](https://github.com/hellwand/tasmofleet/discussions)

## <img src="https://hellwand.github.io/nova/favicon.svg" width="28" height="28" alt=""> NOVA

**Your Unraid® server in your pocket.** A native Android client for Unraid NAS servers, built with Kotlin and
Jetpack Compose: array health, containers, VMs and live system metrics, through the official Unraid API over your own
network.

[![Release](https://img.shields.io/github/v/release/hellwand/nova?sort=semver&label=release&color=0a6e57)](https://github.com/hellwand/nova/releases/latest)
[![F-Droid](https://img.shields.io/f-droid/v/io.github.nofuturekid.nova?logo=fdroid&logoColor=white&color=0a6e57)](https://f-droid.org/packages/io.github.nofuturekid.nova/)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-0a6e57?logo=android&logoColor=white)](https://github.com/hellwand/nova/releases)
[![License: GPL-3.0](https://img.shields.io/github/license/hellwand/nova?color=0a6e57)](https://github.com/hellwand/nova/blob/main/LICENSE)

<a href="https://hellwand.github.io/nova/"><img src="https://hellwand.github.io/nova/assets/screenshots/1.png" width="180" alt="NOVA Overview: array capacity, CPU, memory and network"></a>
<a href="https://hellwand.github.io/nova/"><img src="https://hellwand.github.io/nova/assets/screenshots/3.png" width="180" alt="NOVA Docker tab: containers with status and image updates"></a>
<a href="https://hellwand.github.io/nova/"><img src="https://hellwand.github.io/nova/assets/screenshots/5.png" width="180" alt="NOVA container details: update, restart, stop and Web UI"></a>

**[Website](https://hellwand.github.io/nova/)** · [F-Droid](https://f-droid.org/packages/io.github.nofuturekid.nova/) ·
[Repository](https://github.com/hellwand/nova) · [Releases](https://github.com/hellwand/nova/releases) ·
[Issues](https://github.com/hellwand/nova/issues)

## <img src="https://hellwand.github.io/obsbot4linux/assets/favicon.svg" width="28" height="28" alt=""> OBSBOT on Linux

**Control OBSBOT webcams on Linux**, tested with the Tiny 2 Lite: tracking, framing, zoom, presets, picture and audio,
from the terminal or from your desktop bar.

<a href="https://hellwand.github.io/obsbot4linux/"><img src="https://hellwand.github.io/obsbot4linux/assets/widget-popout.png" width="560" alt="The OBSBOT Control widget: preview, framing controls and tracking modes"></a>

| Tool | What it does | Latest |
| --- | --- | --- |
| **[obsbot4linux](https://github.com/hellwand/obsbot4linux)** | The command line and the background service (daemon) that talks to the camera. | [![Release](https://img.shields.io/github/v/release/hellwand/obsbot4linux?sort=semver&label=&color=b85200)](https://github.com/hellwand/obsbot4linux/releases) |
| **[OBSBOT Control](https://github.com/hellwand/obsbot4linux-dux)** | The widget for the Dux desktop shell, built on obsbot4linux: the same controls in the bar, with a live preview. | [![Release](https://img.shields.io/github/v/release/hellwand/obsbot4linux-dux?sort=semver&label=&color=b85200)](https://github.com/hellwand/obsbot4linux-dux/releases) |
| **[obsbot4linux-updater](https://github.com/hellwand/obsbot4linux-updater)** | Installs official OBSBOT firmware from Linux, without OBSBOT Center or Windows. Works with or without obsbot4linux running. **Unofficial: a failed update can leave the camera unusable.** | [![Release](https://img.shields.io/github/v/release/hellwand/obsbot4linux-updater?sort=semver&label=&color=b85200)](https://github.com/hellwand/obsbot4linux-updater/releases) |

**[Website](https://hellwand.github.io/obsbot4linux/)** · [Install](https://hellwand.github.io/obsbot4linux/#install) ·
[Firmware updates](https://hellwand.github.io/obsbot4linux/#firmware) · [Issues](https://github.com/hellwand/obsbot4linux/issues)

## <img src="https://hellwand.github.io/8bitdo4linux/assets/favicon.svg" width="28" height="28" alt=""> 8bitdo4linux

**Configure 8BitDo controllers on Linux, without the vendor's Windows software**, first model the Ultimate 2 Wireless:
battery in UPower, three profiles with button mapping (back paddles included), sticks, lighting and calibration, from a
desktop app or the command line.

[![Release](https://img.shields.io/github/v/release/hellwand/8bitdo4linux?sort=semver&label=release&color=6b3fb4)](https://github.com/hellwand/8bitdo4linux/releases)
[![License: GPL-3.0-or-later](https://img.shields.io/github/license/hellwand/8bitdo4linux?color=6b3fb4)](https://github.com/hellwand/8bitdo4linux/blob/main/LICENSE)

<a href="https://hellwand.github.io/8bitdo4linux/"><img src="https://hellwand.github.io/8bitdo4linux/assets/buttons.png" width="560" alt="The 8bitdo4linux app in a dark theme: the Buttons page with the controller picture and the list of buttons"></a>

**[Website](https://hellwand.github.io/8bitdo4linux/)** · [Install](https://hellwand.github.io/8bitdo4linux/#install) ·
[Repository](https://github.com/hellwand/8bitdo4linux) · [Releases](https://github.com/hellwand/8bitdo4linux/releases) · [Issues](https://github.com/hellwand/8bitdo4linux/issues)

---

<sub>Unofficial community tools. Tasmota, Unraid®, OBSBOT and 8BitDo are trademarks of their owners; hellwand is not
affiliated with them.</sub>
