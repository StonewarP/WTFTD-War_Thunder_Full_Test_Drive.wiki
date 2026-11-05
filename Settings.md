
**Where:** the gear at the top right. Change what you need, then **Save**.

| Section | What it does |
|---|---|
| **Language** | The app's language: English, Français, Deutsch, Русский, Polski, Español, Português, Italiano, Čeština, 简体中文, 日本語. Vehicle, weapon and map names follow the game's own translations. Translations other than English were machine-assisted and may contain mistakes; some of the newest texts are still in English in the languages other than French. |
| **Theme** | Dark, Light or Same as system (the sun button of the top bar switches it too). |
| **War Thunder folder** | Leave empty to detect it automatically (Steam and standalone); *Detected: …* shows what was found. A network path isn't accepted (a mapped drive letter works). |
| **Oodle runtime (map backgrounds)** | The `oo2core_<n>_win64.dll` / `liboo2core*.dylib` used to read the game's tactical maps. Leave empty for automatic: WTFTD looks in your other games (Steam / Epic folders). See [Maps](Maps#how-it-works-underneath). |
| **Game data** | Where the game data comes from - *Read my installed game* or *Download the community datamine* - with the data version and build date. **Update automatically when the game is patched (checks every 3 h)**, **Update game data** now, and **Remove the datamine copy** (≈1.2 GB your data no longer uses). The **Data** button at the top of the app says where the data comes from (*your game*, *datamine*, or *dev server (datamine)* when the datamine is a whole version ahead of your game) and opens a menu with both databases, their version and date: one click switches at once, nothing rebuilt, and the one missing can be added from there (built apart, see [What changed](What-changed)). Picking the other source here switches the same way when its database is kept, and rebuilds otherwise. See [Updates and uninstall](Updates-and-uninstall). |
| **App window** (Windows) | **Start minimized**, **Minimize to the notification area**, **Close WTFTD when the game closes**. |
| **Custom vehicles** | **Use custom vehicles (any vehicle + modifications)**, the host vehicles, the method for **Aircraft & helicopters**, and **Remove custom vehicle files**. See [Custom vehicles](Custom-vehicles). |
| **Uninstall WTFTD** | **Uninstall WTFTD…**: remove everything, or only some parts. See [Updates and uninstall](Updates-and-uninstall#uninstall). |
| **How it works** | A reminder: WTFTD writes a mission file into `UserMissions`; in the game, *Single missions → User missions*. |
| **Feedback** | **Report a bug** and **Suggest an idea** open GitHub's forms. |
| **Support WTFTD** | The Ko-fi page. WTFTD is free. |

| | | |
|---|---|---|
| ![Settings: language, theme, game folder, Oodle runtime, game data](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/settings.png) | ![Settings: game data updates and the app window](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/settings-app-window.png) | ![Settings: custom vehicles, uninstall, feedback](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/settings-custom-vehicles.png) |

## How it works underneath

Your settings are kept in `user/settings.json`, inside `%LOCALAPPDATA%\WTFTD` (Windows) or
`~/Library/Application Support/WTFTD` (macOS). Changing the data source rebuilds the database and keeps your setups,
missions and settings.

## Limits

- *Read my installed game* is shown disabled from source on a Python older than 3.14, and until the game is found.
- Language: the first launch picks your Windows language; corrections to the translations are welcome
  ([CONTRIBUTING.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/CONTRIBUTING.md#translations)).
