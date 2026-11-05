
**Where:** vehicle panel → **Ammunition** (step 2).

Shells, belts and countermeasures, with the game's own icons, and the penetration of every shell by distance.

![The Ammunition step of a T-72A, with penetration by distance](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/ammunition.png)

## Tanks and ground vehicles

- **4 shell slots** (Slot 1-4), each with a shell type and a number of **Rounds**, and the total against the vehicle's
  capacity (`used / cap rounds`). **Fill** and **Split evenly** share the rounds out. *Over capacity* warns that the game
  may clamp it.
- **Show ammo not normally available** adds shells the vehicle doesn't normally get.
- A missile beside the gun (Gepard 1A2, BMP-2…) gets a slot of its own, full.
- **SAM launchers and ATGMs** start on a named missile set, as in the game's own missions (Crotale NG, Strela-10,
  Chaparral…). A **SAM battery**'s radar vehicle (FSAF SAMP/T, NASAMS, Buk-M3, IRIS-T SLM, Sky Sabre…) holds its launchers'
  missiles, as in the game: 16 Aster-30 on the SAMP/T. In game, deploy a launcher with the *Deploy launcher* key to fire.
- **Custom sight**: see [Custom sights](Custom-sights).

## Aircraft, helicopters and ships

- **Belts** per gun (or group of guns), with the game's belt icons, and what the belt's best round pierces, fragments
  included.
- **Flares / chaff split**: for countermeasure launchers that take both, choose how many of each; the sum is the
  launcher's capacity, like the game's countermeasure slider.

## Penetration by distance

**Penetration by distance** draws a curve for every shell and guided missile of the gun, with the values at 10, 100,
500, 1000 and 2000 m (flat armor, shell at 0°). ● marks the loaded shells. It covers armor-piercing of all kinds (AP,
APCBC, APHE, APCR, APDS, APFSDS, steel darts), HE, HEAT, HESH and guided missiles.

The value is the game's own table when the shell's file has one. Otherwise it is computed (marked ≈) from the shell's
speed, mass and drag with the formulas the game uses: DeMarre for full-calibre shells, Lanz-Odermatt for long rods,
with the speed left at each distance. On the shells compared, it is within 1 mm of the official wiki.

## How it works underneath

The mission's ammunition is written the way the game spawns a vehicle: each set with its count, and for aircraft each
slot tagged with its weapon and countermeasure counts per launcher. The icons come from the game's own icon table, so
they follow game updates.

## Limits

- For aircraft and ships, belts are matched to gun groups in order (best effort).
- The flares / chaff split is checked in game on the F-14B, MiG-29SMT and Su-25; other aircraft aren't.
- SAM batteries: the launchers are units of their own, so **Unlimited ammo** doesn't refill them, and the game limits each
  one to its real load (8 Aster-30 per SAMP/T launcher).
- Penetration was compared with the official wiki's tables, never with the game itself; ship, boat and helicopter guns
  were never compared with anything.
