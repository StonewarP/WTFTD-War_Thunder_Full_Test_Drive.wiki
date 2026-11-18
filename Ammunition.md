
**Where:** vehicle panel → **Ammunition** (step 2).

Shells, belts and countermeasures, with the game's own icons, and the penetration of every shell by distance. The
step's summary shows the rounds loaded (`44 / 44 rounds`) for a ground vehicle, the number of belts otherwise.

## Tanks and ground vehicles

![The Ammunition step of a T-72A: three shell types, penetration by distance, the custom sight](images/ammunition.png)

The main gun gets **4 shell slots**, numbered 1 to 4, each with its colour:

- the shell list: type, shell name and best penetration (`APFSDS · 3BM22 · 425 mm pen.`); *Default* marks the
  vehicle's default shell, **Empty** leaves the slot unused;
- the number of rounds, typed in or set with **−** and **+** (by 10 when the gun holds 200 rounds or more). A shell
  picked for an empty slot starts with 10 rounds, taken from the first filled slot when the gun would hold too many;
- the bar under the slots shows each slot's share and the total against the gun's capacity (`used / cap rounds`).

**Fill** gives slot 1 every round the other slots leave. **Split evenly** shares the capacity out between the slots in
use. *Over capacity* warns when the total is above what the gun holds: the game may clamp it.

![Four shells, one not normally available (⚠), and the over-capacity warning](images/ammunition-over-capacity.png)

- **Show ammo not normally available** (shown when there is some) adds the shells the vehicle doesn't normally get;
  they are marked ⚠ in the list.
- A missile beside the gun (Gepard 1A2, BMP-2…) gets its own penetration curve, and in the mission one of the slots
  left empty, full: keep one of the four slots empty for it.
- **SAM launchers and ATGMs** start on a named missile set, as in the game's own missions (Crotale NG, Strela-10,
  Chaparral…). A **SAM battery**'s radar vehicle (FSAF SAMP/T, NASAMS, Buk-M3, IRIS-T SLM, Sky Sabre…) holds its launchers'
  missiles, as in the game: 16 Aster-30 on the SAMP/T. In game, deploy a launcher with the *Deploy launcher* key to fire.

![A SAM battery's radar vehicle (FSAF SAMP/T) holding 16 Aster-30](images/ammunition-sam-battery.png)

- **Custom sight**, at the bottom: see [Custom sights](Custom-sights).

## Aircraft, helicopters and ships

*Belts are matched to gun groups in order (best effort).* Each gun (or group of identical guns, `5 guns`) gets:

- the **belt** list, with the game's belt icons drawn as the hangar draws them; *Default* is the gun's default belt;
- the penetration of the chosen belt by distance, fragments included;
- **Replace with** (aircraft and helicopters, with [custom vehicles](Custom-vehicles) on): the aircraft's own gun by
  default, or any aircraft gun of the game in its place (an MG 151/20 by an NS-23). Both guns of a pair change, and the
  new one fires its own default belt (*The new gun fires its own default belt.*).

**Flares / chaff split**: for countermeasure launchers that take both, choose how many **Flare** and **Chaff** with the
two boxes or the slider; the sum is the launcher's capacity, like the game's countermeasure slider. Counts move by the
number of launchers.

![The Ammunition step of an F-14B: the cannon's belt with its penetration, the flares / chaff split](images/ammunition-aircraft.png)

Ships and boats get the same lists, one belt per gun group (main guns, anti-aircraft guns…).

![A destroyer's main guns: 5 guns, default HE belt, penetration by distance](images/ammunition-ship.png)

## Penetration by distance

**Penetration by distance** draws a curve for every shell and guided missile of the gun (for a belt: the belt chosen),
with the values at 10, 100, 500, 1000 and 2000 m (flat armor, shell at 0°). ● marks the loaded shells; hover a point to
read it. It covers armor-piercing of all kinds (AP, APCBC, APHE, APCR, APDS, APFSDS, steel darts), HE, HEAT, HESH and
guided missiles.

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
- A gun replaced by another weapon in [Modifications](Modifications) drops the shells picked here: they were the old
  gun's.
- **Replace with** on aircraft only offers itself for guns listed on the aircraft itself with more than one belt (the
  ones this step shows): a modern jet's gun declared by its weapon slots (Rafale, Eurofighter), or a gun with a single
  belt, keeps its own. Not checked in game yet.
- A gun with only one belt in the game's files has nothing to choose: the Rafale's 30 mm, for one, fires a single
  SAP-HEI round with no tracer, in the game as here.
- Penetration was compared with the official wiki's tables, never with the game itself; ship, boat and helicopter guns
  were never compared with anything.
