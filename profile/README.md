# hellwand

Open source tools for Linux desktops and home labs.

## TasmoFleet

A fleet manager for [Tasmota](https://tasmota.github.io/) devices: backups and restore, a settings policy
with one-click compliance, safe bulk firmware updates, MQTT, notifications and SSO. Self-hosted, no cloud.

Optional: **tasmofleet-builder**, a container that builds your own Tasmota images from your build files
(user_config_override.h, PlatformIO settings, CA headers) and hands them to TasmoFleet for the update. Off unless you set it up.
[Builder docs](https://github.com/hellwand/tasmofleet/blob/main/docs/firmware-builder.md)

[Website](https://hellwand.github.io/tasmofleet/) · [Live demo](https://hellwand.github.io/tasmofleet/demo/) ·
[Repository](https://github.com/hellwand/tasmofleet) · [Releases](https://github.com/hellwand/tasmofleet/releases) ·
[Discussions](https://github.com/hellwand/tasmofleet/discussions)

## Nova

A native Android client for Unraid NAS servers, built with Kotlin and Jetpack Compose. Available on F-Droid and as
GitHub releases.

[Website](https://hellwand.github.io/nova/) · [Repository](https://github.com/hellwand/nova) ·
[Releases](https://github.com/hellwand/nova/releases) ·
[F-Droid](https://f-droid.org/packages/io.github.nofuturekid.nova/) · [Issues](https://github.com/hellwand/nova/issues)

## OBSBOT on Linux

Tools to control OBSBOT webcams on Linux, tested with the Tiny 2 Lite.

**obsbot4linux**: the command-line tool and the background service (daemon) that talks to the camera. Tracking,
framing, zoom, presets, picture and audio settings from the terminal.\
[Website](https://hellwand.github.io/obsbot4linux/) · [Repository](https://github.com/hellwand/obsbot4linux) ·
[Releases](https://github.com/hellwand/obsbot4linux/releases)

**OBSBOT Control**: the widget for the Dux desktop shell, built on obsbot4linux. The same controls in the bar, with a
live preview.\
[Repository](https://github.com/hellwand/obsbot4linux-dux) · [Releases](https://github.com/hellwand/obsbot4linux-dux/releases)

**obsbot4linux-updater**: installs official OBSBOT firmware on the camera from Linux, without OBSBOT Center or
Windows. Works with or without obsbot4linux running. Unofficial: a failed update can leave the camera unusable.\
[Firmware updates](https://hellwand.github.io/obsbot4linux/#firmware) ·
[Repository](https://github.com/hellwand/obsbot4linux-updater)

Unofficial community tools, not affiliated with the camera's maker. OBSBOT is a trademark of its owner.
