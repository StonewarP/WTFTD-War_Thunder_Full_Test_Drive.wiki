**Where:** the gear at the top right (also *Game not found* at the top, and **Data settings** in the Data menu). Change
what you need, then **Save**; **Cancel** or × closes without saving. The buttons inside (**Copy**, **Update game data**,
**Remove the datamine copy**, **Remove custom vehicle files**, **Uninstall WTFTD…**, the Feedback ones) act at once,
without **Save**.

## Language and theme

![Settings, top: Language, Theme, War Thunder folder and the Steam launch line](images/settings.png)

- **Language**: the app's language: English, Français, Deutsch, Русский, Polski, Español, Português (Brasil),
  Italiano, Čeština, 简体中文, 日本語. Saving another one reloads the page in it. Vehicle, weapon and map names follow the
  game's own translations. Translations other than English were machine-assisted and may contain mistakes; some of the
  newest texts are still in English in the languages other than French.
- **Theme**: **Dark**, **Light** or **Same as system** (follows your system's setting as it changes). The sun / moon
  button of the top bar (**Switch light / dark theme**) switches between light and dark at once.
- **Units**: **Metric (km/h, m, kg)**, **Imperial (mph, ft, lb)** or **Aviation (knots, ft, nm, lb)**: how speeds,
  heights, distances and weights are shown and typed in, everywhere in the app and the cockpit window (a tank's mass in
  short tons in imperial). Saved missions and setups stay the same. Armor and penetration stay in mm, a ship's
  displacement in metric tons, and the in-game overlay picks its units line by line ([My overlay and alarms](My-overlay-and-alarms)).

## War Thunder folder and Steam

- **War Thunder folder**: leave it empty to detect the game automatically (Steam and standalone); *Detected: …* shows
  what was found. A folder you type must be a War Thunder install (*This folder does not look like a War Thunder
  install* otherwise). A network path isn't accepted (a mapped drive letter works).
- **Open WTFTD with War Thunder from Steam** (Windows and Linux, a Steam install only): the line to paste in Steam's
  launch options for War Thunder (Properties, General, Launch options). **Copy** puts it in the clipboard. Steam then
  starts the game and WTFTD with it (or brings the running one forward), and still counts your play time. Empty the field
  in Steam to stop. See [Install and first launch](Install-and-first-launch#the-app-window).

## Game data

![Settings → Game data: the two sources, the automatic update, Update game data and Remove the datamine copy](images/settings-game-data.png)

WTFTD keeps the game data of the sources ticked here, one or both:

- **Read my installed game**: no download, WTFTD unpacks the game's own files on this PC (≈650 MB on disk, about
  3 minutes). Always your game's exact version, works offline.
- **Download the community datamine**: ≈1 GB from GitHub with Git, a few minutes. Works without the game. Community data,
  not Gaijin's: it can be ahead of or behind your game.

The one used now says *In use*. On **Save**, a newly ticked source is built apart ([What changed](What-changed) shows its
progress, then the Data button switches to it), and an unticked one is removed. The one in use can only be unticked
once the other is kept (*Tick the other one first*): saving then switches to the other and reloads the page.

- **Update automatically when the game is patched (checks every 3 h)**: on by default. See
  [Updates and uninstall](Updates-and-uninstall#game-data-updates).
- **Update game data**: rebuilds the data now; its log shows below, and the page reloads when it's done. Next to it:
  *Data version … · built … · read from your game* (or *from the datamine*).
- **Remove the datamine copy**: shown when you read your installed game but WTFTD still has the datamine it downloaded
  before. It frees ≈1.2 GB your game data no longer uses (downloaded again if you go back to the datamine).

![The Data menu at the top: the data in use, the other one to keep too, and Data settings](images/settings-data-menu.png)

The **Data** button at the top (the data's version, with *your game*, *datamine* or *dev server (datamine)* on a wide
window) picks which one is in use. Its menu lists:

- the data in use, ticked (**Your installed game** or **Community datamine**, *(dev server)* when the datamine is a whole
  version ahead of your game, *(dev server client)* for a dev server install), with its version and build date;
- the other one: one click switches at once, nothing rebuilt, and the page reloads; or, when you don't keep it yet,
  **Keep the datamine's data too** / **Keep your installed game's data too** (*Built apart in a few minutes, then one
  click switches*; its progress shows in What changed);
- **Data settings**: opens this section.

## App window

![Settings → App window: four switches](images/settings-app-window.png)

Windows and Linux only (on macOS the section is hidden). All off by default.

- **Start minimized**: WTFTD opens its window minimized (not on Linux without X11).
- **Minimize to the notification area**: minimizing the window takes it off the taskbar for an icon in the
  notification area, by the clock (Windows only). A click on the icon, or starting WTFTD again, brings it back.
- **Close WTFTD when the game closes**: once War Thunder has run and closed, WTFTD closes its window and quits (not on
  Linux without X11).
- **Launch War Thunder when WTFTD opens, if it isn't running yet**: not twice when Steam starts both.

## Custom vehicles

![Settings → Custom vehicles: the switch, the host vehicles, the method for aircraft and Remove custom vehicle files](images/settings-custom-vehicles.png)

- **Use custom vehicles (any vehicle + modifications)**: on by default. Your vehicle is loaded in place of a host vehicle
  you own, so missions work without buying it. Only new files are written; nothing replaces game files.
- One host vehicle per type (Ground, Aircraft, Helicopters, Boats, Ships). Host vehicles must be owned (reserve vehicles
  are). Once you have marked owned vehicles in [My hangar](My-hangar), they come first in each list, and a warning shows
  under a host that isn't one of them.
- **Aircraft & helicopters**: **New custom aircraft (pkg_user)** (no host needed) or **Host vehicle (userVehicles)**.
- **Remove custom vehicle files**: deletes every file WTFTD added to the game folder (*n file(s) in the game folder*),
  and the copies of [custom sights](Custom-sights). Do it before playing online if you want a clean install.

See [Custom vehicles](Custom-vehicles).

## Uninstall, how it works and feedback

![Settings, bottom: Uninstall WTFTD, How it works and Feedback with the app's version](images/settings-uninstall-feedback.png)

- **Uninstall WTFTD…**: removes what WTFTD put on this PC, everything or only some parts. See
  [Updates and uninstall](Updates-and-uninstall#uninstall).
- **How it works**: a reminder: WTFTD writes a mission file into War Thunder's `UserMissions` folder; in the game,
  *Single missions → User missions*.
- **Feedback**: **Report a bug** and **Suggest an idea** open the Feedback form (see
  [FAQ and troubleshooting](FAQ-and-troubleshooting#reporting-a-bug)); **Support WTFTD** opens the Ko-fi page (WTFTD is
  free). The app's version (*WTFTD 0.33.4*) shows at the end of the row.

## How it works underneath

Your settings are kept in `user/settings.json`, inside `%LOCALAPPDATA%\WTFTD` (Windows),
`~/Library/Application Support/WTFTD` (macOS) or `~/.local/share/WTFTD` (Linux). The app window's place is kept apart, in
`user/window.json`. Changing the data source rebuilds the database and keeps your setups, missions and settings.

## Limits

- *Read my installed game* is shown disabled from source on a Python older than 3.14, and until the game is found.
- Language: the first launch picks your system's language; corrections to the translations are welcome
  ([CONTRIBUTING.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/CONTRIBUTING.md#translations)).
