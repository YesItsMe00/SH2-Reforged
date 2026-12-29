# SH2 Reforged: Modding Guide

SH2 Reforged supports drop-in mods with no file patching or installer edits. Every mod lives in its own folder under your user folder:

```text
%LOCALAPPDATA%\SH2 Reforged\Mods\<mod-id>\
  mod.toml
```

Open **Options → Mods** in-game to browse installed mods, switch individual mods on or off, inspect conflicts, validate files, or export base reference tables and a runnable starter mod.

**To install a mod:** open **Options → Mods**, click **Open Folder**, copy the mod's folder into it, click **Reload** and switch it on. The rest of this guide is for making one.

### What a Mod Can Change

| Part of the game | The game's own | One of your own | Where |
| --- | --- | --- | --- |
| Soldiers | hit points, blows, speeds, ranks, prices, voices, where they train | yes: figure, picture, moves (`.gr2` or Blender `.glb`), voice, bow or horse, aura, ability | `soldiers`, `recruits`, `custom_units` |
| Siege engines | hit points, blows, speeds, prices, men | yes, made at the siege camp | the same three sections |
| Buildings | hit points, prices, how much their workers bring | yes: model, picture, job, up to eight workers | `buildings`, `custom_buildings`, `jobs` |
| Goods and the market | every price and amount | yes, food too, and ground to dig them from | `market`, `custom_goods`, `deposits` |
| Taxes, food, ale, church, crime, arrivals | every number | | `economy` |
| Missiles, damage, effects | who hurts whom, and how much | yes | `missiles`, `damage_matrix`, `effects`, `abilities` |
| Factions | | yes: buildings, soldiers, start, ranks, walls, emblem | `factions` |
| Computer lords | castles, what they build and buy | yes: portrait, name, voice, figure, castles, rules | `[[aic_packs]]`, `custom_lords` |
| Pictures, models, sounds, music, films, typefaces | nearly every file (not the trees, bushes and crops, which are our own) | yes | section 9 |
| Words | every line, in any language | yes | `[[languages]]` |
| Maps | | yes | the map editor, `[[maps]]` |
| The light and colours of a land | | yes | `[[biomes]]` |
| Things that happen in a game | gold, honour, goods and who stands with whom, by script | yes, with buttons and panels | `[[scripts]]`, `[[ui_panels]]` |

**What no mod can change**: how people walk, work and fight beyond the numbers above, how a computer lord thinks, the game's own pages and menus, cutscenes, saves, replays and multiplayer, and the game's name and credits. A mod holds no programs (`.dll`, `.exe`).

---

## 1. Quick Start (2 Minutes)

1. Open **Options → Mods**, click **Mod Makers...** and then **Export Reference**.
   This writes base reference JSON files (`buildings.json`, `soldiers.json`, `recruits.json`, `market.json`, `economy.json`, and `animations.json` with the names of every soldier's animations) and a complete runnable **`starter-example/`** folder into `%LOCALAPPDATA%\SH2 Reforged\mod-reference\`.
2. Click **Open Folder** to open your `Mods\` folder, copy `starter-example\` into it, and click **Reload**.
3. Click **Mod Makers...**, then **Validate Mods** to run all schema, asset, and value-range checks and write `mod-errors.txt` in your user folder.

> **Important (write partial patches only):** Never copy whole base reference files into your mod. Include **only** the specific entries and fields you intend to change. Untouched fields inherit later balance and bug fixes from SH2 Reforged without breaking your mod.

---

## 2. Manifest (`mod.toml`)

Every mod folder must contain a `mod.toml` file whose `id` matches the folder name (lowercase ASCII letters, digits, `-`, and `_`, up to 64 characters).

```toml
schema = 1
id = "my-balance-mod"
name = "My Balance Mod"
author = "Your Name"
version = "1.0"
licence = "CC0-1.0"
about = "Short description shown on the Mods screen."

# Optional: the game versions it is for
min_game_version = "1.2.0"
tested_up_to = "1.3.0"

# Optional: other mods (take the # away only from a line you need)
# requires = ["shared-lib"]          # without that mod, yours is not loaded
# load_after = ["other-mod"]
# incompatible = ["conflicting-mod"]
```

- **`schema = 1`**: The manifest format version (recommended; `1` when left out).
- **`requires`**: Mods that must be enabled for this mod to load; this mod loads after them.
- **`load_after`**: Optional ordering hint when another mod is installed (ignored if absent).
- **`incompatible`**: Mods that cannot be active at the same time.
- **`min_game_version`**: Minimum SH2 Reforged version required (older builds refuse cleanly).
- **`tested_up_to`**: Soft informational badge (newer builds warn without refusing).

---

## 3. Looks and Sound vs Gameplay Mods

SH2 Reforged classifies every mod automatically from its contents, never from a self-declared flag:

- **Looks and sound** (`ClientOnly`): Presentation-only mods (textures, `.glb` models, audio, `[[languages]]` packs, and maps declared with `[[maps]]`). Players keep their own looks-and-sound mods in any multiplayer lobby without syncing or mismatching.
- **Gameplay** (`Synced`): Any mod that changes simulation rules (`[[rules]]`, `[[scripts]]`, `[[aic_packs]]`, `[[options]]` (kept for later: it changes nothing yet), or gameplay data files such as undeclared map or castle files (`maps/*.s2m`, `.s2c`, `.sh2map`, `.sh2rmap`), building and unit definitions (`.bdg`, `.bld`, `.uni`, `.aml`), the animation list (`.anl`), `.gr2` models and skeletal animation `.glb` files under `meshes/units/animations/` (whose clip lengths affect simulation timing), `.aic`, `.dat`, `.luau`, `.lua`, or `.json`).
  - Multiplayer lobbies require every player to run the same gameplay mods and checksum; mismatching joiners get a plain-English list naming the differing mods.
  - Single-player saves and replays pin the active gameplay mods (by ID and SHA-256 hash). If a required mod is still installed locally in `Mods/` with the same hash (even if currently switched off in `mods.txt`), SH2 Reforged activates it in memory for that session without modifying `mods.txt`. A gameplay mod the save did not use is left out for that session. If a required mod is missing or was changed, the save does not load and says why.
  - **Author note on mod updates:** Any edit to a gameplay mod's rules, scripts or definition files, or to its version, changes its SHA-256 hash, so saves made with an earlier copy will report that the mod has changed since the save was written. Warn players before updating a gameplay mod mid-campaign.

---

## 4. Partial-Patch Rules Data Packs (`[[rules]]`)

Declare one or more JSON rules packs in `mod.toml`:

```toml
[[rules]]
file = "rules/balance.json"
```

A rules pack JSON may include any combination of `name`, `economy`, `remove_buildings`, `remove_goods`, `remove_units`, `custom_goods`, `deposits`, `jobs`, `custom_buildings`, `buildings`, `market`, `effects`, `missiles`, `abilities`, `damage_matrix`, `soldiers`, `recruits`, `custom_units`, `rosters`, `factions`, and `custom_lords`:

```json
{
  "name": "Archer & Wood Tweaks",
  "soldiers": [
    { "name": "Archer", "hit_points": 3500, "missile_damage": 900 }
  ],
  "buildings": [
    { "id": 1201, "hit_points": 1200, "cost1": 2 }
  ],
  "recruits": [
    { "unit_type": 19, "gold": 15 }
  ],
  "market": [
    { "kind": 1, "sell": 3, "buy": 6 }
  ]
}
```

### Naming a Building, a Unit or a Good

Every key that takes a building, a unit or a good takes it in any of three ways:

- one of the game's by its name, in any case: `"Archer"`, `"StoneBarracks"`, `"Wood"`;
- a mod's by its id: `"mymod:silk"`;
- either by its number.

So `"unit_type": "Archer"` and `"unit_type": 19` are the same, as are `"remove_goods": ["Wood"]` and `"remove_goods": [1]`. The names and numbers of the game's own stand in the exported reference files. The goods are `Wood`, `Stone`, `Iron`, `Wheat`, `Flour`, `Hops`, `Ale`, `Grapes`, `Pitch`, `Candles`, `Wool`, `Cloth`, `Eels`, `Geese`, `Pigs`, `Vegetables`, `Wine`, `Apples`, `Bread`, `Cheese`, `Meat`, `Bows`, `Crossbows`, `Swords`, `Maces`, `Pikes`, `Spears`, `Armour` and `LeatherArmour`.

A name that is nobody's is refused with the file, line, and nearest matching name if one is close. Another mod's things are known once that mod is read, so put it in your `requires` or `load_after`. In `soldiers`, `recruits` and `buildings`, `name` alone also says which one an entry is about; it renames nothing.

### Custom Goods, Buildings, and Units (Name-Allocated IDs)

Identify new mod content by canonical names (`"modid:item_name"`, lowercase ASCII letters, digits, `_`, or `-`). SH2 Reforged allocates collision-free numbers deterministically at load time and pins `name -> number` inside saves, replays, and custom maps so stacked mods never collide.

```json
{
  "custom_goods": [
    {
      "id": "mymod:silk",
      "name": "Silk",
      "storage": "stockpile",
      "sell": 18,
      "buy": 36
    }
  ],
  "custom_buildings": [
    {
      "id": "mymod:royal_sawpit",
      "name": "Royal Sawpit",
      "base": "SawPit",
      "build_tab": "industry",
      "hit_points": 1600,
      "cost1": 5,
      "cost_gold": 25
    }
  ],
  "custom_units": [
    {
      "id": "mymod:royal_longbowman",
      "name": "Royal_Longbowman",
      "base": "Archer",
      "hit_points": 4500,
      "missile_damage": 1100,
      "gold": 45,
      "honour": 10,
      "goods0_id": "mymod:silk"
    }
  ]
}
```

- **`custom_buildings`**: Inherits job loop, fire, damage, pathing, ground and looks from a built-in `base` archetype (such as `"SawPit"`, `"Granary"`, `"Hovel"`, `"StoneBarracks"`, or `"Market"`; or `base_class_id`), and overrides only the fields you change.
  - `model` (optional): a `.gr2` model, a `.glb` model, or a `.bdg` building definition. A `.gr2` or `.glb` is drawn on its own: the base's foundation, battlements, open and ruined models, flags, torches, lamps, piles, sails, chimney smoke, and construction stages are not drawn over it. Fire points move onto your model's roof, mouse clicks pick your model's own triangles, and traps stay hidden from enemies regardless of the model you supply; only the base's ground footprint, collision, and non-model world features (such as a keep's campfire or garden beds) remain. To supply your own custom footprint (`width` and `depth`), foundations, lights, flags, smoke, open interior, or moving parts, bring a `.bdg` building definition (there is no `width` or `depth` field in `rules.json`).
    - **Blender `.glb` building scale, origin, and facing:** `1` game tile = `2` Blender units (`2 m`). In the default camera view the building's footprint extends along Blender `-X`; the origin is set by the chosen `base` rather than the footprint centre (`FletcherWorkshop` is `4x4` tiles facing Blender `+Y` with its origin 1 tile in from the near-left corner; `StoneBarracks` is `6x6` tiles plus its training yard along `-Y` with its origin at the corner between hall and yard; `SiegeCamp` is roughly `8x8` tiles).
  - `icon` (optional): the picture on its build button, `.png`, `.jpg`, `.jpeg`, `.tga`, `.dds` or `.bmp`, square. Without one the button shows the building.
  - `build_tab` (optional): `industry`, `food`, `justice`, `castle`, `military` or `town`; without one it stands in its base's tab.
  - `cost1` is wood, `cost2` stone, `cost3` iron, `cost_pitch` pitch, `cost_gold` gold.
- **`custom_goods`**: Allocates a new resource kind with `storage` (`"stockpile"`, `"granary"`, `"armoury"`, or `"kitchen"`) and optional market buy/sell prices (`sell`, `buy`, `sell0..3`, `tier0..2`). For a food people eat, add `"food": true` with `"storage": "granary"`. `icon` is its picture in the panels (the same file kinds); without one a good of the same store lends its own. A game holds at most 128 custom goods from all its mods together.
- **`custom_units`**: Inherits from any built-in soldier archetype (`base` name or `base_unit_type`), accepts `"id": "modid:item_name"` (preferred) or explicit `unit_type` (`256..65534`), and can reference custom buildings (`building_id`) and custom goods (`goods0_id`, `goods1_id`).
  - `missile_damage` is what his arrow, bolt, axe or stone does (an archer's 750, a crossbowman's 3000), only for a unit that shoots or throws. `damage` is his blow hand to hand. A stronger shot raises the `strength` the computer lords reckon him by, unless you give `strength` yourself.
  - `walk_speed` and `run_speed` are movement rates in the game's step units (compare values in exported `soldiers.json`, where an `Archer` walks at `2` and runs at `5`); `run_rate_factor` scales the running animation stride pace. A new unit appears in its `building` beside the game's own soldiers without anything more. `rosters` is only for changing a whole list: `{ "roster_id": 0, "building": 24, "units": ["Archer", "mymod:royal_longbowman"] }` leaves the barracks (`24`) those two soldiers and no other (`roster_id` `0` is the normal game's).
  - `goods0` and `goods1` (also written `goods0_id` and `goods1_id`) are the goods he is paid with, each from its own store; `0` is none.
  - One free peasant becomes him. `"takes_peasant": false` recruits him without one; `"takes_monk": true` makes him of a monk from the monastery. Both work the same on one of the game's own units, in `recruits`: `{ "unit_type": "WarriorMonk", "takes_monk": true }`.
  - `building` / `building_id` (and `second_building` / `second_building_id`) must train soldiers: the barracks, the mercenary post, the engineers' guild, the siege camp, the monastery, or a custom building made from one.
  - `model` (optional): a `.uni` unit definition (in `meshes/units/`), or a custom-skeleton `.glb` model (in `meshes/units/models/`).
  - `icon` (optional): his picture where he is trained and on the troops' panel. `animations` and `strikes_as` (optional): how he moves and strikes. See **A Unit's Own Picture and Moves** below.
  - `shooter` (optional) gives a soldier who only fights something to shoot with, and `"mounted": true` (optional) puts him on a horse: see **Shooters and Riders** below.
- **Where the files lie**: a name without a folder is looked for in your mod's `meshes/buildings/` (a building's `model`), `meshes/units/` (a unit's `.uni`), or `meshes/units/models/` (a unit's `.glb` model). Give pictures with their folder (`"icon": "pictures/silk.png"`), any folder of your mod but not its top level. A `.gr2` must lie in `meshes/buildings/`, with its textures beside it. A missing picture costs only itself: for buildings, goods, abilities, and emblems alike, **Validate** names it and the game falls back without disabling your mod. A picture that is damaged, or not the kind its ending says, leaves the whole mod out, and so does a file of a kind the game does not know (such as `.blend` or `.psd`): keep those outside the mod, or in its `files/` folder.

### Custom Deposits & Production Chains (`deposits`, `jobs`)

Define mineable ground deposits (painted in the map editor's rocks panel, beside the iron and stone ground) and multi-step worker loops for custom workplaces in `rules.json`:

```json
{
  "name": "Silver Chain Example",
  "custom_goods": [
    { "id": "mymod:silver_ore", "name": "Silver Ore", "storage": "stockpile", "sell": 6, "buy": 12 },
    { "id": "mymod:silver_coin", "name": "Silver Coin", "storage": "stockpile", "sell": 20, "buy": 40 }
  ],
  "deposits": [
    { "id": "mymod:silver", "name": "Silver Vein", "colour": "#C8D8E8" }
  ],
  "jobs": [
    {
      "id": "mymod:mine_silver",
      "priority": 10,
      "steps": [
        { "do": "gather", "ticks": 12, "anim": "HAMMERING", "place": "yard" },
        { "do": "deliver", "good": "mymod:silver_ore", "count": 2 }
      ]
    },
    {
      "id": "mymod:mint_silver",
      "priority": 20,
      "steps": [
        { "do": "fetch", "good": "mymod:silver_ore", "count": 1 },
        { "do": "work", "ticks": 10, "anim": "HAMMERING", "place": "inside" },
        { "do": "make", "good": "mymod:silver_coin", "count": 2 },
        { "do": "deliver", "good": "mymod:silver_coin", "count": 2 }
      ]
    }
  ],
  "custom_buildings": [
    { "id": "mymod:silver_mine", "name": "Silver Mine", "base": "FletcherWorkshop", "build_tab": "industry", "wants_deposit": "mymod:silver", "job": "mymod:mine_silver" },
    { "id": "mymod:mint", "name": "Roman Mint", "base": "FletcherWorkshop", "build_tab": "industry", "job": "mymod:mint_silver" }
  ]
}
```

- **`deposits`**: Declares a ground mineral vein (`id`, `name`, `colour` such as `"#C8D8E8"` tinted onto stone terrain in both the editor and live play). Set `wants_deposit` on a `custom_buildings` entry so that building can only be placed on tiles painted with that vein.
- **`jobs`**: Ordered loop of `gather`, `fetch` (from the good's store or an optional `from` building; a mod's own goods only), `work` (`ticks`, `anim`, `place`: `"inside"` / `"door"` / `"yard"`), `make`, and `deliver` (to the good's store or an optional `to` building; a mod's own goods only). `ticks` counts worker-loop cycles (roughly `10` ticks is a few seconds of work), and `anim` accepts any worker animation name from exported `animations.json` (such as `"HAMMERING"`, `"CHANDLER OPENS"`, or `"STIRS"`). Optional `priority` (`0..100`) sets hiring order inside the estate's worker round; omitting `priority` hires in the base building's natural turn.
  - `workers` (`1..8`, default `1`): how many work there, each going through the steps by himself.
  - `worker_model` (optional): a `.uni` unit definition the workers of this job wear, yours or one of the game's (`"baker.uni"`); a peasant's without one. It needs the animations your steps name.
  - `access_x` and `access_z` (`-16..16`, default `0` and `-1`): the tile where the workers go in and out, counted from the building's corner and turned with it. The default is the tile in front of the corner.

### The Game's Own Workshops (`output`)

`output` on a building says how much one round of its workers brings, in hundredths of the game's own number:

```json
{
  "buildings": [
    { "name": "Bakery", "output": 150 },
    { "name": "StoneQuarry", "output": 200 }
  ],
  "custom_buildings": [
    { "id": "mymod:big_bakery", "name": "Great Bakery", "base": "Bakery", "output": 300, "cost1": 40, "cost_gold": 200 }
  ]
}
```

- Every building whose workers bring goods takes it: the farms, the hunter's post, the saw pit, the quarry, the iron mine, the pitch rig, the mill, the bakery, the brewery, the vintner, the kitchen's gardens and ponds, and the workshops. The exported `buildings.json` shows it on each of them. On any other building **Validate** says that it changes nothing.
- The number is rounded down, and a round always brings at least one piece. A smith who makes one sword makes two at `200` and still one at `150`.
- A bigger load takes its bearer longer to put down, piece by piece, as every load does.
- **To change what a building makes, or from what**: give your mod a building of its own with a `job` (above) and the game's as its `base`, and take the game's away with `remove_buildings`. A faction's `ai_stand_ins` tells the computer lords to build yours in its place.

### Shooters and Riders (`shooter`, `mounted`)

A custom unit made from a soldier who only fights can be given a bow, and almost any soldier can be given a horse:

```json
{
  "custom_units": [
    {
      "id": "mymod:town_bowman",
      "name": "Town Bowman",
      "base": "Spearman",
      "shooter": { "missile": "arrow" }
    },
    {
      "id": "mymod:hussar",
      "name": "Hussar",
      "base": "Swordsman",
      "mounted": true,
      "horse_model": "horse_knight.aml"
    },
    {
      "id": "mymod:mounted_crossbow",
      "name": "Mounted Crossbowman",
      "base": "Spearman",
      "mounted": true,
      "shooter": { "missile": "bolt", "reload": 120 }
    }
  ]
}
```

- **`shooter`** makes him a true shooter: he picks his own targets, shoots at whom you order him to, shoots back, shoots from walls and siege towers, and the computer lords post him on their towers. Ordered at an enemy out of reach, he walks until he can shoot. On foot he still fights hand to hand with his base's blow when an enemy is upon him.
  - `missile` *(required)*: `"arrow"`, `"bolt"`, `"axe"`, `"spear"`, or the id of one of your `missiles`. How far he shoots is how far the missile flies; there is no range field. Its damage is the missile's own; `missile_damage` changes that of the game's four.
  - `reload` (`0..4000`, default `0`): steps he waits before each shot, beside what his two animations last. A second is 40 steps at the normal game speed.
  - `muzzle_height` (`0..4096`, default `768`, a crossbow's `896`, a rider's `1280`): how far above his feet the missile leaves; a man is 1024 high.
  - `draw_animation` and `loose_animation`: how he makes ready and how he shoots, by the names the game's animation list gives them: `SHOOT` and `SHOOT END` (a bow), `CROSSBOW RELOAD` and `CROSSBOW SHOOT`, `AXEMAN THROWING AXE` and `AXEMAN THROWING A E`, `OUTLAW SPEAR` and `OUTLAW SPEAR E`. Without them he has those of his missile (the bow's for one of yours). His figure must have them: every soldier's of the game has all eight but the fighting monk's, which has the bow's alone. A rider who shoots has the horse archer's, which turn to all sides; if you name others, name both.
  - It can be given to `ArmedPeasant`, `Spearman`, `Maceman`, `Pikeman`, `Swordsman`, `Monk`, `WarriorMonk`, `Berserker` and `BoatWarrior`, and to every rider. An `Archer`, `Crossbowman`, `AxeThrower` or `Outlaw` already shoots: give him a `missile`.
  - With a shooter `looks_for_enemies` is `false` unless you set it: he does not leave his place to charge. `throws_stones` cannot be set beside it.
- **`mounted`** (`true`): he comes with a horse that is part of him, as the light cavalryman and the horse archer do. It takes no horse from the stables, and falls when he does. He keeps his base's hit points, blow, armour and price; his speed, his size as a target and his figure are the game's rider's unless you give `walk_speed`, `run_speed` or `model`. He climbs no walls, ladders or siege towers.
  - Without a `shooter`, and with a base that does not shoot, he fights hand to hand as the light cavalryman does (or as the knight or the lord in the saddle: `strikes_as`). With one, or with a base that shoots, he shoots as he rides, as the horse archer does, and never fights hand to hand (so `damage`, `melee` and `looks_for_enemies` are refused).
  - `horse_model` (optional): the horse's `.aml` definition, yours in `meshes/units/animals/` or one of the game's (`horse_knight.aml`). It must have the animations `WALK`, `RUN`, `IDLE LOOK`, `IDLE HOOVES` and `DIE HIT`.
  - A `model` for a rider must sit on a horse: the game's are `light_cavalry.uni` and `horse_archer.uni`, and `knight.uni` with the `animations` shown below.
  - The `Knight` has a horse from the stables already; `Ladderman`, `Engineer`, `Assassin`, `Thief` and `BoatWarrior` do what they do on foot. These cannot be mounted, nor can siege engines.
- The `strength` the computer lords reckon him by is his base's, or that of the game's man who shoots or rides as he does, whichever is more, unless you give it.
- A figure or horse that lacks an animation it needs is an error in **Validate Mods**, with the line of the unit. In a game he then looks like the game's own man.

### The Town's Rules (`economy`)

How a town lives: what a tax brings and costs, what food, ale and the church do, how fast people come and go, and crime. Give only what you change; the exported `economy.json` has the game's own numbers.

```json
{
  "economy": {
    "tax_popularity": [10, 5, 0, -1, -3, -5, -7, -10, -14, -14],
    "food_popularity": [-12, -6, 0, 6, 12],
    "arrivals": 150,
    "village_gold": 20
  }
}
```

- **Lists have one number for each level**, in the order the panel steps through them.
  - `tax_gold` (10 numbers): the gold a person pays a month, from the larger bribe (below 0) over no taxes to the highest tax. The panel offers the first nine; the computer lords use the tenth too.
  - `tax_popularity` (10): what each does to the popularity in a month. The computer lords choose by both lists.
  - `food_popularity` (5: none, half, normal, extra, double), `ale_popularity` and `church_popularity` (5 each): the same for food, the inn and the church.
- **Paces are in hundredths** of the game's own: `100` is as it is, `200` twice as fast, `50` half, `0` not at all.
  - `food_use`, `ale_use`, `candle_use`: how fast each is used up.
  - `arrivals`, `departures`: how fast people come and leave.
- **Crime:** one criminal for every `people_per_criminal` people (`12`), at most `most_criminals` (`10`) at a time, one after every `crime_months` (`6`).
- `village_gold` (`10`): what a village pays its lord a month.
- `auto_market` (`true`): whether the market may trade by itself.

### Siege Engines

An engine is a unit: change it through the same two sections, by its name.

```json
{
  "soldiers": [
    { "name": "Catapult", "hit_points": 2500, "missile_damage": 3500, "walk_speed": 1.5 },
    { "name": "BatteringRam", "damage": 15000 }
  ],
  "recruits": [
    { "name": "Trebuchet", "gold": 450, "wood": 40, "stone": 20, "men": 5 }
  ]
}
```

- **Names:** `Trebuchet`, `Catapult`, `FireBallista`, `Mangonel`, `Ballista`, `SiegeTowerSmall`, `SiegeTowerLarge`, `BatteringRam`, `Cat`, `Mantlet`, `BurningCart`. The exported `soldiers.json` and `recruits.json` end with their numbers.
- **In `soldiers`:** `hit_points`, `walk_speed`, `run_speed`, `missile_share`, `melee_share_a`, `melee_share_b`, `aim_base`, `aim_per_tile`, `rank`, `strength`, and its blow. The blow is `missile_damage` for what throws or shoots (each rock of a mangonel's volley does it; a ballista's bolt does a thirtieth of it to a building) and `damage` for each swing of the ram. The towers, the cat, the mantlet and the burning cart strike no blow of their own, and the mangonel and the ballista stand on a tower, so they have no speed.
- **In `recruits`:** `gold`, `wood`, `stone` and `men` (`0..50`), taken from the campfire. The computer lords' engines follow them too.
- **`remove_units`** takes an engine out of the game: nobody can make it, the computer lords neither.

**An engine of your own** is a `custom_units` entry whose `base` is an engine. It does what its base does, with your numbers, name, picture and models:

```json
{
  "custom_units": [
    { "id": "romans:onager", "name": "Onager", "base": "Catapult", "hit_points": 1800, "missile_damage": 1200,
      "gold": 90, "wood": 15, "men": 2, "icon": "icons/onager.png", "model_folder": "meshes/siege_equipment/onager" }
  ]
}
```

- It takes `id`, `name`, `base`, `icon`, `model_folder`, `hit_points`, `damage` (ram) or `missile_damage`, `walk_speed`, `run_speed`, `missile_share`, `melee_share_a`, `melee_share_b`, `aim_base`, `aim_per_tile`, `rank`, `strength`, `gold`, `wood`, `stone`, and `men`; what you leave out is its base's. (Soldier-only fields such as `on_hit_effect` are not accepted on siege engines.)
- It is made at the siege camp (which requires an **Engineers' Guild** before any engine can be built), so its `base` is one that is made there. The mangonel and the ballista stand on a tower: change the game's own in `soldiers` and `recruits`.
- **`model_folder`**: a folder inside `meshes/siege_equipment/`. Each piece may be `.glb` (preferred if both exist) or `.gr2`, matching the game's filename for that engine, so `onager/catapult_body.glb` replaces the body while omitted pieces stay the base engine's. Moving pieces (such as `catapult_shooting.glb`, `ram_attack.glb`, or `trebuchet.glb` + `trebuchet_shooting.glb`) may be rigged, animated `.glb` files (or a static `.glb`, which draws still). If you provide only the engine's main whole-body mesh (`catapult_body`, `ballista_one_mesh`, `ram_one_mesh`, `siege_tower_small_one_mesh`, or `siege_tower_large_one_mesh`), SH2 Reforged keeps your whole-body mesh visible during shooting, ramming, or docking instead of reverting to the base engine's pieces. **Validate Mods** checks `model_folder` and reports unrecognized filenames, static moving pieces, and states still using base pieces.
  - **Piece names per engine** (first name is the whole-body mesh):
    - `Catapult`: `catapult_body`, `catapult_shooting` *(moves)*, `catapult_wheels`, `mangonel_rock` *(moves)*, `catapult_destruction` *(moves)*
    - `FireBallista`: `ballista_one_mesh`, `ballista_body`, `ballista_base`, `ballista_top` *(moves via `ballista_shooting`)*, `ballista_shooting` *(moves)*, `catapult_wheels`, `mantlet_destruction` *(moves)*
    - `BatteringRam`: `ram_one_mesh`, `ram_body`, `ram_attack` *(moves)*, `ram_wheels`, `ram_construction` *(moves)*, `ram_destruction` *(moves)*
    - `Cat`: `cat_body`, `cat_wheels`, `cat_construction` *(moves)*, `cat_destruction` *(moves)*
    - `SiegeTowerSmall` / `SiegeTowerLarge` (`<t>` = `siege_tower_small` or `siege_tower_large`): `<t>_one_mesh`, `<t>`, `siege_tower_bridge_down` *(moves)*, `<t>_building`, `siege_tower_wheel`, `<t>_construction` *(moves)*, `<t>_destruction` *(moves)*
    - `Trebuchet`: `trebuchet_packed_01`..`trebuchet_packed_09`, `trebuchet` *(moves via `trebuchet_shooting`)*, `trebuchet_shooting` *(moves)*, `trebuchet_rocks`, `trebuchet_rock` *(moves)*
    - `Mantlet`: `mantlet_body`, `mantlet_wheels`, `mantlet_destruction` *(moves)*
    - `BurningCart`: `burning_cart_body`, `burning_cart_destruction` *(moves)*
- It is made at the siege camp, after the game's own engines. With more than nine, the camp's sign has pages.
- **In a faction**, the `rosters` entry of `"SiegeCamp"` may name engines beside its men. The faction then makes those engines alone, and an engine of yours that a faction names is nobody else's.
- The computer lords do not make a mod's engines yet.

### A Unit's Own Picture and Moves (`icon`, `strikes_as`, `animations`)

A custom unit can show a picture of its own, strike as another soldier does, and play any animation you choose for each thing he does. All of it belongs to him alone: the game's own soldiers and other mods' units stay as they are.

```json
{
  "custom_units": [
    {
      "id": "mymod:raider",
      "name": "Raider",
      "base": "Swordsman",
      "mounted": true,
      "model": "knight.uni",
      "icon": "pictures/raider.png",
      "strikes_as": "Knight",
      "animations": {
        "KNIGHT WALK": "KNIGHT HRS WALK",
        "KNIGHT RUN": "KNIGHT HRS CANTER",
        "KNIGHT IDLE 2": "KNIGHT HRS IDLE",
        "LC DEATH": "KNIGHT HRS FALL"
      }
    },
    {
      "id": "mymod:madman",
      "name": "Madman",
      "base": "Swordsman",
      "strikes_as": "Berserker"
    }
  ]
}
```

- **`model` / `horse_model` (`.glb` custom-skeleton creatures):** Alongside `.uni` / `.aml` definitions, any unit or mount can point `"model"` (in `meshes/units/models/`) or `"horse_model"` (in `meshes/units/animals/`) at a rigged glTF 2.0 `.glb` with its own custom bone hierarchy (biped, quadruped, or any armature). Export an uncompressed `.glb` facing `-Z` (Blender `+Y`, matching Stronghold 2's own soldiers) with a skin, bone weights, and embedded PNG/JPEG textures (or a matching sidecar `.png`/`.dds` beside the `.glb`), and pair it with `.glb` clips in `"animations"` moving the same bone names: custom-skeleton `.glb` models decode into the same character, animation-binding, and crowd-rendering pipeline as `.gr2` models.
  - **Death animations for custom skeletons:** Provide death clips in `"animations"` for `"DIE HIT"`, `"DIE HIT 2"`..`"DIE HIT 5"`, `"DIE SWORD"`, `"DIE SWORD 2"`..`"DIE SWORD 4"`, `"DIE ARROW"`, `"DIE ARROW 2"`..`"DIE ARROW 3"`, and `"DEATH BURNING"` (they may all point to the same `.glb` death clip). Without death clips mapped, a custom-skeleton unit freezes standing when killed and blinks out.
- **`icon`**: one picture for both places, `.png`, `.jpg`, `.jpeg`, `.tga`, `.dds` or `.bmp`. The game sets it in its own frame and on its own parchment, from the top: the sign where he is trained shows the upper part as a square, the troops' panel the whole height. A tall picture of the whole man (about 5 wide to 9 high, 220 by 364 or larger) with a see-through ground looks like the game's own. Without one he has the picture of the game's man he acts as.
- **`strikes_as`**: a soldier whose blows he strikes, hand to hand. On foot: any soldier who fights on foot. On horseback: `Knight` or `Lord` (their blows from the saddle) or `LightCavalry`. How long each blow takes comes with it; the damage stays his own. A `Knight` strikes as a knight, and a rider who shoots never strikes.
- **`animations`**: what he plays instead, by the animation's name. On the left, what the game asks of him; on the right another animation of his figure's family, or a `.gr2` or Blender `.glb` file: yours in `meshes/units/animations/` (a `.glb` must lie inside `meshes/units/animations/` so multiplayer lobbies hash its timing), or one of the game's `.gr2` files by its whole path. How long it lasts is how long the rules wait for it, so a longer blow lands later.
  - A figure walks, runs and stands with its first three animations, and he strikes with the blows of the soldier he strikes as.
  - **Export Reference** writes `animations.json` (every soldier's figure with the names of its animations and blows, and every name of each family of figures with its file) and `skeletons/*.glb` (one local Blender reference rig per family: `soldier.glb`, `hero.glb`, `worker.glb`, `teenager.glb`, `child.glb`, `horse.glb`, generated on your PC from your own Stronghold 2 install so you can animate on each figure's rest pose; never redistribute those reference files).
  - A file must move the bones of his figure, by the same names as in the exported reference rig. Standard Blender glTF 2.0 `.glb` exports (`+Y Up`, mesh optional, `LINEAR`, `STEP`, or `CUBICSPLINE` curves; Blender's frame-1 start offset is shifted to `0` automatically) load through the same bone-binding, blending, and crowd path as `.gr2`. What he holds in his hands stays as in the animation it replaces.
- **`voice`**: what he says when selected, ordered, or charging (works on both `custom_units` and `soldiers` entries). Without it, every custom unit automatically speaks with the voice of the soldier it acts as.
  - Give another soldier's name (`"voice": "Knight"`, `"voice": "Berserker"`) to reuse that soldier's voice, or `"voice": "none"` for a silent unit.
  - Give a JSON object to supply your own `.wav`, `.mp3`, or `.ogg` recordings per line without touching `fx/sh2_speech.csv` (so multiple mods never conflict):
    ```json
    {
      "soldiers": [
        {
          "name": "Berserker",
          "voice": {
            "base": "Berserker",
            "select": ["fx/voices/huskarl_sel1.wav", "fx/voices/huskarl_sel2.wav"],
            "move": "fx/voices/huskarl_move.wav",
            "charge": "fx/voices/huskarl_charge.mp3"
          }
        }
      ]
    }
    ```
    Any line you omit falls back to `"base"` (or the unit's own base soldier if `"base"` is omitted; `"base": "none"` disables fallback). Supported lines: `select`, `move`, `move_long`, `move_to_walls`, `move_to_stones`, `move_horse`, `move_cant`, `patrol`, `disband`, `formation_circle`, `formation_column`, `formation_line`, `formation_open`, `defensive`, `aggressive`, `guard`, `mount`, `dismount`, `dig_moat`, `charge`, `attack_stronger`, `attack_weaker`, `attack_missile`, `attack_hand`, `battle_cry`, `ladder`. Missing files are reported by **Validate Mods** and fall back cleanly in play.
- An animation his figure's family lacks, or a blow he could not strike with it, is an error in **Validate Mods**, with the line of the unit.

### Custom Missiles & Tag Damage Matrix (`missiles`, `damage_matrix`)

Units that shoot (built on `Archer`, `Crossbowman`, `HorseArcher`, `AxeThrower`, or `Outlaw`, or given a `shooter`) can fire custom projectiles defined in top-level `"missiles"` entries, and any melee or ranged unit can participate in a tag-based `"damage_matrix"` lookup:

```json
{
  "missiles": [
    {
      "id": "my-mod:fire_bomb",
      "name": "Greek Fire Jar",
      "speed": 360,
      "arc": "high",
      "damage": 900,
      "weapon_class": "fire_siege",
      "splash_radius": 2,
      "splash_falloff": 300,
      "splash_friendly_fire": true,
      "sets_fire": true,
      "model": "meshes/units/models/arrow.GR2",
      "trail": "fire"
    }
  ],
  "damage_matrix": {
    "fire_siege": { "heavy_armour": 1.75, "light_armour": 1.25 }
  },
  "custom_units": [
    {
      "id": "my-mod:grenadier",
      "name": "Fire Thrower",
      "base": "Archer",
      "missile": "my-mod:fire_bomb",
      "weapon_class": "fire_siege",
      "armour_class": "light_armour"
    }
  ]
}
```

- **`missiles` fields:**
  - `id` *(required)*: canonical `<mod>:<name>` identifier (pinned across saves and multiplayer).
  - `speed` (`50..2000`, default `450`): launch speed. It also decides how far the shooter reaches, how far he can light pitch, and how close the computer lords keep to him in a siege. Fast shots never pass through walls or troops.
  - `arc` (`"low"` or `"high"`, default `"low"`): ballistic launch trajectory.
  - `damage` (`0..100000`, default `750`, an arrow's): base impact damage (and centre-tile splash damage). Do not set `missile_damage` alongside `missile` (including on units inheriting a custom `missile` from their base); edit the missile's `damage` instead. The `strength` the computer lords reckon him by follows `damage` unless you give `strength` yourself.
  - `weapon_class`: optional lowercase tag (`a-z`, `0-9`, `_`, `-`, 1–48 chars) checked against the victim's `armour_class` in `damage_matrix`. Without one the missile takes the shooter's own `weapon_class` as it is shot.
  - `splash_radius` (`0..8`, default `0`) & `splash_falloff` (`0..100000`, default `0`): tile ring radius and damage reduction per ring.
  - `splash_friendly_fire` (default `true`): **by default splash hurts own and allied troops, buildings, and walls** (as the siege engines' does). Set `"splash_friendly_fire": false` to protect friendly forces.
  - `sets_fire` (default `false`): ignites flammable buildings and pitch ditches on impact (an archer beside a lit brazier also lights a custom missile as he shoots).
  - `model`: a `.gr2` or `.glb` in `meshes/units/models/`, yours or one of the game's; the arrow without one. `trail`: `"none"`, `"arrow"` or `"fire"`.
  - `on_hit_effect`: optional id of an entry in `"effects"` applied to every struck unit (direct hits and splash hits alike).
- **`damage_matrix`:** Maps `"<weapon_class>": { "<armour_class>": <multiplier 0..10> }`. Applies after the unit's normal melee/missile armour share; pairs with no entry, and units without a tag, use `1.0`.
- **Unit fields:** `weapon_class`, `armour_class`, `missile`, `aura`, `ability`, and `on_hit_effect` work on both `"soldiers"` overrides and `"custom_units"` (for foot and mounted soldiers; siege engines use the engine fields in **Siege Engines** above).

### Combat Effects, Auras & Abilities (`effects`, `abilities`)

Define reusable status effects (burns, poisons, slows, hastes, attack/armour buffs, and passive auras) in `"effects"`, and active unit abilities in `"abilities"`:

```json
{
  "effects": [
    {
      "id": "my-mod:pitch_burn",
      "name": "Pitch Burn",
      "duration": 160,
      "tick_every": 40,
      "damage_per_tick": 250,
      "speed_scale": 0.75,
      "sets_fire": true
    },
    {
      "id": "my-mod:elder_aura",
      "name": "Elder Blessing",
      "duration": 40,
      "tick_every": 20,
      "heal_per_tick": 150,
      "armour_scale": 0.85,
      "aura_radius": 4096,
      "aura_target": "allies",
      "aura_self": true
    }
  ],
  "missiles": [
    {
      "id": "my-mod:burning_arrow",
      "name": "Burning Pitch Arrow",
      "damage": 750,
      "sets_fire": true,
      "trail": "fire",
      "on_hit_effect": "my-mod:pitch_burn"
    }
  ],
  "abilities": [
    {
      "id": "my-mod:battle_cry",
      "name": "Battle Cry",
      "gold_cost": 10,
      "cooldown": 400,
      "range": 0,
      "radius": 4096,
      "target": "self",
      "effect": "my-mod:elder_aura",
      "ai_use": "allies_hurt"
    }
  ],
  "custom_units": [
    {
      "id": "my-mod:horse_raider",
      "name": "Burning Horse Archer",
      "base": "HorseArcher",
      "missile": "my-mod:burning_arrow"
    },
    {
      "id": "my-mod:field_elder",
      "name": "Field Elder",
      "base": "WarriorMonk",
      "aura": "my-mod:elder_aura",
      "ability": "my-mod:battle_cry"
    }
  ]
}
```

- **`effects` fields** (non-stacking per victim; re-applying refreshes remaining duration):
  - `id` *(required)*: canonical `<mod>:<name>` identifier (pinned across saves and multiplayer).
  - `duration` (`1..100000`, default `150` steps; 40 steps = 1 second at normal speed) and `tick_every` (`1..1000`, default `30`).
  - `damage_per_tick` (`0..5000`) & `heal_per_tick` (`0..5000`): periodic damage or healing (capped at `MaxHealth`). Kills from periodic damage credit the source lord's estate even if the caster already fell.
  - `speed_scale` (`0.1..3.0`, default `1.0`): movement speed multiplier (values `< 1` slow, `> 1` haste).
  - `damage_scale` (`0.1..5.0`, default `1.0`): outgoing damage multiplier (melee and ranged).
  - `armour_scale` (`0.1..5.0`, default `1.0`): incoming damage multiplier (`0.8` = 20% less damage taken, `1.25` = 25% more).
  - `aura_radius` (`0..16384` world units; 1 tile = `1024`): when `> 0`, units with `"aura": "<id>"` pulse the effect to nearby units every 16 steps (`aura_target`: `"allies"`, `"enemies"`, or `"all"`; `aura_self`: `true`/`false`). When an aura bearer dies, their aura clears immediately.
  - `sets_fire` (`true`/`false`): requires `damage_per_tick > 0`; marks damage ticks with fire cause. Non-fire damage effects (such as poison) pass wooden siege engines and ships by; `sets_fire: true` burns them.
- **`abilities` fields:**
  - `id` *(required)*: canonical `<mod>:<name>` identifier.
  - `gold_cost` / `honour_cost` (`0..100000`), `cooldown` (`1..100000` steps, default `300`).
  - `target`: `"self"`, `"allies"`, `"enemies"`, or `"point"`; `range` (`0..65536` world units; `0` = close range, `max(radius, 2048)` / 2 tiles) and `radius` (`0..16384` AoE radius; `0` = single target). `"self"` and `"allies"` abilities fire on click; `"enemies"` and `"point"` abilities are **aimed two-click orders** (click the ability button in the troop panel, then click an enemy or ground point within `range`).
  - `effect` and/or `missile`: at least one payload is required. `animation` (optional): animation name played on cast (validated against the unit's figure). `icon` (optional): an image path (`.png`, `.jpg`, `.jpeg`, `.tga`, `.dds`, or `.bmp`) inside the mod folder framed onto the troop panel order button (if missing or unreadable, the crown shows).
  - `ai_use`: `"never"` (default), `"enemies_in_range"`, or `"allies_hurt"` (computer lords automatically trigger the ability when off cooldown and affordable; `ai_use` decides when to cast, while `target` decides whom it targets).
- **Unit fields:** assign `"aura"`, `"ability"`, and melee `"on_hit_effect"` on `"soldiers"` overrides or `"custom_units"`.

### Asymmetric Factions (`factions`)

Define playable factions in `rules.json` so players and AI lords in Kingmaker can play with distinct building sets, training rosters, starting kits, and rank ladders:

```json
{
  "name": "Roman Faction Example",
  "custom_buildings": [
    { "id": "mymod:castrum", "name": "Castrum", "base": "StoneBarracks", "build_tab": "military", "cost1": 10, "rank": 0 }
  ],
  "custom_units": [
    { "id": "mymod:legionary", "name": "Legionary", "base": "Swordsman", "building_id": "mymod:castrum", "gold": 15, "goods0": 0, "goods1": 0, "rank": 0 }
  ],
  "factions": [
    {
      "id": "mymod:romans",
      "name": "Roman Empire",
      "description": "Disciplined legions trained in a Castrum.",
      "buildings": {
        "add": ["mymod:castrum"],
        "remove": ["FletcherWorkshop"]
      },
      "rosters": {
        "mymod:castrum": ["mymod:legionary", "Spearman"]
      },
      "start_kit": {
        "gold": 2500,
        "honour": 75,
        "goods": { "Wood": 60, "Apples": 40, "Bread": 40 },
        "troops": { "mymod:legionary": 4 }
      },
      "start_rank_name": "Citizen",
      "ranks": [
        { "name": "Decurion", "cost": 25, "unlock_buildings": ["BlacksmithWorkshop"], "unlock_units": ["mymod:legionary"] },
        { "name": "Centurion", "cost": 40 },
        { "name": "Tribune", "cost": 60 },
        { "name": "Prefect", "cost": 90 },
        { "name": "Legate", "cost": 120 },
        { "name": "Quaestor", "cost": 160 },
        { "name": "Praetor", "cost": 210 },
        { "name": "Consul", "cost": 270 },
        { "name": "Imperator", "cost": 350 }
      ],
      "ai_stand_ins": {
        "buildings": { "FletcherWorkshop": "none", "StoneBarracks": "mymod:castrum" },
        "units": { "ArmedPeasant": "mymod:legionary", "Maceman": "mymod:legionary", "Pikeman": "mymod:legionary", "Swordsman": "mymod:legionary", "Archer": "none", "Crossbowman": "none", "Knight": "none" }
      }
    }
  ]
}
```

- **`buildings`**: Use `allowed` (explicit allow-list of classic building names or custom IDs; wall and castle defence tools stay open unless explicitly listed in `remove`) OR `add` / `remove` deltas from the classic build menu. A custom building that a faction names in `add` or `allowed` is that faction's own: nobody else can build it, the classic side included, unless their faction names it too. A custom building no faction names is open to everybody. Build-menu tools can also be named directly in `remove` (such as `"WoodenWall"`, `"SingleWall"`, `"DoubleWall"`, `"TripleWall"`, `"Moat"`, `"Brazier"`, `"PitchDitch"`, `"StoneTipper"`, `"RockThrower"`, `"RollingLogs"`, `"RoundTowerHoarded"`, `"SquareTowerHoarded"`, `"TowerMangonel"`, `"TowerBallista"`).
- **`rosters`**: Per-building recruit lists (`{ "<building name or id>": ["unit", ...] }`) overriding which units this faction trains there. A custom unit named in a faction's roster is that faction's own in the same way, also when he is trained in one of the game's buildings. (A classic lord who takes a faction's own barracks in war can train its men there.)
- **`start_kit`** (optional): Starting `gold`, `honour`, `goods`, and `troops` granted when the seat spawns (replaces the classic starting army chip in Kingmaker). `goods` replaces all classic starting goods (including food), so include at least one food item or your peasants will starve before the first harvest.
- **`start_rank_name`** & **`ranks`** (optional): Custom rank 0 title and a 9-step ladder (`name`, `cost` in honour, optional `unlock_buildings` and `unlock_units`).
- **`ai_stand_ins`** (optional): Maps classic buildings or units removed from the faction to a faction replacement (or `"none"`). Any faction missing required stand-ins for an AI lord is automatically marked **Human-only** in the lobby (and uses a defensive caretaker if the human disconnects in multiplayer).
- **`presentation`** (optional): `emblem` picture path shown beside the faction name in the lobby (if missing or unreadable, only the emblem is skipped). `wall_folder`: the faction's own walls, a folder inside `meshes/buildings/` (`"wall_folder": "meshes/buildings/rome"`). A picture there stands in for the game's of the same name on the walls of that faction's land: `wall.dds` (a stone wall's sides), `walltop.dds` (its walkway), `crenelations.dds` (its battlements' caps), `castle_wall_destroyed.dds` (a damaged one's top), each with its relief beside it (`wall.normalmap.dds`), and the wooden wall's `wood_walls.dds`, `walltop_wood.dds`, `wood_walls_top.dds` and `wood_walls_beams.dds`. What the folder leaves out stays the game's. Towers and gatehouses are buildings: give the faction its own with `custom_buildings`.

### Custom AI Lords (`custom_lords`)

Add new playable AI lords beside the classic eleven in Kingmaker, Siege, and Multiplayer. Every custom lord derives from a classic `base` lord and overrides only what differs:

```json
{
  "custom_lords": [
    {
      "id": "mymod:saladin",
      "name": "Saladin",
      "base": "the_king",
      "portrait": "ui/portraits/saladin.png",
      "voice": "sir_william",
      "figure": "the_king",
      "lady": false,
      "temper": { "warmth": 8, "generosity": 10 },
      "faction": "mymod:desert_kingdom",
      "castles": ["castles/saladin01.aic", "castles/saladin02.aic"],
      "rules": {
        "target_rank": 9,
        "saw_pits": 4,
        "iron_mines": 3,
        "digs_moat": true,
        "siege_base": 45,
        "monthly_gold": 500,
        "custom_roster_id": 10,
        "custom_build_priorities": { "mymod:royal_sawpit": 2 },
        "custom_recruits": ["mymod:desert_archer"]
      }
    }
  ]
}
```

- **`id` / `name` / `base`** (required): Canonical `"modid:lord_name"` ID (name-allocated and pinned in saves and replays so stacked mods never collide), display name, and classic base lord (`1..20` or name such as `"sir_william"`, `"the_king"`, `"lady_seren"`, `"sir_grey"`, `"edwin"`, `"the_bull"`, `"the_hawk"`, `"olaf"`, `"the_hammer"`, `"the_queen"`, `"the_bishop"`).
- **`portrait` / `voice` / `figure` / `lady` / `temper`** (optional): Custom `.png`/`.tga` portrait (framed automatically in the opponent picker and lobby rows; falls back to the base lord's portrait), voice lord (or `"none"` for silent), 3D lord figure on the field, `"her"`/`"his"` pronouns, and diplomacy temper (`warmth` and `generosity`, `-20..20`).
- **`faction`** (optional): Default custom faction canonical ID assigned automatically when this lord is picked or randomized in the Kingmaker lobby.
- **`castles`** (optional): Up to 16 `.aic` castle plans (from your mod's `castles/` folder or classic install plans, with optional `<castle>.aic.json` custom-building sidecars) tried first before falling back to the lord's `design_set`.
- **`rules`** (optional): Any field of `lords.json`, listed in section 7 (economy counts, `digs_moat`, `pours_pitch`, `design_set`, `siege_base`, `siege_engines`, `monthly_gold`, `custom_roster_id`, `custom_build_priorities`, `custom_recruits`), validated at load time.

### Safe Value Ranges & Typo Checking

Every field is checked at load time; unknown keys (such as `"helth"` instead of `"hit_points"`) and out-of-range numbers are refused with clear `file:line` messages:

| Section | Field | Allowed Range |
| --- | --- | --- |
| `custom_buildings` / `custom_goods` / `custom_units` | `id` | `"modid:item_name"` (lowercase ASCII, digits, `_`, `-`) |
| `custom_buildings` | `rank` | `0..100` |
| `buildings` / `custom_buildings` | `only_one`, `half_cost`, `any_estate` | `true` / `false` |
| `buildings` / `custom_buildings` | `id` / `hit_points` | `1..65535` / `0..100000` (`0` = indestructible) |
| `buildings` / `custom_buildings` | `cost1`, `cost2`, `cost3`, `cost_pitch`, `cost_gold` | `0..100000` |
| `buildings` / `custom_buildings` | `output` | `10..1000` |
| `soldiers` / `custom_units` | `unit_type` | existing (or `256..65534` for custom) |
| `soldiers` / `custom_units` | `hit_points` | `1..100000` |
| `soldiers` / `custom_units` | `damage` | `0..10000` |
| `soldiers` / `custom_units` | `missile_damage` | `0..100000` (units that shoot) |
| `economy` | `tax_gold` / the popularity lists | `-20..20` / whole numbers `-100..100` |
| `economy` | `food_use`, `ale_use`, `candle_use`, `arrivals`, `departures` | `0..1000` |
| `economy` | `people_per_criminal` / `most_criminals` / `crime_months` / `village_gold` | `1..1000` / `0..100` / `1..120` / `0..10000` |
| `soldiers` (a siege engine) | `damage` (the ram), `missile_damage` | `0..100000` |
| `recruits` (a siege engine) | `gold`, `wood`, `stone` / `men` | `0..100000` / `0..50` |
| `soldiers` / `custom_units` | `walk_speed`, `run_speed` | `0.05..100` |
| `soldiers` / `custom_units` | `run_rate_factor` | `0.1..20` |
| `soldiers` / `custom_units` | `missile_share`, `melee_share_a`, `melee_share_b` | `0..10` |
| `soldiers` / `custom_units` | `aim_base` / `aim_per_tile` | `0..1000` / `-100..100` |
| `soldiers` / `custom_units` | `rank` / `strength` / `formation_rank` | `0..100` / `0..10000` / `0..100` |
| `recruits` / `custom_units` | `gold`, `honour` | `0..100000` |
| `recruits` / `custom_units` | `takes_peasant`, `takes_monk` | `true` / `false`, not both `true` |
| `soldiers` / `custom_units` | `armoured`, `melee`, `ranged`, `pickable`, `looks_for_enemies`, `throws_stones`, `pushes_ladders` | `true` / `false` (`ranged` only for units that shoot; the game's own shooters cannot be given `false` on foot) |
| `custom_units` | `mounted` / `horse_model` | `true` / `false` / an `.aml` or custom-skeleton `.glb` file (only with a horse) |
| `soldiers` / `custom_units` | `voice` | classic soldier name, `"none"`, or per-line `.wav`/`.mp3`/`.ogg` map |
| `custom_units` | `strikes_as` | a soldier who strikes as he does: on foot, or from the saddle for a rider |
| `custom_units` | `animations` | `{ "<animation>": "<animation, .gr2, or .glb file>" }` |
| `custom_units` | `icon` | a picture inside your mod |
| `custom_units` › `shooter` | `missile` | `"arrow"`, `"bolt"`, `"axe"`, `"spear"` or a missile's `id` |
| `custom_units` › `shooter` | `muzzle_height` / `reload` | `0..4096` / `0..4000` |
| `custom_units` › `shooter` | `draw_animation`, `loose_animation` | an animation's name the figure has |
| `recruits` / `custom_units` | `goods0`, `goods1` | a good, or `0` for none |
| `market` | `good` or `kind` | a good the market trades |
| `market` / `custom_goods` | `sell`, `buy` (the price of one) | `1..100000` |
| `market` / `custom_goods` | `sell0`, `sell1`, `sell2`, `sell3` (how many one click sells) / `tier0`, `tier1`, `tier2` (the stock from which the second, third and fourth of them count) | `1..10000` / `0..100000` |
| `rosters` | `roster_id` / `building` / `units` count | `0..1000` / one that trains soldiers / `1..64` |
| `jobs` | `priority` / `access_x`, `access_z` | `0..100` / `-16..16` |
| `jobs` | `workers` | `1..8` |
| `effects` | `duration` / `tick_every` / `damage_per_tick`, `heal_per_tick` | `1..100000` / `1..1000` / `0..5000` |
| `effects` | `speed_scale` / `damage_scale`, `armour_scale` / `aura_radius` | `0.1..3.0` / `0.1..5.0` / `0..16384` |
| `abilities` | `gold_cost`, `honour_cost` / `cooldown` / `range` / `radius` | `0..100000` / `1..100000` / `0..65536` / `0..16384` |
| `custom_lords` | `id` / `base` / `voice` / `figure` | `"modid:lord_name"` / classic lord (`1..20` or name) / classic lord or `"none"` / playable classic model or `"none"` |
| `custom_lords` | `temper.warmth`, `temper.generosity` / `castles` count | `-20..20` / `1..16` `.aic` plans |

- **`economy` & removals**: Disable auto-market trading with `"economy": { "auto_market": false }`, or cleanly disable built-in buildings, goods, or units across both human and AI lords with `"remove_buildings"`, `"remove_goods"`, and `"remove_units"` (each a list of names, ids or numbers).

---

## 5. Sandboxed Luau Scripting (`[[scripts]]`)

Add deterministic gameplay logic in sandboxed **Luau** (`[[scripts]]`), running identically across every player in multiplayer and surviving save/reload/rewind bit-for-bit:

```toml
[[scripts]]
file = "scripts/royal_decrees.luau"
```

### Lifecycle & State

- **`function on_step(tick)`**: Runs once per simulation tick in deterministic load order (`tick` is the current simulation tick).
- **`function on_cmd_<action>(estate, v0, v1, v2)`**: Runs when a player triggers a synchronized mod action from a `[[ui_panels]]` control. `<action>` is letters, digits and `_`.
- **Step event callbacks** (optional; called before `on_step()` only when at least one matching event occurred, grouped by unique key with a total `count` so large battles never overflow or flood):
  - **`function on_unit_died(estate, unit_type, count, killer_estate)`**: Fires when units, civilians, or animals die. `killer_estate` is `0` for non-combat deaths (ground fire, starvation, age). Always filter by `unit_type`.
  - **`function on_building_destroyed(estate, building_type, count)`**: Fires when a building falls in combat or fire (never when demolished by its owner).
  - **`function on_ability_used(estate, ability, count)`**: Fires whenever a mod-defined unit ability is cast.
- **ID lookup by name (`get_int("$<kind>:<name>")`)**: Custom goods, units, buildings, and abilities receive dynamic IDs at load time, so resolve them by name rather than hardcoding numbers: `get_int("$good:mymod:silver")`, `get_int("$unit:mymod:legionary")`, `get_int("$building:mymod:mint")`, `get_int("$ability:mymod:battle_cry")`. Built-in names work too (`"$good:Wood"`, `"$unit:Spearman"`, `"$unit:Peasant"`, `"$unit:Wolf"`, `"$building:SawPit"`). Unknown names return `0` and record a diagnostic fault.
- **Variables are forgotten**: a script starts afresh at every step, so its variables (`local` or not) begin again each time. Keep whatever you need later with `set_int`.
- **Estates**: an estate is one lord's land, numbered from `1`. Query `10` tells whether anybody holds it, query `9` which player.
- **What is not there**: `print`, `os`, `io`, `require`, `coroutine`, and in `math` the random numbers, sines, powers and logarithms. Calling one stops that call of the script.
- **Persistent state (`get_int(key)`, `set_int(key, value)`)**: Scoped per mod and saved automatically in saves and replays (max 4,096 keys per mod, 32,768 across all mods; 53-bit whole integers: a fraction is refused, so write `math.floor(5 / 2)`). If a script errors or exceeds its work budget, every write and effect from that call rolls back atomically.

### Read-Only Queries (`host_query(op, a0, a1, a2, a3)`)

| `op` | Meaning | Arguments |
| --- | --- | --- |
| `1` | Current simulation tick | *(none)* |
| `2` | Estate gold (floored integer) | `estate` |
| `3` | Estate honour | `estate` |
| `4` | Estate rank | `estate` |
| `5` | Estate popularity (integer) | `estate` |
| `6` | Estate population (current) | `estate` |
| `7` | Estate goods count (built-in, added, or custom) | `estate`, `goodKind` |
| `8` | Estate building count by building type | `estate`, `buildingType` |
| `9` | Estate owning player number | `estate` |
| `10` | Whether estate is alive (`1`, or `0`, also for a number nobody holds: ask it before the others, which stop the script there) | `estate` |
| `11` | Diplomacy relation between two estates (`0` home, `1` ally, `2` team, `3` enemy, `4` neutral) | `estateA`, `estateB` |
| `12` | Map side length in tiles | *(none)* |
| `13` | Current game mode | *(none)* |
| `14` | Whether auto-market is allowed (`1` or `0`) | *(none)* |
| `15` | Estate maximum population (housing) | `estate` |

### Example: Gold for Every Spearman Struck Down

```lua
function on_unit_died(estate, unit_type, count, killer)
    if killer > 0 and killer ~= estate and unit_type == get_int("$unit:Spearman") then
        set_int("$add_gold:" .. tostring(killer), 5 * count)
    end
end
```

### World Effects (`set_int("$<effect>:...", value)`)

Keys beginning with `$` stage validated world effects (applied atomically when the call succeeds; malformed keys abort and roll back the call and record a diagnostic fault). Writing the same key twice in one call keeps only the last: add your numbers up first, then write once.

- **`$add_gold:<estate>`** (`±100,000` per step) / **`$cap_gold:<estate>`** (`>= 0`)
- **`$add_honour:<estate>`** (`±100,000` per step) / **`$cap_honour:<estate>`** (`>= 0`)
- **`$add_good:<estate>:<goodKind>`** (`±10,000` per step; supports built-in, added, and custom goods; they go into the estate's stores, so without the right store nothing is added) / **`$cap_good:<estate>:<goodKind>`** (`>= 0`)
- **`$set_diplomacy:<estateA>:<estateB>`** (`1` = ally, `2` = shared team, `3` = enemy, `4` = neutral)

---

## 6. Native Mod UI Panels (`[[ui_panels]]`)

Declare custom in-game control panels rendered automatically in SH2 Reforged's native parchment-and-stone interface:

```toml
[[ui_panels]]
file = "ui/decrees.json"
```

```json
{
  "id": "royal_decrees",
  "title": "Royal Decrees",
  "controls": [
    { "type": "label", "text": "Treasury: {gold} gold  |  Levy: {state:levy:{estate}}%" },
    { "type": "separator", "text": "Edicts" },
    { "type": "button", "text": "Grant Royal Aid (+250g)", "action": "grant_aid", "arg0": 250 },
    { "type": "toggle", "text": "War Tax", "state_key": "war_tax:{estate}", "action": "toggle_tax" },
    { "type": "slider", "text": "Levy Rate", "state_key": "levy:{estate}", "action": "set_levy", "min": 0, "max": 50, "step": 5 }
  ]
}
```

- **Where it is**: a player opens your panel from the red cloth beside **Menu** at the top of the screen.
- **Supported controls**: `label`, `separator`, `button`, `toggle`, `slider`. A `label` or `button` may have an `icon`: `gold`, `honour`, `men`, or `good:<name or id>`.
- **Placeholders**: `{gold}`, `{honour}`, `{population}`, `{estate}`, `{value}` (for labels with `state_key`), `{state:<key>}` (with `{estate}` expanded inside `state_key` and `{state:...}` for per-player multiplayer panels).
- **Multiplayer safety**: Clicking any control sends a synchronized mod action to `on_cmd_<action>(estate, v0, v1, v2)` in your mod's script (`toggle` sends `v0 = 1` when switched on and `0` when off; `slider` sends the chosen integer in `v0`).
- **Translations**: Panel `title` and control `text` strings are looked up automatically in the active language pack's `"ours"` table (Section 8), so language packs can translate any mod's custom panels without editing the mod.

---

## 7. Selectable AI Castle & Lord Packs (`[[aic_packs]]`)

Package custom `.aic` castle layouts and an optional partial-patch `lords.json` so players can pick them from **Kingmaker → Advanced Options → AI Castles**:

```toml
[[aic_packs]]
id = "tough-castles"
name = "Tough Castles"
castles_dir = "castles"
lords = "lords.json"
```

- `castles_dir`: Folder containing standard binary `.aic` files (kept as `.aic`; `mod.toml` is only the manifest). Name each `.aic` file to match the vanilla castle plan in `Stronghold 2\castles\` that it replaces; omitted castles fall back to the classic Steam 1.5 plans. Do not overwrite `.aic` files inside your Steam `Stronghold 2\castles\` folder (SH2 Reforged ignores modified Steam castle files to protect vanilla play and multiplayer sync). Beside a castle, an optional `<castle>.aic.json` places custom buildings in its plan; the lord builds them once his castle stands:

```text
hawk01.aic.json
{ "custom_buildings": [ { "id": "mymod:royal_sawpit", "x": 60, "z": 44, "rot": 1 } ] }
```

  `x` and `z` (`0..99`) are the building's corner in the plan, counted as the `.aic` file counts its own buildings; `rot` (`0..3`) is its quarter turns. It must fit as the castle's own buildings must: a castle that does not fit the ground is not chosen. A custom keep or wall cannot be placed.
- `lords` (optional): Partial JSON patch overriding selected AI lord personality fields by lord number (`0..20`) or name, plus optional `custom_roster_id`, `custom_build_priorities`, and `custom_recruits` so AI lords build and recruit custom mod content. At most 32 `custom_recruits` a lord. This gives the Hawk five saw pits:

```text
lords.json
{ "lords": { "the_hawk": { "saw_pits": 5 } } }
```

Every field a lord has. Whole numbers: `target_rank`, `stockpiles`, `carter_posts`, `inn`, `breweries`, `saw_pits`, `stone_quarries`, `iron_mines`, `pitch_rigs`, `apple_farms`, `dairy_farms`, `wheat_farms`, `hovels`, `bakeries`, `hop_farms`, `mills`, `hunters_posts`, `blacksmith_workshops`, `fletcher_workshops`, `poleturner_workshops`, `tanner_workshops`, `armourer_workshops`, `gong_pits`, `falconers_posts`, `apothecaries`, `watch_posts`, `torturers_guilds`, `vineyards`, `vintner_workshops`, `bee_hives`, `chandler_workshops`, `sheep_farms`, `weaver_workshops`, `fish_ponds`, `pig_farms`, `gardeners_huts`, `statues`, `design_set`, `build_pace`, `stables`, `bodyguard_size`, `bodyguard_type`, `harass_base`, `harass_range`, `siege_base`, `siege_range`, `siege_laddermen`, `target_rule`, `honour_first_share`, `honour_second_share`, `monthly_gold`. Yes or no (`true`, `false`): `church`, `makes_swords`, `makes_maces`, `makes_bows`, `makes_crossbows`, `makes_pikes`, `makes_spears`, `monastery`, `musicians_guild`, `jousting`, `fairground`, `digs_moat`, `pours_pitch`. Lists of whole numbers: `defensive_limits`, `stage_periods`, `siege_engines`. Beside them the three `custom_` fields above. Any other name is refused.
- A building, unit or roster named here that no mod has is an error in **Validate Mods**; the game leaves it out.

---

## 8. Drop-In Language Packs (`[[languages]]`)

Language packs overlay translated strings onto the player's installed language table (untranslated keys fall back cleanly) and stay strictly **Looks and sound** (`ClientOnly`):

```toml
[[languages]]
code = "fa"
name = "فارسی (Persian)"
file = "lang/fa.json"
rtl = true
font = "fonts/Vazirmatn-Regular.ttf"
```

- `file`: UTF-8 `.json` or an `.xml` table. A `.json` pack holds two lists:

```json
{
  "strings": { "MAINMENU_SETTINGS": "Einstellungen" },
  "ours": {
    "Peace Time": "Friedenszeit",
    "{0} asks you for {1}. Give it?": "{0} bittet dich um {1}. Geben?"
  }
}
```

  - `strings`: Stronghold 2's own texts by their keys (the keys are in your game's `i18n` folder). A pack with only these may leave the list's name out and be a plain `{ "KEY": "Text" }` map.
  - `ours`: the lines SH2 Reforged adds, each by its English exactly as the game writes it (custom mod building, unit, siege engine, good, and `[[ui_panels]]` titles and control texts are also translated here by their English string, everywhere they appear including buttons and tooltips with costs). `language-template/our-words.json` in the game's own folder lists all built-in lines: copy it and fill in what you like. A line you leave empty stays English.
  - `{0}`, `{1}` stand for a name or a number. Keep them, in whatever order your language needs.
  - The game's name, credits, and unofficial-project notice stay as they are: lines mentioning "SH2 Reforged", credits, or attribution cannot be altered by a language pack and remain unchanged.
- `rtl`: Set `true` for right-to-left scripts (Persian, Arabic, Hebrew); enables native HarfBuzz/ICU shaping and automatic per-label direction so untranslated English fallbacks and numbers stay left-to-right.
- `font` (optional): `.ttf`, `.otf`, or `.ttc` bundled inside the mod folder.

Players select installed and mod language packs under **Options**, then **Settings**, then **Game** (the mouse tab), then **Language**.

---

## 9. Asset Overrides & Safety Rules

Give a replacement the same folders, name and ending as the file in your Stronghold 2 folder: `meshes/units/models/archer.dds` in your mod stands for the game's own `meshes\units\models\archer.dds` (or declare `[[replaces]]` / `[[adds]]` with a `source` credit):

- **Images** (max 64 MB): `.dds`, `.tga`, `.png`, `.jpg`, `.jpeg`, `.bmp`. Icons and portraits you add may be any of these. The skin of one of the game's models must stay `.dds` (DXT1, DXT3, DXT5 or uncompressed; not BC7): a `.png` beside it is not used.
- **Audio** (max 128 MB): `.wav`, `.mp3`, and **`.ogg`** (Ogg Vorbis) for the sounds you add and name yourself, such as a `voice`. In place of one of the game's own sounds or pieces of music, keep its ending (mostly `.mp3`): an `.ogg` there is not used.
- **Fonts** (max 32 MB): `.ttf`, `.otf`, `.ttc`
- **Video** (max 512 MB): `.bik`
- **Models** (max 64 MB): `.gr2` or modern **glTF 2.0 binary `.glb`** (standard Blender/Maya export: meshes, UVs, normals, embedded PNG/JPEG textures, PBR materials, node hierarchy, skins, and skeletal animations; no external URIs or Draco/meshopt compression). Custom building `.glb` models are visual-only (building footprint and arrow collision stay on the base `.bdg`) and automatically receive generated build-menu portraits if no custom `icon` is provided. Skeletal animation `.glb` files (mesh optional, placed under `meshes/units/animations/` and referenced in `custom_units.animations`) drive both the character's bones and clip duration in the simulation, and are classified as **Gameplay** (`Synced`).
- **Building, unit, and animation definitions**: `.bdg`, `.bld`, `.uni`, `.aml`, the animation list `meshes\units\AnimList.anl`, and `.gr2` models. The drawing and the rules read the same file, for your own units and buildings as for the game's: another `.bdg` is another ground to stand on, and another animation in the list is another time until a blow lands. One thing stays: where you put another `.gr2` in place of one of the game's animations, it is drawn, but the rules go on by the length of the game's own (give your own unit the file in its `animations`, or give it a name of its own and list that, to change both). The list stands for the whole of the game's; **Validate** names the actions yours leaves out. Any mod bundling `.bdg`, `.bld`, `.uni`, `.aml`, `.anl`, or `.gr2` files is classified as **Gameplay** (`Synced`) and validated on load.
- **Talking heads**: `.gdp`, `.mma`, `.mms` in `meshes\heads\`.
- **Security**: Native code, scripts, and executables (`.dll`, `.exe`, `.bat`, `.ps1`, `.js`, etc.) are strictly blocked anywhere inside a mod folder. All asset headers and decoders are bounds-checked against malformed files.
- **Original work only**: Distribute only your own assets or assets under a compatible open licence; never redistribute copyrighted game files.

---

## 10. Content Packs: Custom Maps & Biomes

Mods can bundle custom maps and atmosphere biomes directly in `mod.toml` (maps declared with `[[maps]]`, plus biomes, stay **Looks and sound**; undeclared map files such as `maps/*.s2m` make a mod **Gameplay**). Campaigns and trails are not supported by mods.

```toml
[[maps]]
file = "maps/oasis_crossing.sh2rmap"
name = "Oasis Crossing"
mode = "kingmaker"          # freebuild | kingmaker | siege | scenario (custom maps: under war or peace, by the map's own kind)
biome = "sahara"            # optional: a biome of this mod, or "othermod:id" for another mod's

[[biomes]]
id = "sahara"
name = "Sahara Sun"
sun_colour = "#FFE0A8"
sun_intensity = 1.15
sun_pitch = 48
sun_yaw = 135
ambient_colour = "#C8B088"
fog_colour = "#E6CFA8"
fog_density = 0.0012
sky_tint = "#F5D9A6"
water_shallow = "#3A9488"
water_deep = "#1B5E68"
ground_tint = "#E8C894"
default = false
```

- **What a map needs:** a map made in the Map Editor asks a player for a mod only when something of that mod is on it: a building, a deposit, a good, a people named for a castle. Other mods that were on while you drew it, one that only changes numbers among them, are not asked for; the map is then played by the rules of whoever plays it.
- **Biomes:** Override sun angle/colour/intensity, ambient light, fog, sky tint, water shallow/deep tints, and ground tint per map or as a mod-wide `default = true`. Returns cleanly to classic lighting when leaving a match.

---

## 11. Multiplayer Mod Sync, Opt-In Sharing & Mod Presets

Every mod is classified automatically when loaded:

- **Looks and sound**: Art, textures, `.glb` models, audio, language packs, and `[[maps]]` and `[[biomes]]` packs. Players keep their own visual mods in any multiplayer lobby without syncing.
- **Gameplay**: Mods that change simulation rules, definitions (including `.gr2` and `.bld`), scripts, `[[options]]`, undeclared map files, or AI castle packs. Everyone in a lobby must run the host's matching synced mod set and load order.

### How Lobby Mod Sync Works
1. **Already installed locally**: If a joiner already has the host's synced mods installed (even disabled or in a different load order), SH2 Reforged activates the host's ordered synced mod set **strictly in memory for that session**, keeping the joiner's own visual-only mods active and **never modifying `Mods/mods.txt`**. When the player leaves the lobby or finishes the match, their own mod setup is restored automatically.
2. **Opt-in peer-to-peer transfer (`share = true`)**: A mod author may optionally allow hosts to share their pack directly in multiplayer lobbies by setting `share = true` in `mod.toml` (default is `false`):

```toml
schema = 1
id = "example-mp-mod"
name = "Example Multiplayer Mod"
version = "1.0.0"
author = "Author Name"
licence = "CC0-1.0"
share = true
url = "https://example.invalid/mods/example-mp-mod"
```

- When `share = false` (the default), the host **never** transmits a single byte of the mod. Joiners who lack it see the mod's name, author, and `url` so they can install it manually.
- When `share = true`, joiners see an explicit consent prompt showing every mod's name, author, download size, and whether it contains scripts (which cannot touch your files or the internet). Nothing downloads until the joiner clicks **Download**.
- Transferred packs are strictly verified before extraction: 64 MB packed / 128 MB unpacked / 2,048 files per mod (128 MB packed / 256 MB unpacked per session), matching pack checksum verification, advertised name/author/version/script checks, path-traversal and symlink rejection, and full asset safety checks. Verified downloads are stored in isolated `Mods/Synced/<modId>_<sha256>/`, never overwrite the player's own `Mods/` folders or `Mods/mods.txt`, can still load saved matches and replays later, and can be cleared anytime from **Options → Mods**.

### Mod Presets & Conflict Inspector (`Options -> Mods`)
- **Named Presets**: Save your active mod selection under a name (saved in `ModPresets/`, one file per preset) and switch between saved mod setups with one click.
- **Conflicts Drawer**: Click **Conflicts** to see everything two mods set differently, which mod wins (the later in the load order) and which are overridden: a number of the rules, by the thing it belongs to (`Archer (hit points)`), a file, or an option. It is only told, never refused. Two mods that change different numbers of the same unit both work, so they are no conflict, nor are two that set the same number alike.
- **Copy Mod List** (under **Mod Makers...**): Copies a clean numbered summary of your enabled mods, sync status, and URLs to your clipboard for sharing with friends.

---

## 12. Troubleshooting & Safe Mode

- **A mod with a fault**: SH2 Reforged reads every mod's rules and checks the spelling of its scripts when it reads the mods. A mod it cannot use is left out whole, together with the mods that `requires` it, and the others work as if it were switched off. The Mods screen shows the reason with the file and line, and Play says it before a game is set up. Of two mods that only fail together, the later in the load order is left out. A save, replay or map that needs a mod which now fails says so instead of opening without it.
- **After changing a file**: Click **Reload** on **Options → Mods**. Rules and scripts are read when the mods are read, not when a game starts. After changing a picture, model or sound, restart the game.
- **A script that does nothing**: **Validate Mods** finds only what the language itself refuses, not a function with a wrong name or a fault while playing. Those are written to `%USERPROFILE%\AppData\LocalLow\SH2 Reforged\SH2 Reforged\Player.log`: look for `script fault`.
- **Validate Mods**: Click **Mod Makers...** on **Options → Mods**, then **Validate Mods**, to check every installed mod and write a full report to `%LOCALAPPDATA%\SH2 Reforged\mod-errors.txt`.
- **Disable All**: Click **Disable All** on **Options → Mods** to return immediately to vanilla (`mods.txt`).
- **Safe Mode**: Launch with `--no-mods` to bypass all mods for one session. If a broken mod ever causes a crash during startup before reaching the first screen, SH2 Reforged automatically enters Safe Mode on the next launch and skips mods for that launch so you can open **Options → Mods** to validate, fix, or disable them.
