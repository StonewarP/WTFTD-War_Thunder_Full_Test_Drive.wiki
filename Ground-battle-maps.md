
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
   doesn't hold, and stay once their side holds all three ([Scenario editor](Scenario-editor)).
5. **Choose** the variant (or **Save…** your edited one, see [My maps](Maps#my-maps)) and **Create mission**.

![A ground battle map's window: Poland, side A and B, layout 2, for ground vehicles, helicopters and aircraft, with a saved variant](images/ground-battle-map-window.png)

![The editor on a ground battle map: capture zones A, B, C, the enemy spawn, the battle area's edge and added units](images/ground-battle-maps-editor.png)

The map's settings (enemy units, time of day, weather) work as on any map: see [Map settings](Maps#map-settings). A
ground battle map has one more, **Ticket loss**: how fast a side loses its tickets while the other holds more zones.

- **As the game**: the game's own rate, about a quarter of the tickets a minute.
- **Slow** and **Very slow**: a half and a quarter of it.
- **None**: no tickets at all, no ticket bar; the zones are still taken.

## In game

- Each zone shows its letter on screen, its outline on the map and its circle on the ground. It starts neutral, turns
  to the side holding it (yours blue, the enemy's red) and is announced when taken.
- Your side and the enemy's each have a ticket bar. The side holding fewer zones loses tickets; at 0 it loses the battle.
- When one side holds all three zones, the battle ends about 30 seconds later, even with **Ticket loss** on **None**.

## How it works underneath

WTFTD reads the layouts from the game's own battle missions: their spawns, capture zones and battle area. You start at
the chosen side's spawn, facing the zones; the mission holds only you and the units you add.

In a tank, the mission marks the three zones as capture zones the way the game's tank Domination does
(`missionMarkAsCaptureZone`, neutral, no airfield announcement, the game's `capture_zone_circle` on the ground) and turns on
the game's capture and tickets (`gt_mp_capture`, `gt_mp_tickets`), as its own solo tank mission does. **Ticket loss**
sets the zones' penalty (`ctaCaptureZoneDominationPenalty`, 28 in the game's rules); **None** turns tickets off.

## Limits

- No AI of its own: the battle holds only the units you add.
- Capture zones and tickets only in a tank: in an aircraft or a helicopter the zones would only cost you tickets.
- **Slow** and **Very slow**: the bar did drop more slowly in game, but even with the penalty at 0 it kept dropping, so
  their effect is unsure. **None** is the sure way to keep playing.
- The number of tickets can't be set: the game takes a share of them a minute, so more tickets don't make a longer
  battle.
- Checked in game (Abandoned Factory, side A): the zones, their circles and announcement, capture by you and by AI tanks,
  the ticket bar, **None**, the end 30 seconds after all three zones are taken.
- **Not checked in game yet**: the other maps and layouts, side B, and an aircraft and a helicopter on the same map.
