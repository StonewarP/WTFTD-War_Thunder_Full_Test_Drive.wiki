
**Where:** Vehicles → **My hangar**, and the tick (**Mark as owned**) on a vehicle's card, in the tree and in its panel.

What you own, your lineups with the rating they play at, and what to research next. The game doesn't tell WTFTD what you
own, so you mark it yourself; it stays on your PC.

## Owned

- One click marks a vehicle as owned, on a card, in the tree or in its panel (**Mark as owned** / **Remove from owned**).
- The table of **Owned / total** marks a whole rank of a nation at once; a click on a full cell removes them. The *Total*
  column and the *All nations* row do the whole line. *Also premium, squadron and event vehicles* includes those. **Undo**
  takes a change back.
- **You played these: mark them owned?** offers the vehicles found in [My battles](My-battles) (**Mark all**, or **Not
  mine**). A rented or trial vehicle shows up there too, so nothing is marked on its own.
- An **Owned only** filter joins the Vehicles tab's filters, and the tree shows what's yours at a glance.
- [Custom vehicles](Custom-vehicles) settings list what you own first and warn about a host you haven't marked.
- [What changed](What-changed)'s *my vehicles* filter includes them.

![My hangar: the table of what you own, by nation and rank](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-hangar-owned.png)

## Lineups

1. Give a new lineup a name, a nation and a game mode, and **Create** it.
2. **Add a vehicle…** from what you own, or from any vehicle of the nation if you're planning.
3. Read what it **Plays at** and what it **Can meet**, the total repair cost and rewards (stock and with all upgrades), and a
   warning on a vehicle 1.0 or more below the top (it can meet opponents 2.0 above it), as the game warns in a squad.
4. A vehicle opens its panel; **Test drive** creates its mission in one click.

The rule, from the official wiki's *Matchmaking* page:

- A lineup plays at its highest vehicle's rating and meets lineups within 1.0 of it.
- **Air Arcade**: the average of the three highest aircraft (A/2 + B/4 + C/4), rounded up.
- **Air Realistic**: only the aircraft you choose counts; shown here for the highest.
- **Naval**: the highest ship counts, and aircraft more than one step above it can't be used.
- **Simulator** has no ±1.0: Air uses rating ranges and Ground uses lists of vehicles, both changing every two days.

## Research plan

**Add a goal**: the vehicle you want. The plan lists the research path to it minus what you own, with the **vehicles**,
**RP** and **SL** left. Goals are in order: what an earlier goal already researches is counted once. **Add to my research
plan** also works from a vehicle's research path.

## How it works underneath

Everything is kept in `user/hangar.json`, checked on the way in and out. A file nothing can read is kept aside as
`user/hangar.bad.json`, and the app says so. Uninstall's *Your settings and library* removes it.

## Limits

- Modules and crew training aren't counted in the plan, and there is no estimate of the battles needed: a replay doesn't say
  what was earned.
- The ratings follow the official wiki's rule; checking them against the game's own *To Battle!* screen is on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
