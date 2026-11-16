
## FAQ

**Can I get banned for this?**
User missions are a normal feature of the game, and WTFTD only uses the game's own files and mechanisms. Custom vehicles add
new files to the game's `content` folder, never replacing a game file. There are no known bans for it, but it isn't endorsed
by Gaijin: use it at your own risk, and remove the custom vehicle files (**Settings → Remove custom vehicle files**) before
playing online if you want a clean install. See [Safety and fair play](Safety-and-fair-play).

**Do I need to own the vehicle?**
No, with [custom vehicles](Custom-vehicles) on (the default). Without them, the game only opens user missions with
vehicles you own.

**Can I play my mission online or with friends?**
No: user missions are single-player, and custom battles use Gaijin's servers and the official vehicle files. Send your
friends the setup instead (**Share** → a code or a `.wtftd` file): they import it and play the same mission on their PC.

**Why does Windows / macOS / my antivirus warn me about the app?**
The apps aren't code-signed yet (Linux doesn't ask). On Windows: **More info → Run anyway**. On macOS: **System Settings →
Privacy & Security → Open Anyway**. Apps packaged with PyInstaller are sometimes flagged by mistake by antivirus software.
Each release lists the SHA-256 of its files, and you can [run from source](Install-and-first-launch#run-from-source).

**The game was updated, did WTFTD break?**
The game data rebuilds itself after each patch (checked every 3 hours and at start-up), or by hand with **Settings → Update
game data** (or **Update now** in the banner). Then create your mission again. See
[Updates and uninstall](Updates-and-uninstall#game-data-updates).

**How do I update WTFTD?**
When a new version is out, a **New v…** button shows at the top: **Update now** downloads it, checks it and restarts. See
[Updates and uninstall](Updates-and-uninstall#wtftd-updates).

**Does WTFTD change my game settings?**
Only one line of `config.blk`, and only if you turn on **Use sound mods** ([Mods](Mods)).

**Does WTFTD collect anything?**
No: no account, no telemetry. It sends nothing.

**Where are my files?**
`%LOCALAPPDATA%\WTFTD` (Windows), `~/Library/Application Support/WTFTD` (macOS) or `~/.local/share/WTFTD` (Linux).
Missions: `UserMissions` in the game folder (**Open UserMissions** in My missions shows it). See
[Install and first launch](Install-and-first-launch#where-your-files-are).

**How do I uninstall?**
**Settings → Uninstall WTFTD…** ([Updates and uninstall](Updates-and-uninstall#uninstall)).

## Troubleshooting

![The top bar when WTFTD found no game: Game not found](images/faq-and-troubleshooting-game-not-found.png)

| Problem | What to try |
|---|---|
| *Game not found* in the top bar | Click it (it opens Settings) and set the **War Thunder folder**. A network path isn't accepted; a mapped drive letter works. |
| *Read my installed game* is greyed out | The game isn't found yet (set its folder in Settings), or, from source, Python is older than 3.14. |
| The mission isn't in *User missions* | Check that it was created (*Mission created* message) and that **Open UserMissions** opens the folder of the game you start. |
| The mission loads another vehicle | One custom vehicle per type at a time: the last mission you create defines it. Create your mission again. |
| *This vehicle isn't in your game data* | Your data is older or newer than the share's: **Settings → Update game data**. |
| No map background in the editor | No Oodle runtime was found (*None found* in Settings): set one in Settings, or play the scenario once with WTFTD open to capture its map. |
| A unit or your start spawns underground | Older air maps have no heightmap: raise its height in the editor, or open the map in 3D once. |
| The overlay doesn't show | It's off until you turn it on (In flight → My overlay → **Turn on the overlay and alarms**), on Windows and Linux. It hides in the hangar and when the game isn't in front. On Linux, My overlay says what may keep it off the screen: no X display, no compositor, or a Wayland session where a full-screen game stays above it (play in a borderless window). |
| The overlay says `AIRCRAFT UNKNOWN` | WTFTD couldn't recognise the aircraft and stays silent rather than guess. Restarting the game made the game's instruments page answer again when it was blank. |
| My battles is empty | Turn on **Autosave Replays** in the game's options; check the game folder in Settings. |
| A challenge's result doesn't come | WTFTD must be open during the mission. |
| *Game data update failed* | The game may be updating, or a file is damaged: the data you have keeps working. Try again later; the banner and the log say why. |
| *The update didn't go through* (WTFTD's own update) | The message says why; **Download** opens the release page to replace the app yourself. See [Updates and uninstall](Updates-and-uninstall#wtftd-updates). |
| Sound mods won't turn on or off | Close War Thunder first: it may write `config.blk` back as it exits. |

## The log

The packaged app writes what it does to a log file, **rewritten at each start** (copy it before you restart WTFTD):

- Windows: `%LOCALAPPDATA%\WTFTD\.cache\wtftd.log`
- macOS: `~/Library/Application Support/WTFTD/.cache/wtftd.log`
- Linux: the terminal you started `./WTFTD` from.
- From source: the console, or `.cache/wtftd.log` in the source folder when started with `start.bat`.

It lists, for instance, each aircraft recognition of the overlay (`Alarms: …`) and the steps of a game data update.

## Reporting a bug

![The Feedback dialog: Report a bug, What happened?, and what is filled in for you](images/faq-and-troubleshooting-feedback.png)

1. Click **Feedback** (the speech bubble at the top of the app, or **Report a bug** / **Suggest an idea** in Settings).
   Pick **Report a bug** or **Suggest an idea**, and write a few words under **What happened?** (or **Your idea**).
   *Filled in for you* lists what is added to a bug report: your WTFTD version, the game data's version, Steam or
   standalone, the data source and your system, and the vehicle you're setting up with its **share code** (when it fits in the link). No path and
   no name: issues are public.
2. **Open on GitHub** opens GitHub's form filled in, in your browser. You read it and send it with your own GitHub
   account (a free account is needed).
3. Or open an [issue](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/issues/new/choose) yourself and paste
   your share code (My vehicles → Share): it lets us rebuild your exact setup. Attach the log if it helps.

Questions: [Discussions](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/discussions). Security problems:
see [SECURITY.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/SECURITY.md).
