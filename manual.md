# TortoiseBotsForeverRollback

Battle.net always installs the newest version of World of Warcraft: Forever. TortoiseBotsForeverRollback brings back the version your TortoiseBotsForever server needs.

## Start

Extract the archive. Nothing has to be installed.

| System | Start | Note |
|---|---|---|
| Windows 10 and 11 (64-bit) | `TortoiseBotsForeverRollback.exe` | Not signed, so Windows may ask before the first start |
| Linux (x64, with a desktop) | `TortoiseBotsForeverRollback` | Installs the Windows game, which you run with Wine or Proton |
| macOS 14 or newer | `TortoiseBotsForeverRollback.app` | Not notarized. Allow the first start under System Settings › Privacy & Security |

There are two macOS packages: `macos-arm64` for Apple silicon and `macos-x64` for Intel.

## Install an older version

You need the game installed by Battle.net. TortoiseBotsForeverRollback is a way back, not a replacement for Battle.net: it offers no version newer than your installed game.

1. Close the game and Battle.net.
2. Pick a version on the left. "Recommended" is the one the newest TortoiseBotsForever release prefers, "Battle.net" is the one Battle.net installs right now.
3. Check the folders and the game language, then press **Continue**. You see how much is copied and how much is downloaded before anything big happens.
4. Press **Install now**.
5. In your launcher, choose the new folder as the game folder.

**Do not add the new folder to Battle.net.** It would update the game again.

## Update a folder you already have

TortoiseBotsForeverRollback finds the versions it installed earlier. Pick another version and leave **Update the existing folder** ticked: the folder becomes the new version, and only the files that changed are added. Untick it to get a separate copy instead.

- Until everything has arrived, the installed version stays as it is. After a cancelled update it still starts.
- Settings, add-ons and the folder itself stay, also its name. A folder named "WoW Forever 71427" can therefore hold a newer version.
- You can go back the same way. The old files are kept, so hardly anything is downloaded.
- Each update makes the folder a little larger, usually by a few hundred MB. If it grows too much, install a fresh copy and delete the old folder.
- The game installed by Battle.net is still needed, and the new version may not be newer than it. Update the game in Battle.net first if you want to go further.
- This works only for folders made by TortoiseBotsForeverRollback or its sister app, never for the game Battle.net installed.
- The game language stays the one of the folder.

## Good to know

- A new copy needs about 55 GB, with high-resolution textures about 95 GB.
- Most files are copied from your installed game, only the rest is downloaded.
- Checking and repairing a finished copy works without the installed game.
- You can cancel at any time. Choose the same version and folder again to continue.
- Choosing a finished installation again checks every file and repairs damaged ones.
- To remove a version, delete its folder.
- On a Mac you get the macOS game. If you choose a Windows game as the source, for example from a CrossOver bottle, you get the Windows game.
- Old versions are for private servers. Blizzard's own servers expect the current one.
- Blizzard may remove old versions from its servers at any time. Some files of the versions up to 70685 are already gone.

## Which versions does my server accept?

The marks follow the newest TortoiseBotsForever release. Its list of client builds is read at every start, so new server releases show up by themselves.

Is your server older, or a different one? Put a text file named `supported-builds.txt` with one build number per line, the preferred one first, next to the program. It then replaces the online list.

## Privacy

No account, no password, no telemetry. The program connects to Blizzard's download and version servers, to wago.tools for the version history and to GitLab and GitHub for the builds TortoiseBotsForever accepts. The lists read last are stored in a folder named `TortoiseBotsForeverRollback`:

- Windows: `%LOCALAPPDATA%`
- Linux: `~/.local/share`
- macOS: `~/Library/Application Support`

## Status

- Windows: installed versions 71427 and 71542 (German, from an installed 71542) start.
- Linux and macOS: the program and its engine pass their tests on real machines. A complete game installed there has not been played yet.
- Windows: a folder updated from 71427 to 71542 was played: login and world work.

Please report what you find.

Unofficial fan project, not affiliated with, endorsed or sponsored by Blizzard Entertainment. World of Warcraft and Warcraft are trademarks of Blizzard Entertainment, Inc.
