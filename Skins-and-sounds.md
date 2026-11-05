
**Where:** Vehicles → **Skins and sounds** (tabs **Skins** and **Sounds**), and the skins block in each vehicle's panel.

Install, list and remove skins and sound mods from files you pick. WTFTD keeps a list of what it installs and only ever
removes that. It doesn't browse or download mods: they come from third parties.

## Skins

1. **Install from a .zip** or **Install from a folder** you trust.
2. WTFTD works out which vehicle the skin is for from its files, and asks when it can't tell (*Which vehicle is it for?*):
   the game itself goes by the name of the skin's `.blk` file.
3. The skin lands in the game's `UserSkins` folder. In the game, pick it in the vehicle's customization.

Skins are listed by vehicle, here and in each vehicle's panel. **View in 3D** shows the skin on the vehicle from its `.tga`
or `.dds` ([3D views](3D-views)). What you installed by hand shows as *Added by hand* and is never touched. **Open the
folder** shows `UserSkins`.

![Skins and sounds: the skins installed, by vehicle](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/skins.png)

## Sound mods

1. **Install from a .zip** holding a sound bank (`.bank`). It lands in the game's `sound/mod` folder.
2. Turn on **Use sound mods** (off by default). They load at the next game start.

**Use sound mods** adds one line to the game's `config.blk`, `enable_mod:b=yes` in its `sound` block - the game's own way -
and no other byte. A copy of the file stays in `user/config.blk.bak`, and turning the switch off puts the file back. It
is refused while the game runs, because the game may write `config.blk` back as it exits: close it first. If the line is
already there, written by you, WTFTD leaves it alone.

**This is the one setting of the game WTFTD ever changes**, and only when you turn this switch on.

## How it works underneath

Archives are treated as untrusted. Nothing from a `.zip` is written until all of it has passed: paths that leave their
folder, absolute paths, links, password-protected files and file types outside a short list (no executables, no scripts)
refuse the whole archive, as do too many files, too large a total and compression past 300 to 1. Files are written under
`UserSkins` and `sound/mod` only, and nothing gets replaced. Every installed file is listed in `user/mods_manifest.json`.
Uninstall has a part for this: *Skins and sound mods installed by WTFTD*, which also puts `config.blk` back.

## Limits

- Sound mods come from third parties, not from Gaijin. The game warns when one stops working, can turn them off, and some
  game modes don't allow them.
- Skins are the game's own feature and only you see them.
- **Not checked on a real install yet**: everything was checked in a made-up game folder. The skin in the game's
  customization, a real sound mod, the `config.blk` round trip and macOS paths are on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
- Some skins can't be drawn in the 3D view: it then shows the normal paint.
