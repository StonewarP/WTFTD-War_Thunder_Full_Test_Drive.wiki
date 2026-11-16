**Where:** the banner under the menus (game data), the **New v…** button at the top (WTFTD itself),
[Settings](Settings) → **Game data** and **Uninstall WTFTD…**.

## Game data updates

WTFTD builds its game database on your PC, from your installed game or from the community datamine
([Install and first launch](Install-and-first-launch)). After a game patch:

- **Automatic** (Settings → **Update automatically when the game is patched (checks every 3 h)**, on by default): every
  3 hours and at start-up, WTFTD checks the version of its source and rebuilds after a patch. A banner follows it:

  ![The banner while the game data is being updated](images/updates-and-uninstall-updating.png)

  *Updating game data 2.61.0.25…* with the step under way, then:

  ![The banner once the game data is updated: new vehicles, See what changed and Reload](images/updates-and-uninstall-updated.png)

  *Game data updated to …* with the number of new vehicles, **See what changed (n)** (opens [What changed](What-changed))
  and **Reload**. The page reloads on its own after a few seconds, unless a vehicle panel is open: then click
  **Reload** when you're ready.
- **By hand**: Settings → **Update game data**. With the automatic update off, WTFTD still looks at your installed game
  at start-up and every 3 hours (a local read, nothing on the network), and a banner offers the update:

  ![The banner when the game was patched and the automatic update is off: Update now](images/updates-and-uninstall-game-patched.png)

  *The game was patched (…): WTFTD's data is older*, with **Update now**. With the datamine as the source, nothing is
  checked without the automatic update.
- When WTFTD itself needs more from the game files (after one of its updates), the banner says *WTFTD was updated: its
  game data needs rebuilding (…)*, with **Update now** (with the automatic update on, the rebuild starts by itself).
- When your data comes from the datamine and the datamine is a whole version ahead of your game (a dev server is open),
  a banner says its vehicles and BRs are the dev server's, with **Read my game instead** (opens Settings).
- Each update for a new game version also fills [What changed](What-changed).

If the game is updating or a file is damaged, the update stops with *Game data update failed* and the reason, and the
data you have keeps working.

From source, `python -m wtftd.builder` rebuilds the data (`--game` for the installed game, `--no-pull` to skip the
download).

## WTFTD updates

WTFTD checks this project's release list a few seconds after it starts, then every 6 hours. When a new version is out,
a **New v…** button shows at the top, before the game's button:

![The New v0.34.0-beta button at the top of the app](images/updates-and-uninstall-new-version-button.png)

and a message says so once per version:

![WTFTD v0.34.0-beta is available, with Update now and What's new](images/updates-and-uninstall-new-version.png)

- **Update now** (in the message, or a click on the **New v…** button) does the rest:
  1. WTFTD downloads the new version for your system from this project's
     [Releases page](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/releases), and from nowhere else
     (GitHub's own file servers; any other redirect stops it). A message says *Downloading WTFTD …*.
  2. It checks the file against the SHA-256 the release lists. If they differ, nothing changes.
  3. It puts the new version in place of the old one, under the same name and in the same folder: your shortcuts, the
     taskbar pin and Steam's launch line keep working.
  4. *WTFTD … is ready: it restarts now*: its window closes and the new version's opens a few seconds later. The old copy
     is removed once it has closed.
- **What's new** opens the release page with its notes.

Your settings, library and missions are kept (they live in `%LOCALAPPDATA%\WTFTD`, not next to the app). Only the latest
release is kept on the Releases page and supported. What changed in each version: the
[changelog](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/CHANGELOG.md). Your version shows
in Settings, at the end of the Feedback row (*WTFTD 0.33.4*).

When the update can't be done in one click, the message offers **Download** instead and the **New v…** button opens the
release page, to download and replace the app yourself:

- running from source: `git pull`;
- on macOS, `WTFTD.app` opened straight from Downloads (macOS runs a temporary copy): move it to Applications first;
- the versions before the one-click update: the first update to it is a download by hand.

If **Update now** fails, *The update didn't go through* says why, with **Download**: GitHub can't be reached, the release
has no file for this system, the file doesn't match its SHA-256 (nothing was changed), WTFTD can't write in its own folder
(`Program Files`, `/opt`...), or the new version didn't start (WTFTD kept the one you have).

The check catches a damaged download, not a release published by someone who took over the GitHub account: the same trust
as downloading it yourself. The apps aren't code-signed yet.

Some versions rebuild the game data once at their first launch, when they read new values from the game files.

## Uninstall

![Settings → Uninstall WTFTD…: every part with its size or count](images/uninstall.png)

**Settings → Uninstall WTFTD…** removes what WTFTD put on this PC: everything, or only the parts you tick. Each part shows
its size or count. Tick what goes, then click **Remove**, and again to confirm (*Click again to confirm*). **Cancel** or ×
closes without removing anything.

| Part | What goes |
|---|---|
| **Everything** | Every part below: nothing of WTFTD is left |
| **Custom vehicle files in the game** | The files WTFTD added to the game's `content` folder, and the copies of [custom sights](Custom-sights). Missions with custom vehicles stop working. |
| **Missions created by WTFTD** | Its missions in `UserMissions` (other missions are kept), with what each one imported beside it |
| **Mods installed by WTFTD** | The skins, sound mods, vehicle packages and hangars WTFTD installed (what you installed yourself stays), and `config.blk` goes back as it was if you turned sound mods on |
| **Cache** | WTFTD's copy of the game files, pictures, maps. Made again when needed. |
| **Game database** | Vehicles, weapons and maps read from the game files. Built again at the next launch. |
| **Your settings and library** | Settings, My vehicles, My maps, My missions, the history of What changed, My hangar, the Test bench results. Gone for good: share what you want to keep first. |
| **The app itself** | `WTFTD.exe` / `WTFTD.app` / `WTFTD` (its path shows), removed once WTFTD has closed |

**War Thunder itself is never touched**: only what WTFTD added to it goes, and the one line of `config.blk` if you turned
sound mods on.

Removing can take a minute (the cache holds thousands of files): *Removing…* shows meanwhile. Then *Removed* lists the
parts, and the page reloads if the database or your settings went. With *The app itself*, WTFTD says *WTFTD has been
removed from this PC*, closes its window and quits, then removes the app (and, with everything, its folder) a few seconds
later, in the background.

Special cases:

- Running from source: *The app itself* can't be ticked; delete the source folder yourself.
- On macOS, `WTFTD.app` opened straight from Downloads runs from a temporary copy: move it to the Trash yourself.
- While War Thunder runs, sound mods and `config.blk` stay as they are (a message says so): close the game and remove
  that part again.
- Without *Custom vehicle files in the game* (or *Mods installed by WTFTD*), removing your settings keeps the lists of
  those files, so they can still be removed later.

To only clean the game folder before playing online, **Settings → Remove custom vehicle files** is enough.

## Limits

- Uninstalling with the packaged app (exe and macOS app) is still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md):
  it was checked from source and on throwaway files.
