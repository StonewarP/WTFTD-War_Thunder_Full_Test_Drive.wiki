
## What you need

- **Windows 10/11**, **macOS** on Apple silicon (on an Intel Mac, [run from source](#run-from-source)) or **Linux**
  (x86-64). macOS and Linux support are newer and less tested than Windows.
- **War Thunder** installed on the same PC (Steam or the standalone launcher) to play the missions. The app itself can
  browse vehicles and weapons without the game if you pick the datamine as data source.
- **Edge or Chrome** (on macOS and Linux: Chrome, Edge, Brave or Chromium) for the app window. Without one (Firefox
  alone, for instance), WTFTD opens in your default browser.

## Download

Get the latest version from the
[Releases page](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/releases):

- Windows: `WTFTD-<version>-windows.exe`. Double-click it: there is nothing to install.
- macOS: `WTFTD-<version>-macos.zip`. Unzip it, move `WTFTD.app` to *Applications* and open it.
- Linux: `WTFTD-<version>-linux.tar.gz`. Unpack it where you like and run `./WTFTD` (from a terminal: its messages
  show there). It's one file that carries its own Python.
  Checked on Ubuntu 24.04 with Chromium; Ubuntu's own Chromium (a Snap) wasn't tried: if no window opens, start
  `./WTFTD --browser`.

The apps are **not code-signed**, so your system warns you the first time:

- **Windows SmartScreen** shows *Windows protected your PC*: click **More info → Run anyway**.
- **macOS Gatekeeper** blocks it: open **System Settings → Privacy & Security** and click **Open Anyway** next to WTFTD.

All the apps are built by GitHub Actions from the released source code, and each release lists their **SHA-256**. To check
your download:

```powershell
Get-FileHash WTFTD-<version>-windows.exe
```

```bash
shasum -a 256 WTFTD-<version>-macos.zip
```

```bash
sha256sum WTFTD-<version>-linux.tar.gz
```

Apps packaged with PyInstaller are sometimes flagged by mistake by antivirus software. If in doubt, compare the
SHA-256 or [run WTFTD from source](#run-from-source).

## First launch: the welcome screen

![The welcome screen with Read my installed game picked: language, the two data sources, where WTFTD keeps its files and what it downloads](images/install-and-first-launch-welcome.png)

Nothing starts before you accept. The welcome screen (**Welcome to WTFTD**) has:

- **Language**, at the top right: the app's language, by default your system's when WTFTD has it (else English). You can
  change it at any time, even while the data is being built.
- The choice of where the game data comes from (see the table below).
- **Here is what it will do:**
  - **Where WTFTD keeps its files**: its own folder (`%LOCALAPPDATA%\WTFTD` on Windows,
    `~/Library/Application Support/WTFTD` on macOS, `~/.local/share/WTFTD` on Linux) for the game database, its copy of the
    game data, your settings and library; in War Thunder's folder only the missions you create (`UserMissions`) and, for
    [custom vehicles](Custom-vehicles), new files in `content/pkg_local` and `content/pkg_user`. Nothing of the game itself
    is changed, and **Settings → Uninstall WTFTD** removes all of it.
  - **What it downloads, and from where**: the game data (nothing with *Read my installed game*), the portable Git when
    needed, vehicle, shell and flag pictures from the game's encyclopedia (`static.encyclopedia.warthunder.com`) and
    `wiki.warthunder.com` as you browse, and this project's GitHub page, only to check whether a newer WTFTD is out.
    No account, no tracking: nothing about you is sent.

| Choice | What happens |
|---|---|
| **Read my installed game** | No download. WTFTD unpacks the game's own files on your PC (≈650 MB on disk, about 3 minutes). Always your game's exact version, works offline. It's picked by default when it can be used. Shown greyed out, with the reason, until the game is found (*Set its folder in Settings*: the gear at the top right works on the welcome screen too) or, from source, on a Python older than 3.14 (the packaged apps have the Python 3.14 it needs). |
| **Download the community datamine** | ≈1 GB from the community [War Thunder datamine](https://github.com/gszabi99/War-Thunder-Datamine) on GitHub with Git (2-5 minutes). Works without the game. It's community data, not Gaijin's: it can be ahead of or behind your game. While a dev server is open it follows the dev server: its vehicles and BRs are then the next update's, and a banner says so. If Git isn't installed, the official portable MinGit (git-for-windows, ≈40 MB) is fetched on Windows; on macOS WTFTD uses Homebrew's Git or Apple's, and offers to install Apple's Command Line Tools if there is none. |

![The welcome screen with Download the community datamine picked: the datamine and the portable Git are listed as downloads](images/install-and-first-launch-welcome-datamine.png)

Click **Accept and read the game files** or **Accept and download** (the button follows your choice). The choices then
make way for *Keep this window open: WTFTD takes care of the rest.* and a progress bar: the step (*Downloading the game
data…*, *Reading the game files…*, *Building the database…*), the percentage and the time left. The page reloads on its own
when the database is ready. If something goes wrong, the log of each step shows under the bar. No game data is shipped
with WTFTD: it is always built on your PC.

You can change the source at any time in [Settings](Settings#game-data) → **Game data**, or keep both and switch with the
**Data** button at the top.

## Where your files are

| What | Where |
|---|---|
| Settings, library (My vehicles, My maps, My weapons, My missions), flight logs, game database, cache | `%LOCALAPPDATA%\WTFTD` (Windows), `~/Library/Application Support/WTFTD` (macOS) or `~/.local/share/WTFTD` (Linux, `$XDG_DATA_HOME/WTFTD` when set) |
| Missions you create | `UserMissions` in the game folder (on macOS inside `WarThunderLauncher.app/Contents/WarThunder.app/Contents/Resources/game`). **Open UserMissions** in the app shows it. |
| Custom vehicle files | New files under `content/pkg_local` and `content/pkg_user` in the game folder, listed in `user/cdk_manifest.json` |
| The app's log | `%LOCALAPPDATA%\WTFTD\.cache\wtftd.log` (see [FAQ and troubleshooting](FAQ-and-troubleshooting#the-log)) |

## The app window

WTFTD runs a small local server on `127.0.0.1:8777` and shows its page in an Edge or Chrome window in app mode. Close
the window to quit. On Windows and Linux the window reopens where you closed it (its screen, its size, maximized or
not), and in [Settings](Settings#app-window) → **App window** it can start minimized, go to the notification area
(Windows only), close with the game and launch the game. On Linux this goes through X11: the browser opens on XWayland in
a Wayland session.

![The right half of the top bar: search, the game's button, the Data button, Feedback, Support, theme, Settings and Player](images/install-and-first-launch-top-bar.png)

The top bar, from left to right after the menus:

- **Search vehicles - name or ID…** (**Ctrl K** jumps to it).
- The **game's button**: a red dot with ▶ while War Thunder is closed: a click launches it (its tooltip says *Game closed ·
  Launch War Thunder*). A green dot while it runs (*Game running*). On a very wide window (about 2000 pixels) the words
  show next to the dot. Where WTFTD can't tell whether the game runs (macOS), it says *Game found* and a click launches
  it. *Game not found* in red when WTFTD found no game: a click opens Settings to set its folder.
- The **Data** button (`v2.61.0.20`, the version of the game data in use; on a wide window *Data v… · your game*,
  *datamine* or *dev server (datamine)*): a click opens a menu to switch between the data of your game and the datamine's
  (see [Settings](Settings#game-data)).
- **Feedback** (speech bubble): reports a bug or suggests an idea on GitHub (see
  [FAQ and troubleshooting](FAQ-and-troubleshooting#reporting-a-bug)).
- **Support WTFTD** (heart): opens the Ko-fi page. WTFTD is free.
- **Switch light / dark theme** (sun or moon).
- **Settings** (gear): see [Settings](Settings).
- **Player** (your game name): opens [My battles](My-battles), once it has battles to show.

When a new version of WTFTD is out, a **New v…** button shows before the game's button (see
[Updates and uninstall](Updates-and-uninstall#wtftd-updates)).

**Launch War Thunder** (the game's button, or the button in the message after **Create mission**) goes through Steam, or
runs the launcher of a standalone install. WTFTD knows the game runs when its window is open (on Linux, while its `aces`
process runs).

With Steam on Windows or Linux, WTFTD can open with War Thunder: [Settings](Settings#war-thunder-folder-and-steam) gives the
line to paste in Steam (War Thunder, Properties, General, Launch options). Steam then starts WTFTD with the game's command
line; WTFTD starts the game, opens (or brings forward the one running) and waits for the game to close, so Steam still
counts your play time. WTFTD never edits Steam's files: empty the field in Steam to stop. On Linux the WTFTD it opens runs
as a user service (`systemd-run`), apart from the game: Steam would otherwise count it as playing until WTFTD closes.

Starting WTFTD again while it runs brings its window to the front (back from the notification area too) instead of a
second copy; started while it's closing, the new one waits a few seconds for it to finish. On macOS (and Linux without
X11) a second start opens its page in your browser.

On Linux WTFTD finds the game installed by Steam (also the Flatpak or Snap Steam, and every Steam library) or by
Gaijin's launcher in `~/WarThunder`; elsewhere, set its folder in [Settings](Settings).

## Run from source

Needs Python 3.10+ and no extra package (standard library only). Reading the installed game instead of the datamine,
and the [3D views](3D-views), need Python 3.14+.

```bash
git clone https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive.git
cd WTFTD-War_Thunder_Full_Test_Drive
python -m wtftd
```

Or double-click `start.bat` (Windows) / `start.command` (macOS); on Linux, `python3 -m wtftd`. `python -m wtftd --browser`
uses your default browser instead of an app window. Running from source, the files live in the source folder instead of
`%LOCALAPPDATA%\WTFTD`.

To build the exe yourself, run `build_exe.bat` on Windows; for the macOS app, `./build_app.sh` on a Mac; for Linux,
`./build_linux.sh`. All need a full Python 3.14+. See [CONTRIBUTING.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/CONTRIBUTING.md).

Next: [Your first mission](Your-first-mission).
