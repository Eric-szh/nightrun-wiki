# Guns and Ammo

Take your guns, ammo and magazines on a Night Run, and change their numbers there. Tags work in every version. Registering is available from The Long Night 0.3.7 (interface version 3).

The Long Night recognizes guns and ammo made the vanilla way on its own; you write nothing. To change the result, there are two ways:

| Way | Where you write it | What it can do |
|---|---|---|
| Tags | In the function that creates the item: add a tag that starts with `nightrun.` | Change the class, add a caliber, set magazine capacity, a few special kinds of gun |
| Registering | Call `register_gun` in `ModHook.OnModItemDirectoryInit` | Change damage, AP (action points), shots, fire modes and reloading, and let enemies carry your gun |

**When not to**: to write a way of firing yourself, see [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md). To add hit chance or damage only in some situations, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md).

**What you get**: when you hover over your gun in the store, the tooltip ends with a "[Night Run]" section showing hit chance, shots and damage. The player can take the gun on a Night Run. Enemies can carry it too, and leave it to the player when they go down.

All the code on this page is in [GunExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/GunExamples.cs) in the sample mod.

## How The Long Night recognizes your guns and ammo

### Guns

Any gun made with the vanilla `GunHelper.InitGun` is recognized with nothing added. The Long Night looks for these, and needs all of them:

| What it looks for | Where it comes from |
|---|---|
| Item types `WEAPON` and `FIREARM` | Your calls to `item.SetGameItemType` |
| Caliber `GUN_CALIBER_TAG` | `InitGun` |
| Firepower `GUN_CURRENT_FIREPOWER_TAG` | `InitGun` |
| Accuracy `GUN_CURRENT_ACCURACY_TAG` | `InitGun` |
| Recoil Control `GUN_CURRENT_RECOIL_TAG` | `InitGun` |
| Reliability `GUN_CURRENT_RELIABILITY_TAG` | `InitGun` |
| Ergonomics `GUN_CURRENT_ERGONOMICS_TAG` | `InitGun` |

Style, `GUN_CURRENT_STYLE_TAG`, may be missing. It then counts as 0 and the gun never crits.

### Ammo

A gun only uses ammo with the same caliber number as itself. If your gun has a new caliber, add ammo for it too, or the tooltip says "No matching ammo; loaded magazine only".

```csharp
private static GameItem RifleAmmo()
{
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.rifle_ammo");
    item.SetSpriteAndShape("Items/items_sec", "heavy_pistol_ammo");              // Use your own sprite here
    item.name = ModHelper.GetLocalized("yourmod", "rifle_ammo_name");
    item.SetValue(30);
    item.SetGameItemType("AMMUNITION");
    item.ModifyTag("GUN_CALIBER_TAG", t => t.Enable().SetInt(762));              // Same caliber as the gun
    item.ModifyTag("AMMO_TYPE_TAG", t => t.Enable().SetString("NORMAL_AMMO"));   // Standard ammo
    return item;
}
```

The Long Night looks for three things on ammo: item type `AMMUNITION`, caliber `GUN_CALIBER_TAG` (1 to 999999) and ammo type `AMMO_TYPE_TAG`. Ammo boxes and other containers do not count as ammo.

| Value of `AMMO_TYPE_TAG` | Ammo type | On a Night Run |
|---|---|---|
| `NORMAL_AMMO` | Standard | The numbers of the caliber |
| `ARMOR_PIERCING_AMMO` | Armor-piercing | Better at going through and wearing down armor, see [Reference: calibers](#reference-calibers); only 70% damage to people without armor |
| `NON_LETHAL_AMMO` | Non-lethal | 33% less damage; people it takes down are unconscious and do not bleed |
| `AIRBURST_AMMO` | Airburst | Only matters for grenades |

How many rounds one item holds depends on the caliber: a 7.62mm item is 10 rounds. To set it yourself, write this on the ammo:

```csharp
ammo.ModifyTag("nightrun.rounds_per_item", t => t.Enable().SetInt(25));      // One item is 25 rounds
```

Once a Night Run has used part of an ammo item, it becomes a vanilla item with limited uses, and its tooltip shows the uses left. If your ammo already has limited uses, the rounds follow the share that is left: a 10-round item with half its uses left is 5 rounds.

### How to check it worked

Load a save and hover over the gun:

- "[Night Run]" at the end of the tooltip means the gun is recognized.
- "Ammo:" followed by the name of your ammo means the ammo is recognized too.
- If it says "Unsupported caliber, treated as 10mm", see [Add a new caliber](#add-a-new-caliber).

## Change the class

The class decides how many hands the gun needs, which fire modes it has, and how much each stat is worth. When a gun does not say its class, The Long Night guesses by length: 7 tiles or longer in the inventory is a rifle, shorter is a pistol. If the guess is wrong, state the class in the function that creates the gun:

```csharp
item.ModifyTag("nightrun.gun_class", t => t.Enable().SetString("rifle"));    // Rifle
```

The tooltip and the "Gun Stats" panel show the new class. There are six values:

| Value | Class | Hands | Fire modes | AP per use |
|---|---|---|---|---|
| `pistol` | Pistol | One | Single, Burst | 1 |
| `smg` | SMG | Two | Single, Burst, Sweep | 2 |
| `shotgun` | Shotgun | Two | One blast of pellets that spreads in a cone | 2 |
| `rifle` | Rifle | Two | Single, 3-Round Burst, Burst | Single 1, the others 2 |
| `sniper` | Sniper rifle | Two | 1 shot at a time | 2, plus working the bolt if firepower is low |
| `mg` | Machine gun | Two | Single, Burst, Suppression over a stretch of floor | 2 |

Two kinds of gun cannot change class: every 12 gauge gun is a shotgun, and every 40mm gun is a grenade launcher.

### A one-handed SMG

"One-handed" is not a class. You add it to another class:

```csharp
item.ModifyTag("nightrun.gun_class", t => t.Enable().SetString("smg"));      // SMG
item.ModifyTag("nightrun.gun_one_hand", t => t.Enable());                    // Held in one hand
```

The gun still counts as an SMG, with these changes: it takes one hand; its optimal range is 1 tile shorter; each round adds 1.5 times the recoil; people within 4 tiles of you find it harder to dodge your bullets, 5 percentage points less at each distance.

One-handed does nothing on a gun that is 7 tiles or longer in the inventory, or that has `nightrun.gun_long`. Pistols are one-handed already.

### Double barrels and revolvers

Put `nightrun.gun_barrels` on a shotgun and it holds one shell per barrel, with the fire modes Single (one barrel) and All (every barrel). Put `nightrun.gun_revolver_feed` on a revolver and a jam is just one dud round, with nothing to clear. See [Reference: tags](#reference-tags).

## Add a new caliber

A caliber is a whole number. A gun and its ammo match when they carry the same number. On a Night Run each caliber has five numbers: damage per round, gunshot noise, optimal range, falloff, and how much recoil each round adds.

- **Optimal range**: at exactly this many tiles, hit chance is the hit chance of the gun. Closer is higher, farther is lower.
- **Falloff**: how fast hit chance drops past the optimal range. A larger number drops faster.

There are four ways. Take the simplest one that fits:

| Way | When to use it | Shares ammo with the original caliber? |
|---|---|---|
| 1. Use a built-in number | It is the same round in real life | Yes |
| 2. Copy a built-in caliber | You want separate ammo with the numbers of a built-in caliber | No |
| 3. Write the five numbers | No built-in caliber fits | No |
| 4. Write nothing | You want it running first | No |

### Way 1: use a built-in number

Give the gun and the ammo caliber 762 and it is a full-power 7.62mm rifle round, 50 damage per round. 762 ammo from other mods fits your gun too. All the numbers are in [Reference: calibers](#reference-calibers).

### Way 2: copy a built-in caliber

Give the ammo your own number, such as 3080, and add one tag:

```csharp
ammo.ModifyTag("nightrun.caliber_as", t => t.Enable().SetInt(762));          // Use the numbers of 762
```

A 3080 gun also does 50 per round but only takes 3080 ammo. Only seven values work: 22, 10, 45, 12, 762, 556 and 50. With 12, the gun counts as a shotgun.

### Way 3: write the five numbers

```csharp
ammo.ModifyTag("nightrun.caliber_damage", t => t.Enable().SetFloat(4.6f));   // 46 per round: the unit is 10
ammo.ModifyTag("nightrun.caliber_noise", t => t.Enable().SetInt(3));         // Noise 3
ammo.ModifyTag("nightrun.caliber_range", t => t.Enable().SetInt(7));         // Optimal range 7 tiles
ammo.ModifyTag("nightrun.caliber_falloff", t => t.Enable().SetInt(4));       // How fast hit chance drops past that
ammo.ModifyTag("nightrun.caliber_recoil", t => t.Enable().SetInt(30));       // 30 recoil per round
```

A rifle with 87% hit chance firing this ammo has 87% at 7 tiles and 64% at 9.

- `caliber_damage` is required. Without it, the other four are not read.
- With only `caliber_damage`, the other four are those of 10mm: noise 2, optimal range 5, falloff 6, recoil 18.
- Damage can be a decimal. The other four must be integers written with `SetInt`.
- There is no upper limit. The Long Night is balanced around these ranges: damage 3 to 5 (30 to 50 per round), noise 1 to 4, optimal range 3 to 8, falloff 3 to 8.

### Way 4: write nothing

The gun is treated as 10mm, 38 damage per round, and still works. The tooltip says "Unsupported caliber, treated as 10mm".

### On the ammo or on the gun

Usually on the ammo, so every gun of that caliber gets the numbers. On a gun they apply to that gun only, and the rounds per item and the kind of casing stay those of 10mm. If both have them, the gun wins.

Pick a number others are unlikely to use. If two mods give the same number different values, the one The Long Night reads first counts. Built-in numbers do not read these tags.

In The Long Night's settings, under "Caliber overrides", the player can make a gun count as another caliber. What the player writes there wins.

## Set magazine capacity

How many rounds a gun holds depends on the magazine attachment fitted to it. If you made the magazine attachment, state its capacity with a tag:

```csharp
magazine.ModifyTag("nightrun.mag_capacity", t => t.Enable().SetInt(30));     // Holds 30 rounds
```

`magazine` is a magazine attachment made with the vanilla `GunModHelper.InitGunModMagazine`. Write 1 to 999; anything else counts as not written.

Without this tag, The Long Night tries these three in order and uses the first that gives a result:

1. Read the description of the magazine, such as "可容纳14发", "容量12发", "A 14 round magazine" or "holds 30 rounds". A description with two different counts is not used.
2. Find the existing magazine with the closest firepower bonus and use its capacity. Only calibers 22, 10 and 762 have magazines to compare with.
3. 4 plus firepower ÷ 10. Firepower 90 gives 13 rounds. Shotguns hold 6 at firepower 85, 1 more per 10 above, 1 less per 10 below, and at least 2.

To set how many rounds the gun holds with no magazine attachment, use `magazine` in `register_gun`, covered next.

## Change the numbers with register_gun

Tags can only change the class. For damage, AP, fire modes and reloading, use `register_gun`: give the item ID and the fields you want to change. Fields you leave out stay as they are. It also works on vanilla guns and on The Long Night's own guns.

### Change the damage

**Step 1**: register in `ModHook.OnModItemDirectoryInit`.

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
if (gun == null) return;             // No Long Night, or older than 0.3.7
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },         // Your mod ID
    { "damage_pct", 150 },           // 150% damage per round
});
```

**Step 2**: build, restart the game and hover over the gun. 7.62mm does 50 per round. If the tooltip says 75, it worked.

`damage_pct` is the percentage of the caliber's damage that each round does:

| Value | Meaning | 7.62mm (50 per round) | 10mm (38 per round) |
|---|---|---|---|
| Left out, or 100 | No change | 50 | 38 |
| 150 | 1.5 times | 75 | 57 |
| 50 | Half | 25 | 19 |
| 110 | A tenth more | 55 | 42 (41.8, rounded up) |

On a shotgun it applies to each pellet, on a grenade launcher to the blast.

### Change AP, reloading and the magazine

Put every field for one gun in one call. If the same mod registers the same gun twice, the second call replaces the first one completely.

```csharp
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },
    { "damage_pct", 150 },
    { "shot_ap", 3 },                // 3 AP per burst
    { "single_ap", 2 },              // 2 AP per single shot
    { "reload_ap", 1 },              // Reloading always costs 1 AP
    { "magazine", 20 },              // 20 rounds with no magazine fitted
});
```

A rifle normally pays 2 AP for Burst and 1 for Single. Here each costs 1 more, for 1.5 times the damage. Sweep, 3-Round Burst and Suppression also cost `shot_ap`.

A gun that can only fire 1 shot at a time pays `single_ap` and ignores `shot_ap`. That covers shotguns and sniper rifles, and pistols and rifles with low firepower.

### Change the fire modes

```csharp
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },
    { "modes", new[] { "Single", "yourmod.two_shots", "Burst" } },
});
```

The mode button goes through them in the order you write. This rifle does not list 3-Round Burst, so it does not have it. Values you can use:

| Value | Mode | Shots per use the gun needs |
|---|---|---|
| `Single` | Single | 2 |
| `Burst` | Burst | Any. Always there; goes last if you leave it out |
| `Sweep` | Sweep | 2 |
| `Triple` | 3-Round Burst | 3 |
| `Band` | Suppression | Any |
| An ID such as `yourmod.two_shots` | A mode registered with `register_fire_mode` | Its `min_shots` |

Upper and lower case matter. If the gun fires too few shots, the button skips that mode.

### Change the shots per use

The number of shots comes from firepower. `shots_base` is the number at firepower 0, and the shots earned by firepower are added to it. `shot_cap` is the most it can fire.

For example, a rifle with firepower 90 fires 3: 1 base shot plus 2 from firepower. With `{ "shots_base", 3 }` it fires 5; with `{ "shot_cap", 2 }` it fires 2.

### Pierce to the people behind

Interface version 9 and up. After hitting someone, the bullet flies on and can hit the people behind them on the same line:

```csharp
gun("yourmod.lance", new Row
{
    { "source", "yourmod" },
    { "pierce", new Row
        {
            { "people", 3 },             // Up to 3 people behind, 0 is no limit
            { "cells", 2 },              // Each within 2 tiles of the last
            { "hit_loss", 10 },          // Hit chance -10 per person
            { "damage_pct", 70 },        // Damage x70% per person
        } },
});
```

With 50 damage per round and a 90% hit chance, once the person in front is hit, the ones behind work out like this, each only if the one before was hit:

| Person behind | Hit chance | Damage |
|---|---|---|
| 1 | 80% | 35 |
| 2 | 70% | 24.5 |
| 3 | 60% | 17 |

- **Everyone is worked out separately**: hit, dodge, armor and damage. Damage goes 100, 70, 49, 34 percent, before armor.
- **It stops on a miss**; nobody further back is checked. Walls and closed doors stop it too.
- **One round per shot**. In a burst, each shot pierces on its own.
- **With piercing ammo in a Utility slot too**, the better value of each field counts; nothing is added up: more people, more tiles, less hit loss, higher damage. Piercing ammo is 1 person, 3 tiles, hit -20 and 100% damage, and the people behind cannot dodge, which also carries over.
- **Enemies holding your gun pierce too**, with the same people, cells, hit and damage numbers you wrote. Their own allies can be hit as well. Piercing ammo in a Utility slot only affects the player's guns.
- Not for shotguns and grenade launchers.

The pierce line in the hit preview shows the likeliest person and the chance; the others are in the list of people who may be hit, 3 at most. The tooltip and the Gun Stats panel show how many people the gun pierces. Point at an enemy holding the gun and their info box lists everyone behind the target who may be hit, with the chance. You do not write any of that.

## Make a gun that runs on energy cells

The energy cell in the gun is the magazine, and reloading swaps the cell. All four vanilla energy cells work. Cells from other mods work in cell-fed guns, shock weapons and the turret with no registration, as long as they carry the vanilla tags `power_source_item`, `power_source_item_energy` (current charge) and `power_source_item_max_energy` (full charge). When you make a cell, call `PowerHelper.InitPowerSourceItem(item, fullCharge, 10)` and it gets all of them.

**Step 1**: use caliber 7301 and make the magazine slot accept cells.

```csharp
private static bool IsCell(GameItem it) => it.IsTag("power_source_item") && it.GetTagReadonly("power_source_item_max_energy").GetInt() > 0;

private static GameItem CellPistol()
{
    var w = GunModHelper.CreateGunModWindow(true, true, 5);
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.cell_pistol");
    item.SetContentWindow(w.Item1);
    item.SetSpriteAndShape("Items/items_misc", "manual1");                       // Use your own sprite here
    item.name = ModHelper.GetLocalized("yourmod", "cell_pistol_name");
    item.SetGameItemType("WEAPON");
    item.SetGameItemType("FIREARM");
    AudioHelper.InitPistol(item);
    // firepower, style, reliability, recoil control, ergonomics, accuracy, caliber
    GunHelper.InitGun(item, 40, 50, 80, 50, 70, 60, 7301);
    w.Item4.mayInventoryAddItemFunc = (it, inv) => IsCell(it) && GeneralHelper.IsItemOwned(it);    // The magazine slot takes energy cells only
    GunModHelper.EnableStockSlot(w.Item2);
    GunModHelper.EnableRailSlot(w.Item3);
    GunModHelper.EnableUnderbarrelSlot(w.Item5);
    GunModHelper.EnableBarrelSlot(w.Item6);
    GunModHelper.EnableSpecialSlot(w.Item7);
    GunModHelper.EnableSpecialSlot(w.Item8);
    GunModHelper.EnableSpecialSlot(w.Item9);
    item.SetValue(300);
    GunHelper.SetEquipmentCondition(item, ItemFeatureList.EquipmentCondition.Good);
    return item;
}
```

Do not call `EnableMagazineSlot` on the magazine slot as well. It would make the slot take only magazines again.

**Step 2**: register how much energy each shot uses. `gun` is the `register_gun` from the previous section.

```csharp
gun("yourmod.cell_pistol", new Row
{
    { "source", "yourmod" },
    { "gun_class", "pistol" },
    { "cells", true },               // The magazine is an energy cell
    { "cell_per_shot", 5 },          // 5 energy per shot
    { "damage_pct", 150 },
});
```

Caliber 7301 runs on cells already, so `cells` is optional there. With any other caliber it is required. 7301 does 34 per round, and 150% of that is 51.

**Step 3**: drag a cell into the magazine slot and look at the "Gun Stats" panel. If it says "Magazine 20 (installed cell)", it worked.

The shots in a cell are its energy divided by the energy per shot, rounded down:

| Cell | Full charge | At 5 per shot | Without `cell_per_shot` |
|---|---|---|---|
| Energy Cell `energy_credit` | 100 | 20 shots | 8 shots (12 each) |
| Energy Cell (Mk. II) `energy_credit_ext` | 250 | 50 shots | 25 shots (10 each) |
| Self Charging Energy Cell `energy_credit_breeder` | 100 | 20 shots | 8 shots (12 each) |
| Disposable Battery `energy_credit_dis` | 1000 | 200 shots | 83 shots (12 each) |
| Another mod's cell, for example 500 | 500 | 100 shots | 41 shots (12 each) |

Enemies have no cells, so they never carry a gun that runs on them. These guns also leave no casings.

## Change the picture in hand to match the gun

An empty magazine, a different fire mode or a state on the gun can each show a different picture of the gun in your hand. Works from The Long Night 0.3.10 (API version 9).

It changes the picture drawn in your character's hand, including the preview in the appearance window. The backpack icon and the cells the gun takes do not change.

**Step 1**: draw a picture and put it in your mod's `Textures/Items/`, for example `rifle_empty.png`. Make it the same size as the item's own picture, with the gun in the same place. Fitted attachments are drawn on top at their usual positions.

**Step 2**: write `look` in `register_gun` and give it a function.

```csharp
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },
    { "look", (Func<Row, string>)Look },
});
```

The Long Night calls it when it draws this gun, and it returns a picture name:

```csharp
private static string Look(Row x)
{
    var states = (Row)x["states"];
    if (states.ContainsKey("overload")) return "rifle_overload";       // Your overload state is on the gun
    if ((int)x["loaded"] == 0) return "rifle_empty";                   // Empty
    if ((string)x["mode"] == "yourmod.tap") return "rifle_tap";        // Switched to your own fire mode
    return null;                                                       // The item's own picture
}
```

**Step 3**: build, restart the game, take the gun into a room and empty the magazine. If the gun in hand changes to the new picture, it worked.

What the function gets:

| Key | Type | What it is |
|---|---|---|
| `id` | String | Item ID |
| `no` | Integer | The number of this one gun. Two guns of the same model have different numbers, the same one `fired` gives |
| `loaded` | Integer | Rounds left in the magazine. For a gun on energy cells, the shots its cell still has |
| `mode` | String | The fire mode now selected, such as `Single`, `Burst` or `yourmod.tap` |
| `states` | Dictionary | The states your mod put on this gun: state name to its variables. See [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |

The name you return:

- `"rifle_empty"` is a picture in your mod. For a picture from another mod, write the full `"ModID:name"`.
- Return `null` or an empty string for the item's own picture.
- If the picture is missing or the function throws, the item's own picture is drawn and one line goes to the log.

The function only returns a name. It is called many times, so change nothing in it.

## Let enemies carry your gun

### If you write nothing

Enemies may already carry your gun, with no attachments. All modded guns without `pool_base` together have at most a 30% chance per pick.

To give enemies attachments and make the gun show up more often, write `pool_base`. It holds the base stats of the copy enemies carry: you tell The Long Night what the gun is like with nothing fitted, and it fits attachments for the enemy.

```csharp
gun("yourmod.old_rifle", new Row
{
    { "source", "yourmod" },
    { "gun_class", "rifle" },                              // Tags are not read in enemy hands, so set the class here
    { "damage_pct", 90 },
    { "enemy_pool", "all" },                               // Which enemies can carry it
    { "pool_base", new Row                                 // Base stats of the copy enemies carry
        {
            { "caliber", 762 },
            { "stats", new[] { 30, 45, 35, 42, 50, 40 } }, // Firepower, accuracy, recoil control, reliability, ergonomics, style
            { "slots", new[] { "Rail" } },                 // Rail attachments only
        }
    },
});
```

Go to the Cartel Stash and hover over the soldiers with guns to see their gear. If one of them has your gun, it worked. Guns are picked at random, so it may take a few trips. When he goes down and leaves the gun, the attachments are on it.

- Use the same numbers in `stats` as in the function that creates your gun. The gun the player loots is made by that function, so if the two differ, the looted gun is not the one the enemy was using.
- `pool_base` only affects the copy in enemy hands. The player's gun does not change.
- If your gun uses a new caliber of its own, `caliber` in `pool_base` does not accept it. Use a built-in caliber with similar numbers, and enemies fire with the numbers of that one. For example, for 44 damage per round and optimal range 7, use 545. A gun taken from an enemy is made by your factory function, so it still has your new caliber.
- With `pool_base`, no `nightrun.` tag is read in enemy hands. Put the class and one-handedness in the same call with `gun_class` and `one_hand`. The effects of `nightrun.gun_fx` do nothing in enemy hands.
- Fields such as `gun_class` and `damage_pct` apply to both the player and enemies. The one exception is grenade launchers: `damage_pct` is not applied in enemy hands.

### Who carries it

The Long Night gives every gun, together with its attachments, a combat score. Stronger guns score higher. The scores are split into four tiers, and each enemy picks only from the range he can reach, so a gun that is too strong or too weak never shows up on him. The old rifle in the example scores about 89, or 85 to 99 with a sight, so ordinary cartel soldiers can get it.

| Tier | Score | Which guns mark it |
|---|---|---|
| 0 | Below 63 | Weaker than the Ironcraft 10 |
| 1 | 63 to 98 | Ironcraft 10 up to the Sentinel Mk. III |
| 2 | 98 to 156 | Sentinel Mk. III up to the Peacemaker |
| 3 | 156 and up | Peacemaker or stronger |

Upgunned is a challenge the player can tick before setting out. Expert difficulty includes level 1, Master includes level 2.

| Enemy | Normally | Upgunned 1 | Upgunned 2 |
|---|---|---|---|
| Soldiers with guns in the Cartel Stash | Tier 1 | Score 80 to 127 | Tier 2 |
| Old Grudge enemies in the Cartel Stash | Tier 2 | Score 127 to about 250 | Tier 3 |
| Old Grudge enemies in the Thieves' Den | Tier 1 | Score 80 to 127 | Tier 2 |
| Thieves with guns, and scavs given a gun | No pick, a fixed gun | Score 45 to 80 | Tier 1 |
| The leader in the Scav Camp | No pick, a fixed gun | Score 80 to 127, one-handed only | Tier 2, one-handed only |
| Mercenaries in Upper Levels Storage | Score 80 to 127, each only his own class of gun | Same | Same |

- Thieves, scavs and the camp leader never get a gun that scores lower than their usual one. If nothing fits, they keep the usual one.
- Machine guns only go to tougher enemies (veterans and elites), never to ordinary ones.
- Scores and tier limits change with The Long Night's balance.

To find the score of your gun, leave `pool_base` out for now, enter the store, wait a moment, then open The Long Night's log and search for the item ID. This line has the score (分) and the tier (档):

```text
[枪池]   yourmod.old_rifle|旧步枪|口径 762|分 88.9|档 1
```

If the line is missing, The Long Night reused its saved result. Close the game, delete `foreign_gun_cache.txt` next to the log, and start again.

### Keep it away from enemies

```csharp
gun("yourmod.rifle", new Row { { "source", "yourmod" }, { "enemy_pool", "none" } });
```

With `"cartel"`, `enemy_pool` limits the gun to soldiers and Old Grudge enemies in the Cartel Stash. With `"cartel_mercs"`, those enemies and the mercenaries in the Upper Ward Storeroom can get it, and nobody else. Machine guns follow the same two settings: veterans and elites elsewhere cannot get them either.

These guns never reach enemies: guns that run on energy cells, guns whose `damage_pct` is so low that they do no damage, and guns with `enemy_pool` set to `none`. `none` only covers picks: a vanilla gun that an enemy always carries, such as the Nestfire of a Thieves' Den thief, stays with him even if set to `none`.

### How attachments work

An enemy's gun has at most 2 vanilla attachments. The Long Night lists every combination that fits and picks from the list. Three fields decide what fits:

| Field | What to write | If left out |
|---|---|---|
| `slots` | The open slots, such as `new[] { "Rail", "Barrel" }` | All six kinds are open |
| `parts` | Accept only these attachments, such as `new[] { "rds", "silencer" }` | Depends on whether the attachment is limited to certain guns |
| `fits_as` | Treat it as this vanilla gun, such as `"smg"` | No attachment limited to certain guns fits |

Some vanilla attachments only fit certain guns. The Guardian Stock, for example, only fits the Peacemaker and the Rampart, and every vanilla magazine is limited. With `{ "fits_as", "smg" }` your gun takes whatever the Peacemaker takes. If you write `parts`, only `parts` counts and `fits_as` is ignored.

List only attachments your gun can really take. When an enemy leaves the gun behind, the attachments are fitted again into the slots you made. If a slot refuses one, that attachment is gone.

The attachment IDs are in [Reference: pool_base](#reference-pool-base).

## Make numbers follow The Long Night's settings

For fixed numbers, `register_gun` is enough and you can skip this section.

The Long Night keeps its balance numbers in one set of settings, each with a name. `GunLowTierDamagePct`, for example, is the damage percentage of low-end vanilla guns, now 90. Say you made a zip gun and want it to always have the same penalty as low-end vanilla guns:

| How you write it | Now | If The Long Night later changes 90 to 80 |
|---|---|---|
| Write 90 in `register_gun` | 90 | Still 90 until you change it and release an update |
| Read the setting in `register_with_config` | 90 | Becomes 80 by itself |

`register_with_config` takes a function. The Long Night calls it whenever it works out gun numbers and hands it two things: `read` reads a setting, `add` registers a gun.

```csharp
var withConfig = ModHelper.Lookup<Action<string, Action<Func<string, object>, Action<string, Row>>>>("nightrun", "register_with_config");
if (withConfig == null) return;
withConfig("yourmod", (read, add) =>
{
    int pct = (int)read("GunLowTierDamagePct");                                      // Read The Long Night's current number: 90
    add("yourmod.zipgun", new Row { { "source", "yourmod" }, { "damage_pct", pct } });    // Register with that number
});
```

`add` works exactly like `register_gun` and takes the same fields. This zip gun is 10mm. If the tooltip shows 35 damage (90% of 38, rounded up), it worked.

Inside this function:

- Register only with `add`. Calls to `register_gun` are refused.
- Do not call `gun_stats`. The gun numbers are not finished yet, so you would not get the final ones.
- Do nothing else. It is called many times.

Settings you are likely to use:

| Name | Now | What it is |
|---|---|---|
| `GunLowTierDamagePct` | 90 | Damage percentage of low-end vanilla guns |
| `Damage22`, `Damage10`, `Damage45`, `Damage762` | 28, 38, 40, 50 | Damage per round of these calibers |
| `ShotgunPelletDamage` | 15 | Damage of each 12 gauge pellet |
| `CellPerShot` | 12 | Energy each shot takes from an energy cell |
| `OwnGuns` | `true` | Whether the player has "Long Night guns" turned on. It is a bool, so write `(bool)read("OwnGuns")` |

If the name is wrong, `read` returns `null`. Casting that to `int` fails, and none of the guns this function registers count.

## How it works: from vanilla stats to Night Run numbers

One gun from start to finish: `yourmod.rifle`, a rifle, caliber 762, Firepower 90, Accuracy 70, Recoil Control 60, Reliability 90, Ergonomics 50, Style 40, registered with `damage_pct` 110, no attachments.

**Step 1: read the gun's current stats.** Condition and attachments are included. With a Red Dot Sight, Accuracy goes from 70 to 97, and everything below uses 97.

**Step 2: apply the class.** Each class is good at some stats and bad at others. First multiply by the percentages in this table:

| Class | Firepower | Accuracy | Recoil Control | Reliability | Ergonomics | Style |
|---|---|---|---|---|---|---|
| Pistol | 50% | 100% | 50% | 100% | 150% | 150% |
| SMG | 150% | 50% | 75% | 100% | 125% | 75% |
| Shotgun | 125% | Unchanged | Unchanged | 125% | 75% | 75% |
| Rifle | 100% | 150% | 125% | 100% | 75% | 75% |
| Sniper rifle | 75% | 150% | Unchanged | 75% | 75% | 125% |
| Machine gun | 150% | 50% | 125% | 75% | 50% | 125% |

**Step 3: turn them into Night Run numbers.** "Adjusted" means after step 2.

| Number | How it is worked out | This gun |
|---|---|---|
| Damage per round | Caliber damage × `damage_pct` | 50 × 110% = 55 |
| Shots per use | SMGs start at 4, the rest at 1. Adjusted firepower gives 1 more at 35, 84, 147, 224 and so on | 90 is past 35 and 84, 1 + 2 = 3 shots |
| Hit chance at the optimal range | Starts at 55%. Adjusted accuracy gives 4% more at 8, 17, 27, 38, 50, 63, 77, 92, 108 and so on | 70 × 150% = 105, eight steps, 55 + 32 = 87% |
| Optimal range | The caliber's range; pistols -1, sniper rifles +5, other classes made one-handed -1 | 8 tiles |
| Losing accuracy during a burst | Each round adds the caliber's recoil, and part of it is removed before the next: 10% + adjusted recoil control × 0.5% | Each round adds 48 and 47.5% is removed. At the optimal range, round 2 has -25 to hit and round 3 has -38 |
| Jams | 0.2% for each point of adjusted reliability below 70 | 90, never jams |
| Free aims | Adjusted ergonomics of 70, 85 and 100 each give one more aim per turn that costs no AP | 50 × 75% = 37, none |
| Reload | 2 AP, or 1 with adjusted ergonomics of 70. Machine guns always 3 | 2 AP |
| Crits | 4% for every 10 points of Style above the target's Composure, times the percentage in the Style column. A crit does double damage | Against Composure 10: 30 above, 12% × 75% = 9% |
| Magazine | No magazine fitted, no `magazine` registered | 4 + 90 ÷ 10 = 13 rounds |

Some rules only matter for some guns:

- **When only 1 shot is fired**, half again as much recoil is removed, up to 90%. In a burst at least 5% is removed, at most 90%.
- **With a magazine of 24 or more**, saving 1 AP on reloads takes more ergonomics: 75 for 24 rounds, 80 for 36, and 5 more for every further 12. If adjusted ergonomics is too low, reloading costs 3 AP: below 45 for 24 rounds, below 50 for 36, and 5 more for every further 12.
- **When a pistol's adjusted ergonomics reaches 115**, one reload per turn costs no AP, and one more for every 15 points above.
- **Accuracy above 50** makes it harder for nearby enemies to dodge your bullets; below 50 makes it easier. This uses the number on the gun, not the adjusted one.
- **Crit chance is capped** at 50%, 70% for pistols, 60% for sniper rifles and machine guns.
- **Every round wears the gun's condition a little**, more with low Reliability and Repairability. With Reliability below 35, a jam also throws out a few rounds.
- **The firepower an underbarrel grenade launcher adds** does not count on a Night Run.

### How distance affects hit chance

At the optimal range, hit chance is the number worked out above. Closer in, half the distance roughly doubles it, up to 100%, but people who are very close dodge some bullets. Farther out, it depends on the falloff of the caliber:

| Falloff | Hit chance left at 1.25 times the optimal range | Hit chance left at 2 times the optimal range |
|---|---|---|
| 0 | 80% | 50% |
| 3 | 77% | 45% |
| 6 | 75% | 41% |
| 8 | 73% | 38% |

The rifle in the example has optimal range 8 and falloff 3: 87% at 8 tiles, 87% × 77% = 67% at 10 tiles, 39% at 16 tiles. The "Gun Stats" panel has a curve with the hit chance at every tile.

The formula is hit chance × (optimal range ÷ distance) to the power k, where k is 1 plus falloff ÷ 20.

### Shotguns

- One blast has 7 pellets, 1 more when adjusted firepower reaches 35, 84, 147 and so on. Each pellet that hits does damage.
- Accuracy sets how wide the pellets spread: 60 degrees up to 30, 2 degrees narrower for every 5 points above, 16 degrees at the narrowest.
- 12 gauge does 15 per pellet and flies at most 4.5 tiles. With any other caliber in the `shotgun` class, each pellet does the caliber's damage per round and flies half a tile past the optimal range.
- With `gun_class` set to `shotgun`, every pellet counts as a full round. In a 50-damage caliber, 9 pellets that all hit do 450, so you will usually want a lower `damage_pct`.

### Sniper rifles

- They fire 1 shot at a time, and firepower adds none. With adjusted firepower below 60 (below 80 on the gun) the rifle is bolt-action: working the bolt after each shot costs 1 AP.
- Each point of hit chance past 100% adds 4% damage, aimed or not. For the other classes it is 1% per point and only after aiming; SMGs get none.

### Recoil cells

Shotguns and sniper rifles do not lose accuracy as they fire. They use recoil cells:

- Capacity: 1 plus Recoil Control ÷ 10, rounded down, at least 1. This uses the number on the gun, not the adjusted one.
- Cells filled by a shot depend on recoil per round: 18 or less fills 1, 19 to 42 fills 2, 43 or more fills 3. A gun with several barrels fills that much per barrel fired.
- When they do not fit, the shooter is pushed back 1 tile, loses the AP left this turn, and the cells empty. The shot itself still goes off.
- Each AP not spent on firing clears 1 cell. Entering the next room clears them all.
- Enemies follow the same rules, except that they clear 1 cell in a turn when they fire and 3 when they do not.

For example, a 12 gauge shotgun with Recoil Control 30 and 22 recoil per round has 4 cells and fills 2 per shot. Two shots in a row are fine; the third pushes you back.

### Large guns

Holding one makes you easier to detect. Two-handed SMGs, rifles, sniper rifles and machine guns are large, and so is anything with `nightrun.gun_long`, or 7 or more tiles long in the backpack and not set as a pistol. Any other gun is large when its vanilla size plus its number of external attachments is more than 14.

## How it works: which one wins

The same thing can be written in several places. Go left to right; the first one present is used.

| What is decided | Order |
|---|---|
| Class | 12 gauge and 40mm are fixed → registered `gun_class` → tag `nightrun.gun_class` → registered with `layer` set to `fallback`, and The Long Night's own class table → length |
| One-handed | Registered `one_hand` → tag `nightrun.gun_one_hand` → `fallback` entries and The Long Night's class table → what the class normally needs |
| Caliber numbers | Built-in numbers → `caliber_as` on the gun → the five numbers on the gun → `caliber_as` on the ammo → the five numbers on the ammo → 10mm |
| Magazine size | Barrel count on guns with several barrels → the cell on guns that run on cells → the larger of the fitted magazine and the registered `magazine` → the registered `magazine` with nothing fitted → class and caliber |
| Damage, AP, modes and the other fields | Registered → registered as `fallback` → the class |

- **The Long Night's own class table**: The Long Night already lists classes, gun by gun, for more than ten published gun mods. Yours may be among them. If you do not like the entry, write a tag or register the gun; both win over the table.
- **Length**: a gun 7 tiles or longer in the inventory, or with `nightrun.gun_long`, is a rifle; the rest are pistols. Only the gun itself counts, not its attachments.
- **The three vanilla SMGs** ignore the class tag and only listen to registering.

When several mods register the same gun, their fields are combined. If two write the same field, the mod whose ID sorts later wins, and the log has a line about it. The Long Night's own entries come first, so anyone can override them. Within one mod, `register_with_config` overrides `register_gun`.

With `layer` set to `"fallback"`, your entry ranks below item tags. It suits numbers for someone else's gun: if the author adds tags, the author wins.

When the player turns your mod off in the game, the guns you registered are withdrawn; turning it on brings them back. The numbers for a room are fixed on entering it and do not change halfway.

## Reference: tags

Write them with `item.ModifyTag` in the function that creates the item. Tags are saved with the item. Without The Long Night they do nothing and cause no errors.

### On guns

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.gun_class` | String: `pistol`, `smg`, `shotgun`, `rifle`, `sniper`, `mg` | The Long Night's class table, then length | The class. An unknown word counts as not written and is logged |
| `nightrun.gun_long` | Just `Enable()` | Depends on length | Two-handed and a large gun; a rifle if it has no class |
| `nightrun.gun_one_hand` | Just `Enable()` | Depends on the class | One-handed. Does nothing together with `gun_long` |
| `nightrun.gun_fx` | String: `last_round`, `calibrate` | No effect | `last_round`: the last round of a magazine that was full always crits if it hits; does nothing on shotguns. `calibrate`: after a Single shot hits someone, further Single shots at the same person ignore crate cover |
| `nightrun.gun_revolver_feed` | Just `Enable()` | Clearing a jam costs AP | Revolver feed: a jam is a dud, and only that round is lost. From 0.3.2 |
| `nightrun.gun_barrels` | Integer 2 to 4 | No separate barrels | Shotguns only. Holds one shell per barrel, fires Single or All, and a jam is a dud in that barrel only. Other values are ignored and logged. From 0.3.3 |
| `nightrun.gun_heavy` | Just `Enable()` | Nothing | Heavy gun. Does nothing yet; reserved for a later version |

AP with `gun_barrels`: one barrel costs 2, another barrel in the same turn costs 1. All barrels cost 2, plus 1 stamina per barrel. One reload fills at most 2 barrels.

### On ammo

The first six also work on a gun, for that gun only.

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.caliber_as` | Integer: 22, 10, 45, 12, 762, 556, 50 | The five below are read | Use the numbers of this built-in caliber. The five numbers on the same item are then ignored |
| `nightrun.caliber_damage` | Number, decimals allowed | The four below are not read | Damage per round in units of 10: 4 is 40, 5.2 is 52. Negative counts as 0 |
| `nightrun.caliber_noise` | Integer | 2 | Gunshot noise: 0 is silent, 1 carries 3 tiles, 2 and 3 carry 6 tiles, 4 and up fills the room. A suppressor takes off 1 |
| `nightrun.caliber_range` | Integer, at least 1 | 5 | Optimal range in tiles: at this distance, hit chance is the hit chance of the gun. Below 1 counts as 1 |
| `nightrun.caliber_falloff` | Integer | 6 | Falloff, see [How distance affects hit chance](#how-distance-affects-hit-chance). Negative counts as 0 |
| `nightrun.caliber_recoil` | Integer | 18 | Recoil added per round. 0 and negative count as 18 |
| `nightrun.rounds_per_item` | Integer 1 to 999 | Depends on the caliber | Rounds in one ammo item. Ammo only. Out of range counts as not written |

### On magazine attachments

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.mag_capacity` | Integer 1 to 999 | See [Set magazine capacity](#set-magazine-capacity) | Rounds this magazine holds. Out of range counts as not written |

### On attachments

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.part_fx` | String: names from the table below, separated by commas | No effect | While fitted to a gun, works the same as the attachment that has the effect built in. Unknown names are skipped and logged. From 0.4.3 |

```csharp
part.ModifyTag("nightrun.part_fx", t => t.Enable().SetString("keep_aim,step_on_kill"));   // Both effects
```

The tooltip of your attachment and the gun stats panel list these effects by themselves.

| Name | Attachment that has it | While fitted |
|---|---|---|
| `retarget` | Compensator | Burst: after the target goes down, the remaining rounds go to an enemy next to them |
| `keep_aim` | Laser Sight | Aim is kept if the target you aimed at is still up |
| `keep_aim_kill` | Target Acquisition Device | After taking down the target you aimed at, aim is kept for the next one. Aim does not stack on this gun |
| `watch_chains` | Guardian Stock | Overwatch continues after it takes someone down |
| `step_on_kill` | Buckler Stock | Free movement after taking down an enemy |
| `still_through_cover` | Bipod | Crate cover does not stop your shots if you have not moved this turn |
| `last_kill_free_reload` | Ammo Display | After taking down an enemy with the last round, the next reload costs no AP |
| `only_target` | Match Grade Barrel | Single shots can only hit the person you aim at. Does nothing on shotguns |
| `stop_on_down` | Tuned Trigger Group | Burst stops once the target is down |
| `one_hand` | Double Barrel Pistol Grip | Held in one hand. A gun that needs two hands loses 1 tile of range |
| `snipe` | 1-8x Variable Scope | Enables Overwatch, plus Overwatch at 8x |
| `step_on_aim` | Compact Scope | Free movement after aiming |
| `quick_draw` | Express Foregrip | Taking the gun in hand costs the AP of a small item |
| `shared_sight` | HIVEMIND AR Reflex Sight | Crate cover does not stop shots at targets your allies can see; while your allies can see an enemy, one extra free aim per turn |
| `pour` | SMG kit for the Lin Heavy Industries L9 | Adds the Pour Out fire mode. Only on guns that fire two or more rounds at a time. The class of the gun does not change |
| `triple_calibrated` | Lin Heavy Industries "Zhuifeng" barrel | 3-Round Bursts at a calibrated target ignore crate cover. The gun needs `calibrate` |
| `step_on_calibrated` | Lin Heavy Industries skeleton stock | Free movement after a Single shot hits a calibrated target. The gun needs `calibrate` |
| `laser_sight` | Laser sight for the Lin Heavy Industries F18 | Enables Overwatch; aim is kept if the target you aimed at is still up; bursts and sweeps have 10% more recoil |
| `close_burst` | Stock for the Lin Heavy Industries F18 | Bursts and sweeps fire 2 more rounds at a target within 3 tiles |
| `steady_switch` | Foregrip for the Lin Heavy Industries F18 | No hit penalty when a sweep or a redirected burst changes target |
| `hide_body` | Suppressor for the Lin Heavy Industries F18 | If the first enemy to go down in the room goes down to this gun, the others grow suspicious after 6 turns instead of 3 |
| `quiet_sniper` | Suppressor for the Lin Heavy Industries XS44 | Shooting someone more than 6 tiles away who has not noticed you does not reveal you to them or to those who hear the shot; alert rises by 8 to 12 instead. The gun is no quieter |
| `long_scope` | Scope for the Lin Heavy Industries XS44 | Enables Overwatch; aiming costs no AP while every enemy you can see is more than 6 tiles away; the moment you aim or start Overwatch, enemies can spot you from 3 tiles farther |
| `quick_reload` | Mag sleeve for the Lin Heavy Industries XS44 | Reloading costs at most 1 AP |

## Reference: calibers

These numbers change with The Long Night's balance. The tooltip in the game is always right.

### Built-in calibers

| Number | Caliber | Damage per round | Noise | Optimal range | Falloff | Recoil per round |
|---|---|---|---|---|---|---|
| 22 | .22 | 28 | 1 | 4 | 8 | 10 |
| 10 | 10mm | 38 | 2 | 5 | 6 | 18 |
| 45 | .45 | 40 | 2 | 5 | 6 | 22 |
| 12 | 12 gauge | 15 per pellet | 4 | Pellets fly at most 4.5 tiles | Does not apply | 22 |
| 762 | Full-power 7.62mm rifle | 50 | 3 | 8 | 3 | 48 |
| 556 | 5.56×45 | 46 | 3 | 8 | 3 | 32 |
| 545 | 5.45×39 | 44 | 3 | 8 | 3 | 29 |
| 739 | 7.62×39 | 50 | 3 | 6 | 5 | 42 |
| 939 | 9×39 subsonic | 44 | 2 | 4 | 7 | 36 |
| 50 | .50 heavy | 80 | 4 | 10 | 2 | 45 |
| 5728 | Small-caliber SMG | 28 | 2 | 7 | 4 | 14 |
| 12733 | Magnum | 50 | 3 | 5 | 6 | 30 |
| 7301 | Energy, runs on energy cells | 34 | 2 | 5 | 6 | 10 |
| 990001 | Energy, uses ammo | 34 | 2 | 5 | 6 | 10 |
| 40 | 40mm grenade | See below | 4 | 8 tiles at most | Does not apply | Does not apply |

**Grenades**: high explosive covers 5×5 tiles: 90 in the center, 60 in the ring next to it, 30 in the outer ring. It does not go through walls, and people who dodge take half. Airburst covers 3×3 tiles with 80 on all nine; it cannot be dodged and cover does not stop it. The farther away, the more the landing point scatters. Both hurt friend and foe.

The vanilla 25mm grenade is for the underbarrel grenade launcher and cannot be used as a gun's ammo.

### Numbers that copy a built-in caliber

Published mods use these numbers. They take the values of the caliber on the right, but the ammo still only fits guns with the same number.

| Number | Copies |
|---|---|
| 8, 9, 101, 102, 918, 919, 921, 76225 | 10mm |
| 220 | .22 |
| 1143, 114323 | .45 |
| 57, 4630 | Small-caliber SMG, 5728 |
| 933 | Magnum, 12733 |
| 103, 55645 | 5.56×45 |
| 54539 | 5.45×39 |
| 76239 | 7.62×39 |
| 12755 | 9×39 |
| 308, 76251, 76254 | 762 |
| 4 | 12 gauge, and the gun is a shotgun |
| 4046 | 40mm grenade |

### Ammo and armor

Each round the player fires leaves 1 casing, and 10 casings make one bundle of used casings. The player can take them back to the store to clean and reload.

- **Armor penetration**: the percentage of the armor's protection that is ignored.
- **Shred**: how much armor durability each hit takes off.

| Caliber | Rounds per item | Used casings | Penetration | Shred |
|---|---|---|---|---|
| .22 | 20 | .22 | 0 | 2 |
| 10mm, small-caliber SMG | 15 | 10mm | 0 | 4 |
| .45, Magnum | 12 | .45 | 5% | 5 |
| 12 gauge | 8 | 12 gauge | 0 | 1 per pellet |
| 762 | 10 | 7.62mm | 10% | 10 |
| 556, 545, 739, 939 | 10 | 7.62mm | 10% | 8 |
| .50 heavy | 5 | 10mm | 10% | 15 |
| 40mm grenade | 2 | None | 0 | 10 |
| No numbers, your own numbers, 990001 | 15 | 10mm | 0 | 4 |

With `caliber_as`, use the row it points to. You cannot write your own penetration or shred.

The class of the gun and the ammo type add to these:

| Which | Penetration | Shred |
|---|---|---|
| Rifle | +5% | × 1.5 |
| Sniper rifle | +10% | × 2 |
| Armor-piercing ammo | +50%, or +60% for shotguns and 12 gauge | × 3 |

For example, a rifle firing armor-piercing 762: penetration 10% + 5% + 50% = 65%, shred 10 × 1.5 × 3 = 45.

### Rounds with no magazine fitted

If you registered `magazine`, that is the number.

| Gun | Rounds |
|---|---|
| SMG | 10 |
| Shotgun | 6 |
| Machine gun | 30 |
| Others, caliber 22 or 45 | 6 |
| Others, caliber 10 | 5 |
| Others, any other caliber | 4 plus firepower ÷ 10 |

Vanilla magazines hold what their description says: 12, 24 and 48 for .22; 9, 14 and 19 for 10mm; 20, 35 and 150 for SMGs. The Long Night's 7.62mm magazines hold 20, 30 and 40, its machine gun drum 50 and its belt box 100.

## Reference: register_gun

Registers the Night Run numbers of one gun by item ID.

```csharp
register_gun(string itemId, Dictionary<string, object> fields)
```

| Parameter | What to write |
|---|---|
| `itemId` | The item ID. Your own gun, a gun from another mod or a vanilla gun |
| `fields` | The fields to change. The type must be `Dictionary<string, object>` |

- **Where to call it**: `ModHook.OnModItemDirectoryInit`. Load order between mods does not matter. Registrations are refused while the player is in a room.
- **Registering twice**: for the same mod and gun, the last call counts and every field of the earlier one is dropped. If one call sets `layer` to `fallback` and the other does not, both are kept.
- **A bad field**: only that field is dropped, the rest still count, and the reason is logged.
- **Numbers**: write integers; decimals are refused. Below the minimum is refused; above the maximum counts as the maximum.
- **True or false**: write `true` or `false`; 0 and 1 are refused.

`gun_fields` lists these fields from code. It returns field name → description, in Chinese.

### Who registered it

| Field | Type | If left out | What it does |
|---|---|---|---|
| `source` | String | Required; a `register_gun` call without it is still accepted, filed under the calling mod, with a log line asking you to add it | Your mod ID, the same as in `manifest.xml`. If it is wrong and the player turns your mod off, the entries stay until the game restarts |
| `source_name` | String | `source` is shown | What the "Gun Stats" panel shows after "From:" |
| `show_source` | Bool | true | Whether the panel shows "From:" |
| `layer` | `"main"` or `"fallback"` | `"main"` | `"fallback"` ranks below item tags |

### Class and damage

| Field | Type | If left out | What it does |
|---|---|---|---|
| `gun_class` | String, one of the six classes | Depends on the tag | The class. Refused on 12 gauge and 40mm guns |
| `one_hand` | Bool | Depends on tag and class | true is one-handed, false is two-handed. On guns 7 tiles or longer, true still means two-handed, except for pistols |
| `damage_pct` | Integer 0 to 10000 | 100 | Percentage of damage per round. Applies to each pellet of a shotgun and to the blast of a grenade launcher |
| `damage_pct_shells` | Bool | true | Whether `damage_pct` also applies to 12 gauge slugs and point-blank shots. Write it in the same call as `damage_pct` |
| `pierce` | Dictionary, see [below](#reference-pierce) | Does not pierce | Hits go through to the people behind, see [Pierce to the people behind](#pierce-to-the-people-behind). Not for shotguns or grenade launchers. Interface version 9 |
| `overflow_pct` | Integer 0 to 10000 | Sniper rifle 4, SMG 0, others 1 | Extra damage percentage for each point of hit chance past 100% |
| `overflow_unaimed` | Bool | true for sniper rifles, false for others | Whether hit chance past 100% counts without aiming |
| `suppresses` | Bool | false for pistols, true for others | Whether enemies hit or grazed by a burst are suppressed and move fewer tiles next turn. true does nothing on a gun without Single |

### Firing

| Field | Type | If left out | What it does |
|---|---|---|---|
| `modes` | Array of strings | Depends on the class | The fire modes, see [Change the fire modes](#change-the-fire-modes). The type is `string[]` |
| `shot_ap` | Integer 1 to 99 | Pistol 1, others 2 | AP for one Burst, Sweep, 3-Round Burst or Suppression. Ignored by grenade launchers |
| `single_ap` | Integer 1 to 99 | Pistol and rifle 1, others 2 | AP for Single, and for guns that only fire 1 shot at a time. Ignored by grenade launchers |
| `shots_base` | Integer 1 to 999 | SMG 4, others 1 | Shots per use at firepower 0. Refused on shotguns and grenade launchers |
| `shot_cap` | Integer 1 to 999 | No limit | Most shots per use |
| `bolt_ap` | Integer 0 to 99 | Bolt-action sniper rifles 1, others 0 | AP to work the bolt after each shot. 0 means no bolt. Ignored by sniper rifles that hold only 1 round |

If a mode you wrote has `ap` in its definition, it uses that and ignores `shot_ap` and `single_ap`.

### Magazine, reloading and condition

| Field | Type | If left out | What it does |
|---|---|---|---|
| `magazine` | Integer 1 to 999 | Depends on class and caliber | Rounds with no magazine attachment. With one fitted, the larger of the two is used |
| `reload_ap` | Integer 0 to 99 | Depends on ergonomics | Fixed AP for reloading; ergonomics and magazine size no longer matter |
| `cells` | Bool | true for caliber 7301, false for others | The magazine is an energy cell. You have to make the magazine slot accept cells yourself |
| `cell_per_shot` | Integer 1 to 10000 | 12, or 10 with an Energy Cell (Mk. II) | Energy used per shot |
| `care_pct` | Integer 0 to 10000 | 100 | Percentage of the condition lost by firing. 0 loses none, 200 loses twice as much |

### Picture in hand

| Field | Type | If left out | What it does |
|---|---|---|---|
| `look` | `Func<Row, string>` | The item's own picture | Changes the picture drawn in hand to match this one gun, see [Change the picture in hand to match the gun](#change-the-picture-in-hand-to-match-the-gun) |

### Enemies

| Field | Type | If left out | What it does |
|---|---|---|---|
| `pool_base` | Dictionary, see the next section | Enemies carry it with no attachments | Base stats of the copy enemies carry. Enemies only fit attachments when you write it |
| `enemy_pool` | `"all"`, `"cartel"`, `"cartel_mercs"`, `"none"` | `"all"` | Who can carry it: everyone, only the cartel, the cartel and mercenaries, nobody |
| `name_key` | String | The item's own name | What the gun is called in enemy hands: a key in your own localization table |

The Long Night sets some numbers of Lin's `testgun` and `lin_l9` itself: `magazine` does nothing on either, and `damage_pct` does nothing on `testgun` in 10mm.

## Reference: pierce

`pierce` is a `Dictionary<string, object>`. All fields are integers and all are optional. An empty dictionary works like piercing ammo in a Utility slot, except that the people behind can dodge.

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `people` | Integer 0 to 99 | 1 | Most people behind it can reach. 0 is no limit |
| `cells` | Integer 1 to 99 | 3 | How many tiles it flies on from the last person |
| `hit_loss` | Integer 0 to 100 | 20 | Hit chance lost per person, in points |
| `damage_pct` | Integer 0 to 10000 | 100 | Damage is multiplied by this percent once more per person |

`cells` and `hit_loss` follow The Long Night's settings when omitted.

## Reference: pool_base

`pool_base` is a `Dictionary<string, object>`. If `caliber` or `stats` is missing or wrong, the whole `pool_base` is refused.

| Field | Type | If left out | What it does |
|---|---|---|---|
| `caliber` | Integer | Required | The caliber. Only numbers listed in [Reference: calibers](#reference-calibers); a new caliber of your own is refused |
| `stats` | Array of 6 integers | Required | Firepower, accuracy, recoil control, reliability, ergonomics, style, in that order. This is not the order of `InitGun` |
| `slots` | Array of strings | All open | The open slots: `Stock`, `Rail`, `Barrel`, `Magazine`, `Under` (underbarrel), `Special`. Upper and lower case matter. An empty array fits nothing |
| `parts` | Array of strings | Depends on the limits of the attachment | Accept only these, by the IDs below. Their slot must be open too. An empty array fits nothing |
| `fits_as` | String | The ID of your gun | For attachments limited to certain guns, treat yours as this vanilla gun. Ignored if you write `parts` |

A wrong entry in `slots` or `parts` only drops that entry.

`InitGun` takes firepower, style, reliability, recoil control, ergonomics, accuracy. Reorder them when you copy.

Attachment IDs. Where "Only fits" is empty, any gun can take it:

| Slot | ID | Attachment | Only fits |
|---|---|---|---|
| `Rail` | `rds` | Red Dot Sight | |
| `Rail` | `rds_makeshift` | Makeshift Red Dot Sight | |
| `Rail` | `scope_variable` | 1-8x Variable Scope | |
| `Rail` | `scope_compact` | Compact Scope | |
| `Rail` | `sight_ar_reflex` | HIVEMIND AR Reflex Sight | |
| `Barrel` | `silencer` | Suppressor | |
| `Barrel` | `silencer2` | Night Owl Suppressor | |
| `Barrel` | `silencer_makeshift` | Makeshift Suppressor | |
| `Barrel` | `compensator` | Compensator | |
| `Magazine` | `mag_10mm`, `mag_10mm_high`, `mag_10mm_ext` | 10mm Magazine, High Capacity, Extended | `heavy_handmade_pistol`, `glock_receiver` |
| `Magazine` | `mag_22`, `mag_22_high`, `mag_22_ext` | .22 Magazine, High Capacity, Extended | `printed_gun`, `handmade_pistol`, `stinger_smg` |
| `Magazine` | `mag_10mm_smg`, `mag_10mm_smg_high`, `mag_10mm_smg_box` | 10mm SMG Magazine, High Capacity, Box | `smg`, `decker_smg` |
| `Under` | `laser` | Laser Sight | |
| `Under` | `laser2` | Target Acquisition Device | |
| `Under` | `laser_toy` | Toy Laser Pointer | |
| `Under` | `bipod` | Bipod | `smg`, `decker_smg`, `stinger_smg` |
| `Under` | `gl` | Underbarrel 25mm Grenade Launcher | `smg` |
| `Under` | `grip`, `grip_express` | Foregrip, Express Foregrip | `smg`, `shotgun`, `double_barrel_shotgun`, `decker_smg`, `stinger_smg` |
| `Stock` | `stock`, `short_stock` | Guardian Stock, Buckler Stock | `smg`, `shotgun` |
| `Stock` | `double_barrel_stock`, `double_barrel_pistol_grip` | Double Barrel Stock, Double Barrel Pistol Grip | `double_barrel_shotgun` |
| `Special` | `internal_springs`, `internal_springs_improved` | High Durability Internal Springs, Improved Internal Springs; only one of the two fits at a time | |
| `Special` | `trigger_group` | Tuned Trigger Group | |
| `Special` | `match_barrel` | Match Grade Barrel | |
| `Special` | `pistol_switch` | Pistol Auto Sear | `printed_gun`, `handmade_pistol`, `heavy_handmade_pistol`, `glock_receiver` |
| `Special` | `ammo_display` | Ammo Display | |
| `Special` | `grip_gel` | Tactile Memory Grip Gel | |

The IDs under "Only fits" are the ones you can write in `fits_as`: `printed_gun` Liberator, `handmade_pistol` Nestfire Compact, `heavy_handmade_pistol` Ironcraft 10, `glock_receiver` Sentinel Mk. III, `smg` Peacemaker, `shotgun` Rampart, `double_barrel_shotgun` Double Barrel Shotgun, `decker_smg` Decker Heavy SMG, `stinger_smg` Stinger SMG.

Enemies do not fit attachments made by mods.

## Reference: register_with_config

Registers a function that works out gun numbers from The Long Night's settings.

```csharp
register_with_config(string source, Action<Func<string, object>, Action<string, Dictionary<string, object>>> callback)
```

| Parameter | What to write |
|---|---|
| `source` | Your mod ID |
| `callback` | Your function. The first parameter, `read(name)`, returns a setting, or `null` if there is none by that name; the second, `add(itemId, fields)`, registers a gun |

- **Registering twice**: a mod has one such function, and the last one replaces the earlier. Put all your guns in the same function.
- **`source` inside `add`**: optional. If you write it, it must match the one outside, or the whole call is refused.
- **If the function fails**: none of the guns it registers count this time, and it is logged. Guns registered with `register_gun` are not affected.
- **To just read a number**: use `read_config`, see [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md).

## Troubleshooting

The Long Night writes the reason in `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `登记枪` (register gun) and for your item ID. The log is in Chinese; the table gives each line with its meaning. `枪` stands for the item ID and `栏` for the field name.

When registering:

| Log line | Why | What to do |
|---|---|---|
| `[登记枪] 枪 的 栏：给的是 XX，没有这一栏，不收` (no such field, refused) | The field name is misspelled | Compare it with the tables above. The other fields still count |
| `[登记枪] 枪 的 栏：给的是 1.5，要整数` (needs an integer) | You wrote a decimal or text | Write an integer |
| `[登记枪] 枪 的 栏：给的是 0，至少 1` (at least 1) | Below the minimum, so the field is refused | Stay within the range in the table |
| `[登记枪] 枪 的 栏：给的是 200，最多 99，照 99 算` (at most 99, counted as 99) | Above the maximum | Stay within the range in the table |
| `[登记枪] 枪 的 栏：给的是 1，要 true 或 false` (needs true or false) | You wrote a number for a bool | Write `true` or `false` |
| `[登记枪] 枪 的 gun_class：给的是 "riffle"，只收 pistol、smg、shotgun、rifle、sniper、mg` (only these are accepted) | The word is misspelled | Use one from the list |
| `[登记枪] 枪 的 source：没写，照收，记在 模组 名下；请作者补上` (no source, accepted and filed under that mod) | A `register_gun` call has no `source`. If the caller cannot be identified, the line ends with `认不出是哪个模组登的` | Write your mod ID |
| `[登记枪] 枪 的 source：缺了或和登回调时的不一样，整行不收` (source missing or different, whole call refused) | The `source` in `add` differs from `register_with_config`, or `source` is empty or not a string | Write your mod ID |
| `[登记枪] 枪 的 source：nightrun 是长夜自己的名字，不收` (nightrun is The Long Night's own name, refused) | `source` is set to `nightrun` | Write your own mod ID |
| `[登记枪] 缺物品 id 或栏目表，不收` (item ID or fields missing, refused) | The item ID is empty or the dictionary is `null` | Pass both |
| `[登记枪] 枪：打着仗不能登记，不收` (cannot register during a run, refused) | Too late, the player is already in a room | Move it to `ModHook.OnModItemDirectoryInit` |
| `[登记枪] 枪 的 modes：给的是 …，要字符串数组` (needs an array of strings) | You passed a `List<string>` | Write `new[] { "Single" }` |
| `[登记枪] 枪 的 modes：没有登过射击模式 XX，这把枪上没有这一档` (mode not registered, the gun does not have it) | The mode name is misspelled, the case is wrong, or registering the mode failed | Use the table in [Change the fire modes](#change-the-fire-modes) |
| `[登记枪] 枪 的 modes：XX 每发扣 3 颗，弹匣只有 2，这把枪上没有这一档` (spends 3 rounds per shot, the magazine holds 2) | Each shot of the mode needs more rounds than the magazine holds | Raise `magazine` or lower `rounds` in the mode |
| `[登记枪] 枪 的 suppresses：modes 里没有 Single，不能选单发的枪不算主动压制，这一栏不起作用` (no Single in modes, so this field does nothing) | A gun without Single cannot suppress | Add `Single` to `modes` or remove `suppresses` |
| `[登记枪] 枪 的 gun_class：12 号口径一律霰弹枪、榴弹发射器不分类别，不收` (12 gauge is always a shotgun, grenade launchers have no class, refused) | These two calibers cannot change class | Remove `gun_class` or change the caliber |
| `[登记枪] 枪 的 shots_base：霰弹枪、榴弹发射器一次一枪，不收` (they fire once per use, refused) | They only fire once per use | Remove `shots_base` |
| `[登记枪] 枪 的 pierce：霰弹枪、榴弹发射器不收` (not for shotguns and grenade launchers) | These guns do not pierce | Remove `pierce` |
| `[登记枪] 枪 的 pierce：给的是 …，没有 XX 这一项，不看它` (no such field, ignored) | A wrong field name inside `pierce` | See [Reference: pierce](#reference-pierce) |
| `[登记枪] 枪 的 栏：别的模组 盖掉了 yourmod 登的` (another mod overrode yours) | Another mod wrote the same field and its value is used | Not an error. If both of you need it, talk to that author |
| `[登记枪] 枪 登记了，物品目录里没认出这把枪（没有这件物品，或者它没有原版的枪那几个标签）` (registered, but no such gun was recognized) | The item ID is wrong or the gun is incomplete | Check [How The Long Night recognizes your guns and ammo](#how-the-long-night-recognizes-your-guns-and-ammo) |

When letting enemies carry the gun:

| Log line | Why | What to do |
|---|---|---|
| `[登记枪] 枪 的 pool_base：给的是 …，要 caliber（整数）和 stats（6 个整数）` (needs caliber, an integer, and stats, 6 integers) | One is missing, or `stats` does not have exactly 6 | Write both; `stats` is an `int[]` |
| `[登记枪] 枪 的 pool_base：给的是 …，不认识的口径 3080，这把枪没有底子` (unknown caliber, the gun has no pool_base) | You used your own new caliber in `pool_base`, so all of it is refused | Use a built-in caliber with similar numbers, such as 762 |
| `[登记枪] 枪 的 pool_base：给的是 …，不认识的槽 rail，丢掉` (unknown slot, dropped) | The slot name is wrong; case matters | Write `Rail` |
| `[登记枪] 枪 的 pool_base：给的是 …，不认识的配件 XX，丢掉` (unknown attachment, dropped) | The attachment ID is wrong, or it comes from a mod | Use the table in [Reference: pool_base](#reference-pool-base) |
| `[登记枪] 枪 登了底子，物品目录里没有这件，敌人不拿它` (has pool_base but no such item, enemies do not carry it) | There is no item with the ID you registered | Make the ID in `dir.Add` and here the same |
| `[登记枪] 枪：登成了敌人打不出的样子，敌人手里照长夜自己的造` (enemies could not fire it, so they use The Long Night's own version) | You changed a vanilla gun that some enemies always carry so that it runs on cells or does no damage | Nothing to fix. Enemies keep the original |
| `[登记枪] 枪 的 name_key：字表里没有 XX，写物品自己的名字` (key not found, the item's own name is used) | The key is not in your localization table | Add it to `Localization/zh.csv` and `en.csv` |

When changing pictures with `look`:

| Log line | Why | What to do |
|---|---|---|
| `[登记枪] 枪 的 look：给的是 …，要 Func<Dictionary<string, object>, string>` (that function type is required) | What you wrote is not such a function | Write it as above, with `(Func<Row, string>)` in front |
| `[登记] yourmod 的 枪 的 look：出错，画原来的图：…` (the function failed, the original picture is drawn) | Your function threw an exception; its name follows | Usually a wrong key name or a cast to the wrong type |
| `[外观] 枪 的图没缩成：拿不到图（yourmod:XX），画原来的图` (picture not found, the original is drawn) | There is no such picture | Check that the file name in `Textures/Items/` matches |

When using `register_with_config`:

| Log line | Why | What to do |
|---|---|---|
| `[登记枪] yourmod 读的配置 XX 没有` (no such setting) | The setting name is wrong | Check spelling and case |
| `[登记枪] yourmod 照配置登枪的回调出错，它登的这几行不算：…` (the function failed, its guns do not count) | Your function threw an exception; its name follows | Usually `null` cast to `int`. Fix the setting name first |
| `[登记枪] 枪：照配置登的回调里只能用传进来的那个登记函数，不收` (use only the function passed in, refused) | You called `register_gun` inside the function | Use `add` instead |
| `[登记枪] 照配置登枪的回调里又来查枪，这一次照长夜自己登的给` (gun looked up inside the function, answered with The Long Night's own entries) | You called `gun_stats` inside the function | Do not look guns up here |
| `[登记枪] yourmod 的登记函数过期了，不收 枪` (the add function has expired, refused) | You kept `add` and used it after the function ended | Use it only inside the function |

For tags and calibers, search for `装备` (equipment):

| Log line | Why | What to do |
|---|---|---|
| `[装备] 枪 的 nightrun.gun_class 是 "XX"，不认识，按默认分类` (unknown, default class used) | The word is misspelled | Use one from [Reference: tags](#reference-tags) |
| `[装备] 枪 的 nightrun.gun_barrels 是 5，只认 2 到 4，不起作用` (only 2 to 4, no effect) | Out of range | Write 2 to 4 |
| `[装备] 枪 的 nightrun.gun_barrels 是 2，这把不是霰弹枪，不起作用` (not a shotgun, no effect) | It only works on shotguns | Add `nightrun.gun_class` set to `shotgun` |
| `[装备] 子弹 带弹药标签但读不出：口径 0 弹种 XX，不算备弹` (caliber or ammo type unreadable, not counted as ammo) | The caliber is outside 1 to 999999, or the ammo type is not one of the four words | See [Ammo](#ammo) |
| `[装备] 物品 挂的口径数有坏值，已纠正：…` (bad caliber numbers, corrected) | A negative number, or an optimal range below 1 | Fix what the line lists |
| `[装备] 物品 的 nightrun.caliber_as 是 9，不是能指的口径（22、10、45、12、762、556、50），不认` (not one of the calibers you can copy, ignored) | Only these seven values work | Use one of them |
| `[装备] 口径 3080 另有 子弹 声明了不一样的数（…），照先见到的（…）` (another ammo item has different numbers for this caliber, the first one seen is used) | Two ammo items give the same caliber different numbers | Make them the same; if the other one is from another mod, change your number |

No error in the log, but something is off:

| What you see | Why |
|---|---|
| No "[Night Run]" in the tooltip | The Long Night is not enabled, or the gun is missing a tag |
| `caliber_range` or `caliber_noise` changes nothing | There is no `caliber_damage`, or you used `SetFloat` |
| You changed `shot_ap` but the AP cost is the same | The gun fires only 1 shot at a time; change `single_ap` |
| You wrote `Triple` but there is no 3-Round Burst | The gun cannot fire 3 shots per use; raise firepower or `shots_base` |
| `one_hand` is `true` but it still takes two hands | The gun is 7 tiles or longer, or has `nightrun.gun_long` |
| Enemies never carry your gun | Its combat score is outside the range they pick from, see [Who carries it](#who-carries-it) |
| Without `pool_base`, you changed `InitGun` but enemies still use the old numbers | The Long Night saves what it recognized last time. Quit the game, delete `foreign_gun_cache.txt` next to the log, and start again |
