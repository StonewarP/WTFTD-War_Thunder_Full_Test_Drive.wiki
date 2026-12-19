
**Where:** Maps → **Ground battle maps** (beta).

The game's **Domination** layouts - 79 layouts on 55 maps - as a solo battle, from either side's spawn. Learn a map's
lines of sight, try a position, or fight for the zones against tanks you add. In a tank, **A, B and C are real capture
zones**, with tickets.

![Maps → Ground battle maps](images/ground-battle-maps.png)

## How to use it

1. In Maps, find the **Ground battle maps** section and click a map. A map that also has a test drive (Fulda, Sinai…)
   is under **Test drive maps**: its Domination layouts are in its window too.
2. Choose a layout and a side: *Domination · side A* or *side B*, and *layout 2* on maps that have two. Each exists for
   **Ground** vehicles, **Helicopter**s and **Aircraft** (aircraft start in the air, 1,000 m above the spawn). With
   a vehicle in the bottom bar, the variants made for it come first; the others say *Not made for this vehicle*.
3. **Edit on the map** shows the capture zones (*Zone A*, *Zone B*, *Zone C*), the other side's spawn (*Enemy spawn*)
   and the *Battle area*. Add enemies or allies there as on any map ([Scenario editor](Scenario-editor)).
4. Tanks you add on **Free (AI)** drive to the nearest zone and take it, then go on to the nearest zone their side
   doesn't hold, and stay once their side holds all three. With tanks on both sides they also fight each other. Set
   **When destroyed** to *Comes back at its start* to have them come back after a delay ([Scenario editor](Scenario-editor)).
   **Fill with AI**, in the editor's panel with nothing selected, puts allies and enemies on each side's multiplayer
   spawns in one click ([Fill with AI](Scenario-editor#fill-with-ai)).
5. **Choose** the variant (or **Save…** your edited one, see [My maps](Maps#my-maps)) and **Create mission**.

![A ground battle map's window: Poland, side A and B, layout 2, for ground vehicles, helicopters and aircraft, with a saved variant](images/ground-battle-map-window.png)

![The editor on a ground battle map: capture zones A, B, C, the enemy spawn, the battle area's edge and added units](images/ground-battle-maps-editor.png)

The map's settings (enemy units, time of day, weather) work as on any map: see [Map settings](Maps#map-settings). A
ground battle map has one more, **Ticket loss**: how fast a side loses its tickets while the other holds more zones.

- **As the game**: the game's own rate, about a quarter of the tickets a minute.
- **Slow** and **Very slow**: a half and a quarter of it.
- **None**: both sides' tickets are topped up every 5 seconds, so the battle doesn't end on tickets.

And **AI routes**, the way Free (AI) tanks find to the zones:

- **Drawn round buildings** (the default): WTFTD draws each tank's route from the map's own navigation data, round
  buildings and walls, slowing down before sharp corners. Each tank stops at a spot of its own in the zone, then goes on.
- **Game's pathfinder**: the game finds the way as they drive. Wheeled vehicles may go round in circles with it.

## In game

- Each zone shows its letter on screen, its outline on the map and its circle on the ground. It starts neutral, turns
  to the side holding it (yours blue, the enemy's red) and is announced when taken.
- Your side and the enemy's each have a ticket bar. The side holding fewer zones loses tickets; at 0 it loses the battle.
  With **As the game**, that's about 2 minutes after one side holds more zones than the other, whatever the number of
  tickets.
- When one side holds all three zones, the battle ends about 30 seconds later.

## How it works underneath

WTFTD reads the layouts from the game's own battle missions: their spawns, capture zones and battle area. You start at
the chosen side's spawn, facing the zones; the mission holds only you and the units you add.

In a tank, the mission marks the three zones as capture zones the way the game's tank Domination does
(`missionMarkAsCaptureZone`, neutral, no airfield announcement, the game's `capture_zone_circle` on the ground) and turns on
the game's capture and tickets (`gt_mp_capture`, `gt_mp_tickets`), as its own solo tank mission does. **Ticket loss**
sets the zones' penalty (`ctaCaptureZoneDominationPenalty`, 28 in the game's rules); **None** gives both sides +5 % every
5 seconds (`gameMPChangeScore`, as the game's own missions give tickets back). Free (AI) tanks of both sides are told
to attack each other every 10 seconds (`unitAttackTarget`), as the game's solo missions order their AI tanks: on their
own they leave other AI alone.

With **Drawn round buildings**, WTFTD reads the level's navigation mesh (the game's own pathfinder data, in the level
file), finds each route on it (A* and a funnel, corners moved 4 m off the walls) and gives it to the tank as straight
waypoints, slower before turns over 30 and 60 degrees. Each tank gets a spot of its own 10 to 26 m from a zone's
centre, and its next route once per stay in the zone.

## Limits

- No AI of its own: the battle holds only the units you add, by hand or with **Fill with AI**.
- Capture zones and tickets only in a tank: in an aircraft or a helicopter the zones would only cost you tickets.
- **Slow** and **Very slow** barely change when the battle ends (in game, 117 seconds with Very slow instead of 130):
  use **None** to keep playing.
- The number of tickets can't be set: the game takes a share of them a minute, so more tickets don't make a longer
  battle.
- Checked in game (Abandoned Factory, side A): the zones, their circles and announcement, capture by you and by AI tanks,
  the ticket bar, **None** keeping the battle going, AI tanks fighting each other and coming back, the end 30 seconds
  after all three zones are taken, routes round the buildings (Puma, Centauro, BMP-1, Pz.IV, no circling), **Fill with
  AI** 7 v 8 at 30 m spacing.
- The navigation data counts a fence as a wall even when it breaks: some routes take a detour.
- **Game's pathfinder** isn't checked in game since the routes are drawn (with it, wheeled vehicles circled, issue #30).
- **Not checked in game yet**: the other maps and layouts, side B, and an aircraft and a helicopter on the same map.
