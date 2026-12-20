# WTFTD - War Thunder Full Test Drive

WTFTD lets you test drive **any** War Thunder vehicle - ground vehicles, aircraft, helicopters, boats and ships - with the
loadout, ammunition, map, targets and conditions you choose, even vehicles you don't own. You can hang any weapon of the
game on any pylon, or make your own weapons.

It takes an **official Test Drive / Test Flight mission** from the game files (with its targets, triggers and respawn
logic), puts your vehicle and setup in it, and writes it to `War Thunder/UserMissions/`. In the game, you play it from
**Single missions → User missions**. User missions are single-player: everything happens on your own PC.

WTFTD is a free, open-source (MIT) hobby project, in **beta**. Some features haven't been checked in the game yet: each
page of this wiki says so where it applies, and the
[in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
lists what is still open.

![A tour of WTFTD](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/demo.gif)

**Video: [WTFTD in 4 minutes on YouTube](https://www.youtube.com/watch?v=XL_hgQVd4qA)** - a mission made in the app, then
a Rafale with a 1.6 Mt bomb, a hypersonic AIM-54, a Leclerc with no reload, a nuclear AIM-120D and a 10x thrust F-104G.

## Install in 3 steps

1. **Download** `WTFTD-<version>-windows.exe` (Windows 10/11), `WTFTD-<version>-macos.zip` (macOS, Apple silicon) or
   `WTFTD-<version>-linux.tar.gz` (Linux, x86-64) from the
   [Releases page](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/releases).
2. **Open it** (on Linux, unpack it and run `./WTFTD`). Nothing to install: the app opens in its own window and finds your game by itself (Steam or standalone).
   The apps aren't code-signed: on Windows click **More info → Run anyway**; on macOS allow it in
   **System Settings → Privacy & Security → Open Anyway**.
3. **Choose where the game data comes from** on the welcome screen (*Read my installed game* or *Download the community
   datamine*) and accept. WTFTD builds its database on your PC in a few minutes, then you're ready.

Then: pick a vehicle, pick a map, **Create mission**, start the game and open **Single missions → User missions**.
Details: [Install and first launch](Install-and-first-launch) and [Your first mission](Your-first-mission).

## The app at a glance

The top menu has five entries, each with its own sub-tabs:

| Menu | Sub-tabs |
|---|---|
| **Vehicles** | Vehicles · My vehicles · My hangar · What changed · Mods |
| **Maps** | Maps · My maps |
| **My missions** | My missions · Challenges |
| **Weapons** | Weapons · My weapons |
| **In flight** | My overlay · Flight data · Battle · My battles · Test bench |

My overlay, Flight data and Test bench work on Windows and Linux (hidden on macOS).

![The top bar: menus, search, the game and data pills, Feedback, Support, theme, Settings and My battles](images/home-top-bar.png)

The top bar also has:

- **Search**: filters the vehicles by name or ID; **Ctrl K** goes to the Vehicles page and puts the cursor in it.
- **The game pill**: green while War Thunder runs, red when it's closed (*Game running* / *Game closed*); a click on it
  launches the game (**Launch War Thunder**). *Game not found* opens Settings to set the game folder.
- **The data pill** (`v2.61.0.20`): the version of the game data WTFTD uses and where it comes from. A click opens its
  menu: the data in use (*Your installed game* or *Community datamine*), **Keep the datamine's data too** (or *your
  installed game's*: built apart in a few minutes, then one click switches between them) and **Data settings**.
- **Feedback**: opens GitHub's bug form filled in with your versions and setup (see below).
- **Support WTFTD** (the heart): the Ko-fi page.
- **Switch light / dark theme** (the sun).
- **Settings** (the gear): see [Settings](Settings).
- **My battles** (your name, once a replay of yours is read): opens [My battles](My-battles).

![The data pill's menu: the data in use, keep the other source's data too, data settings](images/home-data-menu.png)

## Every page

**Getting started**
- [Install and first launch](Install-and-first-launch)
- [Your first mission](Your-first-mission)

**Vehicles and setups**
- [Vehicles and research trees](Vehicles-and-research-trees)
- [Best vehicles](Best-vehicles)
- [Setups and sharing](Setups-and-sharing)
- [Loadouts and pylons](Loadouts-and-pylons)
- [Ammunition](Ammunition)
- [Modifications](Modifications)
- [Cheats and in-mission keys](Cheats-and-in-mission-keys)
- [Custom vehicles](Custom-vehicles)
- [Custom sights](Custom-sights)
- [My hangar](My-hangar)
- [What changed](What-changed)
- [Mods](Mods) (skins, sounds, vehicles of their own)

**Maps and missions**
- [Maps](Maps)
- [Scenario editor](Scenario-editor)
- [Ground battle maps](Ground-battle-maps)
- [My missions](My-missions)
- [Challenges](Challenges)

**Weapons**
- [Weapons](Weapons)
- [My weapons](My-weapons)

**In flight**
- [My overlay and alarms](My-overlay-and-alarms)
- [Fighter HUD](Fighter-HUD)
- [Minimap](Minimap)
- [Flight data](Flight-data)
- [Battle](Battle)
- [My battles](My-battles)
- [Test bench](Test-bench)

**More**
- [3D views](3D-views)
- [Settings](Settings)
- [Updates and uninstall](Updates-and-uninstall)
- [Safety and fair play](Safety-and-fair-play)
- [FAQ and troubleshooting](FAQ-and-troubleshooting)

## Help and feedback

Found a bug or have an idea? The **Feedback** button at the top of the app opens GitHub's form filled in with your
versions, vehicle and your setup's share code: you read it and send it with your own account. You can also open an
[issue](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/issues/new/choose) or ask in
[Discussions](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/discussions).

War Thunder and its data belong to Gaijin Entertainment. WTFTD is a fan-made tool, not affiliated with or endorsed by
Gaijin.
