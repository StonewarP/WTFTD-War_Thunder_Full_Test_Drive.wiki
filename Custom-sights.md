
**Where:** vehicle panel → **Ammunition** → **Custom sight**. Ground vehicles only.

Use a sight of your own with the vehicle you test.

## How to use it

1. Open a ground vehicle's panel, then the Ammunition step.
2. Under **Custom sight**, pick *The game's sight* (no change), a sight from your **UserSights** folder, or **Add a sight
   file** to add a `.blk` sight file.
3. Create the mission. WTFTD says *Sight “…” copied for …*.
4. In the game, **once** for that vehicle, pick `wtftd` in its sight settings: **Options → Main parameters → Ground
   vehicle battle settings → Sight settings → Reticle**.

![Custom sight, at the bottom of the Ammunition step](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/custom-sight.png)

## How it works underneath

WTFTD copies the sight as `wtftd.blk` into the game's `UserSights` folder for the vehicle the game loads: the custom
vehicle's host (for example `UserSights/us_m2a4/wtftd.blk`) and the vehicle itself (`UserSights/<vehicle>/wtftd.blk`).
It never changes the game's settings files: you pick the sight in the game yourself.
**Settings → Remove custom vehicle files** removes those copies too.

## Limits

- *No UserSights folder found* means the game hasn't created it yet: start War Thunder once with your account.
- **Not checked in game yet**: whether the game uses the host's sight folder or the tank's own with a custom vehicle.
