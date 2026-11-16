
**Where:** Vehicles → **Mods** (tabs **WT Live**, **Skins**, **Sounds**, **Vehicles**, **Sights** and **Hangars**; *Skins and sounds* until 0.30.2), and the skins block in each vehicle's panel.

**Several at once:** **Install .zip files**, in any tab, takes several archives at once, and you can drop them
on the Mods view: vehicle packages, skins and sound mods mixed. WTFTD tells each one's kind from its files and
installs them one after the other; a skin it can't place asks which vehicle it's for, then the next one goes on.

Install, list and remove mods from files you pick, or straight from WT Live. WTFTD keeps a list of what it installs
and only ever removes that. Mods come from third parties, not from Gaijin.

## WT Live

The mods players share on [WT Live](https://live.warthunder.com/), inside WTFTD: no browser, no account.

1. Pick a kind: **Vehicles**, **Skins**, **Sounds**, **Missions**, **Sights** or **Hangars**. Sort by newest, most
   downloaded or best rated, or search by tags as WT Live does (`tiger`, `f_14`: each word becomes a `#tag`).
   The next posts come as you scroll down.
2. Each post is a card: its picture, author, date, likes, downloads and the size of its file. Click it to see all
   its pictures and what its author wrote (as plain text). A click on a picture shows it full size (the arrows, or the
   arrow keys, for the others); **Open on WT Live** shows the post itself in your browser, with its comments.
3. **Install** downloads its file and puts it where it belongs, with the same checks as a `.zip` you pick:
   - a vehicle package, a skin or a sound mod: as in the tabs below (a skin WTFTD can't place asks for its vehicle);
   - missions: into My missions and My maps, as [Import](Setups-and-sharing#import-a-game-mission) does;
   - sights: into WTFTD's sight library, to pick in a ground vehicle's panel;
   - a hangar: its files into the game (see [Hangars](#hangars)).

   The card then says *Installed* (on this PC). Large sound mods take a while: the button shows how much has come.

WTFTD asks WT Live for its public list when you open the tab, and downloads a file only when you click Install, from
WT Live's own servers only. Nothing is sent but the filters you pick.

## Sights

Tank sights in one list: WTFTD's library and the game's UserSights folder (`Documents/My Games/WarThunder/Saves/<your
id>/production/UserSights`).

- **Install .zip or .blk files** adds sights to the library: a pack's `.zip` (often a folder per vehicle) or single
  `.blk` files. Sights from WT Live land there too.
- The game's own folder holds yours, marked *Added by hand*: WTFTD lists them and never deletes them. **Open the
  folder** opens it.
- **Delete** takes a sight out of the library.

Pick one in a ground vehicle's panel (**Sight**): each mission then puts it in the game for that vehicle.

## Hangars

A custom hangar (most of WT Live's *Locations*) is a terrain and a hangar file. **Install** (from WT Live, or
**Install .zip files** in this tab) puts its terrain and textures under `content/pkg_local` and its hangar file at the
top of the game folder, never over one of the game's files.

The game uses a hangar named by one line of `config.blk`, and **WTFTD doesn't change that file for it**: the install
message and the Hangars tab show the line (`hangarBlk:t="..."`, from the hangar's README or its post) with **Copy
the line**. Add it to `config.blk` yourself with the game closed. Some hangars also ask for *Use custom localization*
in the game's options. Take the line out before **Delete**, which takes the files back with the game closed.

## Skins

1. **Install from a .zip** or **Install from a folder** you trust.
2. WTFTD works out which vehicle the skin is for from its files, and asks when it can't tell (*Which vehicle is it for?*):
   the game itself goes by the name of the skin's `.blk` file. A skin with a `.blk` for each of several vehicles (the F-4
   MECHA2077's twelve Phantoms) is for all of them: it shows in each one's panel.
3. The skin lands in the game's `UserSkins` folder. In the game, pick it in the vehicle's customization.

Skins are listed by vehicle, here and in each vehicle's panel. **View in 3D** shows the skin on the vehicle from its `.tga`
or `.dds` ([3D views](3D-views)). What you installed by hand shows as *Added by hand* and is never touched. **Open the
folder** shows `UserSkins`.

Each skin gets a picture of its own in the list, by itself: WTFTD draws the vehicle wearing it with the 3D view, once,
in the background (as it starts and after an install), and draws it again when the skin's files change. A skin none of
whose textures can be drawn keeps the vehicle's picture.

![Mods: the skins installed, by vehicle](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/skins.png)

## Sound mods

1. **Install from a .zip** holding a sound bank (`.bank`). It lands in the game's `sound/mod` folder, with the game
   running too: it's heard from the game's next start. Removing one waits for the game closed (it may use the banks).
2. Turn on **Use sound mods** (off by default). They load at the next game start.

**Use sound mods** adds one line to the game's `config.blk`, `enable_mod:b=yes` in its `sound` block - the game's own way -
and no other byte. A copy of the file stays in `user/config.blk.bak`, and turning the switch off puts the file back. It
is refused while the game runs, because the game may write `config.blk` back as it exits: close it first. If the line is
already there, written by you, WTFTD leaves it alone.

**This is the one setting of the game WTFTD ever changes**, and only when you turn this switch on.

## Vehicles of their own (mods)

A custom-vehicle package, as players share them: a `.zip` holding `content/` (the vehicle's files, its 3D model under
`res/`) and `UserMissions/` (its test mission), meant to be copied into the game folder.

1. **Install from a .zip** in the **Vehicles** tab. WTFTD copies it where its README says (with the game running
   too: restart it to use the vehicle, the game reads new vehicles and texts as it starts):
   `content/pkg_local` (or `pkg_user`) and `UserMissions`, nothing else.
2. Its vehicles join WTFTD's: find them in Vehicles with the search, labelled *Mod*, with their breaking limits read
   from their own flight model (alarms and My overlay use them). Take them onto any map like the game's vehicles: their
   missions name them as they are, without [custom vehicles](Custom-vehicles). Each gets a picture drawn from its own
   model, by itself, and **View in 3D** shows it ([3D views](3D-views)).
3. Its test missions are imported like [game missions](Setups-and-sharing#import-a-game-mission): the mission in My
   missions, its map in My maps, its vehicle in My vehicles.
4. Its weapons (the J-50's PL-15 and PL-10, the CL-1201's bomb...) go on the pylons of any aircraft: they're in
   [My weapons](My-weapons#weapons-of-your-vehicle-packages) under the package's name.
5. **Delete** takes back every file it installed, with the game closed (it may be using them). Its weapons go with
   it: the message says which of My weapons and saved loadouts carry them, and those pylons stay empty from then on.

WTFTD reads a package as the game does: a vehicle file may include one of the game's and change it (the CL-1201 is
the game's B-52H with its own model), sit in a folder of its own (the Ratte: missions name it
`p1000_ratte/uk_a17_mk_1_tetrarch`), and `pkg_local` may come without its `content/` folder. Pictures (`.png`, a
HUD's) go under `content/pkg_local` too.

**Nothing of the game is replaced: what's named like it goes in as a copy.** A vehicle named like one of the game's
(the FA-22+'s Su-33) goes into a folder named after the package (`fa_22_2/su_33`), and the package's missions fly
that copy; 3D models and textures named like ones in the game (the F-22 free flight's `su_33`, `f_14d`,
`empty_glass`) are renamed in the package's files. The game's own stay as they are, and the install says what was
copied.

**A tank keeps its load on any map.** The game has no load of its own for a mod's tank: with no shells set, it gets
one round and never reloads, gun and machine guns alike. So WTFTD reads at install the shells the package's own
missions give it (the T-14: 20 3BM42, 10 of its gun's shell, 5 ATGM, 10 HE-VT), else fills its gun with its own shell
as many as its file says it carries, and every mission you make with it loads that. In game it then has its full stock
and the shell choice. Two things stay out of reach: the game doesn't refill it in a rearm zone, and its shells have no
icons, both read from the vehicle's shop data, which a mod's vehicle hasn't got.

**A package made for an older game gets stand-ins.** A package may name game files the game has renamed or removed
since it was made: its damage model (`MetaPartsBlk`), weapons, presets. The game reads every vehicle's damage model as
it starts and stops on one it hasn't got (FATAL ERROR "BLK not found"); the others fail only when used. At install
WTFTD lists each missing file and offers what stands in for it, the closest first (same folder, most words of the
name, same number of engines). The damage model's must get one; the others may stay as they are. A package
installed before is marked *Stops the game* or *missing files* in the Vehicles tab: **Repair** gives the same
choice, with the game closed. A package given stand-ins keeps a **Stand-ins (n)** button: the dialog shows what was
picked and changes it any time (WTFTD keeps the package's files as they came and makes them again). An optional file
gets a stand-in picked for you only when it shares at least half the words of its name; otherwise it's left as it is.
The damage in battle may differ a little from what the mod's author made.

**A vehicle the game won't draw is told.** A 3D model made with an older modding kit (the Ratte's) is replaced by an
empty one in game, so the vehicle drives but stays invisible. The install message says so and the package is marked
*Invisible in game* in the Vehicles tab (WTFTD's own 3D view still shows it). Only the mod's author can fix it, by
exporting the model again with the current kit.

Refused: files outside those two folders, a `.bin` outside `res/`, and a file already there.

## How it works underneath

Archives are treated as untrusted. Nothing from a `.zip` is written until all of it has passed: paths that leave their
folder, absolute paths, links, password-protected files and file types outside a short list (no executables, no scripts)
refuse the whole archive, as do too many files, too large a total and compression past 300 to 1. Files are written under
`UserSkins`, `sound/mod`, and for a vehicle package `content/pkg_local`, `content/pkg_user` and `UserMissions`, and
nothing gets replaced. Every installed file is listed in `user/mods_manifest.json`.
Uninstall has a part for this: *Skins and sound mods installed by WTFTD*, which also puts `config.blk` back.

## Limits

- Sound mods come from third parties, not from Gaijin. The game warns when one stops working, can turn them off, and some
  game modes don't allow them.
- Skins are the game's own feature and only you see them.
- **Not checked on a real install yet**: everything was checked in a made-up game folder. The skin in the game's
  customization, a real sound mod, the `config.blk` round trip and macOS paths are on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
- Some skins can't be drawn in the 3D view: it then shows the normal paint.
- Copies are checked in a made-up game folder only: their flight in game is on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
- A mod vehicle has no battle rating, rank or nation of the game, and its pylons can't be edited yet. Mods come from
  third parties: what they do in game is theirs.
