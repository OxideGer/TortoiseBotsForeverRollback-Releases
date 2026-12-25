<div align="center">

![TortoiseBotsForeverRollback: Never rush a tortoise. Not even with an update.](images/banner.png)

### Battle.net only knows forward. TortoiseBotsForeverRollback knows the way back.

Lists every released version of World of Warcraft: Forever and installs the one your server needs, next to your current game.<br>
For players on servers with [TortoiseBotsForever](https://gitlab.com/tortoisebots/TortoiseBotsForever).

![Version](https://img.shields.io/badge/version-1.1.0-93DD84?style=for-the-badge&labelColor=081512)
![Platforms](https://img.shields.io/badge/Windows_•_Linux_•_macOS-6FA8FF?style=for-the-badge&labelColor=081512)
![Languages](https://img.shields.io/badge/English_•_Deutsch-8FE38A?style=for-the-badge&labelColor=081512)
![License](https://img.shields.io/badge/license-freeware-D0A8FF?style=for-the-badge&labelColor=081512)

**[⬇ Download 1.1.0](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases/tag/v1.1.0)** · [Features](#features) · [Getting started](#getting-started) · [Manual](manual.md) · [Changelog](CHANGELOG.md)

</div>

![Choosing a version](images/versions.png)

## Why

An update arrives, Battle.net installs it, and your server does not accept the new game yet. Battle.net has no button for going back. TortoiseBotsForeverRollback has one, and it takes minutes instead of a full download.

## Features

| | |
|---|---|
| 🐢 **Every version** | The full list of released versions, up to the one Battle.net installed. New ones show up by themselves |
| 🎯 **Knows your server** | Finds the newest TortoiseBotsForever package for ForeverCore at every start, marks each version it accepts and recommends the right one |
| ♻️ **Reuses your game** | Files you already have are copied. Often only a few hundred MB are left to download |
| 🛡️ **Leaves your game alone** | Your installed game is only read. The chosen version gets its own folder |
| ✅ **Checks every file** | Damaged files are fetched again. A finished installation can be checked and repaired |
| 🔁 **Updates in place** | Turns a folder it made into another version. Only changed files are added, no second copy of 50 GB |
| ⏸️ **Stops and continues** | Cancel at any time and pick up where you left off |
| 🎒 **Takes your things along** | Settings and add-ons, if you want. High-resolution textures are optional |

<table><tr>
<td width="50%"><img src="images/ready.png" alt="Summary before the installation"></td>
<td width="50%"><img src="images/progress.png" alt="Running installation"></td>
</tr><tr>
<td align="center"><sub>You see what happens before it happens</sub></td>
<td align="center"><sub>About 4 minutes on the development PC (SSD, game already installed)</sub></td>
</tr></table>

## Getting started

| System | Download | Start |
|---|---|---|
| Windows 10 and 11 (64-bit) | [windows-x64.zip](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases/download/v1.1.0/TortoiseBotsForeverRollback-1.1.0-windows-x64.zip) | `TortoiseBotsForeverRollback.exe`. Not signed, so Windows may ask before the first start |
| Linux (x64, with a desktop) | [linux-x64.tar.gz](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases/download/v1.1.0/TortoiseBotsForeverRollback-1.1.0-linux-x64.tar.gz) | `TortoiseBotsForeverRollback`. Installs the Windows game for Wine or Proton |
| macOS 14 or newer, Apple silicon | [macos-arm64.zip](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases/download/v1.1.0/TortoiseBotsForeverRollback-1.1.0-macos-arm64.zip) | `TortoiseBotsForeverRollback.app`. Not notarized: allow the first start under System Settings › Privacy & Security |
| macOS 14 or newer, Intel | [macos-x64.zip](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases/download/v1.1.0/TortoiseBotsForeverRollback-1.1.0-macos-x64.zip) | same as above |

1. Extract the archive, close the game and Battle.net, start TortoiseBotsForeverRollback.
2. Take the version marked **Recommended** and press **Continue**.
3. Check the summary and press **Install now**.
4. Choose the new folder in your launcher. Do not add it to Battle.net, it would update the game again.

You need the game installed by Battle.net and about 55 GB of free space, 95 GB with high-resolution textures. The [manual](manual.md) has the details.

## Safe by design

- Contains no game files. Everything comes from your own installation or straight from Blizzard's servers.
- No account, no password, no telemetry.
- Old versions are for private servers. Blizzard's own servers expect the current one.

## Status

| | |
|---|---|
| Windows | Version 71427 and a folder updated from 71427 to 71542 played in the world |
| Linux, macOS | The program and its engine pass their tests on real machines. A complete game installed there has not been played yet |

Blizzard may remove old versions at any time. Some files of the versions up to 70685 are already gone.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/TortoiseBotsForeverRollback-Releases/releases) and compare the file with SHA256SUMS.txt.
- If your antivirus reports a file, do not run it. Tell us the file name and the name of the detection on Discord.
- Questions and feedback: [Tortuga Bay Discord](https://discord.gg/TCXVzQW2Dt) · [ForeverCore Discord](https://discord.gg/vXBKZTMGVr)
- Like the app? [Buy me a coffee](https://www.paypal.com/paypalme/tempritscher/1) ☕

Playing on ForeverCore without TortoiseBotsForever? Take the sister app: [ForeverRollback](https://github.com/OxideGer/ForeverRollback-Releases).

More apps: [ForeverLan](https://github.com/OxideGer/ForeverLan-Releases) · [Server Manager](https://github.com/OxideGer/ServerManager-Releases) · [RealmForge](https://github.com/OxideGer/RealmForge-Releases)

## Credits

- App: **Tempritscher (OxideGer)**
- Playerbots: [TortoiseBotsForever](https://gitlab.com/tortoisebots/TortoiseBotsForever) by **Sagiroth** and contributors
- Server: [ForeverCore](https://github.com/Karrz1/ForeverCore) by **Karrz** and contributors
- Version history: [wago.tools](https://wago.tools)

An independent tool, not an official part of these projects.

## License

Free to use, see [LICENSE.txt](LICENSE.txt). Other components: [third-party notices](THIRD-PARTY-NOTICES.txt).

This repository holds downloads and documentation. The source code is not public. "Source code" on the release page only contains these pages.

Unofficial fan project. Not affiliated with, endorsed or sponsored by Blizzard Entertainment. World of Warcraft and Warcraft are trademarks of Blizzard Entertainment, Inc.
