# SH2 Reforged — Modding Guide

SH2 Reforged supports drop-in mods with no file patching or installer edits. Every mod lives in its own folder under your user folder:

```text
%LOCALAPPDATA%\SH2 Reforged\Mods\<mod-id>\
  mod.toml
```

Open **Options → Mods** in-game to browse installed mods, switch individual mods on or off, inspect conflicts, validate files, or export base reference tables and a runnable starter mod.

---

## 1. Quick Start (2 Minutes)

1. Open **Options → Mods** and click **Export Reference**.
   This writes base reference JSON files (`buildings.json`, `soldiers.json`, `recruits.json`, `market.json`) and a complete runnable **`starter-example/`** folder into `%LOCALAPPDATA%\SH2 Reforged\mod-reference\`.
2. Click **Open Folder** to open your `Mods\` folder, copy `starter-example\` into it, and click **Reload**.
3. Click **Validate** to run all schema, asset, and value-range checks and write `mod-errors.txt` in your user folder.

> **Important — write partial patches only:** Never copy whole base reference files into your mod. Include **only** the specific entries and fields you intend to change. Untouched fields inherit later balance and bug fixes from SH2 Reforged without breaking your mod.

---

## 2. Manifest (`mod.toml`)

Every mod folder must contain a `mod.toml` file whose `id` matches the folder name (lowercase ASCII letters, digits, `-`, and `_`).

```toml
schema = 1
id = "my-balance-mod"
name = "My Balance Mod"
author = "Your Name"
version = "1.0"
licence = "CC0-1.0"
about = "Short description shown on the Mods screen."

# Optional compatibility & ordering fields
min_game_version = "1.2.0"
tested_up_to = "1.2.0"
requires = ["shared-lib"]
load_after = ["other-mod"]
incompatible = ["conflicting-mod"]
```

- **`schema = 1`**: Required manifest format version.
- **`requires`**: Mods that must be enabled for this mod to load; this mod loads after them.
- **`load_after`**: Optional ordering hint when another mod is installed (ignored if absent).
- **`incompatible`**: Mods that cannot be active at the same time.
- **`min_game_version`**: Minimum SH2 Reforged version required (older builds refuse cleanly).
- **`tested_up_to`**: Soft informational badge (newer builds warn without refusing).

---

## 3. Looks and Sound vs Gameplay Mods

SH2 Reforged classifies every mod automatically from its contents — never from a self-declared flag:

- **Looks and sound** (`ClientOnly`): Presentation-only mods — textures, `.glb` models, audio, `[[languages]]` packs, and maps declared with `[[maps]]`. Players keep their own looks-and-sound mods in any multiplayer lobby without syncing or mismatching.
- **Gameplay** (`Synced`): Any mod that changes simulation rules (`[[rules]]`, `[[scripts]]`, `[[aic_packs]]`, `[[options]]`, or gameplay data files such as undeclared map or castle files (`maps/*.s2m`, `.s2c`, `.sh2map`, `.sh2rmap`), building and unit definitions (`.bdg`, `.bld`, `.uni`, `.aml`), `.gr2` models (whose clip lengths affect simulation timing), `.aic`, `.dat`, `.luau`, `.lua`, or `.json`).
  - Multiplayer lobbies require every player to run the same gameplay mods and checksum; mismatching joiners get a plain-English list naming the differing mods.
  - Single-player saves and replays pin the active gameplay mods (by ID and SHA-256 hash) and refuse to load cleanly in both directions — if a required mod is missing or modified, or if an extra gameplay mod is active that the save or replay did not use.

---

## 4. Partial-Patch Rules Data Packs (`[[rules]]`)

Declare one or more JSON rules packs in `mod.toml`:

```toml
[[rules]]
file = "rules/balance.json"
```

A rules pack JSON may include any combination of `economy`, `remove_buildings`, `remove_goods`, `remove_units`, `custom_goods`, `custom_buildings`, `buildings`, `market`, `soldiers`, `recruits`, `custom_units`, and `rosters`:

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
  ],
  "rosters": [
    { "roster_id": 0, "building": 24, "units": ["Archer", "mymod:royal_longbowman"] }
  ]
}
```

- **`custom_buildings`**: Inherits job loop, fire, damage, pathing, ground and looks from a built-in `base` archetype (such as `"SawPit"`, `"Granary"`, `"Hovel"`, `"StoneBarracks"`, or `"Market"`; or `base_class_id`), and overrides only the fields you change.
  - `model` (optional): a `.gr2` model, a `.glb` model, or a `.bdg` building definition. A `.gr2` or `.glb` is drawn in place of the base's closed model; the ground it takes, its walls, its inside and its moving parts stay the base's, and the land under it is drawn (a pit's hollow is not dug). A `.bdg` gives all of these itself, the ground (its width and depth) included: there is no `width` or `depth` field.
  - `icon` (optional): the picture on its build button, `.png`, `.jpg`, `.tga`, `.dds` or `.bmp`, square. Without one the button shows the building.
  - `build_tab` (optional): `industry`, `food`, `justice`, `castle`, `military` or `town`; without one it stands in its base's tab.
  - `cost1` is wood, `cost2` stone, `cost3` iron, `cost_pitch` pitch, `cost_gold` gold.
- **`custom_goods`**: Allocates a new resource kind with `storage` (`"stockpile"`, `"granary"`, `"armoury"`, or `"kitchen"`) and optional market buy/sell prices (`sell`, `buy`, `sell0..3`, `tier0..2`). `icon` is its picture in the panels (the same file kinds); without one a good of the same store lends its own. A game holds at most 128 custom goods from all its mods together.
- **`custom_units`**: Inherits from any built-in soldier archetype (`base` name or `base_unit_type`), accepts `"id": "modid:item_name"` (preferred) or explicit `unit_type` (`256..65534`), and can reference custom buildings (`building_id`) and custom goods (`goods0_id`, `goods1_id`).
  - `missile_damage` is what his arrow, bolt, axe or stone does (an archer's 750, a crossbowman's 3000), only for a unit that shoots or throws. `damage` is his blow hand to hand. A stronger shot raises the `strength` the computer lords reckon him by, unless you give `strength` yourself.
  - `goods0` and `goods1` (by number) or `goods0_id` and `goods1_id` (a custom good's id) are the goods he is paid with, each from its own store; `0` is none.
  - One free peasant becomes him. `"takes_peasant": false` recruits him without one; `"takes_monk": true` makes him of a monk from the monastery.
  - `building` / `building_id` (and `second_building` / `second_building_id`) must train soldiers: the barracks, the mercenary post, the engineers' guild, the siege camp, the monastery, or a custom building made from one.
  - `model` (optional): a `.uni` unit definition, which names his figure, attachments and animations.
  - `shooter` (optional) gives a soldier who only fights something to shoot with, and `"mounted": true` (optional) puts him on a horse: see **Shooters and Riders** below.
- **Where the files lie**: a name without a folder is looked for in your mod's `meshes/buildings/` (a building's `model`) or `meshes/units/` (a unit's). Give pictures with their folder (`"icon": "pictures/silk.png"`), any folder of your mod but not its top level. A `.gr2` must lie in `meshes/buildings/`, with its textures beside it. A file you name that is not there is told by name by **Validate**, and the base's is used.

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
- **`jobs`**: Ordered loop of `gather`, `fetch` (from the good's store or an optional `from` building), `work` (`ticks`, `anim`, `place`: `"inside"` / `"door"` / `"yard"`), `make`, and `deliver` (to the good's store or an optional `to` building). Optional `priority` (`0..100`) sets hiring order inside the estate's worker round; omitting `priority` hires in the base building's natural turn.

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
  - Without a `shooter`, and with a base that does not shoot, he fights hand to hand as the light cavalryman does. With one, or with a base that shoots, he shoots as he rides, as the horse archer does, and never fights hand to hand (so `damage`, `melee` and `looks_for_enemies` are refused).
  - `horse_model` (optional): the horse's `.aml` definition, yours in `meshes/units/animals/` or one of the game's (`horse_knight.aml`). It must have the animations `WALK`, `RUN`, `IDLE LOOK`, `IDLE HOOVES` and `DIE HIT`.
  - A `model` for a rider must sit on a horse: the game's are `light_cavalry.uni` and `horse_archer.uni`.
  - The `Knight` has a horse from the stables already; `Ladderman`, `Engineer`, `Assassin`, `Thief` and `BoatWarrior` do what they do on foot. These cannot be mounted, nor can siege engines.
- The `strength` the computer lords reckon him by is his base's, or that of the game's man who shoots or rides as he does, whichever is more, unless you give it.
- A figure or horse that lacks an animation it needs is an error in **Validate**, with the line of the unit. In a game he then looks like the game's own man.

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
  - `model`: a `.gr2` in `meshes/units/models/`, yours or one of the game's; the arrow without one. `trail`: `"none"`, `"arrow"` or `"fire"`.
  - `on_hit_effect`: optional id of an entry in `"effects"` applied to every struck unit (direct hits and splash hits alike).
- **`damage_matrix`:** Maps `"<weapon_class>": { "<armour_class>": <multiplier 0..10> }`. Applies after the unit's normal melee/missile armour share; pairs with no entry, and units without a tag, use `1.0`.
- **Unit fields:** `weapon_class`, `armour_class`, `missile`, `aura`, `ability`, and `on_hit_effect` work on both `"soldiers"` overrides and `"custom_units"`.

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
  - `target`: `"self"`, `"allies"`, `"enemies"`, or `"point"`; `range` (`0..65536` world units; `0` = close range, `max(radius, 2048)` / 2 tiles) and `radius` (`0..16384` AoE radius; `0` = single target).
  - `effect` and/or `missile`: at least one payload is required. `animation` (optional): animation name played on cast (validated against the unit's figure). `icon` (optional): a PNG or JPG path inside the mod folder framed onto the troop panel order button (if missing or unreadable, the crown shows).
  - `ai_use`: `"never"` (default), `"enemies_in_range"`, or `"allies_hurt"` (computer lords automatically trigger the ability when off cooldown and affordable; `ai_use` decides when to cast, while `target` decides whom it targets).
- **Unit fields:** assign `"aura"`, `"ability"`, and melee `"on_hit_effect"` on `"soldiers"` overrides or `"custom_units"`.

### Asymmetric Factions (`factions`)

Define playable factions in `rules.json` so players and AI lords in Kingmaker (and custom maps via default castle factions) can play with distinct building sets, training rosters, starting kits, and rank ladders:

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

- **`buildings`**: Use `allowed` (explicit allow-list of classic building names or custom IDs — wall and castle defence tools stay open unless explicitly listed in `remove`) OR `add` / `remove` deltas from the classic build menu. Build-menu tools can also be named directly in `remove` (such as `"WoodenWall"`, `"SingleWall"`, `"DoubleWall"`, `"TripleWall"`, `"Moat"`, `"Brazier"`, `"PitchDitch"`, `"StoneTipper"`, `"RockThrower"`, `"RollingLogs"`, `"RoundTowerHoarded"`, `"SquareTowerHoarded"`, `"TowerMangonel"`, `"TowerBallista"`).
- **`rosters`**: Per-building recruit lists (`{ "<building name or id>": ["unit", ...] }`) overriding which units this faction trains there.
- **`start_kit`** (optional): Starting `gold`, `honour`, `goods`, and `troops` granted when the seat spawns (replaces the classic starting army chip in Kingmaker). `goods` replaces all classic starting goods (including food), so include at least one food item or your peasants will starve before the first harvest.
- **`start_rank_name`** & **`ranks`** (optional): Custom rank 0 title and a 9-step ladder (`name`, `cost` in honour, optional `unlock_buildings` and `unlock_units`).
- **`ai_stand_ins`** (optional): Maps classic buildings or units removed from the faction to a faction replacement (or `"none"`). Any faction missing required stand-ins for an AI lord is automatically marked **Human-only** in the lobby (and uses a defensive caretaker if the human disconnects in multiplayer).
- **`presentation`** (optional): `emblem` picture path shown beside the faction name in the lobby.

### Safe Value Ranges & Typo Checking

Every field is checked at load time; unknown keys (such as `"helth"` instead of `"hit_points"`) and out-of-range numbers are refused with clear `file:line` messages:

| Section | Field | Allowed Range |
| --- | --- | --- |
| `custom_buildings` / `custom_goods` / `custom_units` | `id` | `"modid:item_name"` (lowercase ASCII, digits, `_`, `-`) |
| `custom_buildings` | `rank` | `0..100` |
| `buildings` / `custom_buildings` | `only_one`, `half_cost`, `any_estate` | `true` / `false` |
| `buildings` / `custom_buildings` | `id` / `hit_points` | `1..65535` / `0..100000` (`0` = indestructible) |
| `buildings` / `custom_buildings` | `cost1`, `cost2`, `cost3`, `cost_pitch`, `cost_gold` | `0..100000` |
| `soldiers` / `custom_units` | `unit_type` | existing (or `256..65534` for custom) |
| `soldiers` / `custom_units` | `hit_points` | `1..100000` |
| `soldiers` / `custom_units` | `damage` | `0..10000` |
| `soldiers` / `custom_units` | `missile_damage` | `0..100000` (units that shoot) |
| `soldiers` / `custom_units` | `walk_speed`, `run_speed` | `0.05..100` |
| `soldiers` / `custom_units` | `run_rate_factor` | `0.1..20` |
| `soldiers` / `custom_units` | `missile_share`, `melee_share_a`, `melee_share_b` | `0..10` |
| `soldiers` / `custom_units` | `aim_base` / `aim_per_tile` | `0..1000` / `-100..100` |
| `soldiers` / `custom_units` | `rank` / `strength` / `formation_rank` | `0..100` / `0..10000` / `0..100` |
| `recruits` / `custom_units` | `gold`, `honour` | `0..100000` |
| `soldiers` / `custom_units` | `armoured`, `melee`, `ranged`, `pickable`, `looks_for_enemies`, `throws_stones`, `pushes_ladders` | `true` / `false` (`ranged` only for units that shoot; the game's own shooters cannot be given `false` on foot) |
| `custom_units` | `takes_peasant`, `takes_monk` | `true` / `false`, not both `true` |
| `custom_units` | `mounted` / `horse_model` | `true` / `false` / an `.aml` file (only with a horse) |
| `custom_units` › `shooter` | `missile` | `"arrow"`, `"bolt"`, `"axe"`, `"spear"` or a missile's `id` |
| `custom_units` › `shooter` | `muzzle_height` / `reload` | `0..4096` / `0..4000` |
| `custom_units` › `shooter` | `draw_animation`, `loose_animation` | an animation's name the figure has |
| `recruits` / `custom_units` | `goods0`, `goods1` | a good's number, or `0` for none |
| `market` | `kind` | `1..64` |
| `market` | `sell0..sell3` / `tier0..tier2` / `sell`, `buy` | `1..10000` / `0..100000` / `1..100000` |
| `rosters` | `roster_id` / `building` / `units` count | `0..1000` / `1..65535` / `1..64` |
| `effects` | `duration` / `tick_every` / `damage_per_tick`, `heal_per_tick` | `1..100000` / `1..1000` / `0..5000` |
| `effects` | `speed_scale` / `damage_scale`, `armour_scale` / `aura_radius` | `0.1..3.0` / `0.1..5.0` / `0..16384` |
| `abilities` | `gold_cost`, `honour_cost` / `cooldown` / `range` / `radius` | `0..100000` / `1..100000` / `0..65536` / `0..16384` |

- **`economy` & removals**: Disable auto-market trading with `"economy": { "auto_market": false }`, or cleanly disable built-in buildings, goods, or units across both human and AI lords with `"remove_buildings"`, `"remove_goods"`, and `"remove_units"` (accepting valid names or numeric IDs).

---

## 5. Sandboxed Luau Scripting (`[[scripts]]`)

Add deterministic gameplay logic in sandboxed **Luau** (`[[scripts]]`), running identically across every player in multiplayer and surviving save/reload/rewind bit-for-bit:

```toml
[[scripts]]
file = "scripts/royal_decrees.luau"
```

### Lifecycle & State

- **`function on_step()`**: Runs once per simulation tick in deterministic load order.
- **`function on_cmd_<action>(estate, v0, v1, v2)`**: Runs when a player triggers a synchronized mod action from a `[[ui_panels]]` control. `<action>` is letters, digits and `_`.
- **Step event callbacks** (optional; called before `on_step()` only when at least one matching event occurred, grouped by unique key with a total `count` so large battles never overflow or flood):
  - **`function on_unit_died(estate, unit_type, count, killer_estate)`**: Fires when units, civilians, or animals die. `killer_estate` is `0` for non-combat deaths (ground fire, starvation, age). Always filter by `unit_type`.
  - **`function on_building_destroyed(estate, building_type, count)`**: Fires when a building falls in combat or fire (never when demolished by its owner).
  - **`function on_ability_used(estate, ability, count)`**: Fires whenever a mod-defined unit ability is cast.
- **ID lookup by name (`get_int("$<kind>:<name>")`)**: Custom goods, units, buildings, and abilities receive dynamic IDs at load time, so resolve them by name rather than hardcoding numbers: `get_int("$good:mymod:silver")`, `get_int("$unit:mymod:legionary")`, `get_int("$building:mymod:mint")`, `get_int("$ability:mymod:battle_cry")`. Built-in names work too (`"$good:Wood"`, `"$unit:Spearman"`, `"$unit:Peasant"`, `"$unit:Wolf"`, `"$building:SawPit"`). Unknown names return `0` and record a diagnostic fault.
- **Persistent state (`get_int(key)`, `set_int(key, value)`)**: Scoped per mod and saved automatically in saves and replays (max 512 keys per mod, 8,192 across all mods; 53-bit whole integers). If a script errors or exceeds its work budget, every write and effect from that call rolls back atomically.

### Read-Only Queries (`host_query(op, a0, a1, a2, a3)`)

| `op` | Meaning | Arguments |
| --- | --- | --- |
| `1` | Current simulation tick | — |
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
| `12` | Map side length in tiles | — |
| `13` | Current game mode | — |
| `14` | Whether auto-market is allowed (`1` or `0`) | — |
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

Keys beginning with `$` stage validated world effects (applied atomically when the call succeeds; malformed keys abort and roll back the call and record a diagnostic fault):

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

- **Supported controls**: `label`, `separator`, `button`, `toggle`, `slider`.
- **Placeholders**: `{gold}`, `{honour}`, `{estate}`, `{state:<key>}` (with `{estate}` expanded inside `state_key` and `{state:...}` for per-player multiplayer panels).
- **Multiplayer safety**: Clicking any control sends a synchronized mod action to `on_cmd_<action>(estate, v0, v1, v2)` in your mod's script.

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

- `castles_dir`: Folder containing `.aic` files. Beside a castle, an optional `<castle>.aic.json` places custom buildings in its plan; the lord builds them once his castle stands:

```text
hawk01.aic.json
{ "custom_buildings": [ { "id": "mymod:royal_sawpit", "x": 60, "z": 44, "rot": 1 } ] }
```

  `x` and `z` (`0..99`) are the building's corner in the plan, counted as the `.aic` file counts its own buildings; `rot` (`0..3`) is its quarter turns. It must fit as the castle's own buildings must: a castle that does not fit the ground is not chosen. A custom keep or wall cannot be placed.
- `lords` (optional): Partial JSON patch overriding selected AI lord personality fields by lord number (`0..20`) or name, plus optional `custom_roster_id`, `custom_build_priorities`, and `custom_recruits` so AI lords build and recruit custom mod content. At most 32 `custom_recruits` a lord.
- A building, unit or roster named here that no mod has is an error in **Validate**; the game leaves it out.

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

- `file`: UTF-8 `.json` key-value map (`{ "KEY": "Translated text" }`) or `.xml` table.
- `rtl`: Set `true` for right-to-left scripts (Persian, Arabic, Hebrew); enables native HarfBuzz/ICU shaping and automatic per-label direction so untranslated English fallbacks and numbers stay left-to-right.
- `font` (optional): `.ttf`, `.otf`, or `.ttc` bundled inside the mod folder.

Players select installed and mod language packs under **Options**, then **Settings**, then **Game**, then **Language**.

---

## 9. Asset Overrides & Safety Rules

Place replacement files inside your mod mirroring the relative path (or declare `[[replaces]]` / `[[adds]]` with a `source` credit):

- **Images** (max 64 MB): `.dds`, `.tga`, `.png`, `.jpg`, `.jpeg`, `.bmp`
- **Audio** (max 128 MB): `.wav`, `.mp3`, and **`.ogg`** (Ogg Vorbis) for custom sound effects, voices, and music.
- **Fonts** (max 32 MB): `.ttf`, `.otf`, `.ttc`
- **Video** (max 512 MB): `.bik`
- **Models** (max 64 MB): `.gr2` or modern **glTF 2.0 binary `.glb`** (standard Blender/Maya export: meshes, UVs, normals, embedded PNG/JPEG textures, PBR materials, node hierarchy, and skins; no external URIs or Draco/meshopt compression). Custom building `.glb` models are visual-only (building footprint and arrow collision stay on the base `.bdg`) and automatically receive generated build-menu portraits if no custom `icon` is provided.
- **Building, unit, and animation definitions**: `.bdg`, `.bld`, `.uni`, `.aml`, and `.gr2` models, yours or in place of the game's own. Because they affect simulation rules (building footprints, animation clip lengths), they classify the mod as **Gameplay** (`Synced`), and each is validated on load.
- **Security**: Native code, scripts, and executables (`.dll`, `.exe`, `.bat`, `.ps1`, `.js`, etc.) are strictly blocked anywhere inside a mod folder. All asset headers and decoders are bounds-checked against malformed files.
- **Original work only**: Distribute only your own assets or assets under a compatible open licence; never redistribute copyrighted game files.

---

## 10. Content Packs: Custom Maps, Campaigns, Trails & Biomes

Mods can bundle custom maps, full story campaigns, skirmish/siege trails, and atmosphere biomes directly in `mod.toml` (maps declared with `[[maps]]`, plus campaigns, trails, and biomes, stay **Looks and sound**; undeclared map files such as `maps/*.s2m` make a mod **Gameplay**):

```toml
[[maps]]
file = "maps/oasis_crossing.sh2rmap"
name = "Oasis Crossing"
mode = "kingmaker"          # freebuild | kingmaker | siege | scenario
biome = "desert:sahara"     # optional biome id

[[campaigns]]
id = "sultan_campaign"
name = "Rise of the Sultan"
description = "Three linked desert sieges across the eastern frontier."
file = "campaigns/sultan.json"
banner = "ui/sultan_banner.png"

[[trails]]
id = "sand_trail"
name = "Desert Skirmish Trail"
description = "A ladder of escalating skirmishes and sieges."
file = "trails/sand_trail.json"
banner = "ui/trail_banner.png"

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

- **Campaign JSON (`file`):** `{ "missions": [ { "title": "...", "map": "maps/m1.sh2rmap", "briefing": "...", "faction": "mod:faction", "biome": "desert:sahara" } ] }`. Appears in a switcher on the War Campaign screen only while the mod is enabled; completion is saved per mod.
- **Trail JSON (`file`):** `{ "missions": [ { "title": "...", "map": "maps/t1.sh2rmap", "mode": "kingmaker", "briefing": "...", "player_faction": "mod:faction", "opponents": ["The Hammer"], "start_gold": 1500, "biome": "desert:sahara" } ] }` (for `"mode": "siege"`, set `"side": "attack"` or `"defend"`, optional `"player_faction"`, and optional `"start_gold"`). Appears in a switcher on the Conquest Trail screen with a progress bar only while the mod is enabled.
- **Biomes:** Override sun angle/colour/intensity, ambient light, fog, sky tint, water shallow/deep tints, and ground tint per map, per mission, or as a mod-wide `default = true`. Returns cleanly to classic lighting when leaving a match.

---

## 11. Multiplayer Mod Sync, Opt-In Sharing & Mod Presets

Every mod is classified automatically when loaded:

- **Looks and sound**: Art, textures, `.glb` models, audio, language packs, and `[[maps]]`, campaign, trail, and biome packs. Players keep their own visual mods in any multiplayer lobby without syncing.
- **Gameplay**: Mods that change simulation rules, definitions (including `.gr2` and `.bld`), scripts, `[[options]]`, undeclared map files, or AI castle packs. Everyone in a lobby must run the host's matching synced mod set and load order.

### How Lobby Mod Sync Works
1. **Already installed locally**: If a joiner already has the host's synced mods installed (even disabled or in a different load order), SH2 Reforged activates the host's ordered synced mod set **strictly in memory for that session** — keeping the joiner's own visual-only mods active and **never modifying `Mods/mods.txt`**. When the player leaves the lobby or finishes the match, their own mod setup is restored automatically.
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
- **Conflicts Drawer**: Click **Conflicts** to see every file, rules table, or option touched by more than one mod, which mod wins (later in load order), and which mods are overridden.
- **Copy List**: Copies a clean numbered summary of your enabled mods, sync status, and URLs to your clipboard for sharing with friends.

---

## 12. Troubleshooting & Safe Mode

- **Validate Mods**: Click **Validate** on **Options → Mods** to check every installed mod and write a full report to `%LOCALAPPDATA%\SH2 Reforged\mod-errors.txt`.
- **Disable All**: Click **Disable All** on **Options → Mods** to return immediately to vanilla (`mods.txt`).
- **Safe Mode**: Launch with `--no-mods` to bypass all mods for one session. If a broken mod ever causes a crash during startup before reaching the first screen, SH2 Reforged automatically enters Safe Mode on the next launch and skips mods for that launch so you can open **Options → Mods** to validate, fix, or disable them.
