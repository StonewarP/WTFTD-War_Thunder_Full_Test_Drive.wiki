
**Where:** [Settings](Settings) → **Custom vehicles**. **On by default.**

War Thunder only opens a user mission if you own its vehicle. Custom vehicles get round that with the game's own
`userVehicles` mechanism, from the game's CDK (popularised by Ask3lad), and they are what makes
[Modifications](Modifications), [custom pylon loadouts](Loadouts-and-pylons), [My weapons](My-weapons) and several
[cheats](Cheats-and-in-mission-keys) possible.

## Settings

![Settings → Custom vehicles: the switch, the host vehicles (with a warning on one not marked as owned), the aircraft method and the files button](images/settings-custom-vehicles.png)

- **Use custom vehicles (any vehicle + modifications)**: on or off. The note under it sums up the rules below.
- **Host vehicles**, one list per type (**Ground**, **Aircraft**, **Helicopters**, **Boats**, **Ships**): a vehicle you
  **own**, loaded in place of the one you test. Each vehicle reads *name (nation, rank)*. The defaults are US reserve
  vehicles every account has: M2A4 (ground), P-26A-34 M2 (aircraft), PT-6 (boats), USS Litchfield (ships). Helicopters
  have no reserve vehicle: pick one you own, or use the default aircraft method below.
  - Once you have marked vehicles as owned in [My hangar](My-hangar), each list starts with them (*Owned*, then *Other
    vehicles*), and a host you haven't marked gets a warning: *Not marked as owned in My hangar: the game needs a vehicle
    you own.*
- **Aircraft & helicopters**: *New custom aircraft (pkg_user)* (the default) or *Host vehicle (userVehicles)*. With the
  default, aircraft and helicopters get a new aircraft file of their own and need no host; the Aircraft and Helicopters
  hosts are then only used by the other method.
- **Remove custom vehicle files**: deletes every file WTFTD wrote into the game (*n file(s) in the game folder* says how
  many there are), and the sight copies of [Custom sights](Custom-sights).

The switch and the lists apply with **Save** at the bottom of Settings; **Remove custom vehicle files** acts at once.

With custom vehicles on, a mission uses one for every vehicle, except those of installed vehicle packages
([Mods](Mods)), which the game loads as they are. A type with no host (helicopters with the *Host vehicle* method) stops
the mission with *No host vehicle set for …*.

## How it works

- The mission uses `unit_class:t="userVehicles/<host>"`, where `<host>` is a vehicle you own. The game then loads
  `content/pkg_local/gamedata/…/userVehicles/<host>.blk`, a file WTFTD writes: it `include`s the real vehicle and applies
  your **modifications**, **pylon-by-pylon loadout** and **your own weapons** with `@override:` lines.
- Aircraft and helicopters (default method) get a new file in `content/pkg_user` (`flightModels/wtftd_<id>.blk`), a copy of the real
  one with your changes. The game knows a helicopter by its name, so a helicopter's file also says it is one (`expClass`):
  without it, it got an aircraft's HUD and keys, and no gunner view (before 0.36.3). Create a helicopter mission made
  with an older version again. Checked in game on the Z-10.
- [My weapons](My-weapons) get files of their own under `content/pkg_user/gameData/Weapons/wtftd/`, which `include` the
  game's weapon.
- AI aircraft with a custom loadout in the [Scenario editor](Scenario-editor) get a custom aircraft of their own.
- The vehicle panel's [Modifications](Modifications) step says which way your vehicle is built: *Custom aircraft* (a new
  aircraft, no host) or *Custom vehicle* (loaded in place of the host it names).

## The rules WTFTD keeps

- **Only new files** are written, never a path that replaces a game file, so online battles use the real vehicles.
- Every file is listed in `user/cdk_manifest.json`, and **Settings → Remove custom vehicle files** deletes them. Do it
  before playing online if you want a clean install. [Uninstall](Updates-and-uninstall) removes them too.
- A host file in `userVehicles` that WTFTD didn't write (from another mod) is backed up before being replaced, and put
  back when you remove the files.
- **One custom vehicle per type at a time**: the last mission you create defines it. If you created another mission with
  the same type since, create yours again before playing it.

## Limits

- This is **not endorsed by Gaijin**: use it at your own risk. There are no known bans for it; see
  [Safety and fair play](Safety-and-fair-play).
- Missions and custom vehicles are local: they can't be played together online (custom battles and co-op use Gaijin's
  servers and the official vehicle files).
- With the *Host vehicle* method, aircraft were seen loading as the real host aircraft instead: keep the default.
- **A tank gets none of its modifications in the mission** (checked in game on the T-90A, 0.36.1): the game loads the
  copy as its host and fits nothing, whatever the mission asks. With **All modifications unlocked**, WTFTD writes the
  tank's thermal sight into the copy as its own equipment, so it's there. Still missing: a laser rangefinder that is a
  modification (you get the crew's slower ranging), the other modifications' gains (engine, traverse...), and the shell
  icons at the bottom of the HUD, which the game reads from the host. Not tested yet: a host you own with its laser
  rangefinder unlocked may bring its own.
- Turning custom vehicles off: the game only opens missions with vehicles you own, aircraft use the official presets, and
  Modifications, custom pylons, saved loadouts, My weapons and the custom-vehicle cheats are gone.
- On macOS, the game may reset its `content` folder at launch: not checked.
