**Where:** Weapons → **Weapons**.

Every missile, bomb, rocket and torpedo of the game (~890), with stats from the game files, what each one is best at, a
comparison, the vehicles that carry it, and how many it takes to destroy a base.

![The Weapons tab: IR missiles ranked for a dogfight, the R-73 opened, three weapons ticked for a comparison](images/weapons-list.png)

## Categories and filters

![Air-to-surface: the guide opened, the nation list, the guidance chips and the Best for chips](images/weapons-guide.png)

- **Categories**: **IR air-to-air**, **Radar air-to-air**, **Surface-to-air**, **Anti-tank (ATGM)**, **Air-to-surface**,
  **Guided bombs**, **Bombs**, **Nuclear**, **Rockets**, **Torpedoes**, each with how many weapons it holds.
- **How to choose: (category)** opens a short guide: tips for the category, and the top 3 weapons for each use. A click
  on one of them opens its row.
- **Search a weapon…** finds a weapon by its name or by what carries it (`S-300` finds the 5V55R). A weapon of another
  category takes you there.
- **All nations** lists the nations: pick one to see only the weapons its vehicles carry.
- Guidance chips (**All**, **IR**, **TV**, **Laser**, **SACLOS**, **Beam rider**, **Active radar**, **Semi-active
  radar**, **Anti-radiation**, **GPS / INS**, **Manual (MCLOS)**, **Acoustic**) show when a category holds more than
  one kind.
- The count on the right says how many weapons are listed.

## What each row shows

Depending on the category: **Motor speed** (Mach for missiles, m/s for rockets and ATGMs, knots for torpedoes),
**Acceleration** off the rail, **Max G**, **Lock angle**, **Tracking** (the seeker's tracking rate), **Lock range** and
**All-aspect** lock range, **Range**, **Seeker range**, **Penetration**, **TNT equiv.**, **Explosive**, **Mass**,
**Caliber**, **Prox. fuse**, **Motor burn**, **BR** (the lowest RB battle rating of the vehicles that carry it) and
**Vehicles** (how many carry it). Hover a column for what it means; a click on a column sorts by it, a second click
turns the order round.

The **Guidance** column holds the guidance type and badges: **IRCCM** (flare rejection, a narrow tracking gate, or both,
graded and explained on hover), **INS**, **Datalink**, **Loft**, **Fire & forget**, **Wire**, **MITL** (the operator
steers it through its camera, new in 2.63) and **Instant win**. An imaging infrared seeker (AIM-9X Block 2, ASRAAM,
IRIS-T, PL-10, Python 5, R-74M2, MICA IR...) gets the top IRCCM grade, *Imaging seeker*: it sees a picture of the
target, not a hot spot, so flares hardly decoy it.

A click on a row opens its details:

- every stat as a tile;
- its rank in the category for each use (*Dogfight #1/62*);
- **Community view:** notes on well-known weapons, summarised from the official forum, wiki and Steam discussions
  (October 2026). Patches can make them outdated;
- **View in 3D** shows its model ([3D views](3D-views));
- **Carried by n vehicles**: the vehicles that carry it, by battle rating. A click opens the vehicle.

**Modify**, at the end of a row, makes your own version of the weapon ([My weapons](My-weapons)). Rows a pylon can't
carry (tank ATGMs, surface-to-air missiles, launchers) have none.

## Best for

**Best for** ranks the category for a use. Each chip says on hover what it weighs:

- IR air-to-air: **Dogfight**, **Head-on**, **Flare resistance**, **Long range**;
- Radar air-to-air: **Beyond visual range**, **Fire & forget**, **Close range**;
- Surface-to-air: **Long range**, **Agility**, **Fire & forget**;
- Anti-tank: **Killing tanks**, **Stand-off**, **Fire & forget**, **Speed**;
- Air-to-surface: **Stand-off**, **Fire & forget**, **Firepower**, **Killing tanks**;
- Guided bombs: **Firepower**, **Fire & forget**, **Stand-off**;
- Bombs: **Firepower**, **Explosive per kg**;
- Nuclear: **Raw power**, **Yield per kg**;
- Rockets: **Killing tanks**, **Blast**;
- Torpedoes: **Speed**, **Long range**, **Firepower**.

A chip adds a **Score** column and sorts by it: 100 is the best weapon of the category for that use, whatever the
filters. A second click takes it off.

## Nuclear

![Nuclear: the yields ranked by raw power, and the ground battles' killstreak nukes marked Instant win](images/weapons-nuclear.png)

**Nuclear** shows each bomb's **Yield** (5 kt to 1.6 Mt) and **Burst height**. The ground battles' killstreak nukes
(Mark 6, Mark 7…) carry an **Instant win** badge: in battle their explosion wins the match, and the game gives them no
yield. Each nuclear bomb lists the vehicles that carry it (mostly the game's killstreak aircraft); WTFTD mounts any of
them on any pylon ([Loadouts and pylons](Loadouts-and-pylons)).

## Compare

![Compare weapons: the R-73, AIM-9M and Magic 2 side by side, the best value of each row marked](images/weapons-compare.png)

- Tick up to 5 weapons, from any category. A bar at the bottom lists them: **×** takes one out, **Clear** empties it.
- **Compare (n)**, from 2 weapons on, opens **Compare weapons**: guidance, every stat with the best value marked, the
  **Best for** scores (on the same 0 to 100 scale as the table), the number of vehicles and the community view.

## Bombing a target

![Bombing a target: an airfield in Realistic at BR 5.0, and how many of each bomb destroy it](images/weapons-bombing.png)

For **Bombs**, **Guided bombs**, **Air-to-surface** and **Rockets**, the **Bombing a target** panel sits above the table:

- **Base that doesn't come back**, **Base that respawns** or **Airfield**;
- **Arcade** or **Realistic / Simulator**;
- **BR of the battle**;
- **Respawns** (Realistic / Simulator, not for a base that respawns): the mission's respawns, which multiply the
  target's HP.

The panel shows the target's HP, and two columns appear in the table:

- **Damage**: what one weapon takes off the target, from its TNT equivalent and the game's explosion table;
- **To destroy it**: how many it takes, all landing in the target's zone.

That table isn't proportional: several small bombs do more than one big one of the same weight, as in game. Napalm and
incendiary bombs hurt a bombing zone through their own multiplier and get no count (*napalm* in the column).

## How it works underneath

All values are read from the weapons' files in the game data WTFTD built. Speeds come from the motor (thrust, burn time,
mass), capped by the game's limits. Rankings are computed from those stats only. The target's HP comes from the game's
mission templates by the battle's BR, and the damage from its explosion table. The ticked weapons, the guide open or
closed and the target picked are kept for the next time.

## Limits

- Real performance also depends on the launch platform (radar, speed, altitude) and on game patches: the rankings are a
  guide.
- Bombing a target was worked out from the game's files and players' reports, not measured in game. Not counted: fires
  after the hit, maps that set their own values, airfields on maps without bases (+20 %). How the battle's BR maps to the
  templates' level is a deduction.
- Community notes are a summary from October 2026.
