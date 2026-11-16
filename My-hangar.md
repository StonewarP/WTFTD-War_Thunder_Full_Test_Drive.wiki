**Where:** Vehicles → **My hangar** (tabs **Owned**, **Lineups** and **Research plan**), and the tick (**Mark as owned**)
on a vehicle's card, in the tree and in its panel.

What you own, your lineups with the rating they play at, and what to research next. The game doesn't tell WTFTD what you
own, so you mark it yourself; it stays on your PC.

## Owned

![My hangar, Owned: the table of what you own, by nation and rank](images/my-hangar-owned.png)

- One click on the tick marks a vehicle as owned, on a card, in the tree or in its panel (**Mark as owned** / **Remove
  from owned**). The tab's name counts what you own.
- The table shows **Owned / total** per nation and rank. A click on a cell marks that whole rank of that nation; a click
  on a full cell removes them. The **Total** column and the **All nations** row do the whole line. A message says how
  many changed, with **Undo**.
- The chips above it (**All**, **Ground**, **Aircraft**, **Helicopters**, **Boats**, **Ships**) limit the table to a
  kind of vehicle.
- **Also premium, squadron and event vehicles** counts and marks those too (they're left out by default).
- **See them in Vehicles** shows what you own in the Vehicles tab, with its **Owned only** filter on.

![Vehicle cards: the green tick marks what you own](images/my-hangar-cards.png)

**You played these: mark them owned?** offers the vehicles found in [My battles](My-battles) that aren't marked, with how
many battles each: **Mark as owned**, **Not mine** (never offered again), or **Mark all n**. A rented or trial vehicle
shows up there too, so nothing is marked on its own.

![You played these: the vehicles of My battles, offered to mark](images/my-hangar-played.png)

What you own is used elsewhere too:

- an **Owned only** filter joins the Vehicles tab's filters, and the tree shows what's yours at a glance;
- [Custom vehicles](Custom-vehicles) settings list what you own first (reserve vehicles count: every player has them)
  and warn about a host you haven't marked;
- [What changed](What-changed)'s **My favorites, saved and owned vehicles** filter includes them.

## Lineups

![A lineup in Realistic: what it plays at, what it can meet, its costs and rewards, a vehicle far below the top](images/my-hangar-lineups.png)

1. Give a new lineup a name (**New lineup's name**), pick its nation and **Create** it. **Lineup** picks among yours; the
   bin deletes the one shown.
2. Pick its mode: **AB**, **RB** or **SB**.
3. **Add a vehicle…** from what you own in that nation. **Planning: any vehicle of this nation** offers them all; one you
   don't own is marked **Not owned**.
4. Read the tiles:
   - **Plays at**: the lineup's rating;
   - **Can meet**: the ratings it can be matched against;
   - **Repair cost**: the total, with all upgrades, and *Stock* below;
   - **Reward (Silver Lions)** and **Reward (Research points)**: from the lowest to the highest of its vehicles.
5. The table lists each vehicle's **BR**, **Repair cost**, **SL reward** and **RP reward**. A vehicle 1.0 or more below the
   top is marked (*1.3 below the top*: it can meet opponents 2.0 above it), as the game warns in a squad. In naval, an
   aircraft too high for the ships is marked **Can't be used**.
6. **Test drive** creates the vehicle's mission in one click. A click on a vehicle's name opens its panel; **×** takes it
   out of the lineup.

The rule, from the official wiki's *Matchmaking* page, is written under the tiles:

- A lineup plays at its highest vehicle's rating and meets lineups within 1.0 of it.
- **Air Arcade**: the average of the three highest aircraft (A/2 + B/4 + C/4), rounded up.
- **Air Realistic**: only the aircraft you choose counts; shown here for the highest.
- **Naval**: the highest ship counts, and aircraft more than one step above it can't be used.
- **Simulator** has no ±1.0: Air uses rating ranges and Ground uses lists of vehicles, both changing every two days.

## Research plan

![The research plan: two goals, the path to the first opened, what you own struck out](images/my-hangar-plan.png)

- **Add a goal: vehicle name**: type and pick the vehicle you want.
- The tiles add up what's left for all goals: **Vehicles left**, **RP left** and **SL left**.
- Each goal shows how many vehicles are left, with their RP and SL, and its **Research path**: every vehicle on the way,
  with its research cost, purchase cost and research-point reward. What you own is struck out.
- Goals are in order (the arrows move one up or down): what an earlier goal already researches is counted once. The bin
  removes a goal. A goal you own is marked **Owned**.

**Add to my research plan** also works from a vehicle's research path, in its panel.

![A vehicle's research path in its panel, with Add to my research plan](images/my-hangar-research-path.png)

## How it works underneath

Everything is kept in `user/hangar.json`, checked on the way in and out. A file nothing can read is kept aside as
`user/hangar.bad.json`, and the app says so. Uninstall's *Your settings and library* removes it.

## Limits

- Modules and crew training aren't counted in the plan, and there is no estimate of the battles needed: a replay doesn't say
  what was earned.
- The ratings follow the official wiki's rule; checking them against the game's own *To Battle!* screen is on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
