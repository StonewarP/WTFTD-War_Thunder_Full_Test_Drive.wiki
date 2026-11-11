
**Where:** Vehicles → Vehicles.

Every vehicle of the game (3,700+), with pictures from the War Thunder wiki and encyclopedia, as a grid or as the game's
research trees, with filters, stats, sorting, a weapon picker and a side-by-side comparison.

![Vehicle browser](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/01-browse.png)

| Research trees | Stats: tanks over 60 km/h, best turret armor first |
|---|---|
| ![Research tree](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/02-tree.png) | ![Stats filters](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/07-stats.png) |

## Browsing

- **Grid** or **Tree** view (top of the list). In the tree, pick a nation; folders of vehicles open on a click;
  *Premium & special* vehicles sit apart.
- **Categories**: All, Ground, Aircraft, Helicopters, Boats, Ships.
- **Filters**: Nations, Rank, Battle rating (up to the highest BR in the game data) with its **BR mode** (AB / RB / SB), **Type** (light / medium / heavy tank,
  tank destroyer, SPAA, fighter, bomber, attacker, helicopter, drone, destroyer… with the game's own names),
  *Premium & event only*, *Favorites only*, *Owned only* (see [My hangar](My-hangar)), and *Show non-playable units*
  (AI, removed and unreleased units found in the game files: they may not load or behave oddly). **Reset filters**
  clears them.
- **Sort** by battle rating, rank, name, nation, **rarity** (with badges: premium, squadron, pack, event, removed,
  non-playable) or any stat.
- The **search box** (Ctrl K) finds a vehicle by name or ID.

## Stats and fine search

Open **Stats & weapons** in the filters:

- **Stats** on each card: top / reverse speed, power-to-weight, engine power, mass, turret / hull armor (front / side /
  rear), turret traverse, vertical aiming, main gun caliber, best AP and HEAT penetration, reload; for aircraft turn time, roll rate,
  climb rate, top speed altitude, ceiling, thrust-to-weight, wing loading; for ships displacement and engine power; crew; research and
  purchase cost; repair cost and rewards (see [Economy](#economy)).
- **Upgrades: Stock / All upgrades** switches every stat. Stock values come from the modules' penalties; for aircraft
  (speed, climb, turn) they are estimated from the modules' effects.
- **min / max** on any stat (pick a vehicle type to filter by all its stats), and sort by it: fastest, best turning,
  best armored…
- **Weapon or ammo carried**: type a name (`AIM-9L`, `DM53`, `B61`), or **Choose weapons…** to open the **weapon
  picker**: pick weapons by their game icon (missiles, bombs, rockets, nuclear, guns, shells - or a shell type like
  *Any APFSDS*), with how many vehicles carry each. Vehicles must carry **all** the picked weapons.

| Carrying the AIM-9L, fastest first | Weapon picker |
|---|---|
| ![Weapon search and stats](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/08-stats-drawer.png) | ![Weapon picker](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/09-weapon-picker.png) |

## The vehicle panel

Click a vehicle to open its panel (drag its edge to resize it). The top of the panel has:

- the star (**Add to favorites**), the tick (**Mark as owned**, see [My hangar](My-hangar)), **Add to comparison**, the
  cube (**View in 3D**, see [3D views](3D-views)), **Open on the wiki**, and **Close**;
- its rank, type, battle ratings and stats;
- **Economy**, **Research path**, **Breaking limits** (aircraft and helicopters), **Measured** results from the
  [Test bench](Test-bench), its skins ([Skins and sounds](Skins-and-sounds)), and a line when it changed in the latest
  game patch ([What changed](What-changed)).

Below come the setup steps (Loadout, Ammunition, Modifications, Cheats, Fuel, Advanced) described in
[Your first mission](Your-first-mission), and at the bottom: **Save to My vehicles**, **Share**, **Preview .blk** and
**Select vehicle**.

## Compare up to 5 vehicles

The **Add to comparison** button (next to the favorite star, on a card or in the panel) adds a vehicle; **Compare (n)**
opens the table, in sections. A bar marks the rows where the vehicles differ, and the best value is highlighted; the
vehicle columns all have the same width.

- **Battle rating**; **Performance**: every stat, gears, and the measured rows of the [Test bench](Test-bench);
  **Flight model**: airframe and Mach limits, gear limit, critical angle of attack, empty mass, fuel, engines.
- **Firepower**: caliber, penetration, reload, traverse and vertical aiming, main gun ammunition, depression /
  elevation, stabilizer, autoloader, guns with their count and rounds, shell types, pylon weapons, maximum weapon load,
  fire directors (ships).
- **Protection**: armor, active protection (sector, shots), smoke grenades, engine smoke screens.
- **Optics and night vision**: gunner and commander sight zoom, night vision of each seat (thermal or infrared, and its
  generation), rangefinder (laser or optical), automatic target tracker.
- **Radar**: search radar, detection range, scan zone, look-down (head-on, all aspects), track while scan and its
  targets, surface search, tracking radar and its range, modes (IFF, BVR and close combat lock, helmet sight lock,
  semi-active missiles, command guidance, target type ID, datalink), frequency bands, IRST, passive receiver (ESM).
- **Warning and countermeasures**: radar warning receiver with its range, bands and warnings (lock, launch, threat
  types), missile and laser warning, countermeasure charges, automatic countermeasures.
- **Avionics** (aircraft): sights and designators (CCIP, CCRP, helmet sight...), weapon guidance.
- **Crew** with its seats, and **Economy**.

**Stock / All upgrades** applies here too: a rangefinder, a thermal sight or smoke grenades that come with a module are
left out of a stock vehicle.

![Vehicle comparison](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/10-compare.png)

## Research path

In the vehicle panel: each vehicle along the line from the first one to the one you picked, with its research (RP) and
purchase (SL) cost, the totals, and each vehicle's reward in research points. Modules, crew training and the rank
requirements are not counted. A goal can go to your research plan ([My hangar](My-hangar)).

## Economy

What a vehicle costs and earns, for the AB / RB / SB mode you pick in the panel or in the filters: repair cost stock and
with all upgrades, Silver Lions and Research Points rewards, free repairs, research and purchase cost. The numbers sort
and filter like the other stats, stand in the comparison with the best one marked, and [What changed](What-changed)
lists them. They are worked out as the game's own card does, rounding included, and matched the official wiki on the 26
vehicles checked. A premium vehicle's reward includes its premium bonus. There is no estimate of the battles needed to
research a vehicle.

## Breaking limits

For aircraft and helicopters: max speed, max Mach, gear and flaps limits, variable sweep, engines, fuel capacity and
empty mass, read from the flight model. The same limits drive the alarms of [My overlay](My-overlay-and-alarms).

## How it works underneath

Everything comes from the game database WTFTD built on your PC (see [Install and first launch](Install-and-first-launch)).
Aircraft and armor stats come from the game's own stat cards; others are computed from the vehicle files (tank top speed
from the gearbox). Armor-piercing penetration is the shell's own table when its file has one, else computed with the
formulas the game uses (DeMarre, Lanz-Odermatt) - see [Ammunition](Ammunition). Pictures are fetched from the War Thunder
wiki and encyclopedia as you browse.

The comparison's radars, warning receivers, optics and protection are summed up the way the game's own X-ray card does
(its interface scripts): a radar's range is the longest of its transmitters, its scan zone the widest of its patterns,
look-down and track while scan come from its signals and modes. A module that brings a sensor, a sight or smoke counts
with all upgrades only.

## Limits

- Computed stats are estimates: tank top speed from the gearbox is within about ±10 %.
- Stock aircraft performance is estimated from the modules' effects.
- Research path: modules, crew training and rank requirements are not counted.
- Non-playable units may not load or behave oddly in a mission.
- Comparison: the sensors of a pod on a pylon (targeting, ECM) are left out, ship armor is not compared.
