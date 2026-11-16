
## Game data updates

WTFTD builds its game database on your PC, from your installed game or from the community datamine
([Install and first launch](Install-and-first-launch)). After a game patch:

- **Automatic**: every 3 hours and at start-up, WTFTD checks the version of its source and rebuilds after a patch
  (*Updating game data …*, then *Game data updated to …* with the number of new vehicles and a **Reload** button). Turn it
  off in [Settings](Settings) → Game data.
- **By hand**: Settings → **Update game data**. With the automatic update off, WTFTD still looks at your installed game
  at start-up and every 3 hours (a local read, nothing on the network) and a banner says *The game was patched*, with
  **Update now**; with the datamine as the source, nothing is checked without the automatic update.
- When WTFTD itself needs more from the game files (after one of its updates), the banner says its data needs rebuilding.
  Once rebuilt, the page reloads on its own, or offers **Reload** while a vehicle panel is open.
- Each update for a new game version also fills [What changed](What-changed).

If the game is updating or a file is damaged, the update stops with a message and the data you have keeps working.

From source, `python -m wtftd.builder` rebuilds the data (`--game` for the installed game, `--no-pull` to skip the
download).

## WTFTD updates

When a new version is released, a **New …** button shows at the top of the app, and a message says so once.
**Update now** does the rest:

1. WTFTD downloads the new version for your system from this project's
   [Releases page](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/releases), and from nowhere else (GitHub's
   own file servers; any other redirect stops it).
2. It checks the file against the SHA-256 the release lists. If they differ, nothing changes.
3. It puts the new version in place of the old one, under the same name and in the same folder: your shortcuts, the
   taskbar pin and Steam's launch line keep working.
4. Its window closes and the new version's opens a few seconds later. The old copy is removed once it has closed.

Your settings, library and missions are kept (they live in `%LOCALAPPDATA%\WTFTD`, not next to the app). **What's new**
opens the release page with its notes. Only the latest release is kept on the Releases page and supported. What changed
in each version: the [changelog](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/CHANGELOG.md).

The button opens the release page instead, to download and replace the app yourself:

- running from source: `git pull`;
- on macOS, `WTFTD.app` opened straight from Downloads (macOS runs a temporary copy): move it to Applications first;
- an app in a folder WTFTD can't write in (`Program Files`, `/opt`...): the update says so;
- the versions before the one-click update: the first update to it is a download by hand.

The check catches a damaged download, not a release published by someone who took over the GitHub account: the same trust
as downloading it yourself. The apps aren't code-signed yet.

Some versions rebuild the game data once at their first launch, when they read new values from the game files.

## Uninstall

**Settings → Uninstall WTFTD…** removes what WTFTD put on this PC: everything, or only the parts you tick. Each part shows
its size or count; a second click confirms (*Click again to confirm*).

| Part | What goes |
|---|---|
| **Everything** | Every part below: nothing of WTFTD is left |
| **Custom vehicle files in the game** | The files WTFTD added to the game's `content` folder. Missions with custom vehicles stop working. |
| **Missions created by WTFTD** | Its missions in `UserMissions` (other missions are kept) |
| **Skins and sound mods installed by WTFTD** | Those only (what you installed yourself stays), and `config.blk` goes back as it was |
| **Cache** | WTFTD's copy of the game files, pictures, maps. Made again when needed. |
| **Game database** | Vehicles, weapons and maps read from the game files. Built again at the next launch. |
| **Your settings and library** | Settings, My vehicles, My maps, My missions, the history of What changed, My hangar, the Test bench results. Gone for good: share what you want to keep first. |
| **The app itself** | `WTFTD.exe` / `WTFTD.app`, removed once WTFTD has closed |

**War Thunder itself is never touched**: only what WTFTD added to it goes, and the one line of `config.blk` if you turned
sound mods on.

Removing can take a minute (the cache holds thousands of files). With *The app itself*, WTFTD closes its window and quits,
then removes the app and its folder a few seconds later, in the background.

Special cases:

- Running from source: delete the source folder yourself.
- On macOS, `WTFTD.app` opened straight from Downloads runs from a temporary copy: move it to the Trash yourself.
- While War Thunder runs, sound mods and `config.blk` stay as they are: close the game and remove that part again.

To only clean the game folder before playing online, **Settings → Remove custom vehicle files** is enough.

![Settings → Uninstall WTFTD…](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/uninstall.png)

## Limits

- Uninstalling with the packaged app (exe and macOS app) is still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md):
  it was checked from source and on throwaway files.
