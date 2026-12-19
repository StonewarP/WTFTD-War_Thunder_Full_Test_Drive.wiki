
**Where:** Maps → **Maps** and Maps → **My maps**.

Every map you can test on, each with the game's own tactical map as its picture. A mission is a vehicle and a map:
pick them in any order, they meet in the bottom bar ([Your first mission](Your-first-mission#the-bottom-bar)).

![The Maps tab with a tank picked: the "For Leopard 2A4" filter, the test drive maps and the ground battle maps](images/maps-list.png)

## What's in the Maps tab

One tile per map: its tactical map, its name, the kinds of vehicles it has variants for (icons) and how many variants it
holds. A tile whose variant is in the bottom bar carries a ✓ chip with that variant's kind. The maps come in four
sections:

- **Test drive maps**: the game's official Test Drive / Test Flight scenarios (about 80 of them) with their targets -
  firing range, Fulda, naval range, airfields, heli ranges, carriers, seaplane bases… - plus the **hangar maps** (regular,
  winter, Halloween, Lunar New Year, anniversary): 36 maps in all.
- **Ground battle maps** (beta): the game's Domination layouts, see [Ground battle maps](Ground-battle-maps). A map that
  also has a test drive (Fulda, Sinai…) stays under Test drive maps, its Domination layouts in its window.
- **Air battle maps** (beta): the game's Air RB and air duel layouts, 122 on 59 maps, *Side A* or *Side B* (and
  *Air RB* or *Air duel* in the variant's tags). You start at that side's spawn. **Edit on the map** shows the other
  side's spawn and, in Air RB, the bases (**Allied base** / **Enemy base**, their buildings) and the airfields. No AI of
  their own: **Fill with AI** puts fighters and bombers on each side ([Fill with AI](Scenario-editor#fill-with-ai)).
  A tank map with an Air RB layout too stays under Ground battle maps.
- **All the game's other maps** (beta): the game's other maps (79 of them) as a **Bare map** - you alone, no targets -
  for each kind of vehicle the map suits, placed where the game's own missions (battles, training…) put that kind of
  vehicle. Aircraft start in the air. Add units with **Edit on the map**.

![The "All the game's other maps" section](images/maps-other-maps.png)

The bar above the tiles:

- **For {vehicle}** (only once a vehicle is picked, and chosen for you then): the maps that have a variant made for
  that vehicle. **All**: every map. **Ground**, **Aircraft**, **Helicopter** (drones too), **Ship**, **Boat**: the maps
  with a variant for that kind of vehicle.
- **Search a map…**: filters by name (the map's or its scenarios').
- **{n} maps**: how many tiles are shown. Maps that suit the picked vehicle come first.

## Choosing a map

1. Click a map: its window lists its **variants** (scenarios), those made for your vehicle first.
2. **Choose** a variant: it goes into the bottom bar (the button then reads **Chosen**).
3. Or **Edit on the map** to change it in the [Scenario editor](Scenario-editor) (move, add or remove units, your start),
   even before picking a vehicle. Once you've edited it, the button shows how many changes it holds
   (*{n} change(s)*).

![A map's window: Fulda Gap with a variant chosen and edited, Save…, and the map's settings](images/maps-map-window.png)

Each variant row says what it is:

- its kind (**Ground**, **Aircraft**, **Helicopter**, **Drone**, **Ship**, **Boat**) and, for the hangars, its name;
- its start: *Ground start* or *Air start*;
- tags: *Jet*, *Carrier*, *Seaplane*, *Seaplane base*, *Rocket plane*, *In flight*, *Modern*, *Universal*, *Hangar*,
  *Night*; *Targets of {nation}* when the targets belong to one nation;
- *Domination · side A / B* (· *layout 2*) for a [ground battle map](Ground-battle-maps), *Bare map* for one of the
  game's other maps;
- warnings: *Not made for this vehicle* (it doesn't suit the vehicle in the bottom bar), *Map not installed* (the
  game has no files for that level on this PC: the row can't be chosen).

![A bare map's window: one variant per kind of vehicle](images/maps-bare-map.png)

If the map you picked doesn't suit the vehicle you take next, WTFTD says so (*{map} doesn't suit this vehicle: {other}
picked instead.*) and picks another one.

## Map settings

Once a variant is chosen, the map window shows **Settings of {map}** (or of your saved variant). They belong to the map:
they go with any vehicle, and into the variant when you save it. Before that it says *Choose a variant to set its
targets, enemies, time and weather.*

- **Enemy units**:
  - **As in the scenario**: the enemies behave as the scenario says (the test drives' targets don't fire).
  - **Don't shoot back**: no enemy can fire.
  - **Shoot**: the scenario's enemies set to hold fire fire at will (a unit whose **Fire** you set in the editor keeps
    yours).
- **Time of day**: **As scenario**, **Day**, **Morning**, **Noon**, **Evening**, **Dusk**, **Dawn**, **Night**.
- **Weather**: **As scenario**, **Clear**, **Good**, **Hazy**, **Thin clouds**, **Cloudy**, **Cloudy & windy**,
  **Overcast**, **Poor**, **Rain**, **Thunderstorm**, **Fog**.
- **Ticket loss** (ground battle maps only): **As the game**, **Slow**, **Very slow**, **None**. See
  [Ground battle maps](Ground-battle-maps).

Where and how you start (ground or air, altitude, speed, heading) is set on the map itself: **Edit on the map → You**
([Scenario editor](Scenario-editor#your-start-you)).

## My maps

An edited variant (or one whose settings you changed) can be saved under a name: **Save…** on its row in the map window.
The saved variant then shows under the variant it comes from, with a ★:

![A saved variant under its scenario: Chosen, Edit on the map, Update, Rename and delete](images/maps-saved-variant.png)

- *from {scenario}* and *{n} change(s)* say what it holds; *modified* says you changed it since it was saved.
- **Choose** / **Chosen**: makes it the mission's map, with any vehicle.
- **Edit on the map**: opens it in the [Scenario editor](Scenario-editor).
- **Update** (once *modified*): saves the changes into it.
- **Rename** (the sliders icon) and the bin: renames or deletes it. A message offers **Undo** after a delete.

Saved variants are listed in Maps → **My maps** (the menu's counter says how many):

![My maps with three saved variants](images/maps-my-maps.png)

- Each row: the map's picture, the variant's name, its map, kind and number of changes; *imported* for one that came
  from a game mission.
- **Choose** makes it the mission's map (*"{name}" chosen*). **Open** shows it in its map window.
- **Share** sends it ([Setups and sharing](Setups-and-sharing#share-and-import)). A variant imported from a game
  mission can't be shared: send its `.zip` instead.
- The bin deletes it.
- **Import** takes a friend's shared map, or a War Thunder user mission as players share them (a `.zip`, or its
  `.blk`): see [Import a game mission](Setups-and-sharing#import-a-game-mission).

## How it works underneath

The scenarios and their maps come from the game database WTFTD built from the game files. The tactical map pictures are
read from the game's texture packs (`content/base/res/*.dxp.bin`), which are Oodle-compressed: WTFTD decodes them with
its own decoder (`wtftd/lzdecode.py`, the Python twin of the 3D views' one), no Oodle runtime needed, on Windows, macOS
and Linux. A level whose map isn't in your game files is captured from the game's local page (`localhost:8111`) the
first time you play it with WTFTD open. Maps show as a small copy, each decoded once (up to about 10 s for the biggest).

The map's settings go into the mission WTFTD creates: the time of day and weather into the mission's settings; **Don't
shoot back** and **Shoot** change the enemy units' fire orders when the mission starts.

Saved variants are kept in `user/variants.json`.

## Limits

- *Map not installed*: the game doesn't have that level's files on this PC.
- Bare maps are beta. Ground, air and naval starts were checked in game.
- A few scenarios pick their spawn or enemies from your vehicle's nation (Mozdok heli / UCAV, Denmark hydrobase): the
  editor shows their default branch.
