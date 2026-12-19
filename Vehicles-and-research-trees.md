**Where:** Vehicles → Vehicles.

Every vehicle of the game (about 3,400, over 3,700 with the non-playable units), with pictures from the War Thunder
wiki and encyclopedia, as a grid or as the game's research trees, with filters, stats, sorting, a weapon picker and a
side-by-side comparison.

![The vehicle grid with its filters on the left](images/vehicles-and-research-trees-grid.png)

## Browsing

- **Grid** or **Tree** (top right of the list). Each card shows the vehicle's rank, its battle rating in the BR mode
  of the filters, a star when it's a favourite, and a tick that marks it as owned in one click (**Mark as owned**, see
  [My hangar](My-hangar)). A badge gives its rarity: *Premium*, *Squadron*, *Pack*, *Event*, *Removed* or
  *Non-playable*.
- The **Tree** shows one nation and one vehicle type at a time, as in the game: pick a nation (*Pick a nation*, or one
  flag of the filters), then the type with the tabs above the tree (Ground, Aircraft, Helicopters, Boats, Ships).
  Leaving *All* for the tree picks Ground. A folder shows how many vehicles it holds and its BR range, and opens on a
  click. Premium and event vehicles sit in their own columns on the right, as in the game. The filters still apply:
  what they leave out is dimmed, not hidden.

![The German ground tree, a folder open](images/vehicles-and-research-trees-tree.png)

The sidebar's filters:

- **Categories**: **All**, **Ground**, **Aircraft**, **Helicopters**, **Boats**, **Ships**, each with its count.
- **Nations**: click flags to keep only those nations (several can be on); in the tree, one nation at a time.
- **Rank**: I to the highest rank, several at once.
- **Battle rating**: a range from 1.0 up to the highest BR in the game data, with its **BR mode** (**AB** / **RB** /
  **SB**). The BR mode also sets the BR on the cards and the mode of the economy figures.
- **Type** (once a category is picked): the game's own classes with their counts (Light Tank, Medium Tank, Heavy Tank,
  Tank Destroyer, SPAA, Fighter, Jet Fighter, Interceptor, Strike Aircraft, Bomber, Destroyer...), several at once.
- **Stats & weapons**: see [below](#stats-and-fine-search).
- **Options**: **Favorites only**, **Owned only** (see [My hangar](My-hangar)), **Premium & event only**, and
  **Show non-playable units** (AI, removed and unreleased units found in the game files: they may not load or behave
  oddly).
- **Reset filters** clears them all.

**Sort** (grid only): **Battle rating**, **Rank**, **Name**, **Nation**, **Rarity** (rarest first), or any stat of the
*Performance* list, best first (↓ the highest, ↑ the lowest). Sorted by a stat, each card shows its value.

The **search box** at the top (**Ctrl K** from anywhere) finds a vehicle by name or ID.

## Stats and fine search

The sidebar's **Stats & weapons** section:

- **min / max** on each stat of the picked category (with *All*, only top speed, crew and the costs: *Pick a vehicle
  type to filter by all its stats*). Sort by the same stat to see it on the cards: fastest, best turning, best
  armored...
- The stats: top / reverse speed, power-to-weight, engine power, mass, turret / hull armor (front / side / rear), turret
  traverse, vertical aiming, main gun caliber, best AP and HEAT penetration, reload; for aircraft and helicopters turn
  time, roll rate, climb rate, top speed altitude, ceiling, thrust-to-weight (power-to-weight for propeller aircraft),
  wing loading; for ships displacement and engine power; crew; research and purchase cost; repair cost and rewards (see
  [Economy](#economy)).

![Ground vehicles over 60 km/h, best turret armor first](images/vehicles-and-research-trees-stats.png)

- **Weapon or ammo carried**: **Choose weapons...** opens the weapon picker (**Choose weapons**): the weapons and shells
  the vehicles of the picked category carry, by their game icon, with how many vehicles carry each. Narrow it with the
  categories (**All**, **Air-to-air · IR**, **Air-to-air · radar**, **Air-to-ground missiles**, **Anti-tank missiles**,
  **Rockets**, **Bombs**, **Guided bombs**, **Nuclear**, **Torpedoes**, **Mines**, **Targeting pods**, **Drop tanks**,
  **Guns & cannons**, **Shells & ammo**, as the category has them) or the search box (**Search a weapon or shell...**).
  *Shells & ammo* starts with shell types (*Any APFSDS*, *Any HEATFS*...). Click weapons to pick them: vehicles must
  carry **all** the picked weapons. **Clear** drops them, **Done** closes the window. The picked weapons stay in the
  sidebar, under the button, each with its ×.

| Weapon picker | Carrying the AIM-9L, fastest first |
|---|---|
| ![The weapon picker, AIM-9L picked](images/vehicles-and-research-trees-weapon-picker.png) | ![Aircraft carrying the AIM-9L, sorted by top speed](images/vehicles-and-research-trees-weapon-search.png) |

## The vehicle panel

Click a vehicle to open its panel (drag its left edge to resize it, **Drag to resize**).

![The Leopard 2A6's panel](images/vehicles-and-research-trees-panel.png)

The top of the panel has:

- its rank and type, and the buttons: the star (**Add to favorites**), the tick (**Mark as owned**, see
  [My hangar](My-hangar)), **Add to comparison**, the cube (**View in 3D**, see [3D views](3D-views)),
  **Open on the wiki** (its page on the War Thunder wiki), the full screen button
  ([Your first mission](Your-first-mission)) and **Close**;
- its name, full name and ID, its battle ratings AB / RB / SB;
- its stats, with **Stock** / **All upgrades**: the values that modules change are highlighted, and hovering one shows
  both;
- **Economy** and **Research path** ([below](#economy));
- a line when it changed in the latest game patch (*Changed in* ...: a click shows it in [What changed](What-changed));
- its installed skins, each with **View in 3D** and its folder ([Mods](Mods));
- **Breaking limits** for aircraft and helicopters ([below](#breaking-limits));
- **Signatures** (the aircraft and helicopters the game gives them to, 137): **Radar**, the multiplier the game applies
  to its radar cross-section from the **front**, **side** and **rear** (stealth shaping lowers it; the RCS in m² that
  the game's card shows from rank VI is worked out by the game, not in its files); **IR, engine**, the multiplier on its
  engines' infrared brightness, and **IR, airframe**, its airframe's own;
- **Measured**: what the [Test bench](Test-bench) measured for it (aircraft and helicopters, Windows and Linux), with a button to
  the bench.

Below come the setup steps (Loadout, Ammunition, Modifications, Cheats, Fuel, Advanced) described in
[Your first mission](Your-first-mission), and at the bottom: **Save to My vehicles** (save icon), **Share**,
**Preview .blk** and **Select vehicle** ([Setups and sharing](Setups-and-sharing)).

## Compare up to 5 vehicles

**Add to comparison** (in the vehicle panel) adds a vehicle to the tray at the bottom left. The tray lists them, each
with its ×; **Clear** empties it and **Compare (n)** opens the table (two vehicles or more).

![The comparison tray with three tanks](images/vehicles-and-research-trees-compare-tray.png)

The table goes in sections. A bar marks the rows where the vehicles differ, and the best value is highlighted; the
vehicle columns all have the same width. Each column has its × and **Open**, which opens the vehicle's panel.

![Comparison of the M1A2 Abrams, Leopard 2A6 and T-90A](images/vehicles-and-research-trees-compare.png)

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

![Protection, optics and crew rows of the same comparison](images/vehicles-and-research-trees-compare-more.png)

**Stock / All upgrades** applies here too: a rangefinder, a thermal sight or smoke grenades that come with a module are
left out of a stock vehicle.

## Research path

In the vehicle panel, under Economy (click **Research path** to open it): each vehicle along the line from the first
one to this one, with its research (RP) and purchase (SL) cost and its reward in research points, and the totals on
the line itself. Vehicles you marked as owned are left out of the totals (*n left*). Modules, crew training and the
rank requirements are not counted. **Add to my research plan** puts the vehicle in your plan ([My hangar](My-hangar)).

![Economy and research path of the Leopard 2A6](images/vehicles-and-research-trees-economy.png)

## Economy

What a vehicle costs and earns, for the **AB** / **RB** / **SB** mode you pick in the panel or in the filters (they
are the same switch): research and purchase cost, repair cost stock and with all upgrades, Silver Lions and Research
Points rewards, free repairs. The numbers sort and filter like the other stats, stand in the comparison with the best
one marked, and [What changed](What-changed) lists them. They are worked out as the game's own card does, rounding
included, and matched the official wiki on the 26 vehicles checked. A premium vehicle's reward includes its premium
bonus. There is no estimate of the battles needed to research a vehicle.

## Breaking limits

For aircraft and helicopters: max speed, max Mach, gear limit, engines, fuel capacity and empty mass, then the flaps'
limits by position and the variable sweep's limits by position (speed and Mach), read from the flight model. The same
limits drive the alarms of [My overlay](My-overlay-and-alarms).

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
