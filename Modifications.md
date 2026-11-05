
**Where:** vehicle panel → **Modifications** (step 3). Shown only with [custom vehicles](Custom-vehicles) on (the
default; otherwise the panel says *Enable custom vehicles in Settings to modify stats*).

Change a vehicle's numbers, swap its parts, or give it another weapon. Each value shows the stock one (*Stock: …*);
**Back to stock** resets one, **Reset all modifications** resets them all, and the step's summary says how many you
changed.

![The Modifications step of an F-14B: flight model, sensors, engine, avionics](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/modifications.png)

## What you can change

| Group | Values |
|---|---|
| **Mobility** | Engine power, Max RPM, Empty mass, Fuel, Brake force, Top speed |
| **Flight model** | Engine thrust, Throttle boost, WEP / afterburner boost |
| Guns | Turret traverse, Gun elevation speed, Ammo capacity, Reload, Time between shots |
| Shells (**Shell to edit**) | Muzzle velocity, Projectile mass, Explosive mass, HEAT penetration, Rod working length (APFSDS pen.) |
| **Sensors** (aircraft) | Radar, Radar warning receiver, Missile warning, Laser warning: keep them *As it is*, swap them for any other of the game, or add those it lacks |
| **Engine** (aircraft) | **Engine of** another aircraft: jets from jets, propellers from propellers |
| **Avionics** (aircraft) | Laser designator, Point of interest, Helmet sight, CCIP for guns / rockets / bombs, CCRP for bombs / guns: on or off |
| **Replace with** (tanks and ships) | Another ground or ship weapon in place of a gun |
| **Voices** | **Crew language** (through the mission's country), **Cockpit warning voice** (Betty, Rita, Xiao906), **Special crew voice** |

About voices: the crew speaks the language of its country when the game's Crew language option is on *Auto* (outside
arcade) or *Crew country*. Special voices need the game's *Use special crew voice-over*. WTFTD doesn't touch the game's
sound options.

The **Super mobility** cheat also changes mobility values ([Cheats](Cheats-and-in-mission-keys)); a value you set here wins.

## How it works underneath

WTFTD writes a [custom vehicle](Custom-vehicles) file that `include`s the real vehicle's file and changes your values with
`@override:` lines. For jets, the thrust change scales the flight model's thrust table, which is where the game takes
their maximum thrust from. Weapons and sensors you swap in are referenced from the game's own files. The real vehicle's
file is never changed, so only your offline missions use the modified vehicle.

## Limits and what's checked in game

- Checked in game: jet **Engine thrust** (F-14B), and the mobility changes behind Super mobility on a T-72A, a Bf 109 F-4
  and an F-14B.
- **Not checked in game yet**: the other modifications, including the ground vehicles' own values, another radar or warning
  receiver, another engine, avionics, a gun replaced by another weapon, and voices. Change one thing at a time and see
  what it does (the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists them).
- A custom tank may speak its host vehicle's language: not checked.
- One custom vehicle per type at a time: the last mission you create defines it.
