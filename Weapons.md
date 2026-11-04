# Weapons

**Where:** Weapons → **Weapons**.

Every missile, bomb, rocket and torpedo of the game (~870), with stats from the game files, what each one is best at, a
comparison, the vehicles that carry it, and how many it takes to destroy a base.

| IR missiles ranked for dogfight, R-73 details and community view | Comparing weapons side by side |
|---|---|
| ![Weapons page](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/11-weapons.png) | ![Weapon comparison](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/12-weapons-compare.png) |

## Categories

IR air-to-air, Radar air-to-air, Surface-to-air, Anti-tank (ATGM), Air-to-surface, Guided bombs, Bombs, **Nuclear**,
Rockets, Torpedoes. Filter by nation, or **Search a weapon…**: the search also finds a weapon by what carries it
(`S-300` finds the 5V55R) and goes to its category.

## What each row shows

Depending on the category: guidance (IR, TV, laser, SACLOS, beam rider, active / semi-active radar, anti-radiation,
GPS / INS…), a **Score** (100 = the best weapon of the category), motor speed, max G, lock angle, seeker tracking rate, lock
range and all-aspect lock range, range, seeker range, penetration, TNT equivalent, explosive, mass, caliber, proximity
fuse, motor burn, acceleration off the rail, lowest BR and number of vehicles that carry it. Hover a column for what it
means. Badges mark IRCCM (flare rejection, narrow tracking gate, or both, graded and explained), active seeker, inertial
guidance, datalink, loft, fire & forget and wire guidance.

**Nuclear** shows each bomb's yield (5 kt to 1.6 Mt) and burst height, ranked by raw power and yield per kg. The ground
battles' killstreak nukes (Mark 6, Mark 7…) carry an *Instant win* badge: the game gives them no yield. No aircraft carries
the others in game: mount them on any pylon in WTFTD ([Loadouts and pylons](Loadouts-and-pylons)).

## Best for, guide and community notes

- **Best for** ranks the category for a use: dogfight, head-on, flare resistance, long range, beyond visual range, fire &
  forget, close range, agility, killing tanks, stand-off, speed, firepower, explosive per kg, blast… Each says what it
  weighs.
- **How to choose** gives a short guide per category.
- **Community view**: notes on well-known weapons, summarised from the official forum, wiki and Steam discussions
  (October 2026). Patches can make them outdated.

## Compare, carriers, 3D, modify

- Tick up to 5 weapons, then **Compare (n)** shows them side by side.
- **Carried by n vehicles** lists the vehicles that carry a weapon.
- **View in 3D** shows its model ([3D views](3D-views)).
- **Modify** makes your own version of it ([My weapons](My-weapons)).

## Bombing a target

For bombs, guided bombs, air-to-surface weapons and rockets: pick a **Base that doesn't come back**, a **Base that
respawns** or an **Airfield**, *Arcade* or *Realistic / Simulator*, and the **BR of the battle**. Two columns appear:

- **Damage**: what one weapon takes off the target, from its TNT equivalent and the game's explosion table;
- **To destroy it**: how many it takes, all landing in the target's zone.

That table isn't proportional: several small bombs do more than one big one of the same weight, as in game. Napalm and
incendiary bombs hurt a bombing zone through their own multiplier and get no count.

## How it works underneath

All values are read from the weapons' files in the game data WTFTD built. Speeds come from the motor (thrust, burn time,
mass), capped by the game's limits. Rankings are computed from those stats only. The target's HP comes from the game's
mission templates by the battle's BR, and the damage from its explosion table.

## Limits

- Real performance also depends on the launch platform (radar, speed, altitude) and on game patches: the rankings are a
  guide.
- Bombing a target was worked out from the game's files and players' reports, not measured in game. Not counted: fires
  after the hit, maps that set their own values, airfields on maps without bases (+20 %). How the battle's BR maps to the
  templates' level is a deduction.
- Community notes are a summary from October 2026.
