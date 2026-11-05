
**Where:** [Settings](Settings) → **Custom vehicles**. **On by default.**

War Thunder only opens a user mission if you own its vehicle. Custom vehicles get round that with the game's own
`userVehicles` mechanism, from the game's CDK (popularised by Ask3lad), and they are what makes
[Modifications](Modifications), [custom pylon loadouts](Loadouts-and-pylons), [My weapons](My-weapons) and several
[cheats](Cheats-and-in-mission-keys) possible.

## Settings

- **Use custom vehicles (any vehicle + modifications)**: on or off.
- **Host vehicles**, per type: a vehicle you **own**, loaded in place of the one you test. The defaults are US reserve
  vehicles every account has: M2A4 (ground), PT-6 (boats), USS Litchfield (ships). Helicopters have no reserve vehicle:
  pick one you own, or use the method below. Vehicles you marked in [My hangar](My-hangar) are listed first, and a host you
  haven't marked as owned gets a warning.
- **Aircraft & helicopters**: *New custom aircraft (pkg_user)* (the default) or *Host vehicle (userVehicles)*. With the
  default, aircraft and helicopters get a new aircraft file of their own and need no host.
- **Remove custom vehicle files**: deletes every file WTFTD wrote into the game (shows how many there are).

![Settings → Custom vehicles: the switch, the host vehicles and the aircraft method](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/settings-custom-vehicles.png)

## How it works

- The mission uses `unit_class:t="userVehicles/<host>"`, where `<host>` is a vehicle you own. The game then loads
  `content/pkg_local/gameData/…/userVehicles/<host>.blk`, a file WTFTD writes: it `include`s the real vehicle and applies
  your **modifications**, **pylon-by-pylon loadout** and **your own weapons** with `@override:` lines.
- Aircraft (default method) get a new file in `content/pkg_user` (`flightModels/wtftd_<id>.blk`), a copy of the real
  aircraft with your changes.
- [My weapons](My-weapons) get files of their own under `content/pkg_user/gameData/Weapons/wtftd/`, which `include` the
  game's weapon.
- AI aircraft with a custom loadout in the [Scenario editor](Scenario-editor) get a custom aircraft of their own.

## The rules WTFTD keeps

- **Only new files** are written, never a path that replaces a game file, so online battles use the real vehicles.
- Every file is listed in `user/cdk_manifest.json`, and **Settings → Remove custom vehicle files** deletes them. Do it
  before playing online if you want a clean install. [Uninstall](Updates-and-uninstall) removes them too.
- A host file in `userVehicles` that WTFTD didn't write (from another mod) is backed up before being replaced.
- **One custom vehicle per type at a time**: the last mission you create defines it. If you created another mission with
  the same type since, create yours again before playing it.

## Limits

- This is **not endorsed by Gaijin**: use it at your own risk. There are no known bans for it; see
  [Safety and fair play](Safety-and-fair-play).
- Missions and custom vehicles are local: they can't be played together online (custom battles and co-op use Gaijin's
  servers and the official vehicle files).
- With the *Host vehicle* method, aircraft were seen loading as the real host aircraft instead: keep the default.
- Turning custom vehicles off: the game only opens missions with vehicles you own, aircraft use the official presets, and
  Modifications, custom pylons, My weapons and the custom-vehicle cheats are gone.
- On macOS, the game may reset its `content` folder at launch: not checked.
