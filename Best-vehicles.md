**Where:** Vehicles → **Best vehicles**.

Which vehicle is the strongest for your play style at a battle rating, and what you fight there: the vehicles of a type
ranked by the duels they win, on the game's stats, against everything they can meet at their BR (within 1.0). A click
on one shows whom it beats, whom it doesn't, and why.

## How to use it

1. Pick the type: **Aircraft**, **Helicopters**, **Ground** or **Naval** (boats and ships together: they meet in the
   same battles).
2. Pick the mode, **AB**, **RB** or **SB** (Naval has no Simulator battles: its **SB** is off), and the BR in the list:
   one battle rating, or **Every BR** (every vehicle of the type, each one against its own opponents). **Stock** / **All
   upgrades** is the vehicle panel's switch; here it applies to the ranked vehicles only.
3. Pick a play style, one of the chips ([below](#the-play-styles)). The line under them says what the style is about;
   the next one gives the weight of each stat in its duels, for the mode picked (*Duels: Turn time 1.5 · Wing loading
   1 · Power or thrust/weight 0.6...*; Close air support has a line for its *Duels against SPAA* and one for its
   *Duels against fighters*), and for a style with a second part, its share and its stats (*Against the other
   candidates (50% of the score): ...*).
4. Narrow the list if you like: the rank chips (**I**, **II**...), the nation flags, **Owned only** (what you marked in
   [My hangar](My-hangar)), **Include vehicles no longer available** (off by default) and **Only vehicles made for this
   style** (on by default; off, every vehicle of the type is ranked in the style, but in **Brawler**, **Sniper**,
   **Flanker** and **Ambush** one the style never meets as an opponent, a missile carrier in Brawler or a vehicle armed
   with SAMs only in the others, has no duels: it comes after the scored ones with no score, and hovering its score
   cell says *Not made for this style: no duels.*). They hide rows: they never change a score.
5. Read the table:
   - **#**: the vehicle's place by score among the vehicles listed;
   - **Vehicle**: flag, picture, name, class, and its badge (*Premium*, *Event*, *Removed*...);
   - **Rank** and **BR** in the mode picked (Close air support: the aircraft's BR in ground battles);
   - **Score**, from 0 to 100: 50 when it wins as many duels as it loses (Close air support: its duels against SPAA
     and against fighters count half each, however many of each it meets). For a style with a second part, hovering
     it shows both on the same scale: *Duels: {d} · against the other candidates: {m}*;
   - **Wins / even / losses**: its duels by verdict (hover: how many had *Not enough data*);
   - **Strongest / weakest**: the stat that counts most in its favour over its duels (blue) and the one that counts most
     against it (orange).

   A click on **#**, **Vehicle**, **Rank**, **BR** or **Score** sorts by it, a second click turns the order round
   (**#** brings the ranking back after another sort). The table
   shows 100 vehicles; **Show n more** adds the next ones.
6. A click on a vehicle opens its matchups (a second click closes them):
   - **Open this vehicle** opens its panel in [Vehicles](Vehicles-and-research-trees); **Test drive** creates its
     mission in one click, as in [My hangar](My-hangar);
   - its opponents in **Advantage**, **Even** and **Disadvantage** (and **Not enough data** when some are), with how
     many each: the clearest wins first, and the hardest opponents first among the losses;
   - each opponent with its flag, name and BR, and the two or three stats that decided the duel, yours first: *Turn
     time 18.0 s vs 20.5 s*, in blue when it's in your favour, in orange when not. A rule of the style that changed the
     verdict has a chip of its own ([below](#how-it-works-underneath));
   - the sliders button, **Compare with this opponent**, opens the
     [comparison](Vehicles-and-research-trees#compare-up-to-5-vehicles) on these two vehicles. Your comparison tray
     stays as it was.

The page also says, where it applies:

- every ground style: the armor note (see [Limits](#limits)); a reason drawn from armor ends with an asterisk that shows
  the same note on hover;
- Gun brawler: *Armor is not counted for boats and ships: armored boats (Pr.1124, Pr.1204, MBK-161) are tougher
  brawlers than shown.*
- in **SB**: *Simulator uses rotating brackets: the ±1.0 window is an approximation.*
- Close air support and Anti-aircraft in **AB**: *In Arcade ground battles, players fly aircraft the game hands out,
  not those of their lineup: in AB this ranking is only an approximation.*
- always, at the bottom: *Duels compare the game's stats only: skill, team, map and spotting are not counted.*

The type, mode, BR, style, filters and sort are kept for the next time.

## The play styles

| Type | Style | Ranked | Against | Against the other candidates |
|---|---|---|---|---|
| Aircraft | **Turn fighting**, **Boom and zoom**, **Energy fighting** | Every aircraft | Every aircraft | - |
| Aircraft | **Bomber hunting** | Every aircraft | Bombers, and strike aircraft without radar missiles | Guns, roll rate (40 %) |
| Aircraft | **Close air support** | Strike aircraft; fighters and bombers with 500 kg of ground ordnance or a guided anti-ground weapon (in **Stock**: what the stock aircraft carries) | SPAA and fighters, half of the duels each, at the aircraft's BR in ground battles | Payload, guided weapons, guns (50 %) |
| Aircraft | **Bombing** | Bombers | Fighters | Payload (50 %) |
| Aircraft | **Missiles and radar** | Jets with air-to-air missiles (in **Stock**: the stock aircraft's) | Every jet | - |
| Aircraft | **BVR (radar missiles)** | Jets with radar missiles (in **Stock**: the stock aircraft's) | Every jet | - |
| Helicopters | **Anti-tank missiles** | Helicopters with guided anti-ground weapons | Ground vehicles | Guided weapons, thermal sight, countermeasures, warning receiver, speed, climb (50 %) |
| Helicopters | **Rockets and guns** | Helicopters with unguided rockets or bombs | SPAA | Unguided rockets and bombs, guns, countermeasures, speed (50 %) |
| Helicopters | **Anti-helicopter** | Helicopters with IR air-to-air missiles or guns | Helicopters | - |
| Ground | **Brawler** | Medium and heavy tanks | Ground vehicles but missile carriers, at 500 m | - |
| Ground | **Sniper** | Medium and heavy tanks, tank destroyers | Ground vehicles but those armed with SAMs only, at 2000 m | - |
| Ground | **Flanker** | Light and medium tanks | Ground vehicles but those armed with SAMs only | - |
| Ground | **Ambush** | Tank destroyers | Ground vehicles but those armed with SAMs only, at 1000 m | - |
| Ground | **Anti-aircraft** | SPAA | Aircraft (at their BR in ground battles) and helicopters | Radar, AA guns, SAMs, aiming, power/weight (50 %) |
| Naval | **Gun brawler** | Boats | Boats and ships | - |
| Naval | **Torpedo attack** | Boats and destroyers with torpedoes | Boats and ships | - |
| Naval | **Destroyer** | Destroyers | Boats and ships | - |
| Naval | **Long range** | Ships other than destroyers | Boats and ships | - |

The fighter styles take every aircraft type, not only the game's fighters: the game files the F-15E, F-15EX, F-15I
and F-15IA as strike aircraft, and anything in the air can be met and flown this way. Bombers and attack aircraft are
listed there too, mostly at the bottom. **Missiles and radar** mixes IR dogfights and radar missiles; **BVR** is about
radar missiles only: their range and homing (active before semi-active), the radar's range, launch speed, how many
missiles, a radar warning receiver, countermeasures, climb and ceiling.

## How it works underneath

**A duel** compares the ranked vehicle with one opponent on the stats of the style, each with its weight. On each stat,
a gap inside an even band decides nothing, a gap past a threshold decides fully, and one in between counts in
proportion: top speed 10 and 30 km/h between propeller aircraft (50 and 100 km/h between jets), turn time 5 % and
10 %, climb 8 % and 20 %, penetration 10 % and 30 %, reload 0.5 and 1.5 s. Most stats compare as a ratio, so a duel
reads the same from either side. A propeller aircraft and a jet don't compare power with thrust, an autocannon's
reload (a time per shot or per magazine) isn't compared, nor is the caliber of a vehicle whose main weapon fires only
guided missiles (a missile's diameter is no gun's caliber), nor the gun depression of a fixed missile launcher
(Swingfire, Striker, Type 60 ATM, LOSAT: its missile steers after launch).

What a vehicle has or hasn't (missiles, radar, rangefinder, thermal sight, warning receiver, torpedoes...) counts as
none when it lacks it: one with it beats one without, and two without it tell nothing. Countermeasures count only
against IR missiles (Turn fighting, Missiles and radar, Anti-helicopter): a side's flares count as none when the other
side carries no IR missile (against guns, flares decoy nothing), and aren't compared when neither side carries one. In
**BVR** they count against the other side's radar missiles only. In **BVR**, **Radar lock on the other (stealth
counted)** compares who can lock the other first: its search radar's range times the fourth root of the other's
radar cross-section multiplier (the game's front value; the F-35's is 0.0069), so a stealthy jet is seen late and sees
the others early. A
measured value unknown on either side is left out; when less than 60 % of the style's weight can be compared, the
duel is *Not enough data* and doesn't count.

The duel's result is the weighted mean of its stats, from -1 to 1: from 0.2 it's an *Advantage*, from -0.2 down a
*Disadvantage*, in between *Even*. Then a rule of the style can change it, with its chip:

- Turn fighting, *Can refuse your turn fight: faster and climbs better*: an opponent more than 4.5 % faster that climbs
  more than 15 % better leaves you at best *Even*;
- Boom and zoom, *You can't get above it: faster and climbs better*: faster and climbing better beyond the even bands,
  it's a *Disadvantage*;
- Brawler, Sniper and Ambush, *Outgunned: less than half its penetration* at 500, 2000 or 1000 m: a *Disadvantage*,
  only when both vehicles are below BR 8.7 (from there, the penetration of a shaped charge and of a dart don't
  compare).

**Speed lost turning** (Turn fighting, weight 1; Energy fighting, 0.5): how much speed a wing bleeds in a turn, which
the cards' turn time doesn't say (a delta wing loses more). It is the wing's induced drag, 1 / (pi x aspect ratio x
Oswald efficiency) from the flight model's span, wing area and Oswald efficiency, times the wing loading; lower is
better, and in stock it follows the wing loading. Drones and a few AI copies have no value.

Some stats are read from both vehicles:

- **Reach** (Close air support, Anti-tank missiles, Rockets and guns, Anti-aircraft): how far each one hits the other
  from. A guided weapon's range, else 2000 m with bombs and rockets (2500 m for Rockets and guns); an SPAA's missile
  reach, else 3000 m with AA guns (none without AA weapons); another ground vehicle's anti-tank missile range, else
  2000 m. A gap within 500 m is even, from 2000 m it decides. In Rockets and guns every helicopter at a BR gets the
  same duels, so the order within a BR comes from the second part.
- **Penetration at 1000 m (gun or missile)** and **at 2000 m**: Ambush and Sniper judge a missile carrier on its missile
  when it reaches that far.
- **Penetration against front armor**: each one's penetration at the style's range against the other's thinnest front
  plate (the turret's for Sniper: its target is hull down), with a weight of 0.15 at most; **Penetration against side
  armor** (Flanker, 0.4): the gun at 500 m against the thickest side plate. Both count only when both vehicles are below
  BR 8.7.

**The score** counts the duels with a verdict: (wins - losses) / duels, shown from 0 to 100; Close air support takes
the mean of its SPAA duels' and its fighter duels' (a window holds 3 to 7 times more fighters). Six styles add a second
part, *against the other candidates*: where the vehicle stands among the style's vehicles of its BR window on a few
stats (its percentile, ties counting half), for 40 % (Bomber hunting) or 50 % of the score. Equal scores: the larger
mean duel result first.

**Who meets whom**: the vehicles within 1.0 BR in the mode picked (three steps of the game's BR grid, as in its
matchmaking), all nations together. Helicopters share the ground vehicles' BR; Close air support and Anti-aircraft take
an aircraft's BR in ground battles. Removed vehicles still count as opponents (players still have them); hidden and
non-playable units, AI support units, the copies made for events, tutorials and other game modes, the launchers of a
SAM system (they fight through its command vehicle) and the vehicles of mods are left out. Every opponent counts the
same. **Stock** applies to the ranked vehicle only: its opponents are always fully upgraded, as a new vehicle meets
them. Close air support, Missiles and radar and BVR also pick their vehicles by what the stock aircraft carries; the other
styles pick them on the upgraded vehicle and judge them stock. Arcade changes a few weights (aircraft: turn time ×1.3,
guns ×1.2, climb ×0.8, speed ×0.9; ground: thermal sight and rangefinder ×0.5, gun depression ×0.7, power/weight ×1.2;
helicopters, in ground battles too: thermal sight ×0.5); Simulator uses the Realistic ones.

The stats come from the game database WTFTD built (see [Install and first launch](Install-and-first-launch)): the
game's stat cards, and values WTFTD works out from the vehicle and weapon files: the forward guns' burst mass, ground
attack payload, air-to-air missiles, search radar, countermeasures, defensive turrets, guided weapons with their range
and penetration, the main gun's penetration at 500 / 1000 / 2000 m, muzzle velocity, gun depression, stabilizer,
rangefinder, thermal sight, SAM reach, the AA guns' burst mass, the main battery's firepower, all guns firepower and
torpedoes (a tube fired with a gun's trigger counts its torpedoes too: L'Intrepide 7, SUB Tang 26). They're also
stats of [Vehicles](Vehicles-and-research-trees#stats-and-fine-search), to sort and filter by.
A few more serve this page only: a helicopter's unguided rockets and bombs (its ground attack payload without its
guided weapons), whether a main gun is automatic, and whether a vehicle's main weapon fires only guided missiles (a
missile carrier: its muzzle velocity is then its fastest missile's). The ranking uses that data alone: nothing from the
game while it runs, no players' results.

## Limits

- **Armor is nominal.** Every ground style shows this note: *Armor here is the stat card's plate thickness. It does not
  count slope, composite, ERA or spaced armor: sloped tanks (T-34, Panther) are better protected than shown, and from
  BR 8.7 (first ERA at 8.7, add-on armor at 9.0, composite at 9.7) these numbers mean nothing: the card gives a
  Leopard 2A6 turret 75 mm. So front armor counts very little (at most 0.15 of a duel), side armor a little more for
  flankers (side plates are mostly upright, so closer to the truth), and from BR 8.7 armor does not count at all, nor
  does the Outgunned rule (the penetration of a shaped charge and of an APFSDS dart don't compare). The Brawler
  ranking, where armor decides most in game, is the least reliable.* Nothing in the page says a gun can't penetrate a
  vehicle: weak spots and effective armor aren't in the data. So the armored heavies come last in **Brawler**: the four
  Tiger H1s and the IS-1s at RB 5.7, the IS-3 and IS-4M in **Every BR**, though players pick them to brawl.
- **Boats and ships have no armor in the data**: armored boats (Pr.1124, Pr.1204, MBK-161) are tougher brawlers than
  **Gun brawler** shows, and its note says so.
- **The game's stats only**: skill, team play, maps and spotting aren't counted. A duel compares stats with thresholds;
  it doesn't simulate a fight. The speed lost turning doesn't count the thrust it would take to hold the turn: power
  or thrust is a stat of its own beside it.
- **No play counts or win rates**: the data has neither, so every opponent counts the same, a rare one as much as one
  met in every battle, and no player's result goes into a score.
- **Simulator** air and ground battles use rotating brackets: the ±1.0 window is an approximation there. In Arcade
  ground battles players fly the aircraft the game hands out, so Close air support and Anti-aircraft are only an
  approximation in **AB**.
- **Helicopters' manoeuvre values** (turn time, roll rate, wing loading...) are placeholders in the game files: no style
  compares them. Helicopters are judged on speed, climb, weapons and sensors.
- A missile's range in the game files is how far it flies, not how far it's launched from: guided weapons count 10 km at
  most (a guided bomb without a range 8 km), and an IR SAM reaches as far as its seeker locks on from any side, no
  farther than it flies (one that locks on in flight, as the IRIS-T SLM: its range).
- Stock aircraft performance (speed, climb, turn) is estimated from the modules' effects, as in
  [Vehicles](Vehicles-and-research-trees).
- **Wrong or rough values in the game files**:
  - the D.500, D.501, D.510 and D.371 cards copy the Gladiator's wing loading and roll rate (its power/weight too, now
    brought near their own flight model's): they rank higher in Turn fighting than they should;
  - a propeller aircraft's **Power/weight** card can be far from what its flight model's engines give (Fury Mk II 250
    hp/t against 453, Zeppelin 390 against 52.5): WTFTD brings it within 15 % of the flight model's figure, up or down,
    so 191 aircraft show another value than the game's card (Fury Mk II 393.9, Zeppelin 60.4). A card that counts one
    engine of a twin is multiplied first;
  - the CW-21's card copies the P-40E-1's **Wing loading** (175 kg/m² against 124 in its flight model), and the
    M.B.157's, Sakeen's, F-47N's and WM-23's are off too: their power/weight is now near their flight model, their wing
    loading isn't;
  - jets of a family share one card's turn time and wing loading (the F-4s and F-5Es: 26 s, 303 kg/m²), which favours
    the Phantoms in Turn fighting;
  - helicopters' thrust/weight is the card's placeholder: the Vehicles page shows it, no duel reads it;
  - ground attack payload can be about 1 % off: each weapon's mass is rounded before the count multiplies it.
- **What a weapon counts for**:
  - Close air support has no measure of a gun's power against tanks, so the cannon attackers (Ju 87 G-1 and G-2,
    Hs 129 B-2 and B-3, IL-2-37, IL-2, Su-6, IL-10) come last in their lists;
  - APKWS and other guided rockets set a helicopter's anti-tank reach (they do outrange SPAA), and the Vikhr's
    proximity fuze isn't counted against helicopters;
  - the GCS-1 guided bomb's seeker can't lock a tank, so it isn't a guided anti-ground weapon (F-1, F-4EJ Kai, F-2A);
  - an IFV with an autocannon and anti-tank missiles keeps its autocannon's muzzle velocity, and a vehicle whose main
    weapon fires only guided missiles shows its missile's top speed as **Muzzle velocity**, on the Vehicles page too
    (78 vehicles);
  - the LOSAT's muzzle velocity, 1654 m/s, is worked out from its motor (its card says 1520), and its penetration at
    2000 m reads 775 mm, its missile's figure at 1000 m (675 at 2000 m); it's no longer available, so it's hidden
    unless **Include vehicles no longer available** is on;
  - the main gun is the gunner's weapon or the first one in the vehicle's file, else the largest caliber but never a
    machine gun under 15 mm: a vehicle left with only those has no main gun, so no caliber, penetration or muzzle
    velocity in its duels;
  - a rocket launcher is judged as a gun: rocket artillery (Type 75 MLRS, BM-31-12, BM-13N) beats a few heavy tanks
    (IS-3, IS-4M, E-100, KV-2) in **Brawler** on reload, turret traverse and power/weight, one more reason the armored
    heavies come last there;
  - **Main gun caliber** follows the game's own groups of weapons, as its card does: five boats keep their 76.2 mm gun
    in a secondary group (LCS(L)(3), SGB 304, SGB 309, PCE-842, Yuri Asagao) and show 40 mm, the 70 ft MGB 12.7 mm; on
    the 21 boats whose biggest gun is in a secondary group, **Gun brawler**'s caliber and its all guns firepower
    describe different guns.
- **Naval**: in **Stock**, 133 boats and ships show a top speed 1 km/h off the game's card (it's rounded twice). In
  **AB** the duels use the Realistic speeds and stock speed loss, while the game gives Arcade engines a boost by ship
  type (boats the most) and makes Arcade torpedoes faster up close.
- **Stock**: an aircraft whose every preset needs a modification (12, the F-4S, F-2A ADTW and Su-30MKK among them)
  carries only its fitted weapons in stock, and 29 aircraft and helicopters show less in stock than their free pylon
  loads would carry; in **Stock**, only Close air support, Missiles and radar and BVR pick their vehicles by their
  stock loads.
- The [comparison](Vehicles-and-research-trees#compare-up-to-5-vehicles)'s countermeasures row doesn't count the
  modifications that replace the launchers: a Eurofighter shows 32 there, while its duels count 352.
