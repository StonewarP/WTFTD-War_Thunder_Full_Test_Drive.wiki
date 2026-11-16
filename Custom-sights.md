
**Where:** vehicle panel → **Ammunition** → **Custom sight**, at the bottom of the step. Ground vehicles only.

Use a sight of your own with the vehicle you test.

![Custom sight, at the bottom of a T-72A's Ammunition step, on a sight of WTFTD's library](images/custom-sight.png)

## The options

- The list: **The game's sight** (no change, the default), then every sight WTFTD knows, as *name · where it is*:
  - *name · WTFTD*: a sight of WTFTD's own library: the ones you added here, and those from a pack or from WT Live
    ([Mods](Mods) → Sights);
  - *name · folder*: a sight of the game's `UserSights` folder, under its vehicle's folder (or `all_tanks`).

  A sight picked for this vehicle that isn't found any more shows with ⚠.
- **Add a sight file**: pick a `.blk` sight file on your PC. It goes into WTFTD's library (`user/sights`) and is picked
  for this vehicle.
- The note under the list says where to pick the sight in the game. *No UserSights folder found: start War Thunder once
  with your account.* shows when the game hasn't created that folder yet.

## How to use it

1. Open a ground vehicle's panel, then the Ammunition step.
2. Under **Custom sight**, pick a sight, or **Add a sight file**.
3. Create the mission. WTFTD says *Sight "wtftd" copied for …*, with the vehicles it was copied for.
4. In the game, **once** for that vehicle, pick `wtftd` in its sight settings: **Options → Main parameters → Ground
   vehicle battle settings → Sight settings → Reticle**. Later missions only change that file's content.

## How it works underneath

WTFTD copies the sight as `wtftd.blk` into the game's `UserSights` folder for the vehicle the game loads: the custom
vehicle's host (for example `UserSights/us_m2a4/wtftd.blk`) and the vehicle itself (`UserSights/<vehicle>/wtftd.blk`).
It never changes the game's settings files: you pick the sight in the game yourself. Every copy is listed in
`user/sights_manifest.json`; **Settings → Remove custom vehicle files** removes those copies too. The sights of the
game's folder are yours: WTFTD never deletes them.

## Limits

- *No UserSights folder found* means the game hasn't created it yet: start War Thunder once with your account.
- A sight file must be a `.blk` of 512 KB at most.
- **Not checked in game yet**: whether the game uses the host's sight folder or the tank's own with a custom vehicle.
