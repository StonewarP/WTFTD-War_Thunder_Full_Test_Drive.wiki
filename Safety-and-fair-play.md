
What WTFTD reads, writes and sends, and the line it keeps with the game. The full detail is in
[SECURITY.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/SECURITY.md).

## Fair play: your own vehicle, never the enemy

The in-flight tools ([My overlay](My-overlay-and-alarms), [Fighter HUD](Fighter-HUD), [Minimap](Minimap),
[Flight data](Flight-data), [Battle](Battle), [Test bench](Test-bench)) only read what the game publishes on your own PC,
on its local page `127.0.0.1:8111`.

- Overlays show **only your own vehicle's data**, plus the map's **fixed objects** (airfields, capture zones, bases) and,
  **only if you turn them on, your allies**.
- **Never enemies.** The game's map data also lists the enemies it has spotted: WTFTD drops them as soon as it reads them.
  Gaijin's staff said overlays built on this local data are fine, and that enemy markers on one can count as an ESP overlay
  ([forum, 2024](https://forum.warthunder.com/t/tools-using-data-provided-on-port-8111/106664/197)). WTFTD never shows them.
- The overlay is a **separate window**: nothing is injected into the game and nothing touches it.
- The Test bench **presses no key and sends no input** of any kind: you fly.
- The Fighter HUD uses your own aircraft's numbers: no target, no threat, no other aircraft.
- [My battles](My-battles) keeps only your own line of a replay: no enemy's name, nobody's stats. The one other name it
  keeps is a teammate who shot you down, on your PC. In the overlay, the numbers of the battle under way count only the
  battle log lines that name you.

None of this is endorsed by Gaijin.

## What WTFTD changes in the game folder

- `UserMissions`: the missions you create.
- With [custom vehicles](Custom-vehicles) on: **new files only**, under `content/pkg_local` and `content/pkg_user` - never a
  path that replaces a game file. Each one is listed in `user/cdk_manifest.json`, and **Settings → Remove custom vehicle
  files** deletes them. Do it before playing online if you want a clean install.
- Only when you ask: `UserSkins`, `sound/mod`, and `content/pkg_local`, `content/pkg_user` and `UserMissions` for the
  [mods](Mods) you install (skins, sound mods, vehicles of their own), each file
  listed in `user/mods_manifest.json`.
- **The only game setting WTFTD ever changes** is one line of `config.blk` - `enable_mod:b=yes` in its `sound` block - and
  only when you turn on **Use sound mods**. A backup stays in `user/config.blk.bak`, it's refused while the game runs, and
  turning it off or uninstalling puts the file back.
- [Custom sights](Custom-sights): a copy of your sight in `UserSights`; the game's settings files are never changed.
- Everything else of the game is **read only**: `global.blk` (one key, to recognise your aircraft), the game's data
  containers, its models and textures for the [3D views](3D-views), its replays.

## Can I get banned?

User missions are a normal feature of the game (*Single missions → User missions*), and WTFTD only uses the game's own
files and mechanisms. Custom vehicles add files to the game's `content` folder (the CDK `userVehicles` mechanism modders
use), never replacing a game file, and only your offline missions use them. There are no known bans for it, but it isn't
endorsed by Gaijin: use it at your own risk.

## Your PC and your data

- **Local server only**: the app's server listens on `127.0.0.1`, never reachable from the network. It only answers
  WTFTD's own page; requests from other websites are refused, and that page only runs the app's own scripts.
- **What it downloads**: unless you read your installed game, the community
  [War Thunder datamine](https://github.com/gszabi99/War-Thunder-Datamine) (with your Git or the portable MinGit); vehicle
  pictures from the War Thunder wiki and encyclopedia; this repository's release list (new version alert).
- **What it sends: nothing.** No account, no telemetry, no analytics. The **Feedback** button only opens GitHub's form in
  your browser: you read it and send it with your own account.
- **Skin and sound archives are untrusted**: an archive with anything suspicious is refused whole
  ([Mods](Mods#how-it-works-underneath)).
- **Shares**: an imported code or `.wtftd` file is checked value by value. Keep WTFTD up to date and import shares only from
  people you trust.
- **The apps** are built by GitHub Actions from the released source code; each release lists their SHA-256. They aren't
  code-signed yet, hence the SmartScreen / Gatekeeper warnings.

## Reporting a security problem

Don't open a public issue: use **Security → Report a vulnerability** on the repository (GitHub's private vulnerability
reporting). See [SECURITY.md](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/SECURITY.md).
