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

1. Close the game and Battle.net.
2. Pick a version on the left. "Recommended" is the one the newest TortoiseBotsForever release prefers, "Battle.net" is the one Battle.net installs right now.
3. Check the folders and the game language, then press **Continue**. You see how much is copied and how much is downloaded before anything big happens.
4. Press **Install now**.
5. In your launcher, choose the new folder as the game folder.

**Do not add the new folder to Battle.net.** It would update the game again.

## Good to know

- One version needs about 55 GB, with high-resolution textures about 95 GB.
- With an installed game most files are copied. Without one everything is downloaded.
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
- An installation without an existing game has not been confirmed in the game yet.

Please report what you find.

Unofficial fan project, not affiliated with, endorsed or sponsored by Blizzard Entertainment. World of Warcraft and Warcraft are trademarks of Blizzard Entertainment, Inc.
