# Add-on Guide

This guide is for authors who want their mod to work with Probably Stolen: The Long Night: bring your guns on a Night Run, or add new fire modes, modifiers and sites.

Written for The Long Night 0.3.10.1 (interface version 11).

## What do you want to do?

| Goal | Code needed? | Page |
|---|---|---|
| Start from zero and see a gun of your own | Yes, about ten minutes | [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md) |
| Let existing guns, ammo and magazines come along on a Night Run | Usually nothing to do | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Change a gun's Night Run damage, costs or class, or add a caliber | Tags, or registering | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Let enemies carry your gun | Registering | [Let enemies carry your gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#let-enemies-carry-your-gun) |
| Add melee weapons, armor plates or throwables | Tags | [Melee, Plates and Throwables](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Melee,_Plates_and_Throwables.md) |
| Give a gun a new way to fire | Registering | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md) |
| Change hit chance, damage or AP, apply a state, or act at a certain moment | Registering | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| Add a site to the objective board | Registering | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) |
| Make an enemy for your own site, or a new kind of attack | Registering | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) |
| Let your own code decide how enemies fight each turn | Registering | [Let your code decide how enemies fight](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#let-your-code-decide-how-enemies-fight) |
| Add a companion, pet or machine, controlled by the player or acting by itself | Registering | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md) |
| Make your enemies and allies move limb by limb, and write motions of your own | Register | [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md) |
| Add a rat trait, inherited or grown from food | Registering | [Give rats new traits](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits) |
| Give an item an upgrade tree, or add upgrades and parts to the turret | Registering | [Upgrade Trees and Turret Parts](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Upgrade_Trees_and_Turret_Parts.md) |
| Make hold-W explanations for your guns and buttons | Registering | [Ponder](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Ponder.md) |
| Keep some items when the player goes down, for example in a hidden pouch | Registering | [Keep items when the player goes down](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#keep-items-when-the-player-goes-down) |
| Read a gun's Night Run numbers, or find out whether the player is on a Night Run | Queries | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md) |
| Find out why a registration did nothing | | [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md) |
| Ask for something that is not here | | [Versions and Requests](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md) |

## Three ways to connect

You can combine all three.

**Do nothing**: The Long Night recognizes guns, ammo, melee weapons and armor plates made the vanilla way.

**Add a tag**: in the item's factory function, add a tag that starts with `nightrun.`. This line makes The Long Night treat the gun as a rifle:

```csharp
item.ModifyTag("nightrun.gun_class", t => t.Enable().SetString("rifle"));
```

Without The Long Night, tags do nothing and cause no errors.

**Register**: hand The Long Night a table from code. These lines raise the gun's Night Run damage to 1.5 times:

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
if (gun != null) gun("yourmod.rifle", new Row { { "source", "yourmod" }, { "damage_pct", 150 } });
```

`Row` is short for `Dictionary<string, object>`. Declare it at the top of the file: `using Row = System.Collections.Generic.Dictionary<string, object>;`. The whole guide uses it.

## How registering works

`ModHelper.Lookup` is part of the game. It gets a function that another mod has made public. Every registration takes the same three steps:

1. Get The Long Night's function with `Lookup`, for example `"register_gun"`.
2. Check for `null`. It is `null` when the player does not have The Long Night, or has an old version. Skip the rest in that case.
3. Hand it an ID and a table.

Register inside `ModHook.OnModItemDirectoryInit`. It is called once, the first time a store loads after the game starts. All mods are loaded by then, so load order does not matter. Loading a save later does not call it again, and registrations stay in effect until the game closes.

## Requirements

- **No reference to The Long Night's files**, and no permissions to declare for registering. Registering uses only types that come with .NET and the game.
- **Whether to list it as a prerequisite**: if your mod works without The Long Night, do not. If it only adds things to The Long Night, you may, and the mod menu will then tell players who do not have it.
- **Mod ID**: `source` in a registration must match the ID in `manifest.xml` exactly. The Long Night uses it to find your localization table and icons, and to remove your registrations when the player disables your mod.

## Sample mod

The public repository has a mod that builds as is: [sample_mod](https://github.com/Eric-szh/nightrun/tree/main/sample_mod). It registers a gun, a fire mode, a site, an enemy and an ally. The examples in this guide are in its `Examples` folder, and all of them compile.

# Your First Gun

By the end of this page you will have a rifle of your own in your store, fire it on a Night Run, and raise its damage. It takes about ten minutes.

You start from the sample mod, not from an empty project.

## Before you start

- The game, with The Long Night 0.3.7 or later.
- The [.NET SDK](https://dotnet.microsoft.com/download) 8.0 or later.
- A save you use for testing.

## Step 1: Download the sample and build it

1. Open the [public repository](https://github.com/Eric-szh/nightrun), click Code, then Download ZIP, and extract it.
2. Open a command line in the `sample_mod` folder and run:

```text
dotnet build -c Release
```

If the game is not in the default install folder, add its location:

```text
dotnet build -c Release -p:Game="D:\SteamLibrary\steamapps\common\Probably Stolen"
```

If it ends with "0 Error(s)" and `sample_mod` now has a `build` folder, this step worked.

## Step 2: Install it

1. In the game folder, under `Mods`, create a folder named `YourMod`.
2. Copy everything from `build` into it. `YourMod` should now look like this:

```text
Mods\YourMod\
    YourMod.dll
    manifest.xml
    Localization\zh.csv, en.csv
    Textures\Items\tap.png, depot_card.png
```

3. Start the game and click "Mods" in the main menu. Select The Long Night Sample Mod in the list on the left and click "Activate". The Long Night must be activated too.
4. Restart the game.

If you load a save now, the gun is not in your store yet. It is registered, but nothing sells or drops it. The next step gives you one.

## Step 3: Put one in your store

`Examples\TestGun.cs` in the sample has a function that puts a gun in your inventory after a save loads:

```csharp
internal static void PutInStore()
{
    ModHook.OnGameLoadedLate += () =>
    {
        GameItem gun = ModHelper.SpawnItem("yourmod.rifle");
        if (gun != null) ModHelper.MoveItemToInventory(gun);
    };
}
```

Open `SampleMod.cs`, find this line in `Init`, and delete the `//` at the start to switch it on:

```csharp
// TestGun.PutInStore();    // For testing: puts one in your store after loading
```

Build again, copy the contents of `build` again, restart the game and load your test save. You do not need to activate the mod again. The gun needs a free 2×3 space in your inventory; without one, nothing appears. Your inventory now has a "Sample Rifle". It looks like a book because the sample borrows a vanilla sprite.

Point at it. The tooltip has a "[Night Run]" line that says "87%  Shots 3  Damage 55": hit chance, rounds per attack and damage per round. That line means The Long Night recognizes the gun.

Every load adds one more rifle. Put the `//` back when you are done testing.

## Step 4: Take it on a Night Run

1. After closing the store, start a Night Run, put the Sample Rifle in a hand slot, choose a site and set out.
2. In a room with enemies, click the mode button beside the gun on the right. It cycles through Single, Double tap (the icon with two bullets) and Burst.
3. Point at an enemy to see the hit preview, then click again to fire.

## Step 5: Change a number

Open `SampleGun.cs` and find where the gun is registered:

```csharp
gun(Rifle, new Row
{
    { "source", "yourmod" },
    { "gun_class", "rifle" },
    { "one_hand", false },
    { "damage_pct", 110 },
```

`damage_pct` multiplies the damage by that percentage. A 7.62 round does 50, and 110% of that is the 55 you saw in step 3. Change it to 150, then build, copy and restart. The tooltip now shows 75.

## Step 6: Make it yours

- Replace `yourmod` with your mod ID in every file: the code, `manifest.xml` and both localization tables. Use only lowercase letters, digits and underscores.
- `YourMod` is the assembly name. If you change it, change it in `SampleMod.csproj`, `manifest.xml` and every `.cs` file together.
- `Create` decides what the gun is: sprite, name, caliber, stats, attachment slots and price, the same way vanilla guns are made.
- Delete the examples you do not need. The site is in `GuideSite.cs`, and the `Examples` folder is only for reference. Keep `FireContext.cs`, because fire modes use it.

## If it did not work

| What you see | What to do |
|---|---|
| The build cannot find `Assembly-CSharp` | The game location is wrong. Add `-p:Game=` as in step 1 |
| The sample is not listed under "Mods" | `manifest.xml` must sit directly in `Mods\YourMod\`, not one folder deeper |
| No gun in the inventory | The mod is not activated, the game was not restarted after a change, or the inventory is full |
| The gun is there, but the tooltip has no "[Night Run]" part | The Long Night is not activated, or is older than 0.3.7 |
| A changed number has no effect | `Mods\YourMod\YourMod.dll` is still the old one. Copy it again and restart |

If none of these help, see [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md).

## Next

- [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md): the other numbers, and how to let enemies carry your gun.
- [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md): how "Double tap" is written.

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

# Melee, Plates and Throwables

Make your melee weapons, armor plates and throwables work on a Night Run. Melee weapons and armor plates are available from The Long Night 0.3.2, throwables from 0.3.3.

**When to use it**: you want players to take your item on a Night Run and swing it, wear it or throw it. None of the three needs registering. A few lines in the item's factory function are enough.

**When not to**: for guns and ammo, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

**What you get**: point at the item in your store and its tooltip ends with a "[Night Run]" section that lists its Night Run numbers.

| What you make | How The Long Night recognizes it | Where its numbers come from |
|---|---|---|
| [Melee weapon](#melee-weapons) | The item type `MELEE_WEAPON` | Base value, size and condition, or tags that set them directly |
| [Armor plate](#armor-plates) | Vanilla `ArmorHelper.InitArmorPlate` | Vanilla `ArmorHelper.InitArmorItem` |
| [Throwable](#throwables) | The tag `nightrun.throw` | Tags |

Every factory function below has to be added to the item directory, inside `ModHook.OnModItemDirectoryInit`:

```csharp
private static void AddItems(ModItemDirectory dir)
{
    dir.Add("yourmod.knife", Knife);
    dir.Add("yourmod.plate", Plate);
    dir.Add("yourmod.grenade", Grenade);
}
```

If you have never made an item, start with [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md). It covers building, installing and putting one in your store. The examples on this page are in [ItemExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/ItemExamples.cs) in the sample mod.

## Melee weapons

### The shortest example

```csharp
private static GameItem Knife()
{
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.knife");
    item.SetSpriteAndShapeFromMod("yourmod", "knife");    // Textures/Items/knife.png, 80×16 pixels, takes 5×1 tiles
    item.name = ModHelper.GetLocalized("yourmod", "knife_name");
    item.SetGameItemType("WEAPON");
    item.SetGameItemType("MELEE_WEAPON");                 // This is what The Long Night looks for
    item.EnableTag("BLADE_ITEM_TAG");                     // A blade; without this line it is blunt
    item.SetValue(115);                                   // The price in the store; The Long Night sets the damage from it too
    return item;
}
```

The Long Night works out damage from the price you give `SetValue`.

**How to check**: point at it in your store. The tooltip should say "[Night Run] Blade: Damage 32". That is the number for this knife without a condition; the next section shows where it comes from. If the tooltip is cut short, hold Left Shift.

### Where the damage comes from

Take the knife above: a blade, 5×1 tiles, base value 115. Now give it Excellent condition:

```csharp
var excellent = ItemFeatureList.EquipmentCondition.Excellent;    // Excellent
item.AddItemFeature(ItemFeatureList.EquipementConditionFeature(excellent));
```

1. **Kind**: a blade shorter than 7 tiles does 28 to 36 damage.
2. **Base value**: 45 or less gives the lowest number, 28. 185 or more gives the highest, 36. 115 is exactly halfway, so 32.
3. **Condition**: Excellent adds 15%, so 32 becomes 37.

A heavy strike with it costs 2 AP and does 37 damage. A light strike costs 1 AP and 1 stamina and does 60%, about 22.

The same value and condition with a different image size:

| Size | What it becomes | No condition | Excellent |
|---|---|---|---|
| 5×1 | Blade | 32 | 37 |
| 7×1 | Blade, Heavy | 43 | 49 |
| 7×2 | Blade, Heavy, Two-handed | 53 | 61 |
| 10×1 | Blade, Heavy, Long | 43 | 49 |

### Common recipes

**Set the damage yourself, whatever the value**

```csharp
item.ModifyTag("nightrun.melee_class", t => t.Enable().SetString("blade"));
item.ModifyTag("nightrun.melee_damage", t => t.Enable().SetInt(42));
```

Without a condition, each hit does 42. A condition still multiplies it: Good adds 5%, which makes 44. Mods the player fits to the weapon change it too.

**Add an effect**

```csharp
item.EnableTag("nightrun.melee_nimble");     // Light
item.EnableTag("nightrun.melee_silence");    // Whoever it hits cannot call out
```

This knife gets +5 melee hit, and its light strikes do 80% damage. An enemy it hits who is still standing cannot call for help or warn others in that room.

**A shorter spear**

```csharp
item.EnableTag("BLADE_ITEM_TAG");
item.EnableTag("nightrun.melee_long");       // Long
```

It reaches one tile further even though the image is under 10 tiles long. It cannot reach through a wall.

### Reference: how a weapon is recognized

| What it looks at | Result |
|---|---|
| The item type includes `MELEE_WEAPON` and the item is not a gun | It is a melee weapon |
| It has `nightrun.melee_class` | Blade or blunt, as the tag says |
| It does not, but has vanilla `BLADE_ITEM_TAG` or `MELEE_SHARP_WEAPON_TAG` | Blade |
| It has neither | Blunt |
| A blade 7 tiles long or more | Also Heavy |
| 7 tiles long or more and at least 2 tiles wide | Also Two-handed |
| 10 tiles long or more | Also Long |

Length is the larger of width and height, so it does not matter which way you draw it.

### Reference: damage

| Kind | Base value 45 or less | Base value 185 or more |
|---|---|---|
| Blade | 28 | 36 |
| Blade, Heavy | 40 | 45 |
| Blade, Two-handed | 50 | 55 |
| Blunt | 20 | 26 |
| Blunt, Two-handed | 30 | 36 |

Between 45 and 185 the damage scales with the base value and is rounded.

| Condition | Damage | Dodge |
|---|---|---|
| New, Excellent | +15% | +5 |
| Good | +5% | +2 |
| Fair | −8% | −3 |
| Poor | −15% | −5 |
| No condition | No change | No change |

### Reference: blade and blunt

| | Blade | Blunt |
|---|---|---|
| On a hit | 30% chance to make the target bleed, except Heavy blades | Pain rises by 2 times the damage; for blades it is 1 time |
| Whoever it takes down | Goes down bleeding | Is knocked out |
| Armor piercing: how much of the target's Protection and Efficiency is ignored | 10% | 0% |
| Tear: how much Durability the target's armor loses per hit | 4 | 8 |
| Style: the higher, the more often it crits | 25, or 50 when Heavy | 15, or 50 when Two-handed |

- **Style** also gets 20% of the base value. The knife in the example has 25 + 23 = 48.
- **Dodge**: a melee weapon in hand gives 5 dodge, and 5 more from a base value of 100. With 5 more from Excellent, the knife in the example gives 15.
- **Drawing it during a Night Run** costs no AP, or 1 AP for a Two-handed weapon.

### Reference: the four traits

| Trait | What it does |
|---|---|
| Light | Melee hit +5, dodge +5, light strikes do 80% damage |
| Heavy | Melee hit −5, dodge −5, armor piercing +25%, tear times 1.5. Adds the Knockback skill: 2 AP and 1 stamina, and a hit pushes the target back one tile, or adds 20 pain if something blocks the way |
| Two-handed | The other hand cannot hold anything |
| Long | Reaches one tile further, but not through a wall |

### Reference: melee tags

All of them are optional. The Long Night follows the tags you set and uses the rules above for the rest.

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.melee_class` | String `"blade"` or `"blunt"` | Follows the vanilla blade tags | Blade or blunt. Any other word counts as left out |
| `nightrun.melee_damage` | Integer, 1 or more | Follows the base value | Damage per hit, with no upper limit. 0 or a negative number counts as left out |
| `nightrun.melee_bleed` | Enabled | Follows blade or blunt | 30% chance to make the target bleed |
| `nightrun.melee_pain` | Enabled | Follows blade or blunt | Pain rises by 2 times the damage |
| `nightrun.melee_nimble` | Enabled | Off | Light |
| `nightrun.melee_heavy` | Enabled | Follows the size | Heavy. A blade moves to the Heavy damage row |
| `nightrun.melee_two_hand` | Enabled | Follows the size | Two-handed. The weapon moves to the Two-handed damage row |
| `nightrun.melee_long` | Enabled | Follows the size | Long |
| `nightrun.melee_silence` | Enabled | Off | An enemy it hits who is still standing cannot call for help or warn others in that room |
| `nightrun.melee_link` | Enabled | Off | Links the enemy it hits to the nearest other enemy within 2 tiles, until the end of the player's next turn. When the player takes health from one, the other loses half as much. Since 0.4.3 |

- **For "Enabled" tags**, write `item.EnableTag("…")`. For tags with a value, write `item.ModifyTag("…", t => t.Enable().SetInt(42))`, and do not leave out `Enable()`.
- **Tags can add a trait but not remove one.** A blade 7 tiles long is always Heavy. To avoid that, make the image shorter.
- **Effects such as shock and shoving** belong to a few weapons The Long Night knows. There is no tag for them.

### Reference: mod slots

Like vanilla knives, your weapon opens a mod window when the player double-clicks it in the store.

| Condition | Slots |
|---|---|
| Base value 45 or less | 1 |
| Base value above 45 | 2 |
| New or Excellent condition | At least 3 |
| Two-handed | 2 more |

- If double-clicking your item already opens a window of its own, it gets no mod slots.
- The first time your mod is installed, the slots appear after a short wait in the store.

## Armor plates

A plate goes straight into a Night Run Armor slot, or into The Long Night's Armada EDC Armor Vest. The player can wear only one plate across the two Armor slots.

### The shortest example

```csharp
private static GameItem Plate()
{
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.plate");
    item.SetSpriteAndShapeFromMod("yourmod", "plate");    // 48×48 pixels, takes 3×3 tiles
    item.name = ModHelper.GetLocalized("yourmod", "plate_name");
    // Durability 100, efficiency 20, mitigation 0, protection 1, resilience 0, accuracy -5, dodge -5
    ArmorHelper.InitArmorItem(item, 100, 20, 0, 1, 0, -5, -5);
    ArmorHelper.InitArmorPlate(item);                     // This is what The Long Night looks for
    item.SetValue(150);
    return item;
}
```

**How to check**: point at it in your store. The tooltip should say "[Night Run] In an Armor slot: Protection 15, Efficiency 30%".

**What it does to a hit**: at full Durability, take a hit of 35. Protection removes 15 and leaves 20. Efficiency removes 30% of that and leaves 14. Those 14 come out of temporary HP: the plate's 10 first, then 4 of the 30 that medium armor adds. Health does not drop.

### Reference: the seven numbers on a Night Run

`InitArmorItem` takes them in this order:

| Position | What it is | On a Night Run |
|---|---|---|
| 1 | Durability | Used as is. Every hit lowers it, and Protection and Efficiency shrink with what is left |
| 2 | Efficiency | Times 1.5, the percentage taken off each hit. 20 becomes 30%. All worn pieces together stop at 75% |
| 3 | Mitigation | Not used |
| 4 | Protection | Times 15, a fixed amount taken off each hit. 1 takes off 15 |
| 5 | Resilience | Not used |
| 6 | Accuracy modifier | Only negative numbers count. −5 takes 5 points off the wearer's hit chance, shooting or striking |
| 7 | Dodge modifier | Only negative numbers count. −8 takes 8 points off the wearer's dodge. If there is not enough dodge to take from, the shortfall is added to the hit chance of anyone attacking the wearer. It also decides the weight, see below |

The dodge modifiers of all worn pieces add up to a weight tier:

| Total | Tier | What it does |
|---|---|---|
| −3 to 0 | Light | No effect |
| −7 to −4 | Medium | Cannot Sprint. Adds up to 30 more temporary HP in each room |
| −8 or lower | Heavy | Cannot Sprint or dodge, moves slower and is easier to notice. Cannot be pushed, and takes half pain |

The plate in the example has −5, so it is medium armor on its own.

The Long Night's own plates, for comparison:

| Plate | Durability | Efficiency | Protection | Accuracy | Dodge |
|---|---|---|---|---|---|
| Light | 80 | 10 | 0 | −2 | −2 |
| Standard | 100 | 15 | 0 | −5 | −5 |
| Special | 125 | 18 | 1 | −2 | −3 |
| Heavy | 150 | 20 | 3 | −6 | −8 |

### How your plates differ from The Long Night's

- **Temporary HP** is always 10, less when Durability is not full. The Long Night's plates give 10 to 20.
- **Price** does not drop with Durability.
- **Repairs** work the same: with a metal ingot in the store; during a Night Run only while you are at a rest room.
- **A vest of your own** does not fit an Armor slot. Only plates do.

## Throwables

### The shortest example

```csharp
private static GameItem Grenade()
{
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.grenade");
    item.SetSpriteAndShapeFromMod("yourmod", "grenade");
    item.name = ModHelper.GetLocalized("yourmod", "grenade_name");
    item.SetValue(80);
    item.ModifyTag("nightrun.throw", t => t.Enable().SetString("blast"));      // It explodes
    item.ModifyTag("nightrun.throw_damage", t => t.Enable().SetInt(75));       // 75 damage where it lands
    return item;
}
```

Only the `nightrun.throw` line is required.

**In play**: the player carries it in the backpack or pockets, double-clicks it, picks a landing tile and throws. Each throw uses up one.

**How to check**: point at it in your store. The tooltip should say "[Night Run] Throw: blast hits the 3×3 area".

### The four effects

| `nightrun.throw` | Effect | May the thrower be in the area? |
|---|---|---|
| `"blast"` | Explosion. Full damage on the landing tile, a third less for each ring outward. The whole room hears it | No |
| `"flash"` | Flash. Stuns everyone in the area. Heard within 6 tiles | No |
| `"smoke"` | Smoke. Blocks sight but not movement, and makes no sound | Yes |
| `"noise"` | Lure. Of the people within 3 tiles who hear it and have not noticed the player, the nearest one turns to look | Yes |

- **Blast**: with 60 damage, the landing tile takes 60, the next ring 40 and the ring after that 20. People behind a wall are not hurt. A target may dodge and take half, and armor works as usual.
- **Flash**: people behind a wall are not affected.
- **Blast and flash do not pick sides.** Allies in the area are affected too, but not the thrower.
- **Smoke**: when someone who has not noticed the player sees the smoke go up, alert rises by 2 to 4.
- **Lure**: alert rises by 1 to 2, even if nobody hears it.
- **Through a wall**, sound carries half as far.

The landing tile cannot be a wall, a gap or a closed door, and there cannot be a wall between it and the player.

### Common recipes

**A big bomb with a short throw**

```csharp
item.ModifyTag("nightrun.throw", t => t.Enable().SetString("blast"));
item.ModifyTag("nightrun.throw_damage", t => t.Enable().SetInt(90));
item.ModifyTag("nightrun.throw_radius", t => t.Enable().SetInt(2));        // 5×5 tiles
item.ModifyTag("nightrun.throw_range", t => t.Enable().SetInt(4));         // Up to 4 tiles away
item.ModifyTag("nightrun.throw_ap", t => t.Enable().SetInt(2));
item.ModifyTag("nightrun.throw_stamina", t => t.Enable().SetInt(1));
```

It costs 2 AP and 1 stamina. The landing tile takes 90, the next ring 60 and the outer ring 30. The area is 5×5, so the player has to be at least 3 tiles from the landing tile.

**A flash that stuns for one turn**

```csharp
item.ModifyTag("nightrun.throw", t => t.Enable().SetString("flash"));
item.ModifyTag("nightrun.throw_rounds", t => t.Enable().SetInt(1));        // Stuns for 1 turn
```

**Smoke that lasts**

```csharp
item.ModifyTag("nightrun.throw", t => t.Enable().SetString("smoke"));
item.ModifyTag("nightrun.throw_rounds", t => t.Enable().SetInt(5));        // The smoke stays for 5 turns
```

**A noise maker you can throw far**

```csharp
item.ModifyTag("nightrun.throw", t => t.Enable().SetString("noise"));
item.ModifyTag("nightrun.throw_range", t => t.Enable().SetInt(8));
```

### Reference: throwable tags

All except `nightrun.throw` are optional. Write every number with `SetInt`. A number outside its range is moved to the nearest limit, and the log gets a line about it.

| Tag | Type | If left out | What it does |
|---|---|---|---|
| `nightrun.throw` | String, one of the four above | Required | Which effect. Lowercase |
| `nightrun.throw_damage` | Integer 10 to 90 | 60 | Damage on the landing tile. Only `blast` uses it |
| `nightrun.throw_range` | Integer 1 to 8 | 6 | How many tiles it can be thrown |
| `nightrun.throw_radius` | Integer 0 to 2 | 1 | Area: 0 is the landing tile, 1 is 3×3, 2 is 5×5. `noise` does not use it |
| `nightrun.throw_rounds` | Integer, 1 to 2 for `flash`, 1 to 5 for `smoke` | 2 for `flash`, 3 for `smoke` | How many turns the stun or the smoke lasts |
| `nightrun.throw_ap` | Integer 1 to 3 | 1 | AP cost |
| `nightrun.throw_stamina` | Integer 0 to 3 | 0 | Stamina cost |

- **For blast and flash, `throw_range` must be larger than `throw_radius`.** The thrower may not stand in the area, so a grenade with range 2 and radius 2 can never be thrown. The log does not warn you.
- **Each item ID is read once.** The first numbers read stay in use until the game closes.
- **At most 8 kinds** count, across all mods together.
- **Guns and melee weapons** do not become throwables with this tag.
- **Enemies** do not use them.

## Dragging another item onto a melee weapon or armor

Say you made a whetstone that is dragged onto a knife. Do it the vanilla way: set `mayThisTargetItemFunc` and `canThisTargetItemFunc` on the whetstone. The Long Night does not interfere. Version 0.3.4.1 and older blocked it.

## Troubleshooting

Melee weapons and plates write nothing to the log. Use this table:

| What you see | Why |
|---|---|
| The tooltip has no "[Night Run]" section | A melee weapon without `SetGameItemType("MELEE_WEAPON")`, or a plate without `InitArmorPlate`. For throwables, see the log below |
| You added a tag and the number did not change | `Enable()` is missing, or an integer was written with `SetString` or `SetFloat`. Use `SetInt` |
| You changed the code and the one in your store did not change | Items already in the save keep their old tags and values. Get a new one |
| A knife says "Blunt" | It has no `BLADE_ITEM_TAG`, or `nightrun.melee_class` holds a wrong word |
| Every landing tile for a grenade is too close | `throw_range` is not larger than `throw_radius` |

Throwables write to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `投掷物`. The log is in Chinese. In this table `物品` stands for your item ID.

| Log line | Why | What to do |
|---|---|---|
| `[投掷物] 认到别的 mod 的 物品（名字）：blast，扔 默认 格…` (found this item from another mod: blast, default throw range…) | It was recognized. The numbers you set follow; those you left out show as 默认 (default) or 0 | Nothing |
| `[投掷物] 物品：nightrun.throw 写的 "Blast" 认不出（只认 blast、flash、smoke、noise），不当投掷物` (unknown effect, not a throwable) | The effect name is misspelled or has capital letters | Copy it from the table |
| `[投掷物] 物品：nightrun.throw_range 写的 12 超出 1 到 8，按 8 算` (12 is outside 1 to 8, using 8) | The number is out of range | Move it into the range. The item still works |
| `[投掷物] 物品：别的 mod 的投掷物超过 8 种，这一种不认` (more than 8 kinds from other mods, this one is ignored) | The player's mods add more than 8 kinds together | Make fewer kinds |

# Fire Modes

Give a gun a way of firing that you write yourself. Available from The Long Night 0.3.7 (interface version 3).

**When to use it**: The Long Night comes with Single, Burst, Sweep, 3-Round Burst and Suppression. Write your own mode when none of them does what you want, for example "fire once, then again if the target is still up" or "stun whoever gets hit".

**When not to**: to change only the number of shots, the AP cost or the damage, set a few numbers with `register_gun` instead. See [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

**What you get**: the player takes your gun on a Night Run and clicks the mode button on the right until your mode comes up. When they point at an enemy, The Long Night works out hit chance, damage and shots from the function you wrote. This guide calls that table the hit preview.

| Mode button (the icon with two bullets) | Hit preview |
|---|---|
| ![Mode button](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/mode_button.png) | ![Hit preview](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/hit_preview.png) |

## The two parts of a fire mode

| Part | What it holds | Example |
|---|---|---|
| Definition | A table: its name, its AP cost, how many shots | Named "Double tap", 2 AP, 2 shots |
| Fire function | A C# function: who each shot goes to and when to stop | Both shots at the person the player picked |

The Long Night handles the rest: jams, hits, crits, armor, damage, recoil, gunshot noise, animation and how enemies react.

## Your first mode: Double tap

You need a gun that is already registered. See [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md).

**Step 1**: copy the helper file [FireContext.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/FireContext.cs) into your project as it is. It wraps the data The Long Night gives you in a few easy functions. Every example on this page uses it.

**Step 2**: write the fire function.

```csharp
using NightRunBuiltIn;
using Row = System.Collections.Generic.Dictionary<string, object>;

private static void TwoShots(Row raw)
{
    var x = new FireContext(raw);
    int can = x.Pull(x.Shots);                       // Pull the trigger; returns how many you may fire
    for (int i = 0; i < can; i++) x.Shoot(x.Aim);    // All at the person the player picked
}
```

`x.Shots` is how many shots this action should fire. It comes from `fixed_shots` in the definition in step 3. `Pull` returns a smaller number when the magazine runs short or the gun jams partway, so always fire the number it returns.

**Step 3**: register the mode, then list it in the gun's `modes`. Both go in `ModHook.OnModItemDirectoryInit`, next to where you register the gun.

```csharp
var mode = ModHelper.Lookup<Action<string, string, Row, Action<Row>>>("nightrun", "register_fire_mode");
if (mode == null) return;                            // The Long Night is missing or older than 0.3.7
mode("yourmod", "yourmod.two_shots", new Row
{
    { "name_key", "yourmod.two_shots" },             // Name: a localization key
    { "tip_key", "yourmod.two_shots_tip" },          // Button tooltip: a localization key
    { "icon", "tap" },                               // Button icon: Textures/Items/tap.png
    { "ap", 2 },                                     // Costs 2 AP
    { "fixed_shots", 2 },                            // Fires 2 shots
}, TwoShots);
```

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },
    { "modes", new[] { "Single", "yourmod.two_shots" } },    // Single and your mode; Burst is always there
});
```

Use a square image for the icon. The sample mod has `tap.png` ready.

**Step 4**: add two lines to the localization table `Localization/en.csv`, and to `zh.csv` as well.

```text
yourmod.two_shots,"Double tap"
yourmod.two_shots_tip,"Spend 2 AP to fire 2 shots."
```

**Step 5**: build, restart the game, take the gun on a Night Run and click the mode button on the right.

- If the button changes to your icon and the hit preview shows two shots when you point at an enemy, it works.
- If your icon never comes up, or the tooltip shows a key such as `yourmod.two_shots_tip`, see [Troubleshooting](#troubleshooting).

## Common recipes

Each block is a complete fire function. Swap it in for the one in step 2. The full source is in [FireModeExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/FireModeExamples.cs) in the sample mod.

### Stop once the target is down, and save ammo

```csharp
private static void StopWhenDown(Row raw)
{
    var x = new FireContext(raw);
    int can = x.Pull(x.Shots);
    for (int i = 0; i < can; i++)
        if (x.Read(x.Shoot(x.Aim)).Down) return;     // Stop when down; unfired rounds go back to the magazine
}
```

With `fixed_shots` set to 3, if the first shot downs the enemy, the magazine loses only 1 round.

### One shot that is more accurate and hits harder

```csharp
private static void CarefulShot(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) > 0) x.Shoot(x.Aim, 15, 150);      // +15 points to hit, 150% damage
}
```

If the hit preview normally shows a total hit chance of 60% and 38 damage, this mode shows 75% and 57. The hit section gains a row with the name of the mode and +15.

### Stun on a hit

```csharp
private static void StunShot(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) == 0) return;
    x.Shoot(x.Aim);
    x.Status(x.Aim, "stun", 1);                      // Does nothing on a miss, so no check is needed
}
```

The hit preview gains an "On hit" row that says how many turns the stun lasts.

### A 30% chance of one more shot

```csharp
private static void MaybeMore(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) == 0) return;
    x.Shoot(x.Aim);
    if (x.Roll(300) && x.Pull(1) > 0) x.Shoot(x.Aim);   // 300 in a thousand, which is 30%
}
```

When the chance is 50% or less, the hit preview shows only the first shot and does not mention that another may follow. [The Long Night runs your function first](#the-long-night-runs-your-function-first) explains why. Put the chance in the `tip_key` text so that players know about it.

### Split shots between the target and people next to them

```csharp
private static void TwoPeople(Row raw)
{
    var x = new FireContext(raw);
    int[] who = x.SweepTargets(x.Aim, x.Shots);      // Who each shot goes to, spread the way Sweep does it
    int can = x.Pull(x.Shots, plan: who);
    for (int i = 0; i < can; i++) x.Shoot(who[i]);
}
```

With another enemy on the tile next to the target and 6 shots, each of them gets 3. Shots are split between 3 people at most. Add `{ "lists_targets", true }` to the definition and the hit preview lists who each shot goes to.

### Suppress a line on the ground

```csharp
private static void GroundLine(Row raw)
{
    var x = new FireContext(raw);
    if (x.Line != null) x.FireLine(x.Line["from"], x.Line["to"]);
}
```

The definition needs `{ "ground", true }`. The player then picks two ends on the ground. The gun fires twice its usual number of shots, spread evenly along the line. The line must cover at least 2 tiles, and the mode cannot be used in a turn when the player has moved.

### Support shotguns

```csharp
private static void AnyGun(Row raw)
{
    var x = new FireContext(raw);
    if (x.Shape != "bullets") { x.FireWhole(x.Aim); return; }    // Shotguns fire as a whole
    int can = x.Pull(x.Shots);
    for (int i = 0; i < can; i++) x.Shoot(x.Aim);
}
```

A shotgun fires a spread of pellets that cannot be split into single shots, so `Pull` returns 0 for it. These guns can only fire the way they normally do, with `FireWhole`.

40mm grenade launchers only have `Burst`. Listing your mode in their `modes` does nothing, and the log says so.

## The Long Night runs your function first

The hit preview has to show the number of shots and their targets before anything is fired. To do that, The Long Night runs your function once and only notes what it wants to do. This guide calls that a trial run. There is one more trial run right before the real shot, as a check.

Trial runs and real shots use the same function, but it gets different answers:

| You call | In a real shot | In a trial run |
|---|---|---|
| `Pull` | Spends rounds and may jam | Spends nothing, never jams |
| `Read` | What the shot really did | Always a miss |
| `Roll(300)` | True 30% of the time | True only when the chance is above 50%, so false here |
| `Status` | Applies the state to whoever was hit | Adds it to the hit preview, returns false |

So the hit preview cannot always show everything. In that case it adds a line:

| Your function | Line in the hit preview |
|---|---|
| Fires again after calling `Read` | Later shots depend on earlier results |
| Fires again after a `Roll` with a chance above 50% | Later shots depend on chance |
| Fires, or applies a state, only after a `Roll` with a chance of 50% or less | None, and no "On hit" row either. Put it in the tooltip |

Follow three rules in the function:

1. **Do the same thing in the same situation.** Do not use `Random`, and do not decide by numbers you kept from last time. Use `Roll` for chance.
2. **Do nothing outside the function.** A trial run can happen every time the player moves the mouse, so handing out items, writing saves or counting here would happen many times. If you must keep a count, check `x.Preview` first and skip it when true.
3. **Do not change health, positions or items directly, and do not register anything here.** The 11 functions in the reference below are the only way to affect the game.

## Reference: register_fire_mode

Registers a fire mode.

```csharp
register_fire_mode(string source, string id, Dictionary<string, object> def, Action<Dictionary<string, object>> fire)
```

| Parameter | What to write |
|---|---|
| `source` | Your mod ID, the same as in `manifest.xml`. Names and icons are looked up in this mod |
| `id` | The ID of the mode, starting with your mod ID, for example `"yourmod.two_shots"` |
| `def` | The definition. See the next section for its fields |
| `fire` | The fire function |

- **Where to call it**: `ModHook.OnModItemDirectoryInit`. Registrations are refused while the player is in a room.
- **Registering twice**: the last one with the same `id` counts.
- **Replacing a built-in mode**: use The Long Night's own name as the `id`. With `"Triple"`, the 3-Round Burst of every gun becomes yours. The names are `Burst`, `Single`, `Sweep`, `Triple` (3-Round Burst), `Band` (Suppression), `Grenade` (underbarrel grenade), `OneBarrel`, `AllBarrels` and `Pour`.
- **Who uses it**: only the player. Enemies carrying your gun fire in their own way.
- **When the player disables your mod**: guns set to this mode go back to Single, or to Burst if they have no Single.

## Reference: definition fields

Only `name_key` is required. A field with a bad value is dropped and the rest still count; the reason goes to the log. All numbers are integers.

### Name and button

"Key" means a key in your own localization table.

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `name_key` | key | Required | Name of the mode |
| `label_key` | key | Uses `name_key` | Text on the button when there is no icon. The button is narrow, so keep it to one short word |
| `icon` | string | The button shows text | Button icon: the name of an image in your mod's `Textures/Items/`, without `.png` |
| `tip_key` | key | Uses `name_key` | Tooltip of the button |
| `tip_args` | string array | None | What `{0}`, `{1}` and so on stand for in the tooltip, see the next table |
| `one_name_key` | key | Uses `name_key` | Name on guns that fire only 1 shot per action |
| `shell_name_key` | key | Uses `name_key` | Name on shotguns. When you replace `Burst`, grenade launchers use it too |
| `class_note_key` | key | None | One more sentence in the gun's class description |
| `panel_note_key` | key | None | One more sentence on the firepower row of the gun stats panel |

Words you can use in `tip_args`. For a tooltip that reads "Costs {0} AP. Click for {1}.", write `new[] { "ap", "next" }`:

| Word | Replaced with |
|---|---|
| `next` | The mode you get with one more click |
| `ap` | The AP cost of this mode |
| `ap_now` | The AP cost if you fired right now |
| `min_spread` | This mode's `min_spread` |
| `burst_recoil_pct` | Recoil of this gun class in a burst, in percent: 50 for rifles, 100 for the rest |
| `band_shots` | How many times the usual shots Suppression fires |
| `barrel_follow_ap` | For multi-barrel guns, the AP cost of another barrel in the same turn |
| `all_barrels_stamina` | For multi-barrel guns, the stamina cost of all barrels |

### Cost and shots

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `ap` | integer 1 to 99, or the name of a Long Night setting | Same as the gun's Burst | AP cost. A setting name such as `"CostAttack"` follows The Long Night's balance |
| `costs_as_single` | true or false | false | When `ap` is not set, costs the same as the gun's Single |
| `fixed_shots` | integer 1 to 999 | The gun's shots per action | The value of `x.Shots`. Modifiers from other mods that add shots are included in `x.Shots` too |
| `rounds` | integer 1 to 999 | 1 | Rounds spent per shot. If it is larger than the magazine, the gun does not have this mode |
| `min_shots` | integer 0 to 999 | 0 | The gun must fire at least this many shots per action to have the mode. 3-Round Burst uses 3 |
| `button_from` | integer 0 to 999 | 1 | The gun must fire at least this many shots per action for this mode to bring up the mode button. 0 means it never does |

### Limits and aiming

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `once_per_round` | true or false | false | Usable once per turn. All modes with this field share that one use, even across guns |
| `needs_walk` | true or false | false | Usable only after moving this turn |
| `ground` | true or false | false | The player picks a line on the ground, not a person. Cannot be combined with the two fields above |
| `min_spread` | integer 0 to 90, or a setting name | No minimum | Shots scatter at least this many degrees to each side |
| `lists_targets` | true or false | false | The hit preview lists who each shot goes to |
| `camera` | `"shoulder"`, `"high"`, `"side"` or `"none"` | `"shoulder"` | The view after the first click on an enemy: over the hero's shoulder with the aiming circle; a higher view with you and everyone aimed at in frame; the two of you from the side; no change. Modes with `ground`, shotguns and grenades never change the view. Interface version 17 |

### Working with The Long Night's rules

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `suppresses` | true or false | true | Enemies hit or grazed are suppressed and move fewer tiles next turn. Pistols, and guns without Single, never suppress |
| `class_recoil` | true or false | false | Applies the burst recoil discount of the gun class: half for rifles, no change for the rest. No discount when firing only 1 shot |
| `one_pull` | true or false | false | Counts as a single shot, so Calibrated applies. Calibrated is a gun effect: after a single shot hits someone, further single shots at them ignore box cover |
| `one_pull_if_one` | true or false | false | Counts as a single shot only on guns that fire 1 shot per action |
| `part_calibrates` | true or false | false | Calibrated also applies with the Tailwind part installed |
| `auto_mode` | mode ID | This mode | The mode used when a skill such as Overwatch fires for the player. For example `"Burst"` |

You can look these fields up in code with `fire_mode_fields`, which returns field names with a description.

## Reference: FireContext

The fire function receives a dictionary. Wrap it with `new FireContext(raw)`. It is valid only for this one action. If you keep it and use it later, nothing happens.

### Values you can read

| Name | Type | What it is |
|---|---|---|
| `Shots` | `int` | How many shots this action should fire |
| `Aim` | dictionary | What the player picked: `id` is the number of the person, `x` and `y` the tile. You can pass it to `Shoot` as it is |
| `Line` | dictionary | Only in `ground` modes: the two ends of the line, `from` and `to`. `null` in other modes |
| `Shooter` | dictionary | Who is firing: `id`, `ours` (on the player's side or not), `x`, `y` |
| `Gun` | dictionary | The gun: `id` item ID, `hand` which hand, `mode` which mode, `loaded` rounds in the magazine, `rounds` rounds per shot, `shape` same as `Shape`. From interface version 9 also `no`, the number of this very gun, and `states`, your states on it, see [dictionary of a gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dictionary-of-a-gun); enemy guns have neither |
| `Shape` | `string` | How the gun fires: `bullets` single bullets, `pellets` pellets, `barrels` a multi-barrel shotgun, `shell` a grenade, `under` an underbarrel grenade |
| `Preview` | `bool` | Whether this is a trial run |

### Pull

Pulls the trigger once and returns how many shots you may fire. Call it before `Shoot`.

```csharp
int Pull(int n, int rounds = 0, bool jam = true, int[] plan = null)
```

| Parameter | What to write |
|---|---|
| `n` | How many shots you want to fire. Reduced automatically when the magazine runs short |
| `rounds` | Rounds spent per shot. 0 uses `rounds` from the definition |
| `jam` | Whether this pull can jam. `false` means it cannot |
| `plan` | Who each shot is meant for, as numbers of people. Use it when you fire at several people; leave it out for one |

- **Returns 0** when there is no ammo, the gun is jammed, the bolt has to be worked first, or `Shape` is not `bullets`.
- **Shots you do not fire**: their rounds go back in the magazine when the function ends or you pull again.
- **Firing nothing at all**: every round goes back and there is no gunshot, but the AP is still spent.
- **Example**: fire 1 shot, then a heavy one that spends 2 rounds: `x.Pull(1)`, `x.Shoot(x.Aim)`, then `x.Pull(1, rounds: 2)`, `x.Shoot(x.Aim, 0, 200)`.

### Shoot

Fires one shot at someone and returns the number of that shot. Pass it to `Read` to see the result.

```csharp
int Shoot(object target, int hitAdd = 0, int dmgPct = 100)
```

| Parameter | What to write |
|---|---|
| `target` | Who to shoot: `x.Aim`, or the number of a person |
| `hitAdd` | Percentage points added to hit chance. Negative numbers lower it |
| `dmgPct` | Damage in percent: 100 is unchanged, 150 is 1.5 times |

- **When it does not fire**: the shots from `Pull` are used up, the target is on the player's side, or the shooter cannot see them. No shot is used up and no round is spent.
- **Shooting someone who is already down**: the bullet still flies and counts as a shot.

### Read

Tells you what a shot did.

```csharp
Result Read(int shot)
```

| Field of the result | Type | What it is |
|---|---|---|
| `Hit` | `bool` | Whether it hit |
| `Down` | `bool` | Whether the target is down |
| `Damage` | `int` | Health the target lost |
| `At` | `int` | Who it was really fired at, or -1 for nobody. Some attachments switch to another target when the first goes down |
| `Fired` | `string` | Whether the shot left the gun, see the next table |

| `Fired` | Meaning |
|---|---|
| `fired` | It was fired |
| `held` | The target was already down and an attachment held the shot back. The round is returned |
| `dud` | Misfire |
| `jammed` | The gun jammed |
| `empty` | No ammo |
| `unreachable` | This person cannot be hit |
| `done` | The shots from `Pull` are used up |

### FireWhole

Fires the gun once the way it normally does and returns the number of the shot. It is the only choice for shotguns, grenade launchers, underbarrel grenades and multi-barrel guns.

```csharp
int FireWhole(object target)
```

No `Pull` is needed. Besides a person, `target` can be a tile (a dictionary with `x` and `y`). Guns that fire single bullets accept only a person.

### FireLine

Fires along a line on the ground and returns the number of the shot. Only modes with `ground` in the definition can use it.

```csharp
int FireLine(object from, object to)
```

The two ends are usually `x.Line["from"]` and `x.Line["to"]`. No `Pull` is needed.

### Roll

Rolls a chance and returns true or false.

```csharp
bool Roll(int chance)
```

`chance` is out of a thousand: 300 is 30%, 1000 always succeeds.

### Status

Applies a state to an enemy you just hit and returns whether it took.

```csharp
bool Status(object target, string what, int turns = 1, Dictionary<string, object> vars = null)
```

| Parameter | What to write |
|---|---|
| `target` | Who gets it |
| `what` | `"stun"`, `"bleed"`, or a state you registered with `register_state` |
| `turns` | How many turns a stun lasts, 1 to 99. Other states ignore it |
| `vars` | Variables to change in your own state. Leave it out if there are none |

It works only on enemies who were hit by this action and are still up. Put it right after `Shoot` so that the hit preview can list it under "On hit".

### SweepTargets

Works out who `n` shots go to, spread the way Sweep does it, and returns the numbers of the people. It only plans and does not fire.

```csharp
int[] SweepTargets(object target, int n)
```

Besides the target, it counts only enemies on the eight tiles around them who are visible and not completely hidden by a crate or wall, 3 people at most in total.

### CanFireOnce

Whether the gun can fire another shot now: not jammed, no bolt to work, enough rounds.

```csharp
bool CanFireOnce(int rounds = 0)
```

### Look

Lists everyone in the room.

```csharp
Dictionary<string, object>[] Look()
```

One dictionary per person:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | Number of the person |
| `ours` | `bool` | Whether they are on the player's side |
| `x`, `y` | `int` | The tile they are on |
| `down` | `bool` | Whether they are down |
| `hp` | `int` | Health |
| `armor` | `int` | Durability left on their armor, all pieces added up |
| `aiming` | `int` | Number of the person they are aiming at, or 0 for nobody |

**Example**: to find the nearest hostile enemy who is still up, see the `Nearest` function in the sample mod's `SampleGun.cs`.

### Sound

Makes a sound on a tile. The Long Night plays the gunshot itself, so you do not need this for it.

```csharp
void Sound(int x, int y, int noise)
```

`noise` is how loud it is: 0 is silent, 1 carries 3 tiles, 2 and 3 carry 6 tiles, and 4 or more is heard in the whole room. Walls halve the distance.

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `登记`. The log is in Chinese. In this table `模式` stands for your mode ID and `枪` for the item ID.

| Log line | Why | What to do |
|---|---|---|
| `[登记模式] 模式：没有 name_key，不收` (no name_key, refused) | The mode has no name, so it was not registered | Add `name_key` to the definition |
| `[登记模式] 模式：没有 XX 这一栏，不收` (no such field, refused) | A field name is misspelled | Compare it with the tables above. The other fields still count |
| `[登记模式] 模式：ap：要整数` (needs an integer) | You wrote a decimal or text | Write an integer. Other fields give the same line |
| `[登记枪] 模式：打着仗不能登记，不收` (cannot register during a run) | You registered too late, while the player was in a room | Move it to `ModHook.OnModItemDirectoryInit` |
| `[登记枪] 枪 的 modes：没有登过射击模式 模式，这把枪上没有这一档` (mode not registered, the gun does not have it) | `modes` on the gun does not match the `id` you registered, or registering failed | Make both the same; fix the errors of the mode itself first |
| `[登记枪] 枪 的 modes：模式 每发扣 3 颗，弹匣只有 2，这把枪上没有这一档` (spends 3 rounds per shot, the magazine holds 2) | `rounds` is larger than the magazine | Lower `rounds` or use a larger magazine |
| `[登记] 射击模式 模式：出错，这间房剩下的不叫它：…` (error, not called again in this room) | Your function threw an exception; its name follows | Fix the function. In this room the mode is off and the gun uses Burst. It is back in the next room |
| `[登记模式] 模式：动作调得太多，停火` (too many actions, cease fire) | A loop in your function never ends | Loop over the number `Pull` returned. One action may call at most 100 plus 8 times the magazine size |
| `[登记模式] 模式：真打调的动作和预告时不一样…` (the real shot differs from the trial run) | The same situation led to different actions | Do not use `Random` or decide by numbers you kept |
| `[登记模式] 模式：status 不认识 XX…` (unknown state) | The state name is misspelled or not registered | Use only `stun`, `bleed` and states you registered |
| `[登记模式] 模式：函数返回以后又用它的 ctx，不做` (ctx used after the function returned) | You kept `x` and used it after the action | Use it only inside the fire function |
| `[登记模式] 模式：在只管答话的函数里用外面的 ctx 改局面，不做` (outer ctx used inside an answer-only function) | While firing, you called an action on `x` inside `when`, a modifier or another function that only returns an answer | Move the action back into the fire function |

Nothing in the log, but something is off:

| What you see | Why |
|---|---|
| The name or tooltip is a key such as `yourmod.two_shots` | The key is not in your localization table, or `source` does not match your mod ID |
| The button never reaches this mode | The gun fires fewer shots per action than `min_shots`, or `modes` on the gun does not list it |
| The button shows text, not the icon | The image name in `icon` is wrong, or the image is not in `Textures/Items/` |
| The game freezes | The function has an endless loop that never calls `x`, such as `while (true) { }`. The Long Night cannot stop that one |

# Modifiers, States and Moments

Change a number, remember something, or act at a certain moment on a Night Run. Available from The Long Night 0.3.7 (interface version 3).

| Name | What it is for | Example |
|---|---|---|
| Modifier | Changes a number | +3 to hit while holding your rifle |
| State | Remembers something | The player has the charm on this trip, with 1 use left |
| Moment | Does something at a certain time | When the player is about to go down, use up the charm and stay at 10 health |

You can use each on its own or combine them. This page starts with a modifier, adds a state, and adds a moment last.

**When to use them**: when a number should change with the situation, such as during a Sneak Attack, while hurt, or while carrying something. Also when you want something to happen at the start of a turn, when an enemy goes down, and so on.

**When not to**:

- To give one gun a fixed damage, shot count or AP cost, use `register_gun`. See [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).
- To change how a gun fires, for example one more shot if the target is still up, write a [fire mode](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md).

## Step 1: +3 to hit with this gun

This needs only a modifier and no function. You need a gun first; see [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md).

**1. Register it.** Put this in `ModHook.OnModItemDirectoryInit`, next to where you register the gun:

```csharp
using System;
using Row = System.Collections.Generic.Dictionary<string, object>;
```

```csharp
var line = ModHelper.Lookup<Action<string, string, string, Row, object>>("nightrun", "register_stat_line");
if (line == null) return;                        // The Long Night is missing or older than 0.3.7
line("yourmod", "rifle_hit", "hit", new Row      // mod ID, a name you pick, which number to change
{
    { "side", "you" },                           // the player only
    { "ways", new[] { "gun" } },                 // gunfire only
    { "items", new[] { "yourmod.rifle" } },      // with this gun only
    { "row", "rifle_hit" },                      // what the hit preview calls it, a localization key
}, 3);                                           // add 3 points
```

**2. Add the text.** One line in `Localization/en.csv`, and one in `zh.csv` as well:

```text
rifle_hit,"Zeroed sights"
```

**3. Build, restart the game and take the gun on a Night Run.** Point at an enemy and hold Left Shift to expand the hit preview. If the hit section has a new row, "Zeroed sights (Your Mod Name) +3", it works. Point with a different gun and the row is gone.

If the row is missing, see [Troubleshooting](#troubleshooting).

## Step 2: +3 only while carrying a charm

The charm is an item of your own with the ID `yourmod.charm`. A modifier cannot look into the backpack, so this takes three parts: register a state, check the backpack on arrival and put the state on the player, and have the modifier look for that state.

Every register function has to be looked up before it is called. The rest of this page wraps them in a few short functions:

```csharp
private static void Line(string name, string stat, Row options, object value)
{
    var f = ModHelper.Lookup<Action<string, string, string, Row, object>>("nightrun", "register_stat_line");
    if (f != null) f("yourmod", name, stat, options, value);
}

private static void State(string name, Row options)
{
    var f = ModHelper.Lookup<Action<string, string, Row>>("nightrun", "register_state");
    if (f != null) f("yourmod", name, options);
}

private static void Moment(string name, string moment, Row options, Action<Row> act)
{
    var f = ModHelper.Lookup<Action<string, string, string, Row, Action<Row>>>("nightrun", "register_moment");
    if (f != null) f("yourmod", name, moment, options, act);
}

// Carry out one action inside a moment function
private static Row Do(Row ctx, string action, Row args = null)
{
    return ((Func<Row, Row>)ctx[action])(args);
}

// The player's number
private static int Me(Row ctx)
{
    foreach (Row u in (Row[])Do(ctx, "look")["units"])
        if ((bool)u["ours"]) return (int)u["id"];
    return -1;
}
```

**1. Register the state and add `state` to the modifier.** The modifier is still called `rifle_hit`, so it replaces the one from step 1:

```csharp
State("charm", new Row
{
    { "ends", "trip" },                          // lasts until the trip ends
    { "badge", "charm" },                        // text on the status chip, a localization key
});
Line("rifle_hit", "hit", new Row
{
    { "side", "you" }, { "ways", new[] { "gun" } }, { "items", new[] { "yourmod.rifle" } }, { "row", "rifle_hit" },
    { "state", "charm" },                        // only while the charm state is on
}, 3);
```

**2. On entering a room, check for the charm and put the state on.** This also goes in `ModHook.OnModItemDirectoryInit`:

```csharp
Moment("charm_check", "turn_start", null, ctx =>
{
    if ((int)ctx["round"] != 1) return;                // check once, in the first turn of each room
    foreach (GameItem item in EmporiumEntry.Instance.GetAllAfterhourOwnedItems())    // backpack, pockets and floor
        if (item.identifier == "yourmod.charm")
        {
            Do(ctx, "set_state", new Row { { "name", "charm" } });    // no target means the player; no change if it is already on
            return;
        }
});
```

`turn_start` is the moment the player's turn begins. For all moments, see [Which moments there are](#which-moments-there-are). `GetAllAfterhourOwnedItems` is a function of the base game; it also lists items inside containers. It leaves out whatever is in the hand, armor and utility slots, so the charm has to be in the backpack or a pocket.

Checking in every room means a charm picked up on the way counts from the next room on. Do not check in `nightrun:arrived` instead: the player has not chosen their gear yet, and items a preset takes from the store are not on them at that point.

**3. Add the text.** The tooltip of a state is its `badge` key plus `_tip`:

```text
charm,"Charm"
charm_tip,"+3 to hit with your rifle."
```

**How to check it**: put the charm in the backpack, set out and enter the first room. The player's states include a "Charm" chip with your tooltip, and the hit preview of the rifle has the +3 row. Go again without the charm and both are gone.

With `trip`, the state follows the player into the next room and ends with the trip. The next trip checks again. If the player drops the charm on the way, the state still stays until the trip ends.

## The Long Night runs your function first

From step 3 on you write functions. One thing to know before you do: **your function is also called when nothing has really happened yet**.

The hit preview has to show damage before anything is fired, and the movement preview has to show what will happen on the way before the player moves. To do that, The Long Night runs your function once and looks at what it does. This guide calls that a trial run.

| Function | When trial runs happen |
|---|---|
| The function that works out a modifier | When the player points at an enemy or looks at buttons and tooltips, and when enemies plan their moves. One attack can call it dozens of times |
| A function for `stepped` (someone moved one tile) | When the player points at a tile to move to, when a charge is previewed, and when the game draws what a patrolling enemy will see next |
| A function for `before_down` (about to go down) or `downed` (an enemy went down) | Normally never. It happens when your own `lose_hp` brings someone to 0 during a trial run |
| `when` (whether to call the function) | Along with its moment. The `when` of `before_down` is also asked when shotgun previews and shots work out whether pellets pass through someone |
| Functions for `fired`, `reloaded` and `hurt` | Never for `fired` and `reloaded`. For `hurt`, only when your own `lose_hp` takes health during a trial run |
| Functions for the other moments | Never |

During a trial run, the actions of a moment function change a copy of the room, and the real room stays as it is:

| You use | For real | In a trial run |
|---|---|---|
| `ctx["preview"]` | false | true |
| `heal`, `lose_hp`, `set_state` and other actions | Really change things | Change only the copy, which is then thrown away |
| `roll` with 300 in a thousand | True 30% of the time | For movement and charge previews, true only when the chance is above 50%, so false here. For what a patrolling enemy will see next it does roll, and the real move may turn out differently |

Follow three rules in your functions:

1. **Give the same answer in the same situation.** Do not use `Random`, and do not decide by a count you kept yourself. For chance, use `roll` in a moment function. To count, use a state.
2. **Do nothing outside the function.** Handing out items, playing sounds or writing saves would happen many times during trial runs. In a moment function, check `ctx["preview"]` first and skip these when it is true. Modifier functions and `when` do not get `preview`: they only look and answer.
3. **Do not change health, positions or items directly, and do not register anything here.** The actions listed below are the only way to change things on a Night Run.

## Step 3: the charm saves the player once

When the player's health reaches 0, before going down, use up the charm and stay at 10 health.

**1. Give the state a field and register the moment.** This `State` call replaces the one from step 2. The modifier and the `turn_start` part stay the same:

```csharp
State("charm", new Row
{
    { "ends", "trip" },
    { "badge", "charm" },
    { "fields", new Row { { "left", 1 } } },             // uses left, starting at 1
});
Moment("charm_save", "before_down", new Row
{
    { "state", new object[] { "charm", "left", 1 } },    // charm is on and left is 1
    { "when", new Func<Row, bool>(at => true) },         // required for this moment
}, ctx =>
{
    Do(ctx, "revive", new Row { { "hp", 10 } });
    Do(ctx, "set_state", new Row { { "name", "charm" }, { "vars", new Row { { "left", 0 } } } });
    Do(ctx, "tell", new Row { { "amount", 10 } });       // combat log and floating text
});
```

`when` simply answers `true` because `state` has already done the filtering: only the player can have `charm`, and `left` must be 1. Once used, `left` is 0 and the function is no longer called. The +3 to hit stays.

**2. Add the text.** `tell` looks for two keys: the name of the moment plus `.log` goes to the combat log, plus `.float` floats above the head.

```text
charm,"Charm ({0} left)"
charm_save.log,"The charm held. {2} health left."
charm_save.float,"Charm"
```

**How to check it**: let an enemy bring the player to 0. The player stays up with 10 health, the combat log has your line, and the chip reads "Charm (0 left)". At 0 again on the same trip, the player goes down as usual.

## Common recipes

Each recipe goes in `ModHook.OnModItemDirectoryInit` and uses `Line`, `State`, `Moment`, `Do` and `Me` from step 2. The sample mod has them all in [StateExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/StateExamples.cs).

### +50% Sneak Attack damage

```csharp
Line("sneak_more", "damage", new Row { { "side", "you" }, { "seg", "mul" }, { "row", "sneak_more" } },
    new Func<Row, Row>(at => (bool)at["sneak"] ? new Row { { "pct", 150 } } : null));    // null means no change
```

A melee attack is a Sneak Attack when the enemy has not noticed the player and is hit from behind or the side. The Long Night doubles the damage and this multiplies it by 1.5 again: a hit of 10 used to be 20 as a Sneak Attack and is now 30. The hit preview already shows the multiplied number.

A gun needs the Night Owl Suppressor for a Sneak Attack. Only its first shot counts as one, so the modifier applies only to that shot.

### Recover 2 health every turn

```csharp
Moment("regen", "turn_start", null, ctx => Do(ctx, "heal", new Row { { "amount", 2 } }));
```

The player gains 2 health at the start of each turn, and the combat log says "Recovered 2 Health." At full health nothing happens. The first turn in a room counts too.

### 1 AP back when an enemy goes down

```csharp
Moment("rush", "downed", null, ctx =>
    Do(ctx, "add_ap", new Row { { "target", Me(ctx) }, { "amount", 1 } }));    // without target it means the enemy who went down
```

If the player has 1 AP left and downs an enemy, they have 2. It can go above the usual 3 per turn.

- Enemies who bleed out or are hit by each other count too. `by` tells who did it. `gun` tells which gun was used (interface version 9 and up).
- If an enemy goes down while the enemies are acting, the point does not last until the player's turn, because AP is dealt out again then.

### Walking raises the alert bar 30% less

```csharp
Line("quiet_steps", "alert_gain", new Row { { "side", "you" }, { "seg", "mul" }, { "ways", new[] { "alert_near" } } }, 70);    // 70 means 70% is left
```

Walking up to an enemy who has not spotted the player used to add 2 to 6 Alert; now it adds seven tenths of that. Fractions are kept on the bar until they make a whole cell, and the move preview counts them. Leave out `ways` to cut every cause by 30%; the clock line then reads "+0.7 per turn". Interface version 14.

### 1 Stamina back at the start of every turn

```csharp
Moment("second_wind", "turn_start", null, ctx => Do(ctx, "add_stamina", new Row { { "amount", 1 } }));
```

The player gets 1 Stamina when their turn starts, up to the maximum, with no food or water cost. Call `tell` as well to write a line in the combat log. Interface version 14.

### Noisy steps on long moves

```csharp
Moment("loud_steps", "stepped", new Row
{
    { "walks", new[] { "mine" } },                                  // the player's movement only
    { "when", new Func<Row, bool>(at => (int)at["cell"] >= 2) },    // counted from 0, so 2 is the third tile
}, ctx =>
{
    var to = (Row)ctx["to"];
    Do(ctx, "sound", new Row { { "x", to["x"] }, { "y", to["y"] }, { "noise", 1 } });
});
```

Moving 2 tiles is silent. Moving 3 makes a noise on the third tile, and anyone within 3 tiles who has not noticed the player does so at once.

- The player cannot undo a move in which your function took an action.
- The function knows only the coordinates of the tile, not whether it is water, grass or a doorway. Making one kind of ground noisy is not possible yet.

### Badly hurt enemies do not dare to attack

```csharp
Moment("coward", "turn_start", null, ctx =>
{
    foreach (Row u in (Row[])Do(ctx, "look")["units"])
        if (!(bool)u["ours"] && !(bool)u["down"] && (int)u["hp"] <= 20)
            Do(ctx, "break_attack", new Row { { "target", u["id"] } });
});
```

When the player's turn starts, no enemy with 20 health or less can attack this round. They still move, flee, reload and heal: one who chases the player walks up and does not swing. The damage above their head is crossed out, the red tiles go away, and the way they will walk is a dim dashed line.

- Enemies have already chosen their intent before `turn_start`, so this stops the attack the player is looking at.
- A big attack that is being wound up is not affected. Add `{ "wind_up", true }` to stop that too.

### Lose 2 less health per hit

```csharp
Line("thick_skin", "taken", new Row { { "side", "you" } }, -2);
```

This takes 2 off after armor: a hit that would cost 20 health costs 18, and one that would cost 1 costs 0. All pellets of one shotgun blast count as one hit.

The enemy tooltip still says 20, because this number is not part of it. To let players see it in advance, change `damage` instead, with `{ "side", "foe" }` and -2. That comes off before armor.

### A chance to fire again

```csharp
Line("lucky_trigger", "again", new Row { { "items", new[] { "yourmod.rifle" } } }, 30);
```

After firing this gun, there is a 30% chance to fire at the same person once more. It costs no AP but does spend rounds. The hit preview gains the row "Chance to fire again: 30%", and the combat log says "fired again" when it happens. There is one extra action at most.

It does not happen when the gun is jammed, empty or needs bolting, or when the target is down.

### +1 damage for every enemy downed on this trip

This one combines all three. The number in the state stays with the player for the whole trip:

```csharp
State("streak", new Row { { "ends", "trip" }, { "fields", new Row { { "n", 0 } } }, { "badge", "streak" } });

Moment("streak_up", "downed", null, ctx =>
{
    int me = Me(ctx), n = 0;
    Row now = Do(ctx, "get_state", new Row { { "name", "streak" }, { "target", me } });
    if ((bool)now["has"]) n = (int)((Row)now["vars"])["n"];
    Do(ctx, "set_state", new Row { { "name", "streak" }, { "target", me }, { "vars", new Row { { "n", n + 1 } } } });
});

Line("streak_damage", "damage", new Row { { "side", "you" }, { "state", "streak" }, { "row", "streak_row" } },
    new Func<Row, Row>(at =>
    {
        var states = (Row)((Row)at["who"])["states"];
        return new Row { { "value", ((Row)states["streak"])["n"] } };
    }));
```

```text
streak,"Streak {0}"
streak_row,"Streak"
```

After 1 enemy goes down, a gun with 38 damage shows 39. The count carries over to the next room. It is cleared on the way home, and the next trip starts from zero.

The modifier function can read `streak` directly because of `state`: without that state on, the function is not called.

### Empty the magazine, and that gun reloads for 1 AP less

The state goes on the gun, so two guns of the same model keep separate ones (interface version 9 and up):

```csharp
State("dry", new Row { { "ends", "trip" }, { "on", "gun" } });

Moment("ran_dry", "fired", null, ctx =>
{
    if ((int)ctx["loaded"] == 0 && !(bool)ctx["under"]) Do(ctx, "set_state", new Row { { "name", "dry" } });
});
Moment("filled", "reloaded", null, ctx =>
{
    if ((string)ctx["what"] != "under") Do(ctx, "drop_state", new Row { { "name", "dry" } });
});

Moment("filled_outside", "turn_start", null, ctx =>
{
    foreach (Row gun in (Row[])((Row)ctx["hero"])["guns"])
        if ((int)gun["loaded"] > 0) Do(ctx, "drop_state", new Row { { "name", "dry" }, { "gun", gun } });
});

Line("quick_swap", "ap", new Row { { "ways", new[] { "pay_reload" } }, { "state", "dry" } }, -1);
```

Without `gun`, `set_state` and `drop_state` mean the gun that was just fired or reloaded. When `state` on a modifier names a gun state, it looks at the gun being used. The state stays with the gun when it changes hands, goes into the backpack or moves on to the next room.

Reloading on the route map does not call `reloaded`, so the state is also taken off at the start of each turn from any gun in hand that has rounds.

## Items for the utility slots

Interface version 18 and up. The two utility slots in the gear window only take registered items. Once registered, your item fits, and works while it is there.

```csharp
private static void Rangefinder(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var slot = (Action<string, string, Row>)lookup("register_slot_item");
    state("yourmod", "ranging", new Row { { "ends", "trip" } });
    line("yourmod", "ranging_hit", "hit", new Row { { "side", "you" }, { "ways", new[] { "gun" } }, { "state", "ranging" }, { "row", "rangefinder_name" } }, 5);
    slot("yourmod", "yourmod.rangefinder", new Row
    {
        { "desc", "rangefinder_slot" },
        { "desc_nums", new object[] { "config:BipodRangeBonus", 5 } },   // The Long Night's own numbers are "config:name"
        { "gives", "long_range" },      // Better distance for guns
        { "state", "ranging" },         // There while it is in the slot
    });
}
```

This registers the effect. Add the item itself with `dir.Add`, as in [Melee, Plates and Throwables](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Melee,_Plates_and_Throwables.md).

**How to tell it works**: point at the rangefinder, and its tooltip has a section for the utility slot with your line under it. Put it in a slot and the gun panel shows the longer best distance. Aim in a room, and the hit preview has a +5 line.

`register_slot_item(string source, string itemId, Dictionary<string, object> fields)`.

| Field | What to write |
|---|---|
| `desc` | (required) The line under "in the utility slot" in the item's tooltip, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `gives` | Built-in effects, one or a list: long_range better distance for guns, no_point_blank cannot shoot adjacent people, aim_stack aiming stacks, aim_part choose a body part when shooting, steady_burst steadier bursts, aim_holds_hurt keeps aim when hurt, pierce hits one person behind the target, spare_mag cheaper reloads at a hit penalty, quiet_steps harder to notice when moving, stamina_up higher stamina cap, half_fed half food use, slot_guard lets you block, dazzle lets you dazzle (it is lit like the flashlight, so you are seen from further away), pry lets you shove, free_drugs drugs cost no action points, more_dependence dependence grows faster |
| `cover_search` | A percent from 1 to 100: while it is in the slot when a room is entered for the first time, each piece of cover there has this chance to be searchable. With several slotted the highest applies; they do not add up. Interface version 21 and up |
| `use_from_slot` | true: can still be used with a double click while in the slot |
| `state` | Your own state (on = unit) put on the player while it is in the slot, for your stat lines, moments and buttons to look at; removed when it is taken out |

- **Without `desc` it is rejected.** Items The Long Night already takes (bipod, flashlight, spare magazines and so on) cannot be registered again, nor can one another mod has registered. Any other wrong field is dropped on its own.
- **Two of the same** count once. Two items with the same built-in effect also count once.
- **Before the room is cleared** it can be taken out but not put back, like The Long Night's own.
- **`state`** goes on the player. Set `ends` to `"trip"`: with anything shorter it is removed at that point and only comes back in the next room. Taking the item out removes it, and its variables with it.
- **Your armor-piercing ammo** needs no registration: The Long Night goes by ammo type, so it fits and pierces one person behind the target.

## How it works

**Order**: The Long Night's own come first, then other mods in alphabetical order of mod ID. Within one mod, fixed numbers come before functions.

**Damage is worked out in three segments**, and `seg` decides which one your number goes into. With a base of 40 and a critical that doubles it:

| You write | How it works out | Result |
|---|---|---|
| No modifier | 40 × 2 | 80 |
| `add` with 10 | (40 + 10) × 2 | 100 |
| `mul` with 150 | 40 × 2 × 1.5 | 120 |
| `late` with 10 | 40 × 2 + 10 | 90 |

**Gunfire has two segments for hit chance.** `add` goes in before range falloff, so it shrinks with distance. `late` goes in after it and does not shrink. For example, with the same gun, 79% up close becomes 82% with +3. Beyond ten tiles, 23% becomes only 24% with `add`, and about 26% with `late`.

**Names**: registering the same name again for the same number replaces the old one. The same name with a different number makes a second modifier. Moments work the same way, by moment and name. States go by name alone.

**If your function throws**: when it happens during a real action, that registration is off for the rest of the room and comes back in the next one. Actions already done are not undone. In a preview, only that one call is ignored.

**When the player disables your mod**: its modifiers, states and moments no longer do anything.

## Reference: register_stat_line

Registers a modifier.

```csharp
register_stat_line(string source, string name, string stat, Dictionary<string, object> options, object value)
```

| Parameter | What to write |
|---|---|
| `source` | Your mod ID, the same as in `manifest.xml`. Localization keys are looked up in this mod |
| `name` | A name you pick. No colons, vertical bars or line breaks |
| `stat` | Which number to change. See [numbers you can change](#reference-numbers-you-can-change) |
| `options` | See the next table. Can be `null` if you need none |
| `value` | How much to add or multiply. See [three ways to write the value](#three-ways-to-write-the-value) |

Call it in `ModHook.OnModItemDirectoryInit`. It is refused while the player is in a room. The same goes for `register_state` and `register_moment`.

### Modifier options

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `seg` | `"add"`, `"mul"` or `"late"` | The first one this number accepts | Which segment it goes into. The next section lists what each number accepts; with anything else the whole modifier is refused |
| `side` | `"you"`, `"foe"`, `"both"`, `"ally"`, `"ours"` or `"all"` | `"both"` | `you` is only the player and `foe` only enemies; `both` is those two and leaves allies out. `ally` is only allies, `ours` is the player and allies, `all` is everyone. It looks at the attacker; for `dodge`, `taken` and `pain_pct`, at the one being hit |
| `ways` | string array | All situations of this number | Only these situations. Wrong ones are dropped; if none are left, the whole modifier is refused |
| `items` | string array of item IDs | Hands are not checked | Only when one of these is used. Shots and strikes look at the weapon used. Where no item is named, such as taking drugs, either hand counts. If the number does not accept `items`, the whole modifier is refused |
| `state` | A state name, or `new object[] { state, field, value }` | No state needed | Only while the state is on. The second form also needs the field to equal that value. A person's state is checked on the attacker (or the one being hit), a room's state on this room, a gun's state on the gun being used |
| `row` | localization key | Your mod's name | Name of the row in the hit preview and the shot report |
| `show_source` | true or false | true | Adds your mod's name in brackets after the row name |
| `report` | `"own"` or `"none"` | `"own"` | `damage` only. Has its own row in the shot report, or none |

`report` also accepts `aim`, `overflow`, `overpen`, `ammo`, `sneak`, `part`, `hard` and `crit`, which currently work like `none`.

### Three ways to write the value

| Form | Used in | Example |
|---|---|---|
| An integer | `add`, `late` | `3` adds 3, `-2` takes off 2 |
| An integer | `mul` | A percentage: `150` multiplies by 1.5, `100` changes nothing, `0` gives 0 |
| `new[] { numerator, denominator }` | `mul` only | `new[] { 1, 3 }` is one third. `damage` uses the exact fraction; other numbers round it down to a whole percentage first, 33 here |
| A `Func<Row, Row>` | All | Receives the situation and returns the number to add or multiply by |

The function returns a dictionary with integers:

| Segment | Key to return | Example |
|---|---|---|
| `add`, `late` | `value` | `new Row { { "value", 5 } }` |
| `mul` | `pct` | `new Row { { "pct", 150 } }` |
| `mul` | `num` and `den`; `den` is 1 if omitted | `new Row { { "num", 1 }, { "den", 3 } }` |

Returning `null` or an empty dictionary changes nothing. If both `pct` and `num` are there, `pct` is used.

## Reference: numbers you can change

"Limit" is the most a single modifier can add or take off. Anything beyond is cut to the limit, with a line in the log. `mul` is always 0 to 1000000.

| Number | What it changes | `seg` | `ways` | `items` | Limit |
|---|---|---|---|---|---|
| `hit` | Hit chance, in points | `add`, `late` | `gun`, `melee`, `zap`, `hand_shot` | Yes | 100 |
| `dodge` | Dodge, in points | `add` | None | No | 100 |
| `crit` | Critical chance out of a thousand: 50 is 5%. Rats and others that cannot be crit are not affected | `add` | `gun`, `melee`, `zap`, `hand_shot` | Yes | 1000 |
| `damage` | Damage of one hit, before armor | `add`, `mul`, `late` | `gun`, `melee`, `zap`, `hand_shot`, `second_blade`, `thorn`, `shell` | Yes | 999 |
| `taken` | Extra health lost per hit, after armor; negative means less. A hit that was already 0 stays 0. Not shown in previews | `add`, `mul`, `late` | None | No | 999 |
| `pain_pct` | Pain gained per hit | `mul` | None | No | |
| `ap` | AP cost. Firing costs at least 1, everything else at least 0 | `add` | All `pay_` situations | Yes | 99 |
| `stamina` | Stamina cost, at least 0 | `add` | Same as `ap`, but only `pay_skill`, `pay_melee` and `pay_aim` cost stamina | Yes | 99 |
| `cells` | Tiles per move, at least 0 | `add` | `my_walk`, `my_charge`, `my_step`, `card_walk`, `foe_walk` | No | 99 |
| `kick` | Recoil per shot | `mul` | None | Yes | |
| `shots` | Shots per action. Only the player's bullet guns, not shotguns or grenades. At least 1, and never more than what is loaded | `add` | None | Yes | 999 |
| `again` | Chance to fire again after an action, in points. Player only | `add` | None | Yes | 100 |
| `wear` | Maintenance lost by firing | `mul` | None | Yes | |
| `max_hp` | Maximum health, the player and allies only. Worked out again only on entering a room or using steroid serum, and for an ally when it is placed | `add` | None | No | 999 |
| `max_stamina` | Maximum stamina, player only | `add` | None | No | 999 |
| `alert_gain` | Cells the alert bar rises, at least 0. Interface version 14 | `add`, `mul` | All `alert_` situations | No | 20 |
| `stamina_gain` | Stamina regained on entering a room or by Breathe. Interface version 14 | `add`, `mul` | `regain_room`, `regain_breathe` | No | 999 |

- **Things that are free**, such as a free aim or reload, stay free. `ap` and `stamina` do not make them cost anything.
- **`alert_gain`**: adds apply first, then multipliers. A rise that was 0 to begin with is not asked. Fractions are kept, one pool per room, until they make a whole cell; leaving the room or loading a save keeps them. Only rises are changed: falling Alert and cells already filled are untouched; at 0 the bar never rises, but enemies who see the player or hear gunfire still spot them. Whose number it is: the walker for walking, the unit you are controlling for actions on your turn, the player for the clock and for a missing comrade, so `side` set to `you` covers the clock. Item descriptions still give the base number. `row` is not shown anywhere.
- **`stamina_gain`**: changes the base amount (3 both on entering a room and for Breathe), rounds down after multiplying, and only then applies the hunger and thirst cuts: a hungry or thirsty player still gets 1, a starving or dehydrated one gets nothing. The food and water cost is unchanged. It does not change what energy drinks or frozen food restore. `row` is not shown anywhere.
- **Single and 3-Round Burst** also get `shots`. A fire function that fixes its own number of shots does not.

### What the situations mean

| Situation | Meaning |
|---|---|
| `gun` | Bullets and pellets from a gun |
| `melee` | A melee strike, including the one at the end of a charge. Enemies hitting with a gun stock count too |
| `zap` | Stun guns |
| `hand_shot` | The blade fired from a Bionic Hand |
| `second_blade` | The second cut from a Bionic Hand's blade after a melee strike |
| `thorn` | The Bionic Hand's blade cutting back after a melee hit |
| `shell` | Anything that explodes: launched grenades, underbarrel grenades and thrown items |
| `pay_shot` | Firing |
| `pay_melee` | Heavy Strike, Light Strike, Knockback |
| `pay_skill` | Skills such as Charge, Sprint, Overwatch and Volley. See `act` for the names |
| `pay_reload` | Reloading |
| `pay_aim` | Aiming |
| `pay_equip` | Taking an item in hand |
| `pay_drug` | Taking drugs |
| `pay_food` | Eating and drinking |
| `pay_medic` | Bandaging, injections, helping someone |
| `pay_leave` | The extra cost of walking away from an adjacent enemy |
| `pay_break` | Breaking free when grabbed |
| `my_walk` | The player moves |
| `my_charge` | The player charges |
| `my_step` | The player moves some other way: the steps before and after Point-Blank, or free tiles from a stock or a scope. Each grant counts once. Interface version 20 and up |
| `card_walk` | An enemy moves according to the intent card shown |
| `foe_walk` | An enemy without an intent card moves or charges, or shifts between two shots |
| `alert_near` | Alert: stopping beside someone who has not spotted you, or passing by them |
| `alert_pry` | Alert: forcing a lock or a shutter, bashing a door, raising shutters with a switch |
| `alert_miss` | Alert: missing someone who has not spotted you; someone sees a comrade hit but not you |
| `alert_lure` | Alert: thrown junk, thrown casings, the laser dot, an enemy done opening an empty gift box |
| `alert_smoke` | Alert: an enemy sees the smoke you threw |
| `alert_missing` | Alert: an enemy finds someone missing |
| `alert_clock` | Alert: the rise every turn (calm, someone down, in combat) |
| `alert_mod` | Alert: raised by another mod |
| `regain_room` | Stamina: regained on entering a room |
| `regain_breathe` | Stamina: regained by Breathe |

### What the function can read

Every number gives these:

| Key | Type | What it is |
|---|---|---|
| `who` | dictionary | Whose number it is. See [dictionary of a person](#dictionary-of-a-person) |
| `vs` | dictionary | The person on the other side, same as `who`. The key is missing when there is nobody, so check `ContainsKey` first |
| `round` | `int` | Which round it is. Missing outside a room |
| `room` | dictionary | Your states on this room: state name to fields. Missing outside a room |

What each number gives on top:

| Number | `vs` | Other keys |
|---|---|---|
| `hit` | Yes | `way`, `item`, `distance`, `shot` |
| `crit` | Yes | `way`, `item`, `distance` |
| `damage` | Yes | `way`, `item`, `distance`, `aim_layers`, `overflow`, `rounds`, `pellets`, `sneak`, `crit_pct`, `part_pct`, `dodged` |
| `again` | Yes | `item`, `hand`, `mode`, `distance` |
| `taken` | Only when the player is the attacker | None |
| `dodge`, `pain_pct`, `max_hp`, `max_stamina` | No | None |
| `ap`, `stamina` | No | `way`, `item`, `act` |
| `cells` | No | `way`, `now` |
| `alert_gain`, `stamina_gain` | No | `way`, `amount` |
| `kick` | No | `item`, `pull` |
| `shots` | No | `item`, `hand`, `mode`, `loaded`, `per` |
| `wear` | No | `item` |

| Key | Type | What it is |
|---|---|---|
| `way` | `string` | The situation, with the names from the table above |
| `gun` | dictionary | Only when a gun of the player is used; every number that has `item` also has it. See [dictionary of a gun](#dictionary-of-a-gun). Interface version 9 |
| `item` | `string` | Item ID of what is used. For an underbarrel grenade it is the gun that carries the launcher. An empty string when no item is named, such as for skills, drugs, enemy melee and thrown items |
| `distance` | `int` | Tiles to the target. Only for `gun`, `hand_shot`, `shell` and for `again`; not for melee or stun guns |
| `shot` | `int` | Which shot of this action, counted from 0. Missing in `late` |
| `aim_layers` | `int` | How many times aim is stacked, 0 when not aimed |
| `overflow` | `int` | Hit chance above 100 turns into damage; this is how many points were above |
| `rounds` | `string` | Ammo type: `standard`, `piercing`, `non_lethal` or `airburst`. For `shell` it is the type of that grenade; thrown items are always `standard` |
| `pellets` | `int` | How many pellets hit. 0 when it is not a shotgun |
| `sneak` | `bool` | Whether this is a Sneak Attack |
| `crit_pct` | `int` | Critical multiplier in percent, 100 without a critical |
| `part_pct` | `int` | With a body part chosen, multiplier of the part this bullet hit, in percent; 100 without one |
| `dodged` | `bool` | Whether the target dodged the blast. Meaningful only for `shell` |
| `hand` | `int` | Which hand: 0 left, 1 right, -1 not in hand |
| `mode` | `string` | Fire mode ID, such as `"Burst"` or `"yourmod.two_shots"` |
| `loaded` | `int` | Rounds left in the magazine |
| `per` | `int` | Rounds spent per shot |
| `pull` | `int` | Shots in this action |
| `act` | `string` | Which action, see the next table. An empty string when it is neither a skill nor melee |
| `now` | `int` | Tiles so far, before your modifier |
| `amount` | `int` | The base number of cells or points, before any add or mul |

Values of `act`:

| Situation | Values |
|---|---|
| `pay_melee` | `light_melee` Light Strike, `knock_melee` Knockback. A Heavy Strike is not a skill and gives an empty string |
| `pay_skill` | `charge` Charge, `sprint` Sprint, `watch` Overwatch, `snipe` 8x Overwatch, `retaliate` Retaliate, `dazzle` Dazzle, `laser` Laser Dot, `volley` Volley, `twin_strike` Flurry, `cqb` Point-Blank, `pry` Shove, `hand_shot` firing the blade, `breathe` Catch Breath, `guard` Guard, `power_shock` Overcharge |

When a preview shows what would happen from another tile, `distance` and the `x` and `y` of both people are for that tile. When a burst is previewed, every shot is asked with the health and pain from before the attack. In the real attack, later shots see a target already hit by the earlier ones.

### Dictionary of a person

`who` and `vs` both look like this:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | The person's number |
| `ours` | `bool` | Whether they are on the player's side |
| `hero` | `bool` | Whether this is the player's own character |
| `kind` | `string` | Who it is, see the next table. The player is `player`, an ally is its registered name, and an ally of another mod is `mod_id:name` |
| `x`, `y` | `int` | Which tile they are on |
| `hp`, `max_hp` | `int` | Health and maximum health |
| `pain` | `int` | Pain, 0 to 100 |
| `down` | `bool` | Whether they are down |
| `bleeding` | `int` | 1 while bleeding, 0 otherwise. Only inside a room. Interface version 18 |
| `states` | dictionary | Your states on this person: state name to a dictionary of fields. States of other mods are not visible |
| `armor_dur` | `int[]` | Durability left on each armor piece. Only on the hero and allies wearing armor. Interface version 12 |

- **`guns`**: only on the `hero` in `ctx`. The guns in the player's two hands, each a [dictionary of a gun](#dictionary-of-a-gun) plus `hand`, `loaded` (rounds in the magazine) and `mode` (fire mode). Interface version 9.
- **`masked`**: `bool`, only on the `hero` in `ctx`. Whether the player is wearing a headscarf that still has durability. Interface version 10.
- **Outside a room**: `max_hp` and `max_stamina` are also asked on the route map, and `regain_room` of `stamina_gain` is asked just before entering a room. `who` then has only `ours`, `hero`, `pain` and `states`, and `ctx` has no `round` or `room`.
- **In `before_down`**: there is no `hp` or `pain`.
- **When the person is not known**: `who` has only `ours` and `hero`. If your function covers both sides, check `ContainsKey` before reading other keys.

| `kind` | Who |
|---|---|
| `rat`, `rat_meat` | Rat, Meat Rat |
| `thief`, `thief_knife` | Thief with a club, with a knife |
| `thief_gun10`, `thief_gun22` | Thief with a 10mm pistol, with a .22 pistol |
| `thief_carrier` | Carrier |
| `scavenger`, `scav_raider` | Scav, Raider Scav |
| `cartel_melee`, `cartel_gun` | Cartel Soldier with a melee weapon, with a gun |
| `merc_melee`, `merc_gun` | Upper district mercenary with a melee weapon, with a gun |

### Dictionary of a gun

Interface version 9 and up. Two guns of the same model have the same `id` but different `no`.

| Key | Type | What it is |
|---|---|---|
| `id` | `string` | Item ID |
| `no` | `int` | The number of this very item, the `uniqueId` of the vanilla item. It stays the same when the gun changes hands, leaves the store or is loaded from a save |
| `states` | dictionary | Your states on this gun: state name to a dictionary of fields |

Enemy guns and the guns allies fire through `strike` have no number, and there is no `gun` key for them.

## Reference: register_state

Registers a state. This only tells The Long Night that the state exists; putting it on someone is a separate step.

```csharp
register_state(string source, string name, Dictionary<string, object> options)
```

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `ends` | See the next table | Required | When it comes off by itself |
| `on` | `"unit"`, `"room"` or `"gun"` | `"unit"` | Whether it goes on a person, on the room or on one gun. `"gun"` needs interface version 9 |
| `fields` | dictionary: name to integer or `int[]` | No fields | Fields and their starting values. A field can be a list of integers, for keeping a separate number for each of a group of things. With a decimal, the whole state is refused |
| `badge` | localization key | Not shown | Text on the status chip. The same key plus `_tip` is the tooltip. In both, `{0}`, `{1}` stand for the field values, in alphabetical order of field name |

| `ends` | When it comes off | For room states |
|---|---|---|
| `"turn_end"` | The player ends the turn | Yes |
| `"acted"` | This person has acted. On the player, when the turn ends. A round in which an enemy is stunned or in too much pain to act does not count, and the state stays | No |
| `"round"` | All enemies have acted, end of the round | Yes |
| `"room"` | The player leaves this room | Yes |
| `"trip"` | This trip ends | No |

Gun states can use all five; `"acted"` comes off when the player ends the turn. Gun states have no chip, so `badge` does nothing for them. Use `tell` to show something to the player.

When the time comes, your functions for that moment run first, and then the state comes off.

There are three ways to put a state on:

| Where | Use | On whom |
|---|---|---|
| Outside moment functions, such as in `nightrun:arrived` | `put_state` | The player, or this room |
| In a moment function | `set_state` from `ctx` | Anyone, this room, or one of the player's guns |
| In a fire function | `Status`, see [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md#status) | An enemy just hit |

## Reference: put_state and drop_state

`put_state` puts a state on the player (or this room). If it is already on, only the fields you give are changed. `drop_state` takes it off.

```csharp
bool put_state(string source, string name, Dictionary<string, object> vars)
bool drop_state(string source, string name)
```

- **`vars`**: field name to integer, or `int[]` for a field registered as a list. With `null`, a new state starts with the registered values, and one that is already on keeps its fields. They are not reset.
- **Only your own states** can be changed.
- **Returns `true`**: done.
- **Returns `false`**: the state was never registered; it is a gun state (use `set_state`); the player is not on a Night Run; an action is being carried out, or you called it in a moment function (use `set_state` there); or it is a room state and the player is not in a room. `drop_state` also returns `false` when the state was not on.

## Reference: register_moment

Registers a moment function.

```csharp
register_moment(string source, string name, string moment, Dictionary<string, object> options, Action<Dictionary<string, object>> act)
```

| Parameter | What to write |
|---|---|
| `source` | Your mod ID |
| `name` | A name you pick. `tell` uses it to find text in the localization table |
| `moment` | Which moment, see the next table |
| `options` | See the table after that. Can be `null` if you need none |
| `act` | The function to call, which receives a `ctx` |

### Which moments there are

| Moment | When it is called | `who` |
|---|---|---|
| `turn_start` | The player's turn begins, AP already dealt out | The player |
| `round_start` | The round begins, once per round, after `turn_start` | None |
| `turn_end` | The player ended the turn, and enemies have not acted yet | None |
| `acting` | An enemy is about to act. Not called for one who is stunned or in too much pain to act | That enemy |
| `acted` | An enemy has acted | That enemy |
| `unit_end` | End of the round, once for everyone still up, the player included | That person |
| `round_end` | End of the round, after every `unit_end` | None |
| `stepped` | Someone moved one tile | The one moving |
| `before_down` | Health reached 0, but the person is not down yet. Called for both sides | The one going down |
| `downed` | An enemy went down. Not called for the player. With `who`, also called when an ally goes down | The one who went down |
| `card_played` | An enemy finished an [intent card](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-a-new-intent-card) that a mod registered. Not called for The Long Night's own cards, on the turn spent charging, or when he is interrupted or goes down | The enemy who played it |
| `fired` | One of the player's guns has finished firing and every shot has landed. A volley calls it once per gun. Firing at a shutter or cover counts too. Not called when no shot went off. Stun guns and thrown items do not count. Interface version 9 | The player |
| `reloaded` | The player has reloaded, swapped the cell of a gun or loaded an underbarrel grenade, inside a room. Not called on the route map or for the cell of a stun weapon. Interface version 9 | The player |
| `hurt` | Someone lost health, including from bleeding and your own `lose_hp`. Called once per shot of a burst, and once per person for a blast of pellets. Also called for the hit that takes them down, after `downed`. Interface version 9 | The one who lost health |
| `dropped` | Trial. An enemy with `carries` goes down, surrenders, or throws it down and flees in pain. Not called when he gets out of the door. Interface version 10 | The one who dropped it |
| `cleared` | The room is announced as cleared, once per room; not called again when you come back. Interface version 18 | The player |

- **Attacking inside `fired`**: `strike`, `strike_blast`, `shift` and `lay` all work. What you do there never calls `fired` again, and `extra` is true in any `hurt` it causes.
- **`hurt` can only look**: the only actions are `look`, `get_state`, `set_state`, `drop_state`, `tell` and `stop`, because an attack may still be halfway through. To hit or damage someone in response, record it in a state here: for damage done by the player's gunfire, act in `fired`; for damage taken on the enemies' turn, act in that enemy's `acted`, where `strike` needs `by` set to whoever does the hitting (left out, it is that enemy, and nothing happens). `turn_end` is a whole round late. See the example below.
- **Order within a round**: `turn_start`, `round_start`, the player acts, `turn_end`, `acting` and `acted` for each enemy, `unit_end`, `round_end`.
- **On entering a room**: `turn_start` and `round_start` of the first round are called right away.
- **`before_down`**: The Long Night's own ways to survive, such as Smelling Salts, go first. If one is used, your function is not called. If your function leaves the person with more than 0 health, they stay up and functions of later mods are not called.
- **After the fight is over**: nothing is called.
- **Allies**: a moment without `who` is called for the player and enemies only, never for allies.
- **A fallen ally**: in `downed` it can still use `strike`, `strike_line` and `strike_blast`, see [Act as it goes down](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#act-as-it-goes-down). Interface version 12.

Hitting back: `hurt` only records a state, and damage from the enemies' turn is settled in that enemy's `acted`.

```csharp
private static void Grudge()
{
    State("grudge", new Row { { "ends", "round" } });

    // An enemy hit the player: mark that enemy
    Moment("grudge_mark", "hurt", null, ctx =>
    {
        if (!ctx.ContainsKey("by") || !(bool)((Row)ctx["who"])["ours"] || (bool)((Row)ctx["by"])["ours"]) return;
        Do(ctx, "set_state", new Row { { "name", "grudge" }, { "target", ((Row)ctx["by"])["id"] } });
    });

    // Once he has acted, the player hits back; by is required, or it would be the enemy himself
    Moment("grudge_hit", "acted", null, ctx =>
    {
        if (!(bool)Do(ctx, "get_state", new Row { { "name", "grudge" } })["has"]) return;
        Do(ctx, "drop_state", new Row { { "name", "grudge" } });
        Do(ctx, "strike", new Row { { "target", ((Row)ctx["who"])["id"] }, { "by", Me(ctx) }, { "damage", 6 }, { "hit", 1000 } });
    });
}
```

### Moment options

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `state` | Same as `state` for modifiers | No state needed | Called only while `who` has this state. The three moments without `who` can only use a room state. Only `fired`, `reloaded`, `hurt` and `downed` can use a gun state, and it is looked up on `gun` |
| `when` | `Func<Row, bool>` | Always called. Required for `stepped` and `before_down` | Your function is called only if this returns true. It can read the same keys as `ctx`, without `preview` and the actions |
| `walks` | string array | All kinds of movement | `stepped` only. Which kinds of movement it covers |
| `who` | An ally's registered name, or `"ally"` | Called for the player and enemies only | Called only for this kind of ally; `ally` means any kind. Only `turn_start`, `unit_end`, `stepped`, `before_down`, `downed` and `hurt` accept it |

For `before_down`, `when` should return true only if you really keep the person up. The Long Night uses the answer to preview whether pellets pass through them.

Values for `walks`:

| Movement | Who is moving |
|---|---|
| `mine` | The player, moving or charging |
| `move` | An enemy moving as planned |
| `run` | An enemy charging |
| `alarm` | Someone going to the alarm |
| `haul` | Someone hauling goods |
| `burrow` | Someone digging underground |
| `patrol` | Someone on patrol |
| `wander` | Someone wandering |
| `check` | A Checker on their loop |
| `look` | Someone coming to look at a disturbance |

## Reference: ctx

The dictionary a moment function receives. After the function returns it no longer works.

### What you can read

| Key | Type | When it is there | What it is |
|---|---|---|---|
| `moment` | `string` | Always | Which moment |
| `preview` | `bool` | Always, but not in `when` | Whether this is a trial run |
| `round` | `int` | Always | Which round it is |
| `room` | dictionary | Always | Your states on this room: state name to fields |
| `who` | dictionary | Not in `round_start`, `turn_end` and `round_end` | [Dictionary of a person](#dictionary-of-a-person) |
| `hero` | dictionary | Always, but not in `when` | The player's own character, a [dictionary of a person](#dictionary-of-a-person) |
| `controlled` | dictionary | Always, but not in `when` | The one the player is controlling now. It is `hero` when nobody was switched to, and during the enemies' turn |
| `by` | dictionary | Only `downed`, and only when the player's side did it | Who took them down, a [dictionary of a person](#dictionary-of-a-person) |
| `ap` | `int` | Only `turn_start` with `who` | AP this ally holds after getting this turn's. Interface version 12 |
| `stunned` | `bool` | Only `turn_start` with `who` | Whether it is stunned this turn. Interface version 12 |
| `from`, `to` | dictionary with `x`, `y` | `stepped` only | The tile left and the tile entered |
| `cell` | `int` | `stepped` only | Which tile of this move, counted from 0 |
| `walk` | `string` | `stepped` only | Kind of movement, same names as `walks` |
| `gun` | dictionary | Always in `fired` and `reloaded`; in `downed` and `hurt` only when a gun of the player did it | Which gun, a [dictionary of a gun](#dictionary-of-a-gun). For someone who bled out, the last gun that hit them |
| `mode` | `string` | Only `fired` | Fire mode ID |
| `under` | `bool` | Only `fired` | Whether it was the underbarrel grenade |
| `before` | `int` | Only `fired` | Rounds in the magazine before firing, or in the launcher for an underbarrel grenade |
| `loaded` | `int` | `fired` and `reloaded` | Rounds in it now |
| `rounds` | `string` | `fired` and `reloaded` | Ammo type. Missing when a cell was swapped |
| `shots` | `int` | Only `fired` | Shots that really went off. For shotguns, one per barrel |
| `jammed` | `bool` | Only `fired` | Whether the gun jammed partway |
| `hits` | `Row[]` | Only `fired` | Everyone who was hit: `who` is a [dictionary of a person](#dictionary-of-a-person) as they are now (see `down`), `hits` how many shots or pellets landed, `hp` how much health they lost in total |
| `cells` | `Row[]` | Only `fired` | Tiles the bullets or pellets went through, empty ones and cover included, each with `x` and `y`. Not the wall that stopped them, nothing behind it, and not the player's own tile. For grenades, the tiles in the blast |
| `what` | `string` | Only `reloaded` | `magazine`, `cell`, or `under` for an underbarrel grenade |
| `by` | dictionary | `hurt`, when it is known who did it | Who did it, a [dictionary of a person](#dictionary-of-a-person) |
| `hp` | `int` | Only `hurt` | Health lost this time |
| `way` | `string` | Only `hurt` | `gun` bullets and pellets, `melee`, `blast`, `hole` bitten from a rat hole, `mod` a mod's `lose_hp`, `wound` bleeding and the like |
| `extra` | `bool` | Only `hurt` | Whether a `fired` function caused it |
| `carries` | `int` or `string` | Only `dropped` | What was dropped: a number is money, a string is an item id. The Long Night already leaves the item on the floor; money is up to you |
| `card` | `string` | Only `card_played` | Which card, by the ID it was registered with |
| `hit` | `int[]` | Only `card_played` | IDs of the people it hit. For a card with `strike` set to `false`, the people standing in its cells |

These values are from when your function was called and do not follow your actions. For current values, use `look` or `get_state`.

### Actions

All are `Func<Row, Row>`. Call them with `Do(ctx, action, args)` from step 2. Numbers must be integers; decimals and text count as not given.

For `target`, write a person's number, or the dictionary from `who` or `look`. Without it the target is `who`, except for `tell`, where it is nobody. In moments without `who` you must give a `target`, or nothing happens.

| Action | Input | Returns | What it does |
|---|---|---|---|
| `look` | Nothing | `units`: `Row[]`; `["alert"]`, `["alert_max"]` | Looks at everyone in the room, see the table below. When the room has an alert bar, also gives the current and total cells (interface version 14); without a bar the two keys are absent |
| `roll` | `chance` out of a thousand, 0 to 1000 | `yes`: `bool` | Rolls a chance. 300 is 30% |
| `sound` | `x`, `y`, `noise` | `ok` | Makes a noise on a tile. `noise` is explained below |
| `get_state` | `name`, `target` or `gun` | `has`: `bool`; `vars`: dictionary | Whether a state is on, and its fields. Without the state, `vars` is empty |
| `set_state` | `name`, `target` or `gun`, `vars` | `ok`: `bool` | Puts a state on. If it is already on, only the fields you give are changed |
| `drop_state` | `name`, `target` or `gun` | `ok`: `bool` | Takes a state off. False if it was not on |
| `heal` | `amount` 0 to 9999, `target`, optional `fallen` | `done`: `int`, the actual amount | Restores health, up to the maximum. A line is logged when the player is healed. `fallen` true brings back a fallen ally, see [Bring it back](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#bring-it-back), interface version 12 |
| `mend_armor` | `amount`, `target`, optional `piece`, `cap` | `done`, `piece` | Restores durability of an ally's armor, see [Mend armor](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#mend-armor). Interface version 12 |
| `lose_hp` | `amount` 0 to 9999, `target` | `ok`: `bool` | Takes health off, ignoring armor. At 0 the person goes down as usual |
| `add_pain` | `amount` -9999 to 9999, `target` | `done`: `int`, the actual amount | Adds pain; negative takes it off |
| `add_ap` | `amount` -99 to 99, `target` | `done`: `int`, the actual amount | Adds AP; negative takes it off, down to 0. Works on the player and allies, returns 0 for enemies |
| `add_stamina` | `amount` -999 to 999, `target` | `done`: `int`, the actual amount | Adds Stamina; negative takes it off, down to 0, up to the maximum. Only the player has Stamina, returns 0 for anyone else. No food or water cost, writes nothing to the log. Interface version 14 |
| `break_attack` | `target`; `wind_up`, `bool`, false when left out; `only` | `ok`, and `why` when it was not stopped | Stops an enemy's attack for this round, see below |
| `turn_hostile` | `target`, or `all` set to true | `ok`, and `why` when nobody turned | Trial. Turns an enemy hostile, along with his pack or, if he is `neutral`, every other `neutral`; `all` means everyone standing in the room. Interface version 10 |
| `revive` | `hp`, 1 to maximum health, 1 if omitted | `ok`: `bool` | Leaves the one going down with this much health. Only in `before_down` |
| `stop` | Nothing | `ok`: `bool` | See below |
| `tell` | `target`, `amount` | `ok`: `bool` | Writes to the combat log and shows floating text, see below |
| `place` | `kind`, `cell` | `ok`, `id` or `why` | Puts an ally on the field, see [place](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#place) |
| `take_back` | `target` | `ok`, `who`, `ap` | Takes an ally back, see [take_back](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#take-back) |
| `strike` | `target`, `damage` and more | `ok`, `hit`, `lost`, `down` or `why` | Hits an enemy once, see [strike](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#strike) |
| `shift` | `how`, `target` and more | `ok`, `cells`, `stop` and more | Moves a person, see [shift](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#shift) |
| `play` | `sound`, the name of a sound in your mod; `motion`, a registered motion; `by`, optional | `ok` | Plays it for the player. For `motion` see [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md); there `by` may also be an enemy. Interface version 16. `by` is the ally on the field that makes the sound, the same as `by` of `strike`; leave it out for the actor itself. In moments with no actor, such as `turn_end`, you have to give it or nothing is heard. Put the sound file (wav, ogg or mp3) in the `Sounds/` folder of your mod; its name is the file name without the extension. The `sound` fields of allies, strikes and drops take the same name. Enemies do not hear it; use `sound` for that. Not played in previews. Interface version 9 |
| `next_to` | `target`; `cell`, `by` optional | `ok` | Only asks whether someone is adjacent, see [next_to](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#next_to) in Allies. Interface version 10 and up |
| `trip_get` | `name` | `value`: `int` | Reads a number kept for this trip, 0 if never written. Same numbers as in [site functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#keeping-numbers-in-buttons-and-moments). Interface version 9 |
| `trip_set` | `name`, `value` (integer) | ignore it | Writes a number kept for this trip. Interface version 9 |
| `route_note` | `name`, `text` (a localization key), `n` (integer) | ignore it | Keeps a line in the right column of the route map. The same `name` again changes it; without `text` it is removed. Shared with [site functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-ctx). Trial, interface version 10 |
| `job_info`, `job_step`, `job_keep`, `job_drop` | see [the ctx of site functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-ctx) | same as there | Ask about a job, count progress, keep a number with it, mark it as ruined, see [Let a person give jobs](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#let-a-person-give-jobs). Trial, interface version 10 |
| `theft_seen` | nothing | `ok`: `bool` | Counts as stealing in plain sight whether or not anyone saw it, same as in [site functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-ctx). Trial, interface version 10 |
| `steal` | nothing | `ok`, `seen`: `bool` | The player is stealing right now: everyone who can see it turns hostile and it counts as stealing in plain sight, the same as opening someone's container. If nobody sees it, nothing happens and `seen` is false. Hand over the goods yourself with `earn` or `give_item`. Trial, interface version 10 |
| `add_rep` | `faction`, `n`, `name` | `ok`: `bool` | Changes standing when the trip is settled, same format as in [site functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-ctx). Trial, interface version 10 |

- **Room states**: `get_state`, `set_state` and `drop_state` ignore `target`.
- **Gun states**: these three look at `gun`, the number of a gun or a dictionary from `gun` in `ctx` or `guns` on the `hero`. Without it they mean the `gun` in `ctx`; in button functions and in moments that have no `gun` you must write it. Interface version 9.
- **`noise`**: 1 carries 3 tiles, 2 and 3 carry 6, and 4 or more fills the room. Walls halve it. Whoever hears it notices the player. There is a sound only if someone within 10 tiles of the source is not yet fighting the player. A tile outside the map makes no sound.
- **`stop`**: no later function is called at this moment, your own included. In `acting`, the enemy does nothing this round. In `stepped`, an enemy stops on this tile and does nothing more this round. It does not stop the player from moving.
- **`break_attack`** (interface version 9 and up): this round the enemy does not strike, fire, throw flashbangs or steal, and does not hit back during the player's turn; the Gate Captain's responses all stop. Moving, fleeing, reloading, healing and throwing smoke go on as usual. The player sees the damage crossed out and the red tiles gone, and the combat log says the attack was interrupted; nothing is written when he was not going to attack this round, and `ok` is still true. It lasts until all enemies have acted this round.
  - While the enemy is winding up or about to release a big attack, it is not stopped unless you write `wind_up`: `ok` is false and `why` is `wind_up`. With it, that attack is called off at once, and the enemy does not attack this round either.
  - `why` can also be `target` (no such person, already down, or not an enemy) or `over` (the fight has ended).
  - With `only` set to `"gun"`, only shooting is stopped, and melee goes on. If the enemy was not going to shoot, nothing is stopped: `ok` is false and `why` is `gun`. This is the only word it takes for now; with any other, nothing is stopped and `why` is `only`. Interface version 18.
  - Stopping the same enemy again returns `ok` true and does not add another round.
- **`tell`**: the keys are the name of the moment plus `.log` (combat log) and `.float` (text above the head). If one is missing, that part is not shown. `{0}` is the name of `who`, `{1}` the name of `target`, and `{2}` the `amount`.
- **Losing health and gaining pain are not logged by themselves.** Use `tell` to let the player know.
- **How often**: one call of your function can use at most 100 actions. If your actions set off other moment functions, those can use at most 1000 between them.

For each person, `look` returns:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | The person's number |
| `ours` | `bool` | Whether they are on the player's side |
| `hero` | `bool` | Whether this is the player's own character |
| `controlled` | `bool` | Whether this is the one the player is controlling |
| `x`, `y` | `int` | Which tile they are on |
| `down` | `bool` | Whether they are down |
| `hp` | `int` | Health |
| `armor` | `int` | Durability left on their armor, all pieces together |
| `aiming` | `int` | Number of the person they are aiming at, 0 for nobody |
| `kind` | `string` | What kind of person: the kind name for an enemy, the full registered name for registered enemies and allies. From API version 10 |
| `hostile` | `bool` | Whether they have turned hostile; false for your side. From API version 10 |
| `ap` | `int` | AP in hand. Hero and allies only. Interface version 12 |
| `stunned` | `bool` | Whether they are stunned. Hero and allies only. Interface version 12 |
| `armor_dur` | `int[]` | Durability left on each armor piece. Only on the hero and allies wearing armor. Interface version 12 |

### Dialogs, money and items (trial)

From interface version 10. **Trial**: names may still change, so check the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) before you release.

Works the same way in button functions, in the moments above, and in `arrive` and `room_done` of [sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#add-a-station-without-a-fight).

```csharp
// Show a dialog: bring the thing back for a reward, or buy one for 30 credits
private static void Keeper(Row ctx)
{
    if (ctx.ContainsKey("preview") && (bool)ctx["preview"]) return;
    if (ctx.ContainsKey("complete")) Do(ctx, "complete", null);   // as a stop's arrive it must mark the station done, or the stations behind it stay unreachable
    bool rich = (int)Do(ctx, "cash", null)["value"] >= 30;
    Do(ctx, "show_dialog", new Row
    {
        { "who", "yourmod:keeper" },
        { "look", "maleScav1" },                                        // A portrait of the base game's customers
        { "lines", new[] { "yourmod:keeper_hello", "yourmod:keeper_offer" } },   // One page per line
        { "choices", new[]
            {
                new Row { { "text", "yourmod:keeper_trade" }, { "pays", "yourmod:keeper_reward" }, { "act", new Action<Row>(Trade) } },
                new Row { { "text", "yourmod:keeper_buy" }, { "can", rich ? (object)true : "yourmod:keeper_poor" }, { "act", new Action<Row>(Buy) } },
                new Row { { "text", "yourmod:keeper_leave" } },          // No act: just closes
            }
        },
    });
}

// Take two coils of wire, then give one item of the good tier
private static void Trade(Row ctx)
{
    if ((bool)Do(ctx, "take_item", new Row { { "item", "wire" }, { "count", 2 } })["ok"]) Do(ctx, "draw_loot", new Row { { "tier", "good" } });
    else Do(ctx, "show_dialog", new Row { { "who", "yourmod:keeper" }, { "look", "maleScav1" }, { "lines", "yourmod:keeper_no_wire" } });
}

// Give it only once the money is paid
private static void Buy(Row ctx)
{
    if ((bool)Do(ctx, "pay", new Row { { "amount", 30 } })["ok"]) Do(ctx, "give_item", new Row { { "item", "bandage_item" }, { "count", 2 } });
}
```

| Action | Pass in | Returns | What it does |
|---|---|---|---|
| `show_dialog` | see below | `ok` or `why` | Shows a dialog |
| `cash` | nothing | `value`: `int` | How many credits the player has |
| `pay` | `amount`, 1 to 1000000 | `ok` or `why` | The player pays. If they cannot afford it nothing is paid and `why` is `cash` |
| `earn` | `amount`, 1 to 1000000; optional `stolen` | `ok` or `why` | Gives the player money. With `stolen` set to true it counts as stolen |
| `take_item` | `item`, and `count` or `uses` | `ok`, `count`, `uses` or `why` | Takes carried items. With an item ID in `item` it collects from every stack of that item, held ones last; with a number it takes only from that stack. With `ground` set to true it also takes from the ground. The rest is the same as [use_item](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#carried-and-use-item) |
| `give_item` | `item`, an item ID; `count`, 1 to 10; optional `stolen` | `ok` or `why` | Gives items. With `stolen` set to true they count as stolen from this site on this trip: they carry heat, and cost reputation if the player was spotted |
| `draw_loot` | `tier`, `challenge`, `stolen` as above | `ok` or `why` | Draws one item from this site's loot table. `tier` is `common`, `good`, `hot` (stolen goods) or `jackpot`. Challenges and security count as usual; `challenge` set to false leaves challenges out |

- **Items go on the ground** and count as loot from this trip. In a room, what does not fit is added to Spoils when you leave. On the route map, Spoils opens right away. At most 30 items per room, counted together with `drop_item`.
- **Money and given items** get a line in the log by themselves. Taken items do not; use `tell` for that.
- **Take first, then give**: go on only if `pay` or `take_item` returned true in `ok`.
- **On the route map**, `give_item` and `draw_loot` return false in `ok` when nothing was given: `why` is `item` (no such item), `tier` (the site has no loot table) or `most` (30 items reached). When selling, give the item first and take the money once that worked. In a room, `ok` only means the request was noted; the item appears when the animation gets there.
- **You can call them in previews**: no real money or items move, and no dialog appears.
- Other values of `why`: `over` means the fight has ended; `amount`, `item`, `tier` and `dialog` mean something was written wrong, and a line in the log says what.

Parameters of `show_dialog`. All text is given as localization keys; with numbers, write `new object[] { key, number }`; in the `text` and `pays` of a button, a slot can also take `new Row { { "item", item id } }` to show that item's name (API version 21):

| Parameter | What to write | If left out |
|---|---|---|
| `who` | The name on the name plate. | No name plate. |
| `look` | The portrait: an image in your mod's `Textures`, or the name of a base game customer portrait such as `maleScav1`. | No portrait; the text takes the full width. |
| `lines` | One or more lines, one page each. The effect tags of the base game's dialogue work, such as `<wave>` and `<shake>`. | Required. |
| `choices` | The choices, up to 5, see the next table. | One "Leave". |

| Field of a choice | What to write | If left out |
|---|---|---|
| `text` | The text on the button. | Required. |
| `pays` | The reward or cost, shown after the button text. | None. |
| `can` | False, or the reason it cannot be chosen. Such a button is gray and shows the reason. | Can be chosen. |
| `act` | The function to call, an `Action<Row>`. Its `ctx` is the same as in the function that showed the dialog, and it can show another one. | Just closes. |

- A line too long for one page is split at the end of a sentence. The buttons appear on the last page.
- The player cannot do anything else while a dialog is open. Several dialogs wait in line and appear one by one.
- In a room, the dialog appears after the animations finish and the box window or lock disc is closed. Choosing costs no AP.
- If every choice is gray, a "Leave" button is added at the end.

### Counters (trial)

Since interface version 10. **Trial**: names may still change.

These open the base game's shop counter: their items on the left, the player's on the right, with the base game's price tablet and deals. They work wherever `show_dialog` works. A common place is the `act` of a dialog choice.

```csharp
// A stall: three goods, buys at 70%, carries 200
private static void Shop(Row ctx)
{
    Do(ctx, "open_trade", new Row
    {
        { "name", "shop" }, { "who", "yourmod:keeper" }, { "look", "maleScav1" }, { "lines", "yourmod:keeper_shop" },
        { "goods", new object[] { "bandage_item", new Row { { "item", "wire" }, { "count", 2 } }, new Row { { "tier", "good" } } } },
        { "sell", 120 }, { "buy", 70 }, { "budget", 200 },
        { "refuses", new[] { "metal_ingot" } },
    });
}

// Hand over two wires and a bandage for a flashlight and 30 credits
private static void Errand(Row ctx)
{
    Do(ctx, "open_handover", new Row
    {
        { "who", "yourmod:keeper" }, { "look", "maleScav1" }, { "lines", "yourmod:keeper_errand" },
        { "wants", new object[] { new Row { { "item", "wire" }, { "count", 2 } }, "bandage_item" } },
        { "gives", new object[] { "flashlight" } }, { "pays", "yourmod:keeper_errand_pays" },   // The list shows the flashlight by itself; pays is only for the 30 credits
        { "act", new Action<Row>(ErrandDone) },          // Called only after the handover
    });
}

// Gives the 30 credits written on the list
private static void ErrandDone(Row ctx) { Do(ctx, "earn", new Row { { "amount", 30 } }); }
```

| Action | Returns | What it does |
|---|---|---|
| `open_trade` | `ok` or `why` | Buying and selling, until the player presses "Close" |
| `open_handover` | `ok` or `why` | Handing over what was asked for; closes by itself when done |

Both accept:

| Parameter | What to write | If left out |
|---|---|---|
| `who`, `look`, `lines` | Name, portrait and greeting, as in `show_dialog`. | `lines` is required. |
| `takes` | What they accept: a list of item IDs or base game category tags. | Everything. |
| `refuses` | What they refuse, written the same way. Overrides `takes`. | Nothing. |
| `back`, `table` | Background and table images from your mod's `Textures`, 512×288 pixels, stretched over the screen. The table is drawn in front of the portrait; leave the rest transparent. | The Long Night's stall. |
| `counts` | What gets recorded, see the last table. | Nothing. |
| `faction` | The faction whose reputation changes. Required when `counts` has `rep`. | No faction. |
| `act` | An `Action<Row>`. For a trade it is called after the player closes it, for a handover only once it is done. | Not called. |

`open_trade`:

| Parameter | What to write | If left out |
|---|---|---|
| `name` | The name of this stall. A stall is stocked once per trip; opened again, it keeps the remaining goods and money. | Required. |
| `goods` | What they sell, up to 24 entries. Each is an item ID, or `item` and `count`, or `tier` and `challenge` (drawn as in `draw_loot`). | Sells nothing. |
| `sell`, `buy` | The percentage of the normal price they ask and pay, 1 to 1000. | 100. |
| `budget` | How many credits they carry; when you buy from them, half of what you pay is added back, as in the base game. | No limit. |

`open_handover`:

| Parameter | What to write | If left out |
|---|---|---|
| `wants` | What they want. Each is an item ID or a category tag, or `item`, `count` and `name`. `name` is the text on the paper; without it the item's own name is used, so give one for a category tag. | Write one of this, `worth` and `worth_pct`. |
| `worth` | Items worth this many credits in total; `takes` decides which. | Write one of this, `wants` and `worth_pct`. |
| `worth_pct` | Items worth this percentage of the base value of what they give, such as 70. | Write one of this, `wants` and `worth`. |
| `stolen` | Whether they accept stolen items; also works for `open_trade`: `any` accepts all, `not_here` refuses items stolen from this site on this trip, `none` refuses anything with heat. | `any`. |
| `stolen_line` | What they say when the player hands over something stolen from this site, such as "This is from the camp!" | "I don't take goods of unknown origin." |
| `gives` | What the player gets, written like `goods`. | Nothing. |
| `pays` | One more reward line on the list, only for what is not in `gives`, such as money or reputation. The list already shows each item in `gives`, so naming them here repeats them. This line is only text; give the reward yourself in `act`. | No such line. |

| In `counts` | What is recorded |
|---|---|
| `rep` | Reputation with `faction`, by the base game's formula |
| `crime` | Evidence |
| `return` | Sold items count for returning customers and later reactions |
| `favor` | Wilde's favor |
| `stats` | The base game's trade statistics |

- **A handover must match exactly**: one item short, one too many, something they refuse, or a bag with something in it is not accepted, and they say why. Attachments go along with their gun. With `worth`, anything above the amount is not refunded.
- **The base game's packed materials** (electronic parts trays, compacted scrap, wire spools and so on) count as the material inside: with `wants` set to 2 `wire`, a wire spool with 2 left is an exact match and the whole spool is handed over. Upgrade tree costs work the same way, taking one unit at a time.
- **After closing**, items the player placed but did not trade return to the backpack, then to the ground. The counter closes first when leaving the room, extracting, going down or saving, so nothing stays on it. When going down, the items are lost under the same rules as the backpack.
- **Bought and received items** count as loot from this trip.
- Dialogs and counters share one line and appear one at a time.
- If something was written wrong, `ok` is false, `why` is `trade` or `handover`, and a line in the log says what.

## Reference: stat_fields

Lists in code which keys a number gives and which segments it accepts, as name to description.

```csharp
var fields = ModHelper.Lookup<Func<string, Dictionary<string, string>>>("nightrun", "stat_fields");
if (fields != null)
    foreach (KeyValuePair<string, string> kv in fields("damage")) UnityEngine.Debug.Log(kv.Key + ": " + kv.Value);
```

With the name of a number you get its keys, plus `(seg)`, `(ways)` and `(items)`, which say what it accepts. With `null` or an unknown name you get the list of all numbers.

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `登记` ("register"). The log is in Chinese only. Each line starts with `[登记] your mod 的 name：`, which the table leaves out. The same line is written only once.

| Line in the log | Why | What to do |
|---|---|---|
| `没有 XX 这个数，只有 …，不收`<br>There is no number XX, refused | The name of the number is wrong | Check [numbers you can change](#reference-numbers-you-can-change) |
| `没有 XX 这个时机，只有 …，不收`<br>There is no moment XX, refused | The name of the moment is wrong | Check [which moments there are](#which-moments-there-are) |
| `seg 在 XX 上只收 …，不收`<br>XX accepts only these for seg, refused | This number does not have that segment | Use one of those listed in the log |
| `ways 在 XX 上没有 YY，丢掉`<br>XX has no situation YY, dropped | This number does not have that situation | The other situations still count. If `ways 一种都不剩，不收` (none left, refused) follows, the whole modifier was refused |
| `XX 不看手上拿着什么，没有 items，不收`<br>XX does not look at hands, refused | This number does not accept `items` | Remove `items` and use `state` |
| `state 要状态名，或 [状态名, 变量, 等于几]，不收`<br>state needs a name, or name, field and value, refused | The array does not have three entries, or the third is not an integer | Write `new object[] { "charm", "left", 1 }` |
| `没有 XX 这一项，不看它`<br>There is no option XX, ignored | The name of an option is wrong | Check the options table. The other fields still count |
| `值要一个整数、[分子, 分母]（只有乘段收）或一个函数，不收`<br>The value must be an integer, a fraction (mul only) or a function, refused | You wrote a decimal, or the function has the wrong type | Write an integer, or `new Func<Row, Row>(…)` for a function |
| `值 超了，照 100 算`<br>The value is too large, 100 is used | It is above the limit | Make it smaller |
| `返回的 XX 不是整数，不收这一键`<br>The returned XX is not an integer, ignored | The function returned a decimal or text | Return an `int` |
| `返回的 XX 不认识（add 段只收 value），不收这一键`<br>The returned XX is unknown (add accepts only value), ignored | `add` and `late` need `value`, `mul` needs `pct` | Return that key |
| `ends 必填，只收 turn_end、acted、round、room、trip，不收`<br>ends is required, refused | `ends` is missing or wrong | Add it |
| `房间的状态没有 acted、trip，不收`<br>Room states have no acted or trip, refused | `on` is `room` and you used one of these | Use `turn_end`, `round` or `room` |
| `fields 要一张“名字 → 整数”的表，不收`<br>fields must map names to integers, refused | A field has a decimal, or it is not a dictionary | Use integers only |
| `stepped 必填 when：先问清要不要动手才走得到函数，不收`<br>stepped requires when, refused | `when` is missing. `before_down` has the same line | Add `when` |
| `when 要 Func<Dictionary<string, object>, bool>，不收`<br>when must be a Func, refused | `when` has the wrong type | Write `new Func<Row, bool>(…)` |
| `没登记过状态 XX，不做`<br>State XX was never registered, skipped | The state name in an action is wrong, or the state was refused | Make the names match, and fix the state's own error first |
| `状态 XX 挂在枪上，要写 gun：枪的编号，不做`<br>State XX is on guns, write gun, skipped | This moment has no `gun` and you gave none | Write `gun` |
| `是挂在枪上的，put_state、drop_state 不收；在函数里用 ctx 的 set_state，写 gun`<br>It is a gun state, refused | `put_state` cannot say which gun | Use `set_state` in a moment or button function |
| `XX 没有枪，YY 是挂在枪上的状态，这个条件永远不成立`<br>XX has no gun, this condition is never met | `state` names a gun state at a moment without a gun | Use `fired`, `reloaded`, `hurt` or `downed` |
| `没登记过这种状态，不做`<br>This state was never registered, skipped | The state name in `put_state` or `drop_state` is wrong | Same as above |
| `正在做动作，put_state、drop_state 不收；时机函数里用 ctx 的 set_state`<br>An action is being carried out, refused; use set_state from ctx | You called `put_state` in a moment function | Use `set_state` |
| `不在夜行里，put_state、drop_state 不收`<br>Not on a Night Run, refused | The player has not reached a site yet | Call it in `nightrun:arrived` |
| `房间的状态进了房间才放得了，不收`<br>Room states need a room, refused | The player is on the route map | Use `set_state` in `round_start` |
| `没登记过变量 XX，不写`<br>Field XX was never registered, not set | The field is not in `fields` | Add it when registering. This line starts with `[登记] your mod:state name：` |
| `出错，这间房剩下的不叫它：…`<br>Error, not called again in this room | Your function threw; the error name follows | Fix the function. Often it reads `vs` or `distance` when they are missing |
| `出错，这一次不算：…`<br>Error, ignored this time | Your function threw during a preview | Same as above |
| `动作调得太多，停在这里`<br>Too many actions, stopped here | A loop in the function never ends | Make the loop end |
| `函数返回以后又用它的 ctx，不做`<br>ctx was used after the function returned, skipped | You kept `ctx` and used it later | Use it only inside the function |
| `在只管答话的函数里用外面的 ctx 改局面，不做`<br>an outer ctx was used to change things inside an answer-only function, skipped | Inside `when`, a modifier or another function that only returns an answer, you called an action on the outer function's `ctx` | Move the action back into the function that received the `ctx`. The skipped action returns `ok` false and `why` `asking` |
| `名字里不能有冒号、竖线、换行，不收`<br>No colons, vertical bars or line breaks in names, refused | `name` or the mod ID contains one of these | Change it |
| `正在跑登记的函数，不收`<br>A registered function is running, refused | You register something inside your function | Move it to `ModHook.OnModItemDirectoryInit` |
| `[登记枪] …：打着仗不能登记，不收`<br>Cannot register during a fight, refused | Registered too late, the player is already in a room | Same as above |

Nothing in the log, but something is wrong:

| What you see | Why |
|---|---|
| A modifier or moment never does anything | The state or field name in `state` is wrong or was never registered. This is not logged |
| A function for `round_start`, `turn_end` or `round_end` is never called | `state` names a person's state. These three moments have no `who` and look only at room states. The log says so |
| An action has no effect | A number was a decimal such as `2.0`, which counts as not given, or the moment has no `who` and you gave no `target` |
| The row is a key such as `rifle_hit` | The key is not in your localization table, or `source` is not your mod ID |
| The hit preview has no row for the modifier | The collapsed preview has no breakdown; hold Left Shift. Damage modifiers have no row there, so look at the damage itself. After firing, the shot report has the row |
| `tell` shows nothing | Your localization table has no key made of the moment's name plus `.log` or `.float` |
| The state is gone on the next trip | `trip` lasts one trip. Put it on again in `turn_start`, as in [step 2](#step-2-3-only-while-carrying-a-charm) |

# Ponder

Hold W while pointing at something and The Long Night plays a short explanation: a small room where a few real actions happen under the real rules, with a few lines of text. You can register your own for your guns, buttons and enemies. Interface version 15 and later.

**What you end up with**: when the player points at your thing, the tooltip has an extra grey line "Hold W: Ponder", and holding W plays it. It is also listed in the handbook's Ponder chapter, where clicking the title opens it.

## Make one: the double tap

You need a registered gun and a fire mode first, see [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md).

```csharp
static Row Tap()
{
    return new Row
    {
        { "title", "yourmod:ponder_tap" },
        { "on", new[] { "item:yourmod.rifle" } },     // hold W while pointing at this gun
        { "you", new Row { { "gun", "yourmod.rifle" }, { "mode", "yourmod.tap" } } },
        { "foes", new Row { { "dummy", new Row { { "at", new[] { 4, 1 } }, { "hp", 500 } } } } },
        { "steps", new[]
            {
                new Row { { "say", "yourmod:ponder_tap_1" }, { "at", "hand.mode" } },
                new Row { { "do", "shoot" }, { "to", "dummy" }, { "want", "11" }, { "as", "s1" } },
                new Row { { "say", "yourmod:ponder_tap_2" }, { "at", "dummy.hp" } },
            }
        },
    };
}
```

Register it inside `ModHook.OnModItemDirectoryInit`:

```csharp
var ponder = (Action<string, string, Row>)lookup("register_ponder");
if (ponder == null) return;   // interface version 15 and later
ponder("yourmod", "tap", Tap());
ponder("yourmod", "support", Support());
```

`lookup` here is `name => ModHelper.Lookup<Delegate>("nightrun", name)`.

The text goes in your own localization files; in code you write it as "mod ID:key":

```
ponder_tap,"Double tap"
ponder_tap_1,"Double tap: one pull of the trigger fires two shots for {s1.cost} AP."
ponder_tap_2,"The first shot took {s1.dealt} HP."
```

`{s1.cost}` is replaced by the number worked out by the step named `s1`. Numbers follow the player's current settings, so don't type them in.

## Show your button

Write `button:name` in `do` and the button you registered with `register_action` is pressed, along the same path as in a real fight. A button belonging to an ally kind is pressed by the first such ally on the field (carry the item with `packs` and press the deploy button first). Write `button:name` in `on` and holding W on that button in the battle screen opens this explanation. Items in the small menus that open when you click a person or a thing are not recognized. For a complete example see `Support` in the sample mod's [GuidePonder.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuidePonder.cs).

In an explanation your button's functions cannot see what the player really carries or how much money they have. If your button checks for an item or money, write `carried` and `cash` in `you`:

| Written as | Meaning |
|---|---|
| `"carried", new Row { { "yourmod.module", 1 } }` | Carrying 1 of this module |
| `"carried", new Row { { "yourmod.cell", new Row { { "uses", 30 } } } }` | Carrying 1, with 30 uses left |
| `"cash", 200` | Has 200 credits |

## Fields of an explanation

`register_ponder(source, id, a table)`. Registering the same `id` again replaces it. A missing required field, or a wrong value in `you`, `foes` or a step, rejects the whole explanation; a wrong `group`, `on`, `order`, `slow`, `off` or `right` only drops that field, and a misspelled field name is ignored. All are written to the log. `ponder_fields` lists every field with its description.

| Field | What to write | If left out |
|---|---|---|
| `title` | Title, a localization key | Rejected |
| `steps` | Step by step, a list of dictionaries | Rejected |
| `on` | What opens it when pointed at, a list, see the next table | Only in the handbook |
| `group` | Category in the Ponder directory and handbook, one or a list (the directory lists it under each, the handbook under the first): `controls`, `resource`, `shooting`, `guns`, `care`, `armor`, `melee`, `gear`, `foes`, `stealth`, `identity`, `food`, `drugs`, `leave`, or your own localization key | Your mod's own section |
| `order` | Lower comes first when one thing has several | Registration order |
| `icon` | Picture at the top left: an item ID, or the name of one of the game's icons (`nr_icon_...`) | The first item in `on`, else the Night Handbook |
| `map` | A small room, strings drawn like site rooms, no people, exactly one `P`, at most 7 wide and 3 high | An empty floor |
| `you` | What the hero carries | Empty hands |
| `foes` | People in the room, name to dictionary | One unarmored thief named `foe` |

What you can write in `on`:

| Written as | What is pointed at |
|---|---|
| `item:item ID` | That item, or the gun in hand |
| `gun_class:smg` | Guns of that class |
| `ammo:piercing` | That round |
| `kind:gun`, `kind:armor`, `kind:melee`, `kind:ammo` | Things of that kind |
| `button:reload`, `button:name` | A button on screen |
| `foe:enemy name`, `card:intent card` | That kind of enemy, an enemy showing that intent card; names are written as in [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) for commanding them |
| `state:state name` | An enemy with that state: `windup`, `suppressed`, `unaware`, `challenge`, `peaceful`, or a state registered with `register_state` |
| `intent`, `bar:alert`, `bar:ap` | Intent card, alert bar, AP |
| `cell:box`, `cell:door`, `cell:wall` | That kind of tile |

## Hero and enemies

`you` takes:

| Field | What to write |
|---|---|
| `gun`, `ammo`, `loaded`, `spare`, `mode` | Gun item ID, round in the magazine, rounds in the magazine, spare rounds (round to count), fire mode |
| `parts`, `firepower` | Attachments on the gun, work the gun out with this Firepower |
| `melee`, `other`, `armor` | Melee weapon, other hand, armor |
| `items` | How many of `food`, `water`, `bandage`, `wire`, `crowbar` |
| `slot` | One item in the utility slot (something with an effect there, such as `flashlight` or `match_barrel`), only read from the opening `you` | Nothing |
| `care` | Gun maintenance in percent (read for `you` and for people in `foes`) | 100 |
| `packs` | `you` only: deployable items in the utility slots, a list of `{ item, states, hp, energy }` | Nothing |
| `hp`, `fed`, `water`, `pain`, `scarf` | `you` only: starting HP, Satiety, Hydration, Pain, headscarf durability. Writing `fed`, `water` or `pain` draws the side bars | Nothing |
| `carried`, `cash` | What your buttons see as carried and as money |

Each person in `foes` takes `at` (required), `hp`, `gun`, `look` (enemy name), `armor`, `mood`, `face`, `turn`, `card`. `mood`: `hostile` acts, `unaware` has not spotted you, `challenge` is challenging you, `trade` waits to deal. A still target if left out.

## Steps

A step is a small dictionary with exactly one of these:

| Write | What it does |
|---|---|
| `say` | Shows a line. `at` points its line at someone or a tile, `sec` sets how long it stays |
| `do` | Really does it: `shoot`, `reload`, `ammo`, `mode`, `aim`, `move`, `charge`, `light`, `heavy`, `end_turn`, `volley`, `band`, `bolt`, `undo`, `search`, `open`, `wire`, `crowbar`, `bandage`, `rescue`, `give`, `watch`, `retaliate`, `dazzle`, `breathe`, `twin`, `cqb`, `pry`, `clear`, `flash`, `smoke`, `head`, `arm`, `leg`, `junk`, `casing`, `laser`, `eat`, `drink`, `ingest` (these three need `item`, see `steps.item` in the field reference), or `button:name` |
| `click` | Like `do`, only `reload`, `ammo`, `mode`, `aim`, `charge`, `end_turn`, `undo`; a mouse pointer presses the button first |
| `show`, `hide` | Who comes on, who leaves. Anyone with a `show` step starts off stage |
| `foe` | An enemy shoots at the hero, write `shoot`, and who in `by` |
| `hold`, `put` | The hero changes gear; puts a box, a wall or an alarm (`alarm`) on a tile |
| `focus`, `glow`, `point` | Zooms in on a place, flashes a frame, the mouse pointer clicks |
| `hover`, `select`, `menu`, `pack`, `intents` | Point at, select, open the small menu, open the backpack, turn Intents on |
| `tag`, `tiles` | Shows a hit tag, lights up tiles |
| `wait`, `reset` | Wait some seconds; the room goes back to how it began |

Fields that go with a step:

| Field | Use |
|---|---|
| `to`, `cell`, `cell2` | Who it is aimed at, which tile |
| `times` | How many times, or `hurt` (until armor no longer stops it all), `down` (until they fall); these two need `to`. Reloads and ends turns on its own |
| `want` | Which shots hit, `"100100"` |
| `as` | Names the step so lines can use its numbers |
| `rounds`, `mode` | What to switch to when `do` is `ammo` or `mode` |
| `need` | The step must also produce `bleed`, `jam`, `stray:name` or `end:x,y` |
| `slow` | 1 to 9: the first shot of a `do` hangs in front of the target until this many following lines are said |
| `off` | `true`: the step is not shown, only counted |
| `by`, `right` | Who shoots in `foe`; `point` uses the right button |

## Numbers in lines

Write `{step name.number}`: `damage`, `dealt`, `left`, `temp`, `through`, `guard`, `eff`, `guard_used`, `eff_used`, `after_guard`, `pierce`, `wear`, `shots`, `count`, `cost`, `ammo`, `mag`, `stamina`, `pain`. The entries of `ponder_fields` starting with `number.` are the full list. A config name alone also works, such as `{SweepMaxTargets}`. A number that cannot be read is logged and the explanation does not play.

## What applies inside an explanation

- While yours plays, the fire modes, modifiers, states and moment functions you registered work as usual; those of other mods do not.
- The `ctx` your functions receive has `ponder`, which is true inside an explanation. A function that changes something elsewhere in the game should skip when it is true.
- An explanation can only be written as tables; you cannot put your own functions in it.
- The fight in progress is not affected at all.

An explanation is only worked out when it is first opened. A wrong step or an impossible action is explained in the log, see [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md).

# Sites

Add a site of your own to the objective board. You write its route map, its rooms, and the people and loot inside. Available from The Long Night 0.3.7 (interface version 3).

**When to use it**: you want players to have one more place to go, or you want your own items to come from somewhere.

**When not to**: if you only want to change hit chance, damage or AP, or add a rule to every site, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md).

**What you end up with**: after closing the store, open the Night Run objective board and click "Next page" at the bottom left of the cross-section. There is one more station on the map. Its card shows the site name and "From: your mod's name", and players can pick it on nights when it is open.

## What a site is made of

The whole site is one dictionary that you hand to The Long Night with `register_site`. Functions are registered separately and are optional.

| Part | Fields | What it is | Where it shows in the game |
|---|---|---|---|
| Text and picture | `name`, `who`, `dangers`, `loot_text`, `story`, `picture` | Site name, three lines of intel, a short description, a picture | The card and the intel on the objective board |
| What kind of place it is | `tier`, `people` and others | Danger tier, and who any extra people are | Skulls on the card; reinforcements after an alarm |
| Route maps | `maps` | Where the rooms are, how they connect, where you enter and leave | The route map after you set out |
| Room layouts | `rooms` | Walls, containers and people in each room | The battle screen once you enter a room |
| Loot | `loot` | What containers hold and what an exit adds | Searching containers; leaving |
| Gauntlet | `boss` | Extra boss health, guaranteed drops | The room marked "Gauntlet" on the route map |
| Functions | registered with `register_site_moment` | Do something on departure, before a room, or when the trip ends | Depends on what you write |

A room on the route map is called a station. A station only says what kind of room it is and which group of layouts it uses. The layouts themselves are in `rooms`, sorted into groups. A group can hold several, and one is drawn on departure.

Vigilance, scouting, the schedule, tonight's conditions, challenges and standing all follow The Long Night's own rules. You do not write them. High vigilance makes the loot cheaper; to add people as well, write `alert_order` on the map.

## Your first site: the Old Depot

This site is part of the sample mod. The full code is in [GuideSite.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideSite.cs). The four pieces of code in steps 1 to 4 follow one another and form a single function, `Depot()`. Before registering, the sample also swaps a zombie into the clear room. That step is on the [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) page; skip it for now.

### Step 1: Text and picture

```csharp
static Row Depot()
{
    return new Row
    {
        { "source", "yourmod" },              // your mod ID
        { "name", "yourmod:depot_name" },     // text is always "mod ID:localization key"
        { "who", "yourmod:depot_who" },
        { "dangers", "yourmod:depot_dangers" },
        { "loot_text", "yourmod:depot_loot" },
        { "story", "yourmod:depot_story" },
        { "picture", "yourmod:depot_card" },  // Textures/Items/depot_card.png
        { "ambience", "yourmod:hum" },        // Sounds/hum.ogg
        { "tier", 0 },
        { "people", "scavengers" },
```

Every localization key is written as `"mod ID:key"`, where the part after the colon is a key in your own table. Add these lines to `Localization/en.csv`, and the same keys to `zh.csv`:

```text
depot_name,"Old Depot"
depot_who,"Scavengers"
depot_dangers,"Possible alarms"
depot_loot,"Parts, medicine"
depot_story,"An abandoned transfer depot, now held by scavengers."
depot_thanks,"Old Depot: someone remembers the favor"
goods_parts,"Parts"
```

- **Keep the text short**: one or two lines for `depot_story`, one line each for `depot_who`, `depot_dangers` and `depot_loot`. Longer text makes the card taller, and it covers stations on the cross-section. Check every language you ship.
- **Picture**: save it as `Textures/Items/depot_card.png`. The sample is 518×294, the same size as The Long Night's own. The card only shows the middle of the picture, so keep the subject there.

### Step 2: Draw the route map

This map has three stations, left to right:

```text
column  0      1          2         3          4
row 1  [E0]--[0 clear]--[1 rest]--[2 fetch]--[X0]
```

```csharp
{ "maps", new[] { new Row
    {
        { "id", "main" },
        // entry -> 0 clear -> 1 rest -> 2 fetch (core) -> exit
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "rest" } },
                new Row { { "col", 3 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 4 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
            }
        },
    } }
},
```

- `col` and `row` are where it is drawn, counted from 0.
- From top to bottom, the entries in `stations` are station 0, station 1 and station 2. `links` uses these numbers.
- `"E0"` is the first entry in `entries`, and `"X0"` is the first exit in `exits`.
- `core` marks the core room, the most valuable room on the map.

### Step 3: Draw the rooms

```csharp
{ "rooms", new Row
    {
        { "yard", new[] { new Row { { "map", new[]
            {
                "..........C",
                "..h...w....",
                "P.........E",
                "....h..s...",
                "...........",
            } } } }
        },
        { "store", new[] { new Row { { "map", new[]
            {
                "......#...",
                "..h...D..M",
                "P.....#...",
                "....s.#..C",
                "......#...",
            } } } }
        },
    }
},
```

`"yard"` and `"store"` are group names, the same ones the stations use in `rooms`. Each character is one tile. `P` is where the player comes in, `C` a container, `M` the target container the player has to search, `h` half cover, `#` a wall, and `D` a door. `s` and `w` are scavengers, and `E` is the exit on the other side. For all of them, see [Characters you can use](#characters-you-can-use).

### Step 4: Loot

```csharp
        { "loot", new Row
            {
                { "common", new Dictionary<string, int> { { "screwdriver", 30 }, { "wire", 20 }, { "yourmod.sealed_parcel", 20 } } },
                { "good", new Dictionary<string, int> { { "metal_ingot", 20 }, { "common_medical", 20 } } },
                { "hot", new Dictionary<string, int> { { "surgery_tool", 10 } } },
                { "jackpot", new Dictionary<string, int> { { "portable_water_purifier", 1 } } },
                { "classes", new Row
                    {
                        { "parts", new Row { { "name", "yourmod:goods_parts" }, { "items", new[] { "screwdriver", "wire", "metal_ingot" } } } },
                    }
                },
                { "prices", new Dictionary<string, int> { { "yourmod.sealed_parcel", 45 } } },   // your own items need a price
            }
        },
    };
}
```

- There are four tiers, from ordinary to rare: `common`, `good`, `hot` and `jackpot`. For each item, the game first rolls the tier, then draws one item from that tier.
- The number after an item is its weight. The common tier has `screwdriver` 30, `wire` 20 and the parcel 20, 70 in total, so the chance that the first draw is a `screwdriver` is 30 in 70, about 43%.
- `classes` lists the classes of goods an exit can give. The exit in step 2 has `parts` as its `goods`, which refers to the key `parts` here.
- `yourmod.sealed_parcel` is an item of the sample mod's own. It has to be added to the game with `dir.Add` first, as in [SampleMod.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/SampleMod.cs).

### Step 5: Register it and find it on the board

```csharp
private static void RegisterDepot()
{
    var site = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_site");
    if (site == null) return;                        // The Long Night is missing or older than 0.3.7
    site("yourmod.depot", Depot());                  // Site ID: mod ID, a dot, a name
}
```

Call it inside `ModHook.OnModItemDirectoryInit`, together with the code that adds your items.

Build, restart the game, load a test save, close the store, open the objective board, and click "Next page (1/2)" at the bottom left of the cross-section.

- If the map shows "Old Depot" with "From: your mod's name" to its right, it works. The Long Night's log has a line `[地点登记] 收下 yourmod.depot` (site accepted).
- A grey station marked "Closed" is fine too. Only three sites are open each night, and yours is drawn together with The Long Night's own. Look again the next night, or double-click the item "Inside Line" in the store to open the site on a night you choose.
- If the station is missing, see [Troubleshooting](#troubleshooting).

### Step 6: Add three functions

You can skip this step. Together, the sample's three functions do this: on departure, pick one room and put two more people in it; cut the power when the player enters that room; give 1 standing with the lower levels for walking out.

`ctx` is a dictionary The Long Night gives you. It holds values you can read and actions you can call. This small helper calls an action:

```csharp
static Row Do(Row ctx, string act, Row args) { return ((Func<Row, Row>)ctx[act])(args); }
```

```csharp
// On departure: pick a room, add two people, remember which
static void Depart(Row ctx)
{
    var open = new List<int>();
    foreach (Row room in (Row[])ctx["rooms"]) if ((string)room["kind"] != "rest") open.Add((int)room["id"]);
    int id = open[(int)Do(ctx, "pick", new Row { { "n", open.Count } })["at"]];
    Do(ctx, "extra_people", new Row { { "room", id }, { "n", 2 } });
    Do(ctx, "trip_set", new Row { { "name", "guarded" }, { "value", id + 1 } });   // unset reads as 0, so store id + 1
}
```

```csharp
// Before a room: cut the power in that one
static void RoomSetup(Row ctx)
{
    int guarded = (int)Do(ctx, "trip_get", new Row { { "name", "guarded" } })["value"] - 1;
    if ((int)((Row)ctx["room"])["id"] == guarded) Do(ctx, "dark", null);
}
```

```csharp
// End of the trip: walking out gives 1 standing with the lower levels
static void TripEnd(Row ctx)
{
    if ((string)ctx["way"] == "left") Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 1 }, { "name", "yourmod:depot_thanks" } });
}
```

Register them in the same place as step 5:

```csharp
private static void RegisterDepotMoments()
{
    var moment = ModHelper.Lookup<Action<string, string, string, string, Row, Action<Row>>>("nightrun", "register_site_moment");
    if (moment == null) return;
    moment("yourmod", "guard", "yourmod.depot", "depart", null, Depart);
    moment("yourmod", "power", "yourmod.depot", "room_setup", null, RoomSetup);
    moment("yourmod", "thanks", "yourmod.depot", "trip_end", null, TripEnd);
}
```

On your next trips, one room has two more people and no power. After you walk out, the standing part of the summary window has one more line: "Old Depot: someone remembers the favor".

## Recipes

Every piece of code here is from the sample mod's [SiteExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/SiteExamples.cs). `Depot()` is the dictionary of the site above.

### Add a second route map

```csharp
private static Row BackMap()
{
    return new Row
    {
        { "id", "back" },                            // Must differ from "main", the first map
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 0 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 1 }, { "row", 2 }, { "kind", "fetch" }, { "danger", 1 }, { "rooms", "store" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
            }
        },
        { "entries", new[] { new[] { 0, 0 }, new[] { 0, 2 } } },
        { "exits", new[] { new Row { { "col", 3 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", "E1" }, { "b", 1 } },
                new Row { { "a", 0 }, { "b", 2 } },  // Across, then down
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
            }
        },
    };
}
```

Put both in `maps`: the one from step 2 and `BackMap()`. Each trip draws one of them with equal chances.

This map has two entries. One is drawn as the way in, and the other becomes an exit for that trip. Leaving through it adds no goods.

### Add a side branch and a shortcut

A side branch is a station the player can skip on the way to the core room. A shortcut is a link that opens for good once the player has beaten this map's core room. The game calls it the Maintenance Shaft.

```text
column  0      1          2         3         4
row 0         [3 side]·····shortcut····+
                 |                     :
row 1  [E0]--[0 clear]--[1 rest]--[2 core]--[X0]
```

```csharp
private static Row MapWithShortcut()
{
    return new Row
    {
        { "id", "main" },
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "rest" } },
                new Row { { "col", 3 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
                new Row { { "col", 1 }, { "row", 0 }, { "kind", "fetch" }, { "danger", 1 }, { "rooms", "store" }, { "side", true } },   // The side branch
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 4 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
                new Row { { "a", 0 }, { "b", 3 } },  // The normal link to the side branch
                new Row { { "a", 3 }, { "b", 2 }, { "kind", "shortcut" } },   // The shortcut: side branch straight to the core room
            }
        },
    };
}
```

On the first visit, the way to the core room goes through the clear room and the rest room. After beating it once, the player can go there straight from the side branch.

A map with a shortcut must have a core room, or `shortcut_after` set to `"boss"` and a Gauntlet. Every station must be reachable from at least one entry by normal links alone, so the link from station 0 to the side branch cannot be left out.

### Add a Gauntlet

A Gauntlet is a room with a boss. Beating it opens challenges and expert difficulty at this site, and beating it again on expert opens master difficulty. At a site without a Gauntlet, these stay locked.

```csharp
// Goes last in stations, so it is station 3
private static Row GauntletStation()
{
    return new Row { { "col", 3 }, { "row", 2 }, { "kind", "clear" }, { "danger", 3 }, { "rooms", "den" }, { "boss", true } };
}

// Goes in links: entered from the core room
private static Row GauntletLink()
{
    return new Row { { "a", 2 }, { "b", 3 } };
}

// Goes in rooms, under the group name "den"
private static Row[] GauntletRooms()
{
    return new[]
    {
        new Row { { "map", new[]
            {
                "...........",
                "...h....b..",
                "P......B..M",
                "...h....b..",
                "..........C",
            } }
        },
    };
}

// The site's boss field
private static Row GauntletSettings()
{
    return new Row
    {
        { "hp_expert", 10 },
        { "hp_master", 20 },
        { "extras", new Dictionary<string, int> { { "yourmod.sealed_parcel", 1 } } },   // One always drops
        { "gun_mods", new[] { "rds", "laser" } },    // One of the two always drops
    };
}
```

- The first two go into the map from step 2, the third into `rooms`, and the last one is the site's `boss` field.
- At most one per map. Its `kind` is `clear`, and it cannot also be the core room. It always counts as a side branch.
- The boss is `B` (camp boss) or `R` (meat rat), and a site can only use one of the two. You can also leave the boss out, but then `hp_expert` and `hp_master` are not allowed.
- On normal difficulty only the first `b` appears, counted from top to bottom and left to right. Do not start a patrol on a later one.
- On normal difficulty, at most 2 rats come out of the holes in a Gauntlet with `R`, whatever `holes` says. On expert and master they keep coming as long as the meat rat is alive, regardless of `holes`.

### Add a sneak room

The player completes it by reaching the exit on the other side, with no need to fight.

```csharp
// The station: kind is sneak
private static Row HallStation()
{
    return new Row { { "col", 1 }, { "row", 1 }, { "kind", "sneak" }, { "danger", 1 }, { "rooms", "hall" } };
}

// Goes in rooms, under the group name "hall"
private static Row[] HallRooms()
{
    return new[]
    {
        new Row
        {
            { "private", true },                     // Someone's home
            { "patrols", new[] { new[] { 9, 1, 12, 1 } } },   // The person at column 9, row 1 walks to column 12 and back
            { "map", new[]
                {
                    "......#......C",
                    "..h...#..s....",
                    "......#.......",
                    "P............E",
                    "...#......h...",
                    "...#..s.......",
                    "...#..........",
                }
            },
        },
    };
}
```

- The layout needs an `E`.
- With `private` set to true, people who have noticed the player but have not attacked yet turn hostile when they see a container being opened.
- To make theft cost standing, also give the site an `owner`. `"lower"`, for example, is the lower levels. `private` alone costs nothing.

### Put in your own items and set the odds

```csharp
private static Row OwnLoot()
{
    return new Row
    {
        { "common", new Dictionary<string, int> { { "wire", 30 }, { "yourmod.sealed_parcel", 10 } } },   // The first common item is wire 75% of the time and a parcel 25%
        { "good", new Dictionary<string, int> { { "metal_ingot", 1 } } },
        { "hot", new Dictionary<string, int> { { "surgery_tool", 1 } } },
        { "jackpot", new Dictionary<string, int> { { "portable_water_purifier", 1 } } },
        { "tier_basis", new[] { 5000, 3500, 1300, 200 } },   // Common 50%, good 35%, hot 13%, jackpot 2%
        { "per_box", new[] { 2, 3, 5 } },            // Container 2, target 3, core room target 5
        { "classes", new Row
            {
                { "parts", new Row { { "name", "yourmod:goods_parts" }, { "items", new[] { "wire", "yourmod.sealed_parcel" } } } },
            }
        },
        { "prices", new Dictionary<string, int> { { "yourmod.sealed_parcel", 45 } } },
    };
}
```

- **Repeats get rarer**: each time an item is drawn, its weight is halved for the rest of the trip, so the items in a tier even out over time. Water, food and bandages are not halved. A container holds at most 2 of the same item, and a trip has at most 1 jackpot item.
- The four numbers in `tier_basis` must add up to 10000. The default is 60%, 30%, 9% and 1%.
- Outside the core room and the Gauntlet, the odds of the three better tiers are reduced further, to 75% by default. A 35% good tier becomes about 26%, and the difference goes to the common tier. Set `normal_tier_pct` to 100 to turn this off.
- The Long Night uses the price in `prices` for vigilance and challenges. What the player sells the item for comes from the item itself. Items The Long Night already has a price for do not need one.

### Scatter junk, add alarms, change the art

```csharp
private static void Decorate(Row site)
{
    site["ground_junk"] = 3;                         // 3 pieces of junk on the floor of every room
    site["alarm_pct"] = 30;                          // Each eligible room has a 30% chance of an alarm
    site["look"] = "den";                            // Another set of cover and container art
    site["ambience"] = "dumping_ground";             // The dumping ground's ambience
}
```

Call it before you register: `var depot = Depot();`, then `Decorate(depot);`, then hand `depot` to `register_site`.

Junk means things like empty bottles and glass shards, which players can pick up and throw to draw people away. Clear, fetch and sneak rooms can have an alarm, but the Gauntlet cannot, and the room needs a suitable free tile next to a wall.

### Put two more people in one room

```csharp
private static void GuardTheCore(Row ctx)
{
    foreach (Row room in (Row[])ctx["rooms"])
        if ((bool)room["core"]) Do(ctx, "extra_people", new Row { { "room", room["id"] }, { "n", 2 } });
}
```

Register it on `depart`. The extra people are the kind you set in the site's `people`, placed on floor tiles far from the entrance. In a crowded room, not all of them may fit.

### Keep scouting and the real trip the same

After a perfect stealth trip, the next trip to that site is scouted: before leaving, the objective board shows who is in each room and what the containers hold. To do that, The Long Night runs your functions ahead of time and runs them again on the real trip. Both runs must give the same result.

So use only `roll` and `pick` for anything random. They give the same results for the same trip and room every time.

```csharp
// Registered on depart: on 30% of trips the people are on guard
private static void DecideMood(Row ctx)
{
    bool wary = (bool)Do(ctx, "roll", new Row { { "chance", 300 } })["yes"];   // 300 in a thousand
    Do(ctx, "trip_set", new Row { { "name", "wary" }, { "value", wary ? 1 : 0 } });
}

// Registered on room_setup: follow the stored number
private static void ApplyMood(Row ctx)
{
    if ((int)Do(ctx, "trip_get", new Row { { "name", "wary" } })["value"] == 1) Do(ctx, "wary", null);
}
```

With `Random`, the current time, or a saved number that changes in between, the player sees one thing and meets another.

### Change standing based on how the trip went

```csharp
private static void Reputation(Row ctx)
{
    bool left = (string)ctx["way"] == "left";
    int rooms = ((int[])ctx["done"]).Length;         // How many rooms were completed
    if (left && rooms >= 3) Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 2 }, { "name", "yourmod:depot_thanks" } });
}
```

Register it on `trip_end`. `name` is the text of the extra line in the summary window. By default, one trip adds at most 15 standing per faction, and at most 5 with security. Players can change this in the mod settings. Anything above the cap is lost, and the `added` you get back is what was really added.

### Remember a number between trips

```csharp
private static void CountTrips(Row ctx)
{
    int trips = ModHelper.GetModDataInt("yourmod", "depot_trips", 0);
    ModHelper.SetModDataInt("yourmod", "depot_trips", trips + 1);
}
```

Register it on `trip_end`. Numbers stored with `trip_set` are gone when the trip ends. To keep one, save it with the vanilla `SetModDataInt`.

## Keeping numbers in buttons and moments

`trip_get` and `trip_set` also work in button functions (`register_action`) and moment functions (`register_moment`). They read and write the same numbers as site functions. Interface version 9. This button works once per trip:

```csharp
// Call out: once per trip
static void Radio(Row ctx)
{
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.radio" } })["value"] == 1) { Do(ctx, "refuse", new Row()); return; }
    Do(ctx, "trip_set", new Row { { "name", "yourmod.radio" }, { "value", 1 } });
    Do(ctx, "play", new Row { { "sound", "radio" } });   // use the name of a sound in your mod
}
```

All mods share these numbers within a trip, so start names with your mod id. Numbers written in previews and scouting are not kept.

## Zones, stations without a fight, and rules per room (trial)

From interface version 10. **Trial**: field and action names may still change, so check the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) before you release.

### Give some rooms their own rules

`zones` splits the map, and `zone` on each station says which one it belongs to. Fields you leave out keep the usual rules.

```csharp
private static Row SquareMap(Row site)
{
    site["zones"] = new[]
    {
        new Row { { "id", "square" }, { "name", "yourmod:zone_square" }, { "color", "#529A97" }, { "spotted", false }, { "crowd", false }, { "alarm", false }, { "needs", false }, { "headscarf_anytime", true } },   // The square is a public place
        new Row { { "id", "inside" }, { "name", "yourmod:zone_inside" }, { "color", "#C87145" } },              // Inside: the usual rules
    };
    return new Row
    {
        { "id", "square" },
        { "entry_exit", true },                      // You can leave the way you came in
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "trade" }, { "danger", 1 }, { "rooms", "market" }, { "zone", "square" }, { "never_blocks", true } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 3 }, { "rooms", "store" }, { "zone", "inside" }, { "name", "yourmod:room_store" }, { "vault", true } },   // No core room; the best loot is here
                new Row { { "col", 1 }, { "row", 2 }, { "kind", "stop" }, { "zone", "square" } },   // A station without a fight
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 3 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 0 }, { "b", 2 } },
                new Row { { "a", "X0" }, { "b", 1 } },
            }
        },
    };
}
```

- **`name` and `color` on a zone**: the name is written on the route map. Lines inside the zone and the title bars of its cards use the colour, and lines between two zones are grey. A zone without a colour does not count as one: its lines to another zone use that zone's colour. Drawn as usual if no zone has one.
- **`loot` on a zone**: containers in this zone draw from it. It is written like the site's `loot`, with only `common`, `good`, `hot` and `jackpot`. Tier odds, items per container and junk come from the site, and so do exit goods and job rewards.
- **`name` on a station**: the title of its card, instead of the kind of room. On a core or Gauntlet room it also replaces that label.
- **`never_blocks`**: after the first visit the player can walk on without completing the room. It does not count toward the rooms completed and does not unlock extracting at any time.
- **`vault`**: on a map without a core room, this marks the room that holds the guaranteed loot.
- **`shortcut_after`**: with `"boss"`, beating the Gauntlet opens the shortcuts, and no core room is needed.
- **`headscarf_anytime`**: putting it on in front of people turns those waiting to trade or challenging the player hostile. If someone in that room has already seen the player, they still count as recognized there.
- **A map without a core room** never counts as beaten, unless `shortcut_after` is `"boss"`.

### Add a station without a fight

Set `kind` to `stop` and leave out `rooms` and `danger`. When the player gets there, The Long Night calls your function registered on `arrive`.

```csharp
// Registered on depart: the station is missing on half of the trips
private static void MaybeAway(Row ctx)
{
    if ((bool)Do(ctx, "roll", new Row { { "chance", 500 } })["yes"]) Do(ctx, "absent", new Row { { "room", 2 } });
}

// Registered on arrive: take on a job and show a line in the right column
private static void TakeJob(Row ctx)
{
    if ((bool)ctx["preview"]) return;
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 0) return;   // Already taken
    Do(ctx, "trip_set", new Row { { "name", "yourmod.job" }, { "value", 1 } });
    Do(ctx, "trip_set", new Row { { "name", "yourmod.pass" }, { "value", 1 } });   // People inside let you pass once
    Do(ctx, "route_note", new Row { { "name", "job" }, { "text", "yourmod:depot_job" } });
    Do(ctx, "complete", null);
}

// Registered on room_done: room 1 completed, job done, line removed
private static void JobDone(Row ctx)
{
    if ((bool)ctx["preview"] || (int)((Row)ctx["room"])["id"] != 1) return;
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 1) return;
    Do(ctx, "trip_set", new Row { { "name", "yourmod.job" }, { "value", 2 } });
    Do(ctx, "route_note", new Row { { "name", "job" } });
}
```

Without `complete` the station is not completed: you cannot pass through it, so the stations behind it stay unreachable. `arrive` is called on every visit, before and after completing it. `text` in `route_note` is a localization key, and `{0}` in it becomes `n`. For dialogs, money and giving items, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).

### Change the rules of one room

These go in `room_setup` and only affect that room.

```csharp
// Registered on room_setup: with the job, the first person to see you lets you pass
private static void KnownFace(Row ctx)
{
    if ((int)((Row)ctx["room"])["id"] != 1) return;
    Do(ctx, "no_challenge", null);                   // Hostile on sight, no challenge first
    Do(ctx, "let_go", new Row { { "name", "yourmod.pass" } });   // As many times as the number in yourmod.pass
    Do(ctx, "people", new Row { { "n", -1 } });      // One person fewer
    Do(ctx, "notice", new Row { { "n", 1 } });       // Everyone notices from 1 tile farther
    Do(ctx, "send_home", new Row { { "item", "furnace" } });   // A furnace that stays put; complete the room and it is sent to the store on extraction
}
```

- **`let_go`**: each time someone lets you pass, that number goes down by 1. They leave you alone, but you count as spotted on this trip. It does not work while a headscarf is worn.
- **`people`** is settled on the first visit. Leaving and coming back does not change it.
- **`not_theft`**: opening containers here is not theft, whatever `private` in the layout says.
- **`send_home`** puts an item in this room, just like the layout field. You decide which room gets it: for example, roll once on departure, keep the result with `trip_set`, then check `room["id"]`.

### Place a locked box

A box you have to take apart to open. Clicking it opens a panel where the player removes screws, wires and batteries one by one. A mistake is noisy and destroys some of the items.

```csharp
// Register it with the site, before register_site
private static void RegisterCrate(Func<string, object> lookup)
{
    var box = lookup("register_locked_box") as Action<string, string, Row>;
    if (box == null) return;                         // The Long Night is older than API version 10
    box("yourmod", "crate", new Row
    {
        { "name", "yourmod:crate" },
        { "layers", new[]
            {
                new Row { { "steps", new[] { 5, 7 } }, { "goods", new Row { { "any", 2 } } } },   // Outer layer: 2 items at ordinary odds
                new Row { { "steps", new[] { 5, 7 } }, { "goods", new Row { { "good", 1 }, { "hot", 1 } } } },   // Inner layer: 1 good and 1 hot item
            }
        },
        { "on_take", (Action<Row>)TookFromCrate },
    });
}

// L in a layout is this box
private static Row CrateLegend() { return new Row { { "L", "yourmod:crate" } }; }

// Registered on room_setup: hired by the owner, you may open the one in room 2; other containers there are still theft
private static void HiredToOpen(Row ctx)
{
    if ((int)((Row)ctx["room"])["id"] != 2 || (int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 1) return;
    Do(ctx, "locked_box", new Row { { "kind", "yourmod:crate" }, { "not_theft", true } });
}

// Called for each item taken out
private static void TookFromCrate(Row ctx)
{
    if ((bool)((Row)ctx["box"])["not_theft"]) Do(ctx, "trip_set", new Row { { "name", "yourmod.kept" }, { "value", 1 } });   // Remember it and settle up in trip_end
}
```

- **Placing it**: put it in the `legend` of the site, or place it on a tile with the `locked_box` action in `room_setup`. It does not count as a `C` or `M` in the layout; those work as before.
- **Opening it**: the player has to stand next to it, and opening the panel costs no AP. The outer layer is an access panel held by screws. The innermost one holds red locks; while a lock has power, nothing connected to it may be touched. The parts are placed at random for each box, and every panel can be solved.
- **Two red locks**: the panel with the red lock has two of them, each on its own circuit, and both must be taken off to open it. A layer that rolls 2 or 3 steps has no room for two and gets one.
- **`layers`**: with 1 layer there is only the panel with the red lock. With 2, the outer one opens first; the player takes its items and decides whether to go on.
- **Mistakes and prying**: they destroy items in the current layer only, rounded up. A crowbar needs no other tool, but every try is noisy and may fail.
- **The number of steps left** is not shown anywhere in the game. Do not give it away in your own text either.
- **Half-finished work** stays as it is when the player closes the panel, or leaves the room and comes back. If the turn ends because the player ran out of AP, the panel reopens on their next turn, unless they were spotted, challenged, attacked or approached in between.
- **Theft** depends on the room. To allow just this box, use `not_theft` in `locked_box`.
- **Items** are rolled from the loot table of the room, the same `loot` as in [Reference: site fields](#reference-site-fields). Use `items` for things that are always there.

**Fields of a locked box**

| Field | What to write |
|---|---|
| `name` | (required) Name, a localization key; also the title of the panel window |
| `layers` | (required) Layers of locks from outside in, 1 or 2, one dictionary each: steps is [fewest, most] steps, 2 to 10; goods says how many items it rolls when opened: any uses the odds of an ordinary container, common, good, hot and jackpot take that tier, all from the room's loot table; items is a list of item ids that are always there. goods and items can both be left out. With two layers the outer one is an access panel held by screws, without power; the innermost holds two red locks, each wired to a battery (one if the layer rolls 2 or 3 steps) |
| `picture` | Picture of the box: one name, looked up the same way as picture in register_ground; the built-in red chest by default |
| `steps_per_ap` | Steps you get for 1 AP, 1 to 6, default 2. Unused ones are lost at the end of the turn |
| `screwdriver` | Item you need for screws and for the red lock, default screwdriver (a parts organizer also counts for it); "" for none |
| `wire_cutter` | Item you need for wires, default wire_cutter (a wire spooler also counts for it); "" for none |
| `wrong_ruin` | Percent of this layer's items destroyed by a mistake, rounded up, default 50 |
| `pry_ruin` | Percent of this layer's items destroyed by prying it open, rounded up, default 50 |
| `pry_ap` | AP for one try with a crowbar, 1 to 9, default 2 |
| `pry_chance` | Percent chance that one try opens it, default 50; 0 means it cannot be pried |
| `noise` | Tiles a mistake or a try with the crowbar can be heard, 0 to 20, default 6: like prying a lock, people who have not noticed you raise the alertness bar; 0 is silent |
| `on_step` | Called after each part comes off; part in ctx says which: screw, wire, battery, lock or cover |
| `on_open` | Called after a layer opens; how in ctx is clean, wrong (sprung by a mistake) or pry |
| `on_wrong` | Called after a mistake, before on_open |
| `on_pry` | Called after each try with the crowbar; opened in ctx says whether it worked |
| `on_take` | Called when one of its items is taken out, including when it is stacked onto one you carry, and again if it is put back and taken once more. item in ctx is the item id. This function only gets look, trip_get, trip_set, route_note, get_state, set_state, drop_state and tell |

### Let a station show a registered event

An event is registered on its own and is not tied to a site. A `stop` station with `events` draws one of them on departure. Your events can also appear at sites from The Long Night or other mods, as long as they have such a station.

```csharp
// Register it along with your site; a station with { "kind", "stop" }, { "events", true } can draw it
private static void RegisterEvents()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_event");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.lost_porter", new Row
    {
        { "source", "yourmod" },
        { "sites", new[] { "yourmod.depot" } },   // Leave out to allow every site
        { "weight", 2 },
        { "when", (Func<Row, bool>)(ctx => (int)ctx["day"] >= 3) },
        { "still", (Func<Row, bool>)(ctx => Unseen(ctx) >= 0) },   // If every room has been entered, the next event takes its place
        { "who", "yourmod:porter_name" },
        { "lines", new[] { "yourmod:porter_line" } },
        { "choices", new[]
            {
                new Row
                {
                    { "text", "yourmod:porter_cut_power" }, { "pays", "yourmod:porter_cut_power_note" },
                    { "can", (Func<Row, string>)(ctx => (bool)ctx["spotted"] ? "yourmod:porter_scared" : null) },   // Greyed out with a reason once spotted
                    { "act", (Action<Row>)(ctx => Do(ctx, "dark", new Row { { "room", Unseen(ctx) } })) },
                },
                new Row { { "text", "yourmod:porter_pass" } },   // Does nothing
            }
        },
    });
}

// The first room with a fight that has not been entered; -1 if there is none
private static int Unseen(Row ctx)
{
    foreach (Row room in (Row[])ctx["rooms"])
        if (!(bool)room["entered"] && (string)room["kind"] != "stop" && (string)room["kind"] != "rest") return (int)room["id"];
    return -1;
}
```

- **How they are drawn**: on departure, events whose `when` holds are put in order by `weight`. Each station gets one, with no repeats on a trip. Scouting shows the same result as the real trip.
- **No event at all**: the station is missing on that trip. If other places can only be reached through it, it stays and completes on arrival. To make the station itself rare, keep using `absent` in `depart`.
- **On arrival**: `still` is asked first. If it does not hold, the next event in order takes its place. If none hold, the station counts as completed.
- **After a choice**: `act` is called once and the station is completed. A "Leave" is always added at the end; it does not count as a choice, and the same event is there next time. For how dialogs work and what a choice can do, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).
- **`when`, `still` and `can` only answer questions**: their ctx has the values plus `roll`, `pick`, `trip_get` and `log`. Asking again at the same station gives the same rolls.
- **Changing other rooms**: in `act` and `arrive`, call `dark`, `people` and the like with an extra `room`. Only rooms with a fight that have not been entered can be changed, and it takes effect on entering.
- **A station with `events` does not call `arrive`**.
- **On the route map**: until the player gets there, the card shows only "?" and its lines are dashed purple. A `name` on the station appears after that.

### Put someone to talk to in a room

A person is registered on their own and belongs to a group. A station with a room has `people`: how many of which group come. Every layout it uses has `people_at`: where that group stands. Who comes is drawn on departure. Clicking a person opens a dialog.

```csharp
// Register along with your site; the station has { "people", new Row { { "vendor", 1 } } } and the layout has { "people_at", new Row { { "vendor", new[] { new[] { 4, 1 } } } } }
private static void RegisterPeople()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_person");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.mechanic", new Row
    {
        { "source", "yourmod" }, { "group", "vendor" },
        { "sites", new[] { "yourmod.depot" } },
        { "name", "yourmod:mechanic_name" }, { "look", "maleScav1" }, { "piece", "yourmod:mechanic" },   // Textures/Items/mechanic.png
        { "enemy", "scavenger" },   // Fights like a scavenger
        { "weight", 3 },
        { "hello", new[] { "yourmod:mechanic_hello", "yourmod:mechanic_story" } },   // One page each
        { "again", "yourmod:mechanic_again" },
        { "refuse", (Func<Row, object>)(ctx => (int)((Row)ctx["standing"])["lower"] < 0 ? "yourmod:mechanic_refuse" : null) },   // Refuses while standing with the lower deck is negative
        { "trade", new Row   // The "Trade" button opens a counter
            {
                { "lines", "yourmod:mechanic_shop" }, { "goods", new object[] { "wire", new Row { { "tier", "good" } } } },
                { "sell", 120 }, { "buy", 70 }, { "budget", 200 },
            }
        },
        { "options", new[]
            {
                new Row
                {
                    { "text", "yourmod:mechanic_patch" }, { "pays", "yourmod:mechanic_patch_price" },
                    { "can", (Func<Row, string>)(ctx => (int)Do(ctx, "cash", null)["value"] >= 30 ? null : "yourmod:mechanic_poor") },   // Greyed out with a reason when short of money
                    { "act", (Action<Row>)(ctx => { if ((bool)Do(ctx, "pay", new Row { { "amount", 30 } })["ok"]) Do(ctx, "give_item", new Row { { "item", "wire" } }); }) },
                },
            }
        },
    });
}
```

- **How they are drawn**: on departure, everyone whose `sites` and `when` fit is considered. Those with `always` take their places first, then others are drawn by `weight` up to the number on the station. One person is in only one place per trip. If nobody fits, the room simply has no one. Scouting shows the same result as the real trip.
- **More of them on this trip**: call `set_people` in `depart`.
- **Clicking**: a left click starts the talk. It costs no AP, but the person must be in sight. A right click opens the small menu, where the player can attack.
- **`hello` and `again`**: the first click on a trip says `hello`, later clicks say `again`. When these are functions, they can also call actions such as `route_note`.
- **`trade` and `swap`**: these open the counter from the shop, see [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial) for the format. The name of the stall, the name and the portrait default to the person's own. A function is called on every click, and `null` means no button: use it for better goods at higher standing, or for no business on this trip. `swap` works `times` times per trip, then the button is greyed out.
- **Buttons**: same format as `choices` in `register_event`, and `can` is asked again on every click. "Trade" and "Swap" come first, buttons with `first` go before them, and a "Leave" is always added at the end. To decide on each click which buttons to show, make `options` a function that returns the list. For how dialogs work and what a choice can do, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).
- **The ctx of these functions**: the same as for a button (see [What a button function can use](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#what-a-button-function-can-use)), with the person as `target`, plus three values: `first` (first talk on this trip; always false in `act`), `standing` (standings on departure) and `day`.
- **If attacked**: every neutral person in the room turns hostile and fights as the `enemy` you chose. They stay hostile for the rest of the trip, even if you leave the room and come back, with no more talk or trade.
- **When your mod is off**: the person does not appear and takes no place.

### Add to the camp order list

API version 21, experimental. The vendors in the Scavenger Camp keep an order list: the player pays up front and picks the goods up on the next visit. The list has four classes, and you can add your own items:

```csharp
private static void RegisterOrders()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_camp_order");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.soap", new Row { { "source", "yourmod" }, { "class", "daily" }, { "item", "yourmod_soap" }, { "markup", 40 } });
}
```

- `id` is `"your mod id.name"`. The Long Night's own twenty items are registered the same way and come first.
- Name and price come from the item: the player pays the base price plus `markup` percent, one kind of item per order, the total rounded up.
- A class with more than 4 items is split into pages.
- If your mod is off when the player comes to collect, the money paid is refunded.
- `camp_orders`, a `Func<Dictionary<string, object>[]>`, returns what is on the list now: `id`, `source`, `class`, `item`, `markup` for each.

**Fields of an order item**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `class` | Required: Which class: daily (household), food, medicine or material |
| `item` | Required: Item id |
| `markup` | Markup over the base price in percent, 0 to 500, default 25 |

### Let a person give jobs

A job is registered on its own and names who gives it. That person comes from `register_person` in the section above. Who has a job to offer is drawn on departure. The dialog with that person then has one more button.

```csharp
// Register along with the person above
private static void RegisterJobs()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_job");
    if (add == null) return;   // The Long Night is too old
    // Clear two rooms, then go back to him for the money
    add("yourmod.clear_rooms", new Row
    {
        { "source", "yourmod" }, { "who", "yourmod.mechanic" },
        { "name", "yourmod:clear_name" }, { "line", "yourmod:clear_line" },   // {0} is the progress, {1} the goal
        { "lines", new Row { { "offer", "yourmod:clear_offer" }, { "busy", "yourmod:clear_busy" }, { "ready", "yourmod:clear_ready" } } },
        { "goal", 2 }, { "pay", "yourmod:clear_pay" },
        { "reward", (Action<Row>)(ctx =>
            {
                Do(ctx, "earn", new Row { { "amount", 200 } });
                Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 2 }, { "name", "yourmod:depot_thanks" } });
            })
        },
    });
    // Wants two coils of wire
    add("yourmod.bring_wire", new Row
    {
        { "source", "yourmod" }, { "who", "yourmod.mechanic" },
        { "name", "yourmod:wire_name" }, { "line", "yourmod:wire_line" },
        { "lines", new Row { { "offer", "yourmod:wire_offer" }, { "busy", "yourmod:wire_busy" } } },
        { "wants", new Row { { "wants", new object[] { new Row { { "item", "wire" }, { "count", 2 } } } } } },
        { "reward", (Action<Row>)(ctx => Do(ctx, "earn", new Row { { "amount", 90 } })) },
    });
}

// Registered on room_done; does nothing while the job is not taken
private static void CountRoom(Row ctx) { Do(ctx, "job_step", new Row { { "id", "yourmod.clear_rooms" } }); }
```

- **The list**: accepted jobs stay across trips with no time limit, also after going down or pulling out. They are saved together with the player's money: quit without saving and both go back.
- **At most 3 at a time**: all jobs in the game count together. When full, "Accept" is greyed out. Jobs with `slot` set to `false` do not count.
- **Who offers tonight**: from the people present who have a job, as many as `jobs` on the site says, or all of them if left out. A person with several jobs offers one, drawn by `weight`. While the player holds a normal job of theirs, they offer no other. `extra` jobs are on top of this and are offered whenever the person is there and `when` fits. To change the number for one trip, call `set_jobs` in `depart`.
- **Progress**: you decide what counts, and call `job_step` once each time. It does nothing while the job is not taken or already done, so there is no need to check first. Site functions, button functions and [battle moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) can all call it, except `hurt`.
- **Jobs that want goods**: write `wants` and leave out `goal` and `job_step`. "Hand in" opens the counter from the shop, with the format of `open_handover` in [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial). Handing the goods over completes the job.
- **Handing in**: go back to the person and choose "Hand in". With `hand_in` set to `now`, the job is handed in the moment it is done, and `reward` gets the `ctx` of that moment. A job that is only completed in `trip_end` is not handed in on the spot; the player goes back to the person. How many jobs a person takes back per trip is `jobs_a_trip` on that person.
- **`reward`**: called once when handed in. Give items, money and standing there. Its `ctx` also has `job`, the same dictionary as `job_info` returns, and `job_end`, which keeps a word on how it ended. Handing in shows a receipt window by itself (with `hand_in` set to `now`, the person first says the `ready` lines in a dialog) with the job name and whatever `reward` gave (items and money); anything else, such as standing, goes in `job_end(lines = [...])` (text keys, or `[key, number…]`). `pay` is only the text on the button and gives nothing by itself.
- **`taken` and `dropped`**: called once when the job is accepted or given up. Lend and take back a tool there. Giving up has no penalty.
- **Numbers kept with a job**: `job_keep` stores whole numbers, and `keep` from `job_info` reads them. They are gone once the job is handed in or given up.
- **The person remembers**: `hello`, `options` and the other functions of a person have `jobs` in their `ctx`: `total` jobs handed in to this person, `last` the id of the latest, `last_end` the word it ended with, `times` how often each was handed in, and `any` whether there is a job to talk about right now (offered tonight, or one of theirs already taken); use it to pick a greeting that does not hint at a job when there is none.
- **When your mod is off, or the person is not registered**: its jobs are not shown and take no slot. They stay on the list and go on when it is back.

## Ambushes, themed rooms and people who move around

From interface version 13. The Long Night's own five sites are registered with `register_site` too. Every field they use is open to you.

### Get stopped on the way

```csharp
private static void AddAmbush(Row site)
{
    site["ambush"] = new Row
    {
        { "fight", new[] { "scavenger", "thief_knife" } },   // The first is a scavenger, the second has a knife, any more use the first name
        { "question", "scavenger" },         // Someone who questions you
        { "fight_count", new[] { 2, 3 } },   // Two or three people in a fight
        { "rooms", new[] { new Row
            {
                { "map", new[]
                    {
                        "....h.......",
                        "P..........E",
                        ".....h...h..",
                    }
                },
                { "fight", new[] { new[] { 7, 0 }, new[] { 9, 1 }, new[] { 7, 2 } } },   // Where they stand in a fight
                { "talk", new[] { new[] { 4, 1 } } },   // Where the one who questions you stands
            } }
        },
    };
}
```

While walking between two rooms, the player may be stopped in a corridor. Whether that happens, and which kind it is, follows The Long Night's own odds. It only happens on ground already covered: between two finished rooms, or between a finished room and the entrance. The last stretch to an unfinished room is always safe.

- **Four kinds**: `sneak`, someone is on patrol and you can slip past; `fight`, straight into a fight; `question`, someone questions you; `pass`, someone walks by. A kind only happens if you write who is in it, and every corridor must mark where they stand.
- **Questioning**: use people who challenge you first; for your own enemies, set `attitude` to `territorial`. They let you pass for food or drink, and cartel people only for chemicals that are pure enough. With people who attack on sight, the player can only fight or run.
- **Do not draw people in the corridor**: exactly one `P` and one `E`; where people stand goes in `sneak`, `fight`, `talk` and `pass`.
- Rats are allowed here.

### Add a themed room

```csharp
private static void AddColdStore(Row site)
{
    // Two kinds of containers: a fridge, and a safe for the vault
    site["box_kinds"] = new[]
    {
        new Row { { "id", "yourmod.fridge" }, { "name", "yourmod:fridge_name" }, { "picture", "fridge" } },   // Textures/Items/fridge.png and fridge_open.png
        new Row { { "id", "yourmod.safe" }, { "name", "yourmod:safe_name" }, { "picture", "safe" } },
    };
    site["themes"] = new[] { new Row
        {
            { "id", "yourmod.cold_store" }, { "name", "yourmod:cold_store_name" },
            { "rules", new[] { "cold" } },           // Standing still hurts
            { "card", "med" },                       // The card door takes a medical card
            { "item_box", new Row { { "common_medical", "yourmod.fridge" }, { "blood_bag", "yourmod.fridge" } } },
            { "loot", new Row
                {
                    { "common", new Dictionary<string, int> { { "common_medical", 1 } } },
                    { "good", new Dictionary<string, int> { { "blood_bag", 1 } } },
                    { "tier_basis", new[] { 7000, 3000, 0, 0 } },   // Tiers with odds of 0 can be left out
                }
            },
            { "vault", new Row
                {
                    { "box", "yourmod.safe" },
                    { "loot", new Row { { "hot", new Dictionary<string, int> { { "surgery_tool", 1 } } }, { "tier_basis", new[] { 0, 0, 10000, 0 } } } },
                }
            },
        } };
    ((Row)site["rooms"])["cold"] = new[] { new Row
        {
            { "map", new[]
                {
                    "C...#..C",
                    "P...d...",
                    "..s.#...",
                }
            },
            { "box_kinds", new[] { "yourmod.fridge", "yourmod.safe" } },   // Left to right, top to bottom
        } };
}

// The station names its theme
private static Row ColdStation()
{
    return new Row { { "col", 2 }, { "row", 1 }, { "kind", "clear" }, { "danger", 2 }, { "rooms", "cold" }, { "theme", "yourmod.cold_store" } };
}
```

- **A theme** sets the loot, containers and rules of a room. A station uses it by naming it in `theme`. Write the name as `"your_mod_id.name"`.
- **Kinds of containers**: with `box_kinds` on the layout, each container has its own name and picture, and items are sorted by `item_box`. Items you do not list go in the container that already holds the most items.
- **The vault**: containers of the kind named in `vault` hold the vault's own loot. Close it off with a card door, `d`. Do not put target containers, exits, switches or people inside, and do not let anyone move there, so that players without a card can still finish the room. Using a card alerts everyone in the room and turns them hostile.
- **A site made only of themed rooms**: set `by_theme` to `true` in `loot`. The four tiers in `loot` are then not needed, and every station with a fight needs a `theme`. Classes of goods for the exits still go in `loot`.
- With `look` set to a name such as `upper_med`, the room belongs to that zone: the card takes the zone's colour and the route map draws it as part of the zone. For the floor, walls and furniture to change as well, set the site's `look` to `upper`.

### Same layout, different places each trip

```csharp
// Add to the layout in HallRooms()
private static void MovePeople(Row layout)
{
    layout["spots"] = new[]
    {
        // The person at column 9, row 1 patrols or looks around there, or stands at column 8, row 4
        new Row { { "who", new[] { 9, 1 } }, { "can", new[] { "patrol", "look" } }, { "also", new[] { new Row { { "at", new[] { 8, 4 } }, { "can", new[] { "look" } } } } } },
        new Row { { "who", new[] { 6, 5 } } },
    };
    // A single set: one stands guard, the other watches them
    layout["watch_sets"] = new[] { new[]
        {
            new Row { { "who", new[] { 6, 5 } }, { "do", "post" } },
            new Row { { "who", new[] { 9, 1 } }, { "do", "watch" }, { "target", new[] { 6, 5 } }, { "away", "up" } },
        } };
}
```

- **`who`** is always the person's cell on `map`, even when they stand somewhere else.
- **Anyone who can patrol** needs a route: in `patrols` for the original cell, in `patrol` of the other place for the rest.
- **People with guns do not move.** They stay in their original cell even with `also`, and never watch or check on others.
- **`watch_sets`**: one set is drawn each trip, and everyone in it must be in `spots` first. Someone on watch turns away now and then, which is your chance to get past. If the person they watch goes down, they notice.

### Follow The Long Night's numbers

Most fields that take a number also take `"config:Name"`, which reads The Long Night's setting when it is needed. When a player changes a setting or The Long Night is rebalanced, your site changes with it.

```csharp
private static void FollowTheCamp(Row site)
{
    site["normal_fewer"] = "config:NormalFewerScav";     // People fewer on normal difficulty
    Row loot = (Row)site["loot"];
    loot["core_hot"] = "config:CoreHotScav";             // Guaranteed hot items in the core room
    loot["per_box"] = "config:LootPerBoxScav";           // Items per container
}
```

- Names are the same as for [read_config](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#read_config), which are the names in the settings file. An unknown name rejects the whole site.
- The value is used as it is. `junk_pct` is normally a percentage, but a `config:` setting for it is in hundredths of a percent.
- Not accepted in: `tier`, `danger`, coordinates, `holes`, `ground_junk`, `jobs`, `prices`, `picture_focus`, `cost` inside `budget`, `specials` on a map, `mid` on a line, the counts in `people` and `extras`, and the weights of items in the four tiers.

### A few more

- **Challenges and tonight's conditions**: the ones found everywhere already work at your site. Name the ones that only some sites have in `challenges` and `tonight`. With `armed`, use `armed_swap` to say who gets a gun.
- **More people at high vigilance**: write `alert_order` on the map. To add rats as in the rat-infested storage, write `extra_from_holes` as well, and draw a rat hole, `o`, in the layouts of those stations. `fresh_trash`, one of tonight's conditions, also brings rats out of holes, and rooms without a hole get none.
- **First-clear prize**: `prize` in `boss` always drops the first time the room is beaten.
- **People placed by budget**: with `budget`, The Long Night draws people from your list by threat and places them on the cells marked in `spots` and `budget_spots`. Your own enemies need a `cost`.
- **Brutes**: you can write `grunts` already, but The Long Night has not released them, so nobody comes yet.

## Events for tonight

Interface version 18 and up. "Tonight" on the objective board, such as Packed or Power Outage, can have events of your own. They are drawn together with The Long Night's, at most one per site each night.

What an event does comes from two places, and you can use both: built-in effects (more people, a blackout, some people with guns), which are fields; and your own, through `state`, which your modifiers, moments and buttons look for. This one brings one more person and takes 10 off everyone's hit chance with guns:

```csharp
private static void Leak(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var tonight = (Action<string, string, Row>)lookup("register_tonight");
    state("yourmod", "leak", new Row { { "on", "room" }, { "ends", "room" } });
    // Steam blocks the view: 10 less hit chance for everyone's guns
    line("yourmod", "leak_hit", "hit", new Row { { "side", "all" }, { "ways", new[] { "gun" } }, { "state", "leak" }, { "row", "leak" } }, -10);
    tonight("yourmod", "leak", new Row
    {
        { "name", "leak" },
        { "desc", "leak_desc" },
        { "desc_nums", 10 },                                              // Fills {0} in the description
        { "sites", new[] { "nightrun.rat_storage", "yourmod.depot" } },   // The rat site and your own
        { "more", 1 },                                                    // One more person on the whole site
        { "state", "leak" },                                              // Put on every room
    });
}
```

**How to tell it works**: look at the rat site or your own site on the objective board. On a night when it is drawn, "Tonight" says Leaking Pipes, and the description ends with the name of your mod. Shoot in a room and the hit preview has a -10 line.

`register_tonight(string source, string name, Dictionary<string, object> fields)`. Registering the same `source` and `name` again replaces the event.

| Field | What to write |
|---|---|
| `name` | (required) Name on the objective board, a localization key |
| `desc` | (required) Description on the objective board, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `sites` | Where it can happen: a site ID or a list of them; "listed" means only at sites whose register_site names it under `tonight`; everywhere if left out |
| `news` | Vanilla news event IDs it goes with, one or a list; on such a day the draw is among the matching ones, not the general ones. General if left out |
| `more` | How many more people; more rats where extras come out of holes, for the whole location, 0 to 20 |
| `fewer` | How many fewer people, for the whole location, 0 to 20 |
| `fewer_who` | Who is missing: any (default) or thieves |
| `come_back` | The missing ones return a few turns in, carrying goods. Whoever returns is a thief with a pipe, so use it with `fewer_who` = `thieves` |
| `door_guards` | How many more people in the room with containers next to the entrance, for the whole location, 0 to 20. They are people, not rats, even where extras come out of holes |
| `to_gun` | How many melee people carry a gun instead, for the whole location, 0 to 20 |
| `to_pipe` | How many thieves with pistols carry a pipe instead, for the whole location, 0 to 20; nobody else changes |
| `dark` | Blackout |
| `wary` | Everyone inside is wary from the start |
| `barter` | People waiting to talk trade goods for food and drink |
| `high` | Cartel guards are high: shorter sight, more health. Nobody else changes |
| `empty_box` | One container is empty |
| `goods` | One more item in the core room's container, drawn from these item IDs, one or a list |
| `pack_goods` | Part of the goods is moved to the container next to the entrance |
| `state` | Your own state (on = room) put on every room except the boss room, for your stat lines, moments and buttons to look at |

- Numbers such as `more` and `to_gun` can also be `"config:name"`, which follows The Long Night's settings.
- **Tied to the news**: with `news`, it only happens on a day when the paper has that story, and the board shows the headline too.
- **A wrong required field, `sites` or `news` rejects the whole event.** Any other wrong field is dropped on its own, with the reason in the log.
- **Register the `state` first**, with `on` set to `"room"`. If it is missing or belongs on people, only this field is ignored and the log says so once.
- If the player turns your mod off, a trip that already drew the event still plays through, without your effects.

## Challenges

Interface version 18 and up. Adds an option to the challenge window. Its points and supplies follow The Long Night's own rules.

```csharp
private static void Tired(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var challenge = (Action<string, string, Row>)lookup("register_challenge");
    state("yourmod", "tired", new Row { { "on", "room" }, { "ends", "room" } });
    line("yourmod", "tired_walk", "cells", new Row { { "side", "you" }, { "ways", new[] { "my_walk" } }, { "state", "tired" } }, -1);
    challenge("yourmod", "tired", new Row
    {
        { "name", "tired" },
        { "desc", "tired_desc" },
        { "desc_nums", new[] { 1, 10 } },
        { "points", 2 },
        { "hp_pct", 10 },        // Enemies have 10% more health
        { "state", "tired" },    // Put on every room of a trip with this checked
    });
}
```

`register_challenge(string source, string name, Dictionary<string, object> fields)`. Registering the same `source` and `name` again replaces the challenge.

| Field | What to write |
|---|---|
| `name` | (required) Name in the challenge window, a localization key |
| `desc` | (required) One-line description in the challenge window, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `points` | (required) Points per level, 1 to 5; more points mean more supplies and a higher cap |
| `levels` | Number of levels, 1 to 5, default 1; the numbers below are per level |
| `sites` | Where it can happen: a site ID or a list of them; "listed" means only at sites whose register_site names it under `challenges`; everywhere if left out |
| `need_lookout` | Where people are not hostile by default, the lookout challenge has to be picked first |
| `more` | More people in the whole location; more rats where extras come out of holes, per level, 0 to 20 |
| `to_gun` | How many melee people carry a gun instead, per level, 0 to 20 |
| `armored` | How many people wear armor plates, per level, 0 to 20 |
| `hp_pct` | Extra enemy health in percent, per level, 0 to 200 |
| `damage_pct` | Extra enemy damage in percent, per level, 0 to 200 |
| `hit` | Percentage points added to enemy hit chance, per level, 0 to 50 |
| `move` | Extra cells enemies move each turn, per level, 0 to 5 |
| `heal_cut_pct` | Percent less healing from your medical items; the total is capped, per level, 0 to 100 |
| `wound_pct` | Percent of your maximum health missing at the start; at least 1 point is left, per level, 0 to 100 |
| `wary` | Everyone inside is wary from the start, and nobody trades on this trip |
| `enemy_first` | Enemies act once more as soon as they enter combat |
| `firepower` | Guns of armed enemies are half a tier better per level, two levels at most in total |
| `no_insurance` | No insurance for this trip |
| `light` | One weapon in both hands together, not to be changed during the trip |
| `state` | Your own state (on = room) put on every room, for your stat lines, moments and buttons to look at; if it has a level variable, the picked level is written there |

- **Levels**: with `levels`, every number is per level, so three levels give three times as much. To make your `state` follow the level, give the state a variable called `level`; The Long Night writes the picked level into it.
- **Several at once**: the same effect from different challenges adds up. Healing stops dropping at The Long Night's own limit, and guns get at most two levels better.
- **Where it goes**: after The Long Night's own and before Expert and Master, with your mod's name in brackets. Expert and Master never lock it.
- **If the player turns your mod off**: what they picked is kept but neither counted nor shown, and it is still picked when the mod is back.
- **A wrong required field, `levels` or `sites` rejects the whole challenge.** Any other wrong field is dropped on its own.

## Buttons in the challenge window

Interface version 14 and later. When the player clicks "Challenge" on the target board, your button can sit in the challenge window, left of the page controls, and open your own settings window.

```csharp
private static bool _saved, _draft;   // the saved setting and the one being edited

public static void Register(Func<string, object> lookup)
{
    var button = (Action<string, string, Row, Action<Row>>)lookup("register_challenge_button");
    if (button == null) return;   // interface version 14 and later
    button("yourmod", "settings", new Row
    {
        { "name", "yourmod:settings" },
        { "desc", "yourmod:settings_desc" },
        { "sites", new[] { "nightrun.rat_storage", "yourmod.depot" } },   // the rat site and your own
        { "closed", new Action<Row>(Closed) },
    }, Clicked);
}

private static void Clicked(Row ctx)
{
    _draft = !_draft;   // open your own settings window here
    Debug.Log("[yourmod] " + ctx["site"] + " " + ctx["difficulty"] + " " + _draft);
}

private static void Closed(Row ctx)
{
    // keep it only if the window was confirmed
    if ((bool)ctx["confirmed"]) _saved = _draft;
    else _draft = _saved;
}
```

`register_challenge_button(string source, string name, Row options, Action<Row> clicked)`. Registering the same `source` and `name` again replaces the button. Fields of `options` (`challenge_button_fields` lists them):

| Field | What to write | If missing |
|---|---|---|
| `name` | Text on the button, a localization key | Required |
| `sites` | Which sites show it: a site ID or a list of them, The Long Night's own or ones a mod registered | Every site |
| `desc` | Description in the tooltip, a localization key | Only the name and the mod's name |
| `changed` | Function: the player switched difficulty in the window | Not told |
| `closed` | Function: the challenge window closed | Not told |

A bad `name` or `sites` rejects the whole button; any other bad field is just dropped. The `ctx` the three functions get:

| Key | Type | What it is |
|---|---|---|
| `site` | `string` | Site ID |
| `difficulty` | `string` | Difficulty selected in the window right now: `normal`, `expert` or `master`. Given as ticked even before "Confirm"; `normal` while the site's boss room has not been cleared |
| `confirmed` | `bool` | Only in `closed`: `true` if closed with "Confirm", `false` any other way |

- Buttons from several mods line up to the right and narrow together when they run out of room.
- `changed` is called only when the difficulty really changes. `closed` is called once each time the window opens.
- Your own window has to cover the challenge window and catch the mouse: the challenge window does not close by itself while yours is open.
- `closed` also arrives when a save is loaded or the player returns to the main menu; do not touch anything in the store then.

## Drawing a route map

- **Columns and rows**: both count from 0, up to 20. Stations, entries and exits cannot share a spot.
- **How links bend**: a link is straight if both ends are in the same row or column. Otherwise it goes across first, then down or up.

From `a` at the top left to `b` at the bottom right, there are four ways:

```text
hv          vh          hvh         vhv
a---+       a           a-+         a
    |       |             |         +---+
    b       +---b         +-b           b
```

`mid` sets where the middle part of `hvh` or `vhv` runs, in half steps: 5 means column (or row) 2.5.

- **Not allowed**: a link that passes through another station, entry or exit, and two links that share the same stretch. Two links leaving one station in the same direction count as sharing.
- **Three kinds of link**:

| `kind` | In the game |
|---|---|
| `normal` | Always open |
| `rubble` | A cave-in. The first time through, the player chooses: force through and maybe get hurt, or clear it with a tool that may break |
| `shortcut` | The Maintenance Shaft. Open for good after this map's core room has been beaten, or see `shortcut_after` |

- **Each exit has exactly one link.** The player can leave from it when standing in the room it links to, once that room is completed (or visited, with `never_blocks`). Leaving this way adds goods of the class in `goods`; how many is the first number in `per_box`.
- **Each entry has at least one link.** If you write several, one is drawn on departure. A player who has scouted the site chooses.

The six kinds of station, and when each counts as completed:

| `kind` | Name in the game | Completed when | The layout needs |
|---|---|---|---|
| `clear` | Clear | No enemies are left, including rats still in their holes | |
| `fetch` | Retrieve | Every target container `M` has been searched | At least one `M` |
| `sneak` | Sneak | The player reaches the `E` on the other side | An `E` |
| `trade` | Trade | Everyone waiting to trade has been given something, or is down | People waiting to trade, `w` |
| `rest` | Rest | On entering. Restores some health, and fills food and water | No layout; leave out `rooms` |
| `stop` | A station without a fight | Your `arrive` function calls `complete` | No layout; leave out `rooms` |

## Drawing a layout

One string per row, all the same length, at most 40 rows of 40 characters.

Positions count from 0, column first, then row. In this layout, `s` is at column 4, row 3, which is `4, 3` in a patrol:

```text
column  0123456789
row 0   ......#...
row 1   ..h...D..M
row 2   P.....#...
row 3   ....s.#..C
row 4   ......#...
```

- **Everything must be reachable**: from `P`, the player must be able to walk to every floor tile and next to every container. Doors count as passable, locked ones too.
- **Patrols**: each entry in `patrols` has four numbers: start column, start row, end column, end row. Someone must stand at the start, and the end cannot be a wall.
- **An item that stays put**: `send_home` is an item id. The item is on the ground on the first visit, and the player cannot pick it up or open it. Complete the room and it is sent to the store on extraction. It is lost if the room is not completed, the player goes down, or they give up. It is not drawn on the board.
- **Rat holes**: `o` is a hole, and `holes` is how many rats are still inside. Without an `o`, `holes` does nothing.
- **Several layouts in a group**: one is drawn with equal chances on departure. Several stations can use the same group.

### Characters you can use

| Character | Meaning |
|---|---|
| `.` | Floor |
| `h` | Half cover |
| `#` | Full cover, wall |
| space | Outside the room |
| `P` | Where you come in, exactly one |
| `E` | Exit on the other side: reinforcements arrive here and enemies flee here; at most one, required in sneak rooms |
| `D` | Door |
| `L` | Locked door |
| `o` | Rat hole |
| `C` | Container |
| `M` | Target container |
| `r` | Rat |
| `s` | Scavenger |
| `w` | Scavenger waiting to talk |
| `t` | Thief |
| `k` | Thief with a knife |
| `g` | Thief with a gun |
| `m` | Mercenary, melee |
| `p` | Mercenary, pistol |
| `a` | Mercenary, SMG |
| `i` | Mercenary, rifle |
| `v` | Mercenary, shotgun |
| `j` | Mercenary, sniper rifle |
| `I` | Mercenary, rifle, standard plate |
| `H` | Mercenary, rifle, heavy plate |
| `y` | Cartel, melee |
| `q` | Cartel, gun |
| `R` | Meat rat, boss rooms only, more than one is fine |
| `B` | Camp boss, boss rooms only, at most one |
| `b` | The camp boss's crew, boss rooms only |
| `Q` | The counting room's boss, boss rooms only; the room must be drawn as nine cells, three by three |
| `G` | Thief with a 10mm pistol |
| `T` | Thug from the thieves' den, lead pipe |
| `K` | Thug from the thieves' den, cleaver |
| `c` | Carrier: runs for the back door X with a crate, so the layout needs an X; if he turns up in a room without one (from people or extras) he just stands there |
| `d` | Card door, opened with a keycard; which department's is set by card on the theme, security if the room has no theme |
| `1` | Drug lab machine, heating plate: half cover, runs two turns and rests two, and while it runs, noise made within 4 cells of it carries 3 cells less |
| `2` | Drug lab machine, evaporator; otherwise the same |
| `3` | Drug lab machine, finisher; otherwise the same |
| `Z` | Shutter, raised with a switch; can also be pried or broken; needs an S |
| `S` | Shutter switch, counts as half cover; switches says which shutters it works |
| `X` | Back door that only carriers can use; at most one |
| `F` | Shelf: blocks movement and bullets; can be pushed over in rooms whose theme has shelf_tip; it currently looks like a wall |

What the table does not make clear:

- **`w` is a scavenger waiting to trade with the player**, with no special weapon. He does not challenge the player, and does not attack unless the player starts it. A trade room needs him; with only other people in the room, there is no one to trade with.
- **`s`, `y` and `q` challenge the player first** and attack a little later. While they have not noticed the player, they do not stop a clear room from being completed. Hurting a scavenger costs standing with the lower levels, and hurting the cartel costs standing with the black market.
- **`t`, `k`, `g` and mercenaries attack as soon as they notice the player.** Use them when a room has to be fought through. The clear room in the Old Depot only has `s` and `w`, so a player who comes in unnoticed can leave right away.
- **`B` and `b` are hostile from the start.**
- Upper and lower case mean different things for `s` and `S`, `r` and `R`, `b` and `B`, `h` and `H`, `i` and `I`.
- **Mechanisms**: a shutter, `Z`, needs a switch, `S`, that can be reached from the entry. Do not put target containers, exits, switches or people behind a card door, `d`.
- To place your own enemies, or if you run out of characters, give the site a `legend`, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).

## The five moments

A moment is a point at which The Long Night calls your function. You name it when you call `register_site_moment`.

| Moment | When it is called | What it is for |
|---|---|---|
| `depart` | On departure, right after the map and layouts are drawn | Decide what this trip is like and store a few numbers |
| `room_setup` | Before every room entry, except rest rooms. Leaving and coming back calls it again, with `first` set to false | Change the room using the stored numbers |
| `arrive` | When the player reaches a station without a fight, every time | Do something there and mark it completed |
| `room_done` | When a room is completed for the first time and the player walks out; the fight is over by then. Not called for rest rooms, `stop` stations or rooms with `never_blocks` | Track progress of a job |
| `trip_end` | When a trip ends, after standing has been worked out. Walking out, going down and giving up all count | Change standing, write your own save data |

`depart` and `room_setup` are also called at other times. `preview` is true then, and it is not a real trip:

| When | How often |
|---|---|
| The dry run at registration | 24 times per route map for `depart`, and 24 times per room for `room_setup`, rest rooms excepted; `arrive` and `room_done` likewise, 24 times per station |
| The site is scouted and selected on the objective board | Once each, and again whenever something like challenges or vigilance changes |
| Departing for a scouted site | One extra run for the route map, besides the real one |

So do not open windows, write save data or hand out items in these functions. If you have to, check `(bool)ctx["preview"]` first and skip when it is true. `trip_end` is called once per trip and never ahead of time.

- **Storing numbers**: all functions of a site can read what `trip_set` stored. For example, `depart` stores `guarded` and `room_setup` reads it.
- **Changing values in `ctx` does nothing.** They are copies. Only the actions change the game.
- **`ctx` only works during that one call.** Saving it and calling an action later has no effect.
- **If your function throws**: it is logged and not called again on this trip. What it already did stays, and the site keeps working. If it throws during registration, the site is accepted without that function.
- **At most 500 actions per call.** Past that it is stopped. An endless loop that calls no action freezes the game, and The Long Night cannot stop it.
- **Several functions on one moment** are called in the order you registered them.

## Boxes and barrels in the low view

When the player picks an enemy to shoot or strike, the view drops to eye level. Your pictures show up without any registration, as standing sheets of paper. Use `register_solid` to say which part of the picture is the front and which is the top, and the thing gets thickness. Interface version 17.

```csharp
private static void RegisterCrate()
{
    var solid = ModHelper.Lookup<Action<string, string, Row>>("nightrun", "register_solid");
    if (solid == null) return;                       // Interface version 17
    solid("yourmod", "yourmod:crate", new Row
    {
        { "front", new[] { 5, 13, 37, 19 } },        // The front in the picture: left, top, width, height
        { "top", new[] { 9, 1, 32, 12 } },           // The top in the picture
        { "deep", 70 },                              // 0.7 tiles deep
    });
}
```

The second argument is the picture, written as "mod ID:picture name". A thing with several pictures (a crate shut and open) needs one call per picture.

| Field | What to write | If omitted |
|---|---|---|
| `front` | Which part is the front: `[left, top, width, height]` in pixels, at the original size of 48 per tile. For pictures saved enlarged, count as if shrunk back. | Required. |
| `shape` | `box`; `round`, an eight-sided barrel; `board`, a thin panel that keeps its direction, for signs and screens. | `box`. |
| `top` | Which part is the top. For `round`, the round opening; not used by `board`. | Filled with the colors of the front's top row. |
| `side` | Which part is the side, `box` only. | The front is used. |
| `rise` | What still stands on top: flames in a barrel, a lamp on a cabinet. Not used by `board`. | Nothing. |
| `high` | Height in percent of a tile, 5 to 300. Ignored on waist-high cells that stop bullets (boxes, cover): a registered thing there is drawn 0.8 tile high, as the rules block. Unregistered paper sheets are stretched up to 0.8 if lower, and pressed down by at most 15% if taller. | 80. |
| `wide` | Width in percent of a tile, 5 to 300. | 90. |
| `deep` | Depth in percent of a tile, 5 to 100. Not used by `board`. | 90. |
| `glow` | `true`: stays bright in the dark, for lamps and screens. | Darkens with the room. |

`solid_fields` returns these fields in code, as "field name → description".

## Names you cannot change after release

| Name | What happens if you change it |
|---|---|
| The site ID, such as `yourmod.depot` | Gauntlet records, vigilance and shortcuts all start over |
| A route map's `id` | Shortcuts opened on that map close again |

Everything else can change: text, group names, class keys, function names. When a site's contents change, players lose their scouting of it and have to scout again. Changing only the code inside a function does not affect scouting.

When a player disables your mod, the site disappears from the objective board. Its records stay in the save and are used again once the mod is back on.

If your mod was renamed and the site id changed with it, set `was` so that the records in old saves carry over:

```csharp
private static void Renamed(Row site)
{
    site["was"] = "oldmod.depot";   // the mod used to be oldmod: records in old saves carry over to this site
}
```

## What is checked at registration

After a save loads, The Long Night does a dry run of every site on all three difficulties, a little each frame so the game does not freeze. A site registered during a trip waits until the trip is over.

**One problem rejects the whole site.** The log says which map, station or layout it was. If The Long Night itself fails while reading or testing a site (the log says `收的时候出错`), only that site is rejected and the others are still accepted. The same goes for enemies and intent cards. There are only three exceptions, where the site is still accepted:

- A field name that does not exist is ignored.
- An item ID the game does not have is dropped. If that empties a tier or a class of goods, the whole site is rejected.
- A room group that no station uses is dropped.

What is checked:

- Fields: all required ones are there, with the right type and in range.
- Maps: the rules in [Drawing a route map](#drawing-a-route-map). Normal links alone must reach every station from at least one entry, and at least one exit from every entry. With rubble counted, every entry must reach every station.
- Layouts: the rules in [Drawing a layout](#drawing-a-layout). Exactly one `P`, at most one `E`.
- Loot: at least one item in each of the four tiers, with a weight of 1 or more. Items The Long Night has no price for need one in `prices`.

## Reference: register_site

Registers a site.

```csharp
register_site(string id, Dictionary<string, object> site)
```

| Parameter | What to pass |
|---|---|
| `id` | The site ID, `"mod ID.name"`. The name may only use lowercase letters, digits, `_` and `-` |
| `site` | The site's dictionary; its fields are in the next section |

- **Where to call it**: `ModHook.OnModItemDirectoryInit`.
- **Registering twice**: for the same ID, the last one counts. If the last one is rejected, the earlier one is removed too.
- **Changing the dictionary after registering** does nothing, because The Long Night keeps a copy. Register again instead.

## Reference: site fields

All types are built-in .NET types:

- Numbers are whole numbers. A decimal such as `1.5` rejects the site.
- Each level is a `Dictionary<string, object>`. Tables from item to number, such as `common`, `prices` and `extras`, can be a `Dictionary<string, int>`.
- Lists can be arrays or `List`. `tier_basis` and `per_box` must be `int[]`.
- true and false are `bool`.
- Localization keys are all written as `"mod ID:key"`.

To list these fields from code, use `site_fields`. It returns field name → description.

**The site**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `name` | Required: Site name, a localization key |
| `who` | Required: The Occupants line on the objective board, a localization key |
| `dangers` | Required: The Threats line, a localization key |
| `loot_text` | Required: The Loot line, a localization key |
| `story` | Required: The paragraph under the name, a localization key |
| `tier` | Required: Danger tier, 0 to 3 |
| `people` | Required: Who reinforcements and extra people are: scavengers, thieves, cartel, mercs, or rats (as in the rat-infested storage: scavengers still come, the rats need extra_from_holes); or one enemy (the name of one of The Long Night's enemies, listed on the Enemies page, or the id of an enemy you registered), or a list of enemies picked at random, repeat one to make it more likely; not rats or boss-room-only enemies |
| `legend` | Legend: one character in your layouts to an enemy (the name of one of The Long Night's enemies, listed on the Enemies page, or the id of an enemy you registered), or to something on the ground (mine, cover, or "mod_id:name" from register_ground; there from the start, and still there when you come back), or to a locked box ("mod_id:name" from register_locked_box). Any character works; if it clashes with the character list, yours wins in this site. Leave out to use only the character list |
| `maps` | Required: One or more route maps |
| `zones` | Splits the map into zones with their own rules, one dictionary each; the whole map is one zone if left out |
| `rooms` | Required: Room groups: group name to its layouts |
| `loot` | Required: Loot |
| `box_kinds` | Kinds of containers here, one dictionary each, see below; layouts that use them give each container its own name and picture, and items are sorted by the theme's item_box |
| `themes` | Themed rooms, one dictionary each, see below: their own loot, containers, vault and rules. Set theme on a station to use one |
| `was` | The id this site used to have (if your mod was renamed): alert level, chosen challenges, clear records, shortcuts and the schedule saved under it carry over (who and what you scouted is rolled again). Once shipped, keep it |
| `source_name` | Mod name to show, defaults to your mod's own name |
| `picture` | Card picture as "mod_id:picture", from Textures/Items in your mod; a plain block if left out |
| `deck` | Which deck it is drawn on: lower (default) or upper |
| `sweep` | true = sweep (criminals and pests), false = infiltration (default) |
| `owner` | Which faction owns the goods: lower, upper, security, black_market, revolution; none if left out |
| `look` | Art set: common (default), den (different cover and containers), cartel (different floor, walls, cover and containers) or upper (the Upper Levels' floor, walls, doors, light and furniture; each themed room has its own) |
| `ambience` | Ambience: a vanilla name, or "mod_id:sound" (a file in your mod's Sounds folder); none if left out |
| `alarm_pct` | Percent of eligible rooms with an alarm, default 0; at most 100 |
| `ground_junk` | Pieces of junk on the floor, default 0; at most 50 |
| `jobs` | How many people offer a job (register_job) tonight, 0 to 50, drawn from those present who have one; all of them if left out |
| `boss` | Boss room settings; without a station that has boss = true they do nothing |
| `armed_swap` | Who gets a gun on Armed to the Teeth (challenge or tonight's event): scavenger, trader, thief, thief_knife, cartel_melee, one or a list; nobody if left out |
| `challenges` | Which of the challenges that only some sites have can be picked here: armed, lookout, firepower, or one registered earlier with register_challenge and sites = listed (in full, mod_id:name, if another mod has it); none if left out, the other challenges are always there |
| `tonight` | Which of tonight's events that only some sites have can happen here: armed, lower_blackout, mob_justice, new_guns, gun_buyers, pickpockets, barter, relief, fresh_trash, packed, testing, or one registered earlier with register_tonight and sites = listed (in full, mod_id:name, if another mod has it); none if left out, the other events are always possible |
| `tonight_text` | Tonight's event to its description on the objective board, a localization key; the same names as tonight, and the ones that happen everywhere (crowded, sparse, blackout) |
| `grunts` | Brutes, extra people in large rooms, a dictionary, see below; none if left out. The Long Night has not released brutes yet, so nobody comes for now |
| `grudge` | Whether the enemy from the Old Grudge trait comes: none (default), common with an ordinary good gun, cartel with one from the cartel |
| `normal_fewer` | People fewer in ordinary rooms on normal difficulty, default 0; at most 20 |
| `challenge_extra_pct` | Extra items per container for each challenge point, in hundredths of an item: 50 is half an item per point, with less for high totals; default 0, at most 100 |
| `erratic_pct` | Percent of trips with one person whose movements are erratic, picked from people whose can in a layout's spots has erratic; default 0 |
| `calm_people` | Write true if the people here are not hostile by default: fighting challenges then need the lookout challenge first. It does not change how they behave; default false |
| `extra_from_holes` | Extra people are rats that come out of the holes, in the order of alert_order on the map; default false |
| `cartel_free` | The mod setting that lets players raid the cartel without losing reputation covers this site as well, default false |
| `box_taken` | The line shown when you open the container that someone emptied tonight, a localization key; the general line if left out |
| `picture_focus` | Which part of the card picture the tooltip shows: [percent from the left, percent from the top], default [50, 50]; whole numbers only |
| `unlock` | Has to be unlocked on the contacts panel first, a dictionary, see below; always open if left out |
| `day_one` | Always open on day 1; if several sites have it they take the places in list order, Rat-Infested Storage first; default false |
| `bring` | Useful things to bring, with a reminder if the player has none of them, a dictionary, see below; no reminder if left out |
| `house_rule` | One rule of the place, shown before going, a dictionary, see below; none if left out |
| `trip_items` | Item ids that only exist on the trip, a list: taken away at the end and never brought back. Only your own items ("your_mod_id.name"), and it happens at the end of a trip to any site |
| `ambush` | Being stopped on the way, a dictionary, see below; never if left out |
| `budget` | Places people by a threat budget, a dictionary, see below; placed as drawn if left out |

- **`tier`** is the number of skulls on the card. It does not make enemies stronger. At 1 or more, the trip uses up food and water. At 0, it only does after the player has been to the Thieves' Den.
- **`people`** has five values. `rats` works like Rat-Infested Storage: scavengers still come, and the rats need `extra_from_holes`. `scavengers` are `s`, `thieves` are thieves with a pipe, `t`, and `cartel` are cartel members with melee weapons, `y`. `mercs` are mercenaries armed in the same proportions as the ones in that layout, or with pistols if it has none.
- **`people`** also takes the name of an enemy, or a list of names, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).
- **`sweep`** only changes whether the card says "Clear-Out" or "Infiltration".
- **`owner`**: taking goods from a `private` room counts as stealing from this faction and costs standing with it.
- **`ambience`** is the background sound played while you are at the site; going home brings the shop's back. It takes two kinds of value:
  - One of the three vanilla tracks: `dumping_ground`, `commissary` or `dr_jackson` (the inventor).
  - A sound from your own mod: write `"yourmod:hum"` (mod id, colon, file name without extension) and put the file in your mod's `Sounds/` folder. Use ogg or wav (mp3 leaves a small gap at the loop point). It loops for as long as you stay, so make it join end to start; 1 to 5 minutes is a good length, shorter ones audibly repeat. It follows the game's background volume setting; keep it quiet, around -35 to -45 dB RMS like the vanilla tracks.
  - If the name is wrong or the file is missing, the sound stays as it was, and the log has an `[环境音]` line with the site and the name you wrote.
- **`deck`**: one page of the objective board holds four sites on the lower deck and one on the upper deck. The rest go to the next page.

**One zone in `zones`**

| Field | What to write |
|---|---|
| `id` | Required: Name of the zone, used by zone on a station; unique within the site |
| `name` | Name written on the route map, a localization key; none if left out. Needs color as well |
| `color` | Colour of the zone on the route map, written like #529A97: used for lines inside the zone and the title bars of its cards; lines between two zones are grey. Drawn as usual if left out |
| `tiles` | Floor and wall set for rooms in the zone, given as the start of the picture names: depot looks for depot_floor000 to depot_floor311 (one tile each; the digits are variant 0-3, left/right, top/bottom), depot_wall_top0-3 (144x144) and depot_wall_front0-3 (144x66). Your mod's pictures first, then the ones in The Long Night; the common set fills in anything missing |
| `loot` | This zone's own loot table for containers, a dictionary; the site's loot if left out. Tier odds, items per container and junk come from the site, and so do exit goods and job rewards |
| `armed_swap` | Which enemies get guns here on Armed to the Teeth, overriding the site's armed_swap; takes the same names |
| `spotted` | Whether being spotted, seen or recognized here counts for the trip, default true |
| `deaths` | Whether deaths here count as deaths on the trip, default true |
| `crowd` | Whether difficulty, challenges and tonight's events add people or gear here, default true |
| `lookout` | Whether the Lookout challenge applies here, default true |
| `alarm` | Whether rooms here can have an alarm; if false, an alarm raised elsewhere does not add people here either. Default true |
| `headscarf_wear` | Whether witnesses here wear down the headscarf, default true |
| `headscarf_anytime` | Whether the headscarf can be taken off and put on at any time, even with people around, default false |
| `needs` | Whether each round here costs food, default true; entering a room and walking there still do |

**`loot` of one zone**

| Field | What to write |
|---|---|
| `common` | Required: Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Required: Good tier |
| `hot` | Required: Hot tier |
| `jackpot` | Required: Jackpot tier |

**One map in `maps`**

| Field | What to write |
|---|---|
| `id` | Required: Map name, unique within the site, lowercase letters, digits and _ only; it is part of a save key, so never change it after release |
| `stations` | Required: Stations, one dictionary each |
| `links` | Required: Links, one dictionary each |
| `entries` | Required: Entry positions: a list of [column, row], 1 to 10; column and row at most 20 |
| `exits` | Required: Exits, one dictionary each |
| `alert_order` | Each level of vigilance adds one person, to these stations in this order: a list of station numbers, starting over at the end; nobody is added if left out. With extra_from_holes they are rats in the holes, so those layouts need a hole |
| `specials` | How many of the stations with special are special each trip; default 1 |
| `entry_exit` | You can also extract through the entry you came in by, default false (the other entries always work as exits) |
| `shortcut_after` | Which room opens the shortcuts once beaten: core (default) or boss |

**One station in `stations`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, from 0, at most 20 |
| `row` | Required: Row on the map, from 0, at most 20 |
| `kind` | Required: clear, fetch, rest, sneak, trade, or stop (no fight: your arrive function runs when you get there) |
| `danger` | Danger, 1 to 4; only shown to the player on the route map, it does not change enemies; required except for rest and stop |
| `rooms` | Which room group to draw the layout from; required except for rest and stop. A list of groups draws one of them each trip first |
| `special` | Room group for the special room: among the stations that have it, a few (specials on the map) use this group each trip, the others use rooms |
| `core` | Core room: holds the guaranteed target container (unless a station has vault) and uses the core-room alarm reinforcements; default false |
| `vault` | The most valuable room: the guaranteed items and the larger target container go here, and extra people are placed here first; its layouts need a target container M. At most one per map; the core room if left out |
| `zone` | Which zone it belongs to: an id from zones; required on every station if the site has zones |
| `name` | Name of the station, the title of its card on the route map, a localization key; the kind of room if left out. A station with events shows only a question mark until the player gets there |
| `card_text` | The line under the name on the card, a localization key, e.g. "Trade · Jobs"; replaces the kind icon and the danger skulls. Default: icon and skulls |
| `never_blocks` | Never blocks the way: after the first visit you can walk on and use the exit in front of it without completing it; it never counts as a completed room. Default false |
| `events` | Only on stop: this station shows one event registered with register_event instead of calling your arrive function; if there is none, the station is missing on that trip, or stays and completes on arrival if other places need it to be reachable. Default false |
| `people` | People registered with register_person who stand in this room: group name to how many, 0 to 10; those with always come on top. Drawn from the ones who can come to this site, nobody if there are none. Only on stations with a room, whose layouts need people_at |
| `theme` | Which themed room it is, an id from themes; an ordinary room if left out |
| `side` | Side branch, default false |
| `boss` | Boss room, default false; at most one per map, must be clear, always a side branch |

- **`danger`** is the number of skulls on the route map card. It is only shown to the player and does not change enemies.
- **`core`** does four things: target containers use the third number in `per_box`; `core_hot` hot items are guaranteed; beating it opens the shortcut; and when tonight's conditions add people, this room gets them first. Mark one per map.
- **`side`** puts "Side" on the route map card.

**One link in `links`**

| Field | What to write |
|---|---|
| `a` | Required: One end: a station number from 0, or "E0" for an entry, "X1" for an exit |
| `b` | Required: The other end, same format |
| `kind` | normal (default), rubble, or shortcut (opens after the core room is beaten, or see shortcut_after); links to an entry or exit must be normal |
| `path` | How the line bends from a to b: hv (default), vh, hvh, vhv |
| `mid` | Where the middle part of hvh or vhv runs, in half tiles: 5 means column (row) 2.5; default 0 |

**One exit in `exits`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, at most 20 |
| `row` | Required: Row on the map, at most 20 |
| `goods` | Which class of goods it gives: a key of loot.classes; nothing extra if left out |

**One layout in `rooms`**

| Field | What to write |
|---|---|
| `map` | Required: One string per row, all the same length; see the character list; at most 40 rows of 40 characters |
| `private` | Someone's home: opening containers counts as theft, default false; reputation only drops if board has an owner |
| `holes` | Rats still waiting in the holes, default 0; at most 50. Only matters if the layout has a hole (o) |
| `patrols` | Patrols: a list of [x1, y1, x2, y2]; someone must stand at the start |
| `guard_at` | Trial. The cell that enemies with guard watch over: [x, y]; defaults to the middle of where the pack stands |
| `people_at` | Where registered people stand: group name to a list of [x, y], filled in order; extra people do not fit. Each must be empty floor, and all of them together must not block the way |
| `extras` | Who reinforcements and extra people in this room are, overriding the site's people: one enemy or a list of enemies |
| `send_home` | Put one item in the room that cannot be picked up or opened, an item id; complete the room and it is sent to the store on extraction |
| `spots` | People stand in different places each trip: one dictionary per person, see below; placed as drawn if left out |
| `watch_sets` | People who look out for each other: write a few sets, one is drawn each trip; a set is a list of dictionaries, see below. Everyone in it must be in spots first |
| `switches` | Which switch works which shutters: a list of [switch x, switch y, shutter x, shutter y, …]; a switch not listed works every shutter in the room |
| `budget_spots` | Cells for people placed by budget, one dictionary each, see below, added to the cells in spots; an empty list uses only those; left out, this layout stays as drawn |
| `box_kinds` | The kind of each container (C, M), ids from box_kinds, counted left to right, row by row; list all of them or none, and stations using it need a theme |

**`loot`**

| Field | What to write |
|---|---|
| `common` | Required: Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Required: Good tier |
| `hot` | Required: Hot tier |
| `jackpot` | Required: Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |
| `core_hot` | Guaranteed hot items in the core room, default 1; at most 50 |
| `boss_hot` | Guaranteed hot items in the boss room, default 1; at most 50 |
| `normal_tier_pct` | Odds of better tiers in ordinary rooms, in percent, default 75; at most 100 |
| `boss_box_less` | Items fewer per container in the boss room, default 0; at most 50 |
| `target_room` | Where the guaranteed target container is: core, the core room or the one with vault (default); none for no guarantee |
| `backpack_pct` | Percent chance of a vanilla backpack in the guaranteed target container, default 0; none once the player has had them |
| `purity` | Whether drugs in containers get a purity, default false |
| `rat_meat` | Whether killed rats drop raw meat, default false |
| `classes` | Classes of goods for the exits: name to dictionary; not needed if no exit has goods |
| `prices` | Item id to base price; items The Long Night already prices are ignored |
| `by_theme` | Loot depends on each room's theme: leave out the tiers, junk, odds and counts here and write them in themes, and give every station with a fight a theme; loot that belongs to no room (corridors, pickpockets, exits) uses the first theme. Default false |

- **`junk_pct`** needs `junk`. With `junk_pct` alone, no junk appears.
- **`core_hot`** items are in the target containers of the core room, and each of those containers gets this many. Without a core room there are none.
- **Containers in the Gauntlet**, target or not, all hold the third number in `per_box` minus `boss_box_less`, and at least 1.

**One class in `classes`**

| Field | What to write |
|---|---|
| `name` | Required: Name of the class, a localization key |
| `items` | Required: Item ids in it |

What you list in `items` also has to be in the four tiers. On leaving, goods of this class are picked from the loot table. If the table has none of them, the goods come from the whole table.

**`boss`**

| Field | What to write |
|---|---|
| `hp_expert` | Extra boss HP on expert, default 0; no effect without a boss |
| `hp_master` | Extra boss HP on master, default 0; no effect without a boss |
| `prize` | First-clear prize, an item id: always drops the first time the room is beaten, by chance after that; replaced by a vanilla gun attachment if the player turned custom prizes off |
| `extras` | Guaranteed items: item id to count, at most 50 each; write a list of dictionaries for chances and ranges, see below |
| `gun_mods` | One gun attachment from this list always drops |
| `why` | One more line on the route map card, a localization key |

**One entry when `extras` is a list**

| Field | What to write |
|---|---|
| `item` | An item id, or "config:RatMeatId"; together with count or pct |
| `count` | How many of item: a number, or [least, most]; at most 50 |
| `either` | Two lists of item ids: pct percent of the time the first, otherwise the second, and one item out of it |
| `pct` | Percent: the chance of one item, or of the first list in either |

**One person in `spots`**

| Field | What to write |
|---|---|
| `who` | Required: Which person: their cell on the map, [x, y] |
| `can` | What they can do in their original cell, a list, one is drawn each trip: patrol (patrols must have a route starting here), look, wander, erratic (only drawn if the site has erratic_pct); left out, they patrol if they have a route and stand still otherwise |
| `also` | Other places, one dictionary each; every trip draws one of these or the original cell |

**One place in `also`**

| Field | What to write |
|---|---|
| `at` | Required: The cell, [x, y] |
| `face` | Which way they face: left, right, up or down, default left |
| `can` | What they can do here, same format as above |
| `patrol` | The cell the patrol walks to, [x, y]; needed when can has patrol |

**One person in a set of `watch_sets`**

| Field | What to write |
|---|---|
| `who` | Required: Which person: their cell on the map, [x, y] |
| `at` | The cell they stand in for this set, [x, y], default their original cell |
| `do` | Required: post stands guard, watch keeps an eye on someone, check walks a loop and checks on people |
| `face` | Which way they face: left, right, up or down, default left |
| `target` | Needed for watch: who they watch, that person's cell on the map; must be in this set too |
| `away` | Which way watch looks when turned away, default left |
| `loop` | Needed for check: corners of the loop, a list of [x, y] joined end to end; neighbours must line up, and their own cell must be on the loop |
| `checks` | Needed for check: who they check on, a list of cells on the map; they must be in this set too |

**One cell in `budget_spots`**

| Field | What to write |
|---|---|
| `at` | Required: The cell, [x, y] |
| `can` | What they can do here, same format as spots |
| `gun` | Whether someone with a gun can stand here, default false |
| `melee` | Whether someone with a melee weapon can stand here, default true |
| `face` | Which way they face: left, right, up or down, default left |
| `patrol` | The cell the patrol walks to, [x, y]; needed when can has patrol |

**One kind in `box_kinds`**

| Field | What to write |
|---|---|
| `id` | Required: "your_mod_id.name", used by box_kinds on a layout and item_box on a theme; two sites cannot share one |
| `name` | Required: Its name, a localization key: shown when you point at it or open it |
| `picture` | Picture name; the one with _open added is used once searched. Looks in your mod first, then in The Long Night. Drawn as an ordinary container if there is none |
| `standing` | Stays in the room even though no loot is put in it; default false: containers that get no loot are not placed |

**One theme in `themes`**

| Field | What to write |
|---|---|
| `id` | Required: "your_mod_id.name", used by theme on a station; two sites cannot share one |
| `name` | Required: Its name, a localization key: shown when you point at the card on the route map |
| `look` | Which Upper Levels zone it belongs to: the card takes the zone colour, the route map draws it in that zone and, with look = upper on the site, floor, walls, light and decorations change too: upper_lobby, upper_med_out, upper_med, upper_sec_out, upper_sec, upper_eng_out, upper_eng, upper_ser_out, upper_ser; as the rest of the site if left out |
| `loot` | Required: What containers in these rooms hold, a dictionary, see below |
| `item_box` | Item id to the kind of container it goes in, an id from box_kinds; anything not listed, or whose kind is not in the room, goes in the fullest container |
| `vault` | A vault, a dictionary, see below; none if left out |
| `rules` | Special rules here, a list: cold, or shelf_tip (shelves, F, can be pushed over) |
| `carry` | Which consumables the mercenaries in it carry: lobby, med, sec, eng, ser; none if left out |
| `card` | Which department's card opens the card door (d) in the layout: sec (default), med, eng or ser; a command card opens any |

**`loot` of a theme**

| Field | What to write |
|---|---|
| `common` | Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Good tier |
| `hot` | Hot tier |
| `jackpot` | Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |
| `core_hot` | Guaranteed hot items in the core room, default 1; at most 50 |
| `boss_hot` | Guaranteed hot items in the boss room, default 1; at most 50 |
| `normal_tier_pct` | Odds of better tiers in ordinary rooms, in percent, default 75; at most 100 |
| `boss_box_less` | Items fewer per container in the boss room, default 0; at most 50 |
| `room_hot` | Guaranteed hot items in this room, default 0; the room with the guaranteed target container and the boss room use core_hot and boss_hot |

**`vault` of a theme**

| Field | What to write |
|---|---|
| `box` | Required: Which kind of container belongs to the vault, an id from box_kinds |
| `loot` | Required: Loot of the vault, a dictionary, see below |

**`loot` of a vault**

| Field | What to write |
|---|---|
| `common` | Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Good tier |
| `hot` | Hot tier |
| `jackpot` | Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |

**`ambush`**

| Field | What to write |
|---|---|
| `rooms` | Required: Corridors, one dictionary each; one is drawn when you are stopped |
| `sneak` | Who is there in a sneak ambush: an enemy name or a list, one name per person, extra people use the first. This kind never happens if left out; write at least one of the four |
| `fight` | Who is there in a fight, same format |
| `question` | Who is there when you are questioned, same format; use people who challenge you first, since they take something and let you pass |
| `pass` | Who is there when someone just passes by, one person only |
| `fight_count` | How many people in a fight, [least, most], at most 20; The Long Night's numbers if left out. Fewer come if the corridor marks fewer cells |
| `surprise` | Whether a fight is an ambush (they know you are there from the start), default true |
| `text` | The line shown when you are stopped, a localization key; a general line for each kind if left out |

**One corridor in `rooms` of `ambush`**

| Field | What to write |
|---|---|
| `map` | Required: One string per row, same as a layout; exactly one P and one E, no people in it |
| `sneak` | Where the people of a sneak ambush walk: a list of [x, y, to x, to y], one each |
| `fight` | Where the people of a fight stand: a list of [x, y] |
| `talk` | Where the people who question you stand: a list of [x, y], three or four cells from P so that they see you at once |
| `pass` | Where the passer-by stands: [x, y] |

**`unlock`**

| Field | What to write |
|---|---|
| `upgrade` | Required: Which entry of the contacts panel: a vanilla id, or one your mod added the vanilla way |
| `text` | Required: The line on the card while it is locked, a localization key |

**`bring`**

| Field | What to write |
|---|---|
| `items` | Required: A list of item ids; carrying one of them is enough |
| `board` | Required: What the objective board lists as not carried, a localization key |
| `route` | Required: The line on the route map, a localization key |

**`house_rule`**

| Field | What to write |
|---|---|
| `title` | Required: Title of the row on the objective board, a localization key |
| `text` | Required: What the rule is, a localization key; also on the route map until an alarm goes off |

**`grunts`**

| Field | What to write |
|---|---|
| `come` | Whether they come, default true |
| `guns` | Whether some of them carry guns, default false |
| `hp_melee` | Required: HP of the ones with melee weapons |
| `hp_gun` | HP of the ones with guns, same as hp_melee if left out |

**`budget`**

| Field | What to write |
|---|---|
| `base` | Required: Base number of the site; the budget of a room is the base times how deep the room is times difficulty |
| `on` | 1 turns it on (default), 0 off |
| `hiding` | In ordinary rooms gunmen take cover and can be flanked, and the core room keeps a way through for sneaking; default false |
| `room` | Who can be drawn in ordinary rooms, a dictionary, see below; placed as drawn if left out. Sites with extra_from_holes ignore the cast and only count rats |
| `boss` | Who can be drawn in the boss room, same format |

**One list in `budget`**

| Field | What to write |
|---|---|
| `kinds` | Required: Who can be drawn, one dictionary each |
| `also_drawn` | Other people in the layout that are replaced as well: an enemy name or a list |
| `fixed` | The boss who stays where the layout puts them and counts towards the budget: camp_boss; a boss not written here stays as well but is not counted |
| `gun_body` | Who carries the guns: thief_gun or cartel_gun; taken from the kind with gun if left out |
| `gun_user` | Whose gun pool the guns come from: other, merc or cartel; follows gun_body if left out |
| `gun_tiers` | Gun tiers to draw from, [from, to], 0 to 3; default [0, 1] |

**One kind in `kinds`**

| Field | What to write |
|---|---|
| `foe` | Required: An enemy name, or the id of an enemy you registered |
| `weight` | Required: Weight, higher is drawn more often; 0 is never drawn |
| `gun` | The gun is drawn from gun_tiers; only for thief_gun and cartel_gun; default false |
| `holds` | What they hold, only for camp_crew: pipe_weapon, crowbar or hatchet |
| `cost` | How much budget one of them takes; not needed for enemies The Long Night has priced, required for your own; not with gun, where the drawn gun sets it; whole numbers only |

## Reference: register_site_moment

Registers a function for your own site.

```csharp
register_site_moment(string source, string name, string siteId, string moment, Dictionary<string, object> options, Action<Dictionary<string, object>> act)
```

| Parameter | What to pass |
|---|---|
| `source` | Your mod ID |
| `name` | A name for this function, used in the log |
| `siteId` | The site ID; it must be your own site |
| `moment` | `"depart"`, `"room_setup"`, `"arrive"`, `"room_done"` or `"trip_end"` |
| `options` | Nothing to set at present; pass `null` |
| `act` | The function; it receives a `ctx` |

- **Registering twice**: for the same site, moment and name, the last one counts.
- **Order**: a function can be registered before its site. If the site is rejected, so is the function.

## Reference: register_event

`register_event(id, fields)`, type `Action<string, Dictionary<string, object>>`. `id` is `"your mod id.name"`. `event_fields` returns the two tables below.

**Fields of an event**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `sites` | Which sites it can appear at, a list of site ids, from The Long Night or any mod; every site with event stations if left out |
| `weight` | How common it is, 1 to 1000, default 1; weighed against the other events at the site |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether it can appear on this trip; gets the same values as depart. Always possible if left out |
| `still` | A Func<Dictionary<string, object>, bool>: asked when the player gets there, whether it still holds, otherwise the next event takes its place; gets the same values as arrive. Always holds if left out |
| `look` | The portrait: an image of your mod, or the name of a base game customer portrait such as maleScav1 |
| `who` | Name of the speaker, a localization key |
| `lines` | Required: What is said, a list of localization keys, one page each |
| `choices` | Required: The choices, one dictionary each, 1 to 5; a "Leave" is always added at the end |

**One choice in `choices`**

| Field | What to write |
|---|---|
| `text` | Required: The text on the button, a localization key; with numbers, new object[] { key, number } |
| `pays` | The reward or cost, shown after the button text; none if left out |
| `can` | False, the reason it cannot be chosen (a localization key), or a Func<Dictionary<string, object>, string> asked when the player gets there: return the reason, or null if it can be chosen. Always available if left out |
| `act` | An Action<Dictionary<string, object>>: called once when chosen, can do everything arrive can. Nothing happens if left out |

## Reference: register_person

`register_person(id, fields)`, type `Action<string, Dictionary<string, object>>`, trial. `id` is `"your mod id.name"` and must differ from the ids of your enemies. `person_fields` returns the two tables below.

**Fields of a person**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `group` | Required: Which group: people on a station and people_at in a layout find people by group name |
| `name` | Required: Name, a localization key |
| `enemy` | Required: Which enemy he fights as: an enemy name of The Long Night (as in like when registering an enemy, not rats) or an enemy id you registered yourself. He is always neutral, whatever that enemy's attitude |
| `hello` | Required: What he says the first time you click him on a trip: a localization key, [key, numbers...], a list of them, or a Func<Dictionary<string, object>, object> returning one |
| `again` | What he says when clicked again on the same trip, same format; hello if left out |
| `refuse` | A Func<Dictionary<string, object>, object>: return a line (same format as hello) and he only says that, with no buttons; null as usual |
| `trade` | Trade with him: a dictionary with the parameters of open_trade (name, who and look default to his own), plus text (words on the button, Trade if left out); or a Func<Dictionary<string, object>, object> called on every click that returns one, null for no button |
| `swap` | Swap goods with him: same as trade, with the parameters of open_handover, plus times (how many swaps per trip, default 1); the button says Swap without text |
| `options` | Buttons in the dialog, one dictionary each, at most 5, same format as choices in register_event, plus first (true puts it before Trade and Swap); or a Func<Dictionary<string, object>, object> called on every click that returns a list of them, null for none |
| `look` | The portrait: an image of your mod, or the name of a base game customer portrait such as maleScav1 |
| `piece` | Battle picture as "mod_id:picture", from Textures/Items in your mod; looks like enemy if left out |
| `body` | An animated figure, same format as body in register_enemy; piece is then ignored. Follows enemy if left out |
| `sites` | Which sites he can come to, a list of site ids; every site if left out |
| `jobs_a_trip` | How many jobs can be handed in to him per trip, 1 to 10, default 1; after that he offers no more on this trip |
| `weight` | How common he is, 1 to 1000, default 1; weighed against others of the group |
| `always` | true: he is always there when his group comes, on top of the number on the station; default false |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether he can come on this trip; gets the same values as depart. Always if left out |

**One button in `options`**

| Field | What to write |
|---|---|
| `text` | Required: The text on the button, a localization key; with numbers, new object[] { key, number } |
| `pays` | The reward or cost, shown after the button text; none if left out |
| `can` | False, the reason it cannot be chosen (a localization key), or a Func<Dictionary<string, object>, string> asked when the player gets there: return the reason, or null if it can be chosen. Always available if left out |
| `act` | An Action<Dictionary<string, object>>: called once when chosen, can do everything arrive can. Nothing happens if left out |

## Reference: register_job

`register_job(id, fields)`, type `Action<string, Dictionary<string, object>>`, trial. `id` is `"your mod id.name"`. Do not change it after release: the player's list goes by it. `job_fields` returns the table below.

The Long Night draws a bubble over the person by itself: "!" when there is a job to accept, "?" when it can be handed in, a grey "?" while it is unfinished. When `wants` is written directly as a dictionary with items and counts, it counts as ready only once the player carries enough; when it is a function or asks for a value, it counts as ready as soon as it is accepted.

**Fields of a job**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `who` | Required: Who gives it: ids of people registered with register_person, one or a list; one who is present is picked |
| `name` | Required: What the job is called, a localization key: the words on the button in the dialog |
| `lines` | Required: What is said, a dictionary: offer when asking you, busy while unfinished, ready when handing in, each a localization key or a list of them; no ready needed with wants |
| `line` | Required: The line in the route map's right column, a localization key; {0} is the progress, {1} the goal |
| `reward` | Required: An Action<Dictionary<string, object>>: called once when handed in, and gives the reward. Can do what other functions can at that point, plus job (same as job_info) and job_end(word, lines): word keeps a note on how it ended for hello to read later; lines are extra lines in the hand-in dialog (items and money are listed by itself) |
| `pay` | The reward shown on the accept and hand-in buttons, a localization key or [key, numbers...]; none if left out |
| `goal` | How many times it has to be done, 1 to 100, default 1; call the job_step action each time |
| `wants` | For jobs that want goods: a dictionary with the parameters of open_handover (who, look and lines default to his), or a Func<Dictionary<string, object>, object> returning one. No goal or job_step then; handing the goods over completes it |
| `hand_in` | How it is handed in: back to go back to him (default), now for right when it is done |
| `weight` | How common it is, 1 to 1000, default 1; weighed against other jobs of the same person |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether it can be offered on this trip; gets the same values as depart. Always if left out |
| `slot` | Whether it takes a slot, default true; there are 3 in the whole game |
| `extra` | true: offered on top of tonight's number whenever the person is there and it fits; default false |
| `taken` | An Action<Dictionary<string, object>>: called once when accepted, for example to lend a tool |
| `dropped` | An Action<Dictionary<string, object>>: called once when given up, for example to take the tool back |

## Reference: ctx

Cast each value to the type in this table:

| Type | Which |
|---|---|
| `string` | `site`, `moment`, `difficulty`, `way` |
| `bool` | `preview`, `boss_cleared`, `first`, `spotted`, `masked` |
| `int` | `day` |
| `int[]` | `done` |
| `Dictionary<string, object>` | `standing`, `room` |
| `Dictionary<string, object>[]` | `rooms` |

The keys of `standing` are `lower` (lower levels), `upper` (upper levels), `security`, `black_market` and `revolution`. The values are `int`.

One room in `rooms`:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | The room number, which is its position in `stations` |
| `kind` | `string` | `clear`, `fetch`, `rest`, `sneak`, `trade` or `stop` |
| `rooms` | `string` | The layout group it uses; an empty string for rest rooms and `stop` |
| `danger` | `int` | Danger |
| `core`, `side`, `boss` | `bool` | Whether it is the core room, a side branch or the Gauntlet |

**What is in `ctx`**

| Key | Moment | What it is |
|---|---|---|
| `site` | all | Site id |
| `map` | all | Id of the route map used on this trip, as written in the site's maps |
| `moment` | all | Name of this moment |
| `preview` | all | true = a preview (scouting or validation); do not open windows or write saves |
| `day` | all | Day number when the trip started |
| `difficulty` | all | normal, expert or master |
| `standing` | `depart` | Standing by faction: faction to number |
| `boss_cleared` | `depart` | Whether the boss room here was ever beaten |
| `rooms` | `depart`, `arrive` | Rooms of this trip, one dictionary each: id, kind, rooms, danger, core, side, boss, entered (visited on this trip) |
| `room` | `room_setup`, `arrive`, `room_done` | The current room, same as one entry of rooms |
| `first` | `room_setup` | First time in this room on this trip |
| `spotted` | `room_setup`, `arrive`, `room_done`, `trip_end` | Whether you were spotted on this trip; on a site with zones, only zones with spotted = true count. In room_setup: before this room |
| `masked` | `arrive`, `room_done` | Whether a headscarf is worn now (a worn-out one does not count) |
| `way` | `trip_end` | left, shed (dropped the bag), down, or gave_up (also when no room was entered) |
| `done` | `trip_end` | Ids of the rooms that were completed; stop stations are not included |

An action is a `Func<Dictionary<string, object>, Dictionary<string, object>>`: parameters go in as a dictionary, and a dictionary comes back. `pick(n) → at`, for example, means you pass `n` and read `at` from what comes back. `yes` is a `bool`; `at`, `value` and `added` are `int`. An action without parameters accepts `null`.

**Actions in `ctx`**

| Action | Moment | What it does |
|---|---|---|
| `roll(chance) → yes` | all | Roll once; chance is per mille, 0 to 1000 |
| `pick(n) → at` | all | Pick one of n; at is 0 to n-1 |
| `trip_get(name) → value` | all | Read a number kept for this trip; 0 if never written |
| `trip_set(name, value)` | all | Write a number kept for this trip; whole numbers only |
| `extra_people(room, n)` | `depart` | Put n more people in this room, 1 to 20; not in rest rooms |
| `absent(room) → ok` | `depart` | This station is missing on this trip: not drawn, not reachable. Only for stations without a fight (stop, rest); refused with ok = false if other stations or an exit would be cut off |
| `set_people(room, group, n)` | `depart` | n people of group come to this station, 0 to 10, instead of the number in its people; people with always are not counted |
| `route_note(name, text, n)` | `depart`, `room_setup`, `arrive`, `room_done` | Keep one line in the route map's right column until the trip ends; text is a localization key, {0} becomes n. Writing the same name again changes it, leaving out text removes it |
| `set_jobs(n, most, rest)` | `depart` | n people offer jobs tonight, 0 to 50, instead of the site's jobs; extra jobs are not counted. With most, the number is drawn from n to most. rest = true: whoever offered last night stays quiet tonight; tonight's offers follow the day and are kept, so leaving again the same day offers the same |
| `job_info(id) → taken done step goal who keep times` | all | How a job stands: taken, done, step and goal, who gave it, keep holds the numbers from job_keep, times is how often it was handed in |
| `log(text)` | all | Write a line to the log |
| `wary()` | `room_setup` | The people inside are hostile from the start |
| `dark()` | `room_setup` | The power is out in this room |
| `no_challenge()` | `room_setup` | Territorial people turn hostile on sight instead of challenging you |
| `let_go(name)` | `room_setup` | Challenges become letting you pass; how many times is kept in the trip_set number called name, minus 1 each time, back to normal at 0. Being seen still counts as spotted; not while a headscarf is worn |
| `calm()` | `room_setup` | Territorial people in this room treat you as a guest: no challenge, never hostile on sight, being seen or heard does not count as spotted. Attacking them or stealing in front of them still counts |
| `people(n, foe)` | `room_setup` | n more people in this room; negative for fewer, at least one stays. foe says which kind the extra ones are (the name of a Long Night enemy or the id of one you registered); the usual kind here if left out. Only counts the first time you enter, -20 to 20 |
| `notice(n)` | `room_setup` | People here notice you from n tiles farther, or nearer if negative, at least 1 tile; gun ranges stay the same. -10 to 10 |
| `not_theft()` | `room_setup` | Opening containers here is not theft (overrides private in the layout) |
| `locked_box(kind, x, y, not_theft, hired) → ok` | `room_setup` | Put a locked box on tile x, y; kind is "modid:name". The tile must be half cover in the layout, or open floor where it blocks no path. Leave out both x and y to mean the one of that kind your legend already placed, to change not_theft. not_theft true: taking it apart and taking what is inside is not theft; other containers in the room are unchanged. Call it every time you enter; when you come back the box is where it was, as far as you got, and only not_theft and hired are read. hired true: the owner asked you to open it, so taking it apart is not theft but taking what is inside still is. ok is false if it does not fit |
| `send_home(item)` | `room_setup` | Put one item in this room that cannot be picked up or opened (overrides send_home in the layout); complete the room and it is sent to the store on extraction. An empty item means none. It is only placed once |
| `complete()` | `arrive` | Mark this station as completed; it does not count toward the rooms completed and does not unlock extracting at any time |
| `wary(room)` | `arrive` | For room, one with a fight that has not been entered yet: The people inside are hostile from the start |
| `dark(room)` | `arrive` | For room, one with a fight that has not been entered yet: The power is out in this room |
| `no_challenge(room)` | `arrive` | For room, one with a fight that has not been entered yet: Territorial people turn hostile on sight instead of challenging you |
| `let_go(name, room)` | `arrive` | For room, one with a fight that has not been entered yet: Challenges become letting you pass; how many times is kept in the trip_set number called name, minus 1 each time, back to normal at 0. Being seen still counts as spotted; not while a headscarf is worn |
| `calm(room)` | `arrive` | For room, one with a fight that has not been entered yet: Territorial people in this room treat you as a guest: no challenge, never hostile on sight, being seen or heard does not count as spotted. Attacking them or stealing in front of them still counts |
| `people(n, foe, room)` | `arrive` | For room, one with a fight that has not been entered yet: n more people in this room; negative for fewer, at least one stays. foe says which kind the extra ones are (the name of a Long Night enemy or the id of one you registered); the usual kind here if left out. Only counts the first time you enter, -20 to 20 |
| `notice(n, room)` | `arrive` | For room, one with a fight that has not been entered yet: People here notice you from n tiles farther, or nearer if negative, at least 1 tile; gun ranges stay the same. -10 to 10 |
| `not_theft(room)` | `arrive` | For room, one with a fight that has not been entered yet: Opening containers here is not theft (overrides private in the layout) |
| `send_home(item, room)` | `arrive` | For room, one with a fight that has not been entered yet: Put one item in this room that cannot be picked up or opened (overrides send_home in the layout); complete the room and it is sent to the store on extraction. An empty item means none. It is only placed once |
| `job_step(id, n) → ok step done` | `arrive`, `room_done`, `trip_end` | This job was done n more times, default 1; ok is false and nothing happens if it is not taken or already done |
| `job_keep(id, name, value) → ok` | `arrive`, `room_done`, `trip_end` | Keep a whole number with this job across trips, until it is handed in or given up |
| `job_drop(id, word) → ok` | `arrive`, `room_done`, `trip_end` | This job is ruined: no reward, dropped is not called and it is not offered again on this trip. If it was not taken yet, the offer is withdrawn and ok is false; word is kept and shows up later in his jobs.last_end |
| `theft_seen() → ok` | `arrive`, `room_done` | Counts as stealing in plain sight: this trip counts as spotted and the standing lost for theft doubles, the same as being seen opening a container |
| `add_rep(faction, n, name) → ok` | `arrive`, `room_done` | Add n standing (negative to take away) when the trip is settled, caps still apply; name is the localization key of its line in the results window |
| `cash() → value` | `arrive`, `room_done` | How many credits the player has |
| `pay(amount) → ok` | `arrive`, `room_done` | The player pays amount credits; if short, nothing is paid, ok is false and why is cash |
| `earn(amount, stolen) → ok` | `arrive`, `room_done` | The player receives amount credits. stolen = true: counts as stolen goods, costs standing if you were spotted, and is lost if you go down or give up |
| `carried() → items` | `arrive`, `room_done` | What the player carries, one dictionary each: no, id, count, uses, where, grid |
| `take_item(item, count, uses, ground) → ok count uses` | `arrive`, `room_done` | Take something the player carries. item is an item id or a no from carried; count pieces or uses charges, one piece if omitted; ground = true also takes from the ground. Takes nothing when short. Returns what is left in count and uses |
| `give_item(item, count, stolen) → ok` | `arrive`, `room_done` | Give count pieces (1 to 10); they go to the ground first, the rest to the loot window. stolen = true: counts as stolen and carries heat |
| `draw_loot(tier, challenge, stolen) → ok` | `arrive`, `room_done` | Draw one item from a tier of this site's loot table and give it; tier is common, good, hot or jackpot. Challenges and alert count; challenge = false ignores challenges. stolen = true: counts as stolen and carries heat |
| `show_dialog(who, look, lines, choices) → ok` | `arrive`, `room_done` | Open a dialog; see Dialogs |
| `open_trade(name, who, look, lines, goods, sell, buy, budget, takes, refuses, stolen, counts, faction, back, table, act) → ok` | `arrive`, `room_done` | Open the store counter to trade; see Counter |
| `open_handover(who, look, lines, wants, takes, worth, worth_pct, gives, pays, refuses, stolen, stolen_line, counts, faction, back, table, act) → ok` | `arrive`, `room_done` | Open the store counter to hand things over; see Counter |
| `add_rep(faction, n, name) → added` | `trip_end` | Add n standing (negative to take away), caps still apply; name is the localization key shown in the summary. added is what really changed |

- **`roll`**: 300 is 30%, and 1000 always succeeds. Below 0 counts as 0, above 1000 as 1000.
- **`extra_people`**: several calls for one room add up; each adds 1 to 20.
- **`wary`**: people who have not noticed the player, or who would challenge first, are hostile from the start. Those waiting to trade, `w`, are not affected.
- **`dark`**: people in the room notice the player from 1 tile less, and the optimal range of every gun is 1 tile shorter. The player's gun keeps its range with a light on.
- **`add_rep`**: in `trip_end` it is added at once and `added` is what was really added. Elsewhere it is kept until the trip is settled and returns `ok`. `faction` is one of the five keys of `standing`. `n` is 1 to 1000, or -1 to -1000; 0 changes nothing and only adds the line to the results window. `name` is written as `"mod ID:key"`.
- **`log`** writes `[yourmod.depot] your text`. Runs ahead of time add "（预先看）" (preview) before your text, and the dry run at registration writes nothing.

To list what a moment offers from code, use `site_moment_fields`. Pass the name of the moment; it returns name → description.

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `地点登记` (site registration). For errors while a function runs, search for `[登记] yourmod.depot`. The log is in Chinese; the tables below give the meaning.

A rejected site looks like this, with one reason per line. This one says that a required `danger` is missing, and that the parcel has no price:

```text
!! [地点登记] yourmod.depot 没收（来自 yourmod）：
   maps[0].stations[2].danger：必填，没写
   loot.prices：yourmod.sealed_parcel 没有价，长夜的价目表里也没有
```

`maps[0].stations[2]` is station 2 of the first map; both count from 0. `rooms.yard[0]` is the first layout in the group `yard`.

The registration call:

| Log line | Why | Fix |
|---|---|---|
| `!! [地点登记] yourmod.depot 没收：source 要写你的模组 id` (write your mod ID in source) | The dictionary has no `source` | Add it, the same as in `manifest.xml` |
| `…没收：id 要写成 "yourmod.名字"，名字只用小写字母、数字、_、-` (the ID must be "yourmod.name", in lowercase letters, digits, _ and -) | The first part of the site ID differs from `source`, or the ID has a capital letter or one dot too many | Change the ID |
| `source：没有启用叫 yourmod 的模组` (no enabled mod has this ID) | `source` differs from the ID in `manifest.xml` | Make them the same |
| `…没收：正在跑你的函数，这时不收` (not accepted while your function runs) | You registered from inside one of your site functions | Move it to `ModHook.OnModItemDirectoryInit` |
| `存档键 … 的撞了，换个 id` (save keys clash, use another ID) | Another site leads to the same save name, such as `m.x` and `expert_m.x` | Use another site ID |

Fields:

| Log line | Why | Fix |
|---|---|---|
| `[地点登记] yourmod.depot colour：没有这一栏，不管它` (no such field, ignored) | The field name is wrong. The site is still accepted | Check the tables above |
| `tier：必填，没写` (required, missing) | The field is missing or `null` | Add it |
| `tier：要整数，给的是 1.5（Double）` (needs a whole number) | You passed a decimal or text | Pass a whole number |
| `loot：要一张表（Dictionary<string, object>），给的是 …` (needs a dictionary) | The dictionary has another type | Write `new Row { … }` |
| `maps[0].stations[0].danger：要 1 到 4，给的是 5` (must be 1 to 4) | Out of range | Change the number |

Route maps:

| Log line | Why | Fix |
|---|---|---|
| `maps[0].stations[0].rooms：没有叫 "yrad" 的房间组` (no such room group) | The group names do not match | Use the same name in both places |
| `maps[0].exits[0].goods：loot.classes 里没有 "food"` (not in loot.classes) | That class of goods does not exist | Use a key from `classes` |
| `maps[0]：#0(1,1) 和 #1(1,1) 压在一起` (these overlap) | Two stations are in the same spot. `#0(1,1)` is station 0 at column 1, row 1 | Move one |
| `maps[0]：线 … 从 #1(2,1) 身上穿过` (a link passes through a station) | The link crosses another station | Change `path`, or move the station |
| `maps[0]：线 … 和线 … 叠在同一段上` (two links share a stretch) | Two links run along the same stretch | Give one of them another `path` |
| `maps[0]：从哪个入口走普通的线，都走不到 #3(1,0)` (not reachable by normal links from any entry) | Only rubble or a shortcut leads there | Add a normal link |
| `maps[0]：从 E1 连塌方也算上，还是走不到 #3(1,0)` (not reachable from this entry even with rubble) | From this entry only a shortcut leads there, or nothing does | Add a normal link or rubble |
| `maps[0].exits[0]：要正好一条线，现在是 0 条` (needs exactly one link) | The exit has no link, or several | Keep exactly one |
| `maps[0]：有检修通道就要有一站 core，打通过它才开（shortcut_after）；写了 never_blocks 的不算` (a shortcut needs a core room) | The map has no core room | Set `core` on a station, or change `shortcut_after` |

Layouts and loot:

| Log line | Why | Fix |
|---|---|---|
| `rooms.yard[0]：第 1 行 10 个字，第 0 行 11 个，要一样长` (rows must be the same length) | One row is short | Fill it up |
| `rooms.yard[0]：第 0 行有“x”，不认识这个字` (unknown character) | The character is not in the table | See [Characters you can use](#characters-you-can-use) |
| `rooms.yard[0]：第 0 行有“&”，这个字没开放（…）` (character not available) | The Long Night uses it itself | Use another one |
| `rooms.yard[0]：从入口走不到 箱子 …` (container not reachable) | Walls close it off | Open a way |
| `rooms.yard[0]："B"（营地头儿，只许放在难关房）` (Gauntlet only) | An ordinary room has `R`, `B` or `b`, or shares its group with the Gauntlet | Give the Gauntlet its own group |
| `rooms.hall[0].patrols[0]：起点 (9,1) 上没有人` (no one at the start) | The patrol position is off | Count from 0, column first |
| `[地点登记] yourmod.depot loot.common：没有 wrie 这样东西，划掉` (no such item, dropped) | The item ID is wrong, or the item is not in the game yet. The site is still accepted | Correct the ID |
| `loot.hot：一样都不剩，每档至少一样` (nothing left in this tier) | Every item in this tier was dropped | Correct the IDs, or add an item |
| `boss：没有一站写了 boss = true，这一栏先用不上` (no station has boss = true, so the field does nothing) | The `boss` field is there, but no map has a Gauntlet; the site is still accepted | Set `boss` on a station, or remove the field |

Functions:

| Log line | Why | Fix |
|---|---|---|
| `!! [地点登记] yourmod.depot 的函数 yourmod:guard@depart 不接：depart 抛了 …` (function not accepted, it threw) | Your function threw during the dry run. The site is still accepted | The error name follows; fix the function |
| `[登记] yourmod.depot 的 yourmod:guard@depart：抛了异常，这一趟不再叫它：…` (threw, not called again this trip) | It threw during a trip | Fix the function |
| `[登记] …：动作调得太多，停在这里` (too many actions, stopped) | More than 500 actions in one call | Check your loops |
| `[登记] …：extra_people：没有这间房，或这间房里不打仗，不做` (no such room, or no fighting there) | The room number is wrong, or it is a rest room | Use the `id` from `rooms`, and skip rooms whose `kind` is `rest` |
| `[登记] …：add_rep 的 name 要写成 "模组 id:键"，不做` (write name as "mod ID:key") | The mod ID and colon are missing | Write `"yourmod:depot_thanks"` |
| `[登记] …：函数返回以后又用它的 ctx，不做` (ctx used after the function returned) | You saved `ctx` and used it later | Use it only inside the function |

Nothing in the log, but something is off:

| What you see | Why |
|---|---|
| No "地点登记" in the log at all | Your registration code never ran. The mod is not enabled, or `Lookup` returned `null` |
| The card shows text like `yourmod:depot_name` | The part after the colon is not in your localization table |
| The card picture is a plain dark block | The picture is not in `Textures/Items/`, or its name is wrong. A wrong picture name is not logged |
| The player meets something other than what scouting showed | A function uses something random besides `roll` and `pick`, or reads a number that changes |
| A clear room can be left right away | It only has people who challenge first or wait to trade, see [Characters you can use](#characters-you-can-use) |

# Enemies

Make an enemy of your own and put it in your own site. You write its name, looks, HP, weapon and the way it fights. Available from interface version 4.

**When to use it**: your site needs a person or creature The Long Night does not have, such as a zombie that spits acid.

**When not to**:

- If you only want The Long Night's enemies to carry your gun, see [Let enemies carry your gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#let-enemies-carry-your-gun).
- If you only want to decide what enemies play and where they go this turn, The Long Night's own included, see [Let your code decide how enemies fight](#let-your-code-decide-how-enemies-fight).
- You cannot change the numbers of The Long Night's own enemies yet, or place yours in its five built-in sites.

**What you end up with**: enter your site and there is a zombie in the room. Point at it and the tooltip says "Zombie". It walks up and hits people, or sprays acid over the spot where the player stands.

## What an enemy is made of

| Part | How to register it | What it is | Where it shows in the game |
|---|---|---|---|
| The enemy | `register_enemy` | A copy of an existing enemy with your changes | The person in the room, and his tooltip |
| Pictures | `picture` on the enemy | Up to four: side, back, front, on the ground | The battle screen |
| Intent cards | `deck` and `gun_deck` on the enemy | He draws one each turn and shows it over his head | The icon over his head, the red cells on the floor |
| New intent cards | `register_card` | Attacks The Long Night does not have; optional | Same as above, and they can leave an area on the ground |
| Placement | `legend` on the site | Which character in a layout is him | Once you enter the room |

## Your first enemy: the zombie

This enemy is part of the sample mod. The full code is in [GuideFoe.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideFoe.cs). Build the Old Depot from the [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) page first, because the zombie lives there.

### Step 1: Write the zombie

```csharp
static Row Zombie()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "thief" },                  // every field left out follows the thief
        { "name", "yourmod:zombie" },
        { "desc", "yourmod:zombie_desc" },
        { "picture", "yourmod:zombie" },      // Textures/Items/zombie.png
                { "body", "yourmod:zombie" },         // an animated figure (interface 16); older versions draw the picture above
        { "hp", 90 },
        { "move", 3 },
        { "damage", 14 },
        { "attack", "unarmed" },
        { "feels_pain", false },
        { "firm", true },
        { "rep", false },
        { "drops", new Row { { "raw_meat", 40 } } },
        { "deck", new Row { { "pursue", 3 }, { "yourmod.acid", 2 } } },
    };
}
```

`like` says which enemy to copy and is required. Every field you leave out follows him. Here:

- `feels_pain` and `firm`: he feels no pain, and never surrenders or runs away.
- `rep`: killing him does not change reputation.
- `drops`: a 40% chance to find a piece of raw meat on him afterwards.
- `deck`: five intent cards, three Pursue and two of the acid card from step 4. Until you do step 4, `yourmod.acid` is skipped and the log says so.

Add the text to your localization tables, `zh.csv` as well:

```text
zombie,"Zombie"
zombie_desc,"Feels no pain and never flees"
acid,"Acid Spit"
acid_desc,"Sprays acid over the spot where you stand"
acid_pool,"Acid"
```

### Step 2: Register it

Do this in `ModHook.OnModItemDirectoryInit`, next to the site. The order does not matter.

```csharp
private static void RegisterZombie()
{
    var enemy = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_enemy");
    if (enemy == null) return;                       // The Long Night is missing or its interface version is below 4
    enemy("yourmod.zombie", Zombie());               // Enemy ID: mod ID, a dot, a name
}
```

### Step 3: Put it in a room

Add a `legend` field to the site's dictionary, saying who a character in the layouts stands for:

```csharp
{ "legend", new Row { { "Z", "yourmod.zombie" } } },   // Z in the layouts is the zombie you registered
```

Then change the `w` in the `yard` layout to `Z`:

```text
..........C
..h...Z....
P.........E
....h..s...
...........
```

Build, restart the game and enter the clear room of the Old Depot. The sample comes with pictures, so a green zombie is standing there. Without pictures it looks like a thief named "Zombie".

### Step 4: Make it spit acid

```csharp
static Row Acid()
{
    return new Row
    {
        { "source", "yourmod" },
        { "name", "yourmod:acid" },
        { "desc", "yourmod:acid_desc" },
        { "aim", "square" },                  // a block centred on the cell you stand in
        { "reach", 6 },
        { "size", 1 },
        { "windup", true },
        { "leave", new Row { { "rounds", 3 }, { "damage", 4 }, { "name", "yourmod:acid_pool" }, { "color", "#7FBF3F" } } },
    };
}
```

He only draws this card when the player is within 6 cells and he can see them. He charges for a turn while nine cells change color. On the next turn he sprays: anyone still inside is hit, and the nine cells turn green until three rounds have ended. Entering a cell costs 4 HP, and so does standing on one when the round ends.

To make the card do something The Long Night does not offer, use the `card_played` [moment](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md):

```csharp
// When the acid hits someone, he heals 5
static void AfterAcid(Row ctx)
{
    if ((string)ctx["card"] != "yourmod.acid" || ((int[])ctx["hit"]).Length == 0) return;
    ((Func<Row, Row>)ctx["heal"])(new Row { { "target", ((Row)ctx["who"])["id"] }, { "amount", 5 } });
}
```

Register both:

```csharp
private static void RegisterAcid()
{
    var card = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_card");
    var moment = ModHelper.Lookup<Action<string, string, string, Row, Action<Row>>>("nightrun", "register_moment");
    if (card == null || moment == null) return;
    card("yourmod.acid", Acid());
    moment("yourmod", "acid_heal", "card_played", null, AfterAcid);
}
```

**How to tell it worked**: the log has a line "收下 yourmod.zombie（照 thief）" (accepted) and no lines starting with `!!`. After a few turns in the room, the zombie shows "Acid Spit" over its head.

## Common recipes

All of this code comes from [EnemyExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/EnemyExamples.cs) in the sample mod.

### A guard carrying your gun

```csharp
private static Row Guard()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "thief_gun" },                     // Shoots and reloads like him
        { "name", "yourmod:guard" },
        { "gun", "yourmod.enemy_rifle" },            // A gun you registered with pool_base
        { "armor", "standard" },
        { "hp", 80 },
        { "attitude", "territorial" },               // Challenges the player first
    };
}
```

Without `gun_deck`, he uses The Long Night's cards for that class of gun. Once he is out of ammo, he hits with the rifle butt.

### Borrow how an existing enemy fights

```csharp
private static Row Hound()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "thief_knife" },
        { "name", "yourmod:hound" },
        { "move", 6 },
        { "deck", "rat" },                           // Fights the way rats do
    };
}
```

Write a name in `deck` to use that enemy's whole deck. On higher difficulties it gets nastier cards the way The Long Night's own enemies do. A deck you build yourself stays the same on every difficulty.

### Build a deck and change a few numbers

```csharp
private static Row TunedDeck()
{
    return new Row
    {
        { "pursue", 3 },                             // Three Pursue cards
        { "sweep", 1 },
        { "rush", new Row { { "count", 2 }, { "move_add", 2 }, { "damage_add", -5 }, { "name", "yourmod:lunge" } } },
    };
}
```

Use it as `{ "deck", TunedDeck() }`. Rush gets a new name, moves 2 cells further and hits for 5 less. The more copies of a card, the more often it is drawn.

### Charge up, then hit everyone around and push them back

```csharp
private static Row Slam()
{
    return new Row
    {
        { "source", "yourmod" },
        { "name", "yourmod:slam" },
        { "desc", "yourmod:slam_desc" },
        { "aim", "ring" },                           // Everything around him
        { "reach", 2 },
        { "windup", true },
        { "pain", 10 },
        { "push", true },
    };
}
```

### Leave a line on the ground without hitting anyone

```csharp
private static Row Drip()
{
    return new Row
    {
        { "source", "yourmod" },
        { "name", "yourmod:drip" },
        { "desc", "yourmod:drip_desc" },
        { "aim", "line" },
        { "reach", 5 },
        { "strike", false },                         // Does not hit, only leaves a line
        { "leave", new Row { { "rounds", 2 }, { "pain", 5 }, { "name", "yourmod:goo" } } },
    };
}
```

### A pack that guards a spot

```csharp
// Three of them watch a circle and leave you alone outside it; once half are down, the rest run
private static Row WildDog()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "rat" },
        { "name", "yourmod:wild_dog" },
        { "hp", 35 },
        { "damage", 10 },
        { "pack", "wild_dogs" },
        { "guard", 4 },
        { "rout_pct", 50 },
    };
}
```

Trial, interface version 10 and up. Draw as many in the layout as you want in the pack.

- **The circle**: `guard` is the radius in tiles, outlined on the floor. The centre is the middle of where the pack stands. To guard a certain tile, such as a container, write `guard_at` in the layout.
- **Until they are provoked**: they do not move or attack, have no vision cone and do not react to noise. Hitting them now is not a sneak attack and gets no sneak bonus. The player can turn back, but the room does not count as cleared, so the way on stays shut.
- **What provokes them**: the player or an ally stepping or being placed inside the circle, or the player's side attacking anyone or shooting anything in the room. A push or a stun counts even when it does no damage.
- **Turning hostile**: when one does, the whole pack does, and they attack from the next round on. After leaving and coming back, those still standing are guarding again, and `rout_pct` counts from those present then.
- **Running**: once `rout_pct` of the pack is down, the rest run for the door at once and the room counts as cleared; if the player leaves, they are gone. 50 means two of three, two of four, or three of five.
- `pack` also works alone: no circle, but they turn hostile and run together.
- To have them attack from both sides, put `rat_flank` in `deck`: it prefers a cell that pins the player between two of them, and deals 10 more damage when it does. To decide yourself who goes where, use a [commander](#let-your-code-decide-how-enemies-fight).

### Neutral people and people carrying something

```csharp
// A courier carrying 25: bothers nobody, and runs for the door once he turns hostile
private static Row Courier()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "scavenger" },
        { "name", "yourmod:courier" },
        { "attitude", "neutral" },
        { "carries", 25 },
        { "runs_when_alerted", true },
    };
}

// Registered on the dropped moment: count what he had for this trip
private static void Dropped(Row ctx)
{
    if (!(ctx["carries"] is int)) return;
    var get = (Func<Row, Row>)ctx["trip_get"];
    var set = (Func<Row, Row>)ctx["trip_set"];
    int had = (int)get(new Row { { "name", "found" } })["value"];
    set(new Row { { "name", "found" }, { "value", had + (int)ctx["carries"] } });
}
```

Trial, interface version 10 and up.

- People with `attitude` set to `neutral` mind their own business and do not keep a room from being cleared. They ignore attacks on others, and a masked player too. To have them refuse a masked player, check `masked` on the `hero` in your button function. If the player's side attacks one, or one of them sees a theft, every `neutral` in the room turns hostile. Your code can do the same with the `turn_hostile` action. They stay hostile for the rest of the trip, even after you leave the room and come back.
- Clicking one opens a small menu. To make him talk or trade, register a button with `register_action`, `pick` set to `thing` and `on` set to `unit`, see [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md).
- `head` is the mark over his head until he turns hostile, written like `picture`. Left out, one of The Long Night's own is used.
- `carries` with an item id: it drops on his tile when he goes down or surrenders, and goes into Spoils when the player leaves the room. With a number, it is money: only the `dropped` moment is called, and your function decides what the player gets.
- With `runs_when_alerted` set to `true`, he runs for the door once hostile, without fighting or going for the alarm. If he gets out, what he carried is gone. Add `awake` set to `true` to have him run from the start.

## Pictures

They go in `Textures/Items` in your mod. With `picture` set to `"yourmod:zombie"`, these files are used:

| File | What to draw | Without it |
|---|---|---|
| `zombie.png` | Standing, facing right | All four come from the copied enemy |
| `zombie_up.png` | Standing, from behind | The one facing right is used |
| `zombie_down.png` | Standing, from the front | The one facing right is used |
| `zombie_body.png` | Lying on the ground | The copied enemy's body is used |

- **Size**: standing pictures are 144×177, which is 48×59 pixel art scaled up 3 times, with the feet on the bottom edge. The body is 186×99. The Long Night flips the picture when he faces left.
- **A bigger picture makes a bigger enemy.** Above 288×354 it covers the cells next to him, and the log warns you.
- **Draw what he holds into the picture.** With your own picture, The Long Night no longer adds the weapon to his hand.

To make him move limb by limb, with the weapon drawn by The Long Night, write `body`, see [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md).

## Placing him in a room

The left side of `legend` is exactly one character. Letters, Chinese characters and symbols all work, emoji do not. The right side is the ID of an enemy you registered, or a name from the "Who `like` can copy" table below.

- **If it clashes with one of The Long Night's characters, yours wins**: with `{ "h", "yourmod.zombie" }`, `h` in this site is a zombie and no longer half cover.
- **It only counts in this site.** Other sites use their own legends.
- **One bad entry rejects the whole site**: the left side is not a single character, there is no such enemy, or that enemy was rejected.

The site's `people` field decides who arrives after an alarm and who any extra people are tonight. It can also be a list:

```csharp
{ "people", new[] { "yourmod.zombie", "yourmod.zombie", "thief" } },
```

Arrivals are drawn from the list, so an entry written twice comes twice as often. Rats and enemies limited to boss rooms cannot be used here.

Other mods' sites can use your enemy too, by writing its ID. If the player does not have your mod, that site is rejected.

## How to register an enemy

```csharp
register_enemy(string enemyId, Dictionary<string, object> fields)
```

If `source` or `like` is wrong, the whole enemy is rejected. If any other field is wrong, only that field is dropped, the copied enemy's value is used, and the log gives the reason. Before accepting an enemy, The Long Night has him fight for a few dozen turns in an empty room. If that throws an error, he is rejected.

**Fields of an enemy**

| Field | What to write |
|---|---|
| `source` | (required) Your mod id, exactly as in manifest.xml |
| `like` | (required) Which existing enemy to copy; every field you leave out follows it |
| `name` | Name, a localization key; defaults to the copied enemy's |
| `desc` | The line under the name when you point at him, a localization key; none if left out |
| `picture` | Battle picture as "mod_id:picture", from Textures/Items in your mod; looks like the copied enemy if left out |
| `body` | An animated figure: the name of a body from register_body; picture is then ignored and The Long Night draws the weapon. May be a function given gun (holds a gun), weapon (its kind) and plate (wears a plate), asked when he appears and when those change |
| `body_width` | Body width in hundredths of a cell, without tail or held items; used for the aiming circle, cover and stray bullets; same as the copied enemy if left out (a person is 56, a rat 100) |
| `body_height` | Body height in hundredths of a cell; taller than 125 crouches to 125 beside a box, and a box is 80 high; same as the copied enemy if left out (a person is 170, a rat 70) |
| `hp` | HP on normal, 1 to 100000 |
| `hp_expert` | HP on expert; defaults to hp |
| `hp_master` | HP on master; defaults to the expert value |
| `move` | Cells he moves in a turn, 0 to 20 |
| `damage` | Melee damage, 0 to 1000; gunmen out of ammo use the rifle butt with The Long Night's own damage instead |
| `hit` | Melee hit chance, in percent |
| `bleed` | Chance that a melee hit causes bleeding, in percent |
| `attack` | Kind of melee attack: unarmed, blunt (these knock you out), blade, heavy_blade (these make you bleed) |
| `weapon` | Item id of the melee weapon in his hand, drawn and shown in the tooltip; not drawn when you supply a picture |
| `gun` | Item id of his gun: a vanilla gun, or one registered with register_gun and a pool_base; battery-powered guns are refused |
| `gun_mods` | Attachments on the gun, a list of item ids; ones that do not fit are skipped |
| `armor` | Armor plate: light, standard, special, heavy or old |
| `identity` | target (fair game), bystander or faction; reputation follows it |
| `faction` | Which faction, when identity is faction: lower, upper, security, black_market, revolution |
| `rep` | false: hurting or killing him never changes reputation; true: follows identity |
| `attitude` | What he does on seeing you: hostile attacks, territorial challenges first; neutral (trial) leaves you alone, and attacking one turns every neutral enemy in the room hostile |
| `awake` | true: he comes for you as soon as you enter; false: he starts unaware |
| `feels_pain` | false: he feels no pain |
| `dash` | false: a rat copy does not dash away after biting |
| `firm` | true: never surrenders, never flees from wounds or being alone |
| `affix` | Elite affix; with it he is an elite from the start: shield, pierce_cover, retaliate, swift, frenzy, overwatch, cover, last_stand, wrecker, or one registered with register_elite_affix (short name for your own, "mod_id:name" for another mod's); not for rat copies |
| `mute` | true: never calls out to others |
| `pack` | Trial. Name of the pack he belongs to, any text: when one turns hostile, the whole pack does |
| `guard` | Trial. Watches over a circle this many cells in radius, 0 to 20, outlined on the floor: leaves you alone until you or an ally steps inside or attacks anyone in the room; the room is not cleared until they are dealt with |
| `rout_pct` | Trial. Percent of the pack that must fall before the rest run for the door and the room counts as cleared; 1 to 100, requires pack or guard |
| `head` | Trial. Mark over his head until he turns hostile, written like picture; only for neutral enemies and ones with guard |
| `carries` | Trial. What he carries: an item id, dropped when he goes down or surrenders and added to Spoils when you leave the room; or a number for money, which calls the dropped moment so your function decides what to give. Gone if he gets out of the door |
| `runs_when_alerted` | Trial. true: runs for the door as soon as he turns hostile, without fighting or going for the alarm |
| `drops` | What is found on him afterwards: item id to percent chance |
| `deck` | Melee intent cards: an enemy name (fights like him), or a table (card name to count) |
| `gun_deck` | Intent cards while he has a gun and ammo, same format; a table also requires gun |

**Who `like` can copy**

| Name | Who it is |
|---|---|
| `rat` | Rat |
| `scavenger` | Scavenger |
| `trader` | Scavenger waiting to talk |
| `thief` | Thief |
| `thief_knife` | Thief with a knife |
| `thief_gun` | Thief with a gun |
| `merc_melee` | Mercenary, melee |
| `merc_pistol` | Mercenary, pistol |
| `merc_smg` | Mercenary, SMG |
| `merc_rifle` | Mercenary, rifle |
| `merc_shotgun` | Mercenary, shotgun |
| `merc_sniper` | Mercenary, sniper rifle |
| `merc_plate` | Mercenary, rifle, standard plate |
| `merc_heavy` | Mercenary, rifle, heavy plate |
| `cartel_melee` | Cartel, melee |
| `cartel_gun` | Cartel, gun |
| `meat_rat` | Meat rat, boss rooms only, more than one is fine, cannot be copied |
| `camp_boss` | Camp boss, boss rooms only, at most one, cannot be copied |
| `camp_crew` | The camp boss's crew, boss rooms only, cannot be copied |
| `ledger_boss` | The counting room's boss, boss rooms only; the room must be drawn as nine cells, three by three, cannot be copied |
| `thief_gun_10mm` | Thief with a 10mm pistol, cannot be copied |
| `den_thug` | Thug from the thieves' den, lead pipe, cannot be copied |
| `den_thug_knife` | Thug from the thieves' den, cleaver, cannot be copied |
| `den_carrier` | Carrier: runs for the back door X with a crate, so the layout needs an X; if he turns up in a room without one (from people or extras) he just stands there, cannot be copied |

These names also work in `legend`, `people` and `deck`. `deck` does not take `den_thug`, `den_thug_knife` or `den_carrier`; for the thugs' cards write `thief` or `thief_knife`.

## Intent cards

An enemy draws one card each turn, shows it over his head and follows it when he next acts. While he has a gun and ammo he uses `gun_deck`, otherwise `deck`.

Both fields can be written in two ways: the name of an enemy, or a table. In a table the left side is the card name, and the right side is how many copies, or a small table:

| Field in the small table | What to write |
|---|---|
| `count` | How many copies, 1 to 20, default 1 |
| `move_add` | Cells to move on top of the card's own, may be negative |
| `damage_add` | Damage on top of the card's own, melee cards only |
| `hit_add` | Added hit chance, gun cards only |
| `name` | A new name, a localization key |

When none of his cards can be used this turn, a melee enemy plays Pursue, and one with a gun walks up and shoots.

**Existing melee cards**

| Card | What it does |
|---|---|
| `pursue` | Chase you and hit once; move +0; damage +0 |
| `rush` | Moves further, hits lighter; move +1; damage -10 |
| `slash` | Always causes bleeding; move +0; damage -10 |
| `sweep` | When next to you, sweeps the three cells in front; damage +0 |
| `snatch` | Steals one item from you, then flees; move +0 |
| `stab` | Ultimate: winds up a turn, steps in and stabs, always bleeds; move -2; damage +10 |
| `lock` | Cannot be dodged by moving; covers a long distance; move +3; damage -5 |
| `pounce` | Pounces on the cell you stand on when shown; moving away dodges it; move +0; damage +0 |
| `haymaker` | Ultimate: winds up a turn, then hits everything around; damage +10 |
| `thief_trip` | On hit, your next sprint gives no free move; move +0; damage -10 |
| `thief_ash` | Throws ash: you hit less often next turn |
| `thief_disarm` | Takes a weapon out of your hands, then flees; move +0 |
| `thief_hamstring` | Ultimate: always bleeds and slows you next turn; move -2; damage +10 |
| `rat_dart` | Darts in for a small bite; move +1; damage -5 |
| `rat_bite` | Bites; move +0; damage +0 |
| `rat_tear` | Tearing bite, always bleeds; move -1; damage +0 |
| `rat_ankle` | Bites the ankle and slows you next turn; move -1; damage -5 |
| `rat_charge` | Charges in a straight line along your row or column; ramming adds extra damage; damage +0 |
| `rat_flank` | Bites, preferring a cell that pins you between two of them; move +0; damage +0 |
| `meat_ram` | Rams you back one cell; move +0; damage +0 |
| `meat_gnaw` | Heavy bite, always bleeds; move -1; damage +10 |
| `meat_charge` | Charges in a straight line; ramming adds extra damage; damage +0 |
| `meat_crush` | Ultimate: winds up a turn, then crushes a wide area; move +2; damage +10 |
| `scav_swing` | Swings once; move +0; damage +0 |
| `scav_pry` | Pries you back one cell; worse if you hit something; move -1; damage +0 |
| `scav_guard` | Guards while attacking; takes less damage until his next action; move -2; damage -5 |
| `scav_junk` | Throws junk over an area; damage +0 |
| `scav_trap` | Sets rat traps near you |
| `scav_pilfer` | On hit, takes a food or medical item; move +0; damage -5 |
| `cartel_press` | Presses in and hits; move +1; damage -10 |
| `cartel_smash` | Short move, heavy hit; move -1; damage +5 |
| `cartel_sweep` | When next to you, a heavy sweep over three cells; damage +10 |
| `cartel_drug` | Ultimate: numbs his own pain, then hits a wide area; move +0; damage +0 |
| `merc_grab` | On hit, holds you; breaking free costs 1 AP; move +0; damage -5 |
| `merc_cripple` | Smashes your leg; the pain ignores armor; move -1; damage -5 |
| `hesitate` | Does nothing this turn |

**Existing gun cards**

| Card | What it does |
|---|---|
| `seek_fire` | Moves to a firing position and shoots; move +0 |
| `run_fire` | Moves further, shoots less accurately; move +1 |
| `steady_fire` | Moves less, shoots more accurately; move -2 |
| `volley` | Stands still and fires twice at the area you stood in when shown |
| `spray` | Ultimate: winds up a turn, then sprays an area |
| `double_tap` | Moves in and fires two separate times; move +0 |
| `run_gun` | Fires, steps one cell (always), fires again; move -1 |
| `pin_shot` | Shoots only the cell you stood on when shown |
| `gun_suppress` | Suppresses: lose 1 AP next turn if still in his sight; move +0 |
| `gun_headshot` | Ultimate: winds up a turn, then one heavy aimed shot |
| `gun_flash` | Throws a flashbang |
| `merc_guard` | Guards a line; you get shot when you step into it |
| `merc_back_shot` | Shoots while backing away; move +0 |
| `merc_clear` | Ultimate: winds up a turn, then empties the magazine down a lane |
| `merc_watch` | Overwatch: you get shot when you move or shoot inside the red area |
| `merc_aim` | Ultimate: winds up a turn, then one shot aimed at you |
| `hesitate` | Does nothing this turn |

For pistols, rifles, machine guns and so on.

**Existing shotgun cards**

| Card | What it does |
|---|---|
| `shotgun_close` | Closes in and shoots; move +0 |
| `shotgun_rush` | Rushes in, shoots less accurately; move +1 |
| `shotgun_blast` | Stands still and blasts a cone |
| `shotgun_double` | Ultimate: winds up a turn, then two blasts |
| `shotgun_breach` | Blasts through cover; move +1 |
| `shotgun_slug` | Ultimate: winds up a turn, then one slug |
| `hesitate` | Does nothing this turn |

## How to register a new intent card

```csharp
register_card(string cardId, Dictionary<string, object> fields)
```

Once registered, a card is written in `deck` like the existing ones. `gun_deck` does not accept new cards. If `source`, `name`, `desc`, `aim` or `reach` is wrong, the whole card is rejected. If any other field is wrong, only that field is dropped.

**Fields of a new card**

| Field | What to write |
|---|---|
| `source` | (required) Your mod id, exactly as in manifest.xml |
| `name` | (required) Card name, a localization key |
| `desc` | (required) The line on the card shown when you point at his icon, a localization key |
| `aim` | (required) What it hits: chase walks up and hits once; square is centred on the cell you stood on when the card was shown; cone and line point at you; ring is around him. The last four lock their cells when shown |
| `reach` | Range in cells, 1 to 12; required for everything except chase |
| `size` | square: cells out from the centre, 0 to 3, default 1 |
| `angle` | cone: degrees to each side, 15 to 90, default 30 |
| `windup` | true: shown and charged for a turn, lands on the next; not for chase |
| `strike` | false: does not hit, only leaves its area and calls your card_played function; not for chase |
| `bleed` | Chance that a hit causes bleeding, in percent; defaults to his own |
| `pain` | Extra pain on a hit, 0 to 99; armor does not stop it, but heavy armor halves it |
| `push` | true: a hit pushes you back one cell |
| `leave` | Leaves an area on the ground, its own fields are listed separately; chase leaves it only under whoever it hits |

- **Damage and movement are the enemy's own.** To add or subtract, use the small table in `deck`.
- **Except for `chase`, the cells are fixed when the card is shown.** A player who walks away is not hit. Walls and closed doors block it.
- **The card is not drawn if it could not reach the player when shown.** `chase` skips this check and can always be drawn.
- **The player and companions in those cells are each hit once**, using the enemy's hit chance. Other enemies are not hit.

**What goes in `leave`**

| Field | What to write |
|---|---|
| `rounds` | How many round ends it lasts, 1 to 10, required |
| `damage` | HP lost for each cell you step into, and again at the end of a round spent on it, 0 to 99 |
| `pain` | Pain added at the same times, 0 to 99 |
| `name` | Its name, a localization key, required |
| `color` | Colour on the ground, as "#7FBF3F" |

- **When it hurts**: once on entering a cell, so four cells mean four times, and once more if you are still standing on it after all enemies have acted. There is no hit roll. Armor reduces the damage as usual; only heavy armor reduces the pain, by half.
- **Enemies walk over it unharmed.**
- **How long it stays**: the end of the round it appeared in counts as the first. With 3, it lasts through three round ends.
- **It stays whether or not anyone was hit.** Only `chase` needs a hit, and leaves it under whoever was hit.
- When the player clicks a distant cell, the automatic path goes around it if there are enough moves, and straight through if not. It is gone once you leave the room.

## Elite affixes

Interface version 18 and up. The affix named on the mark over an elite's head, such as Shield or Swift. You can add your own, or give one to your own enemy from the start.

```csharp
private static void ThickSkin(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var affix = (Action<string, string, Row>)lookup("register_elite_affix");
    state("yourmod", "thick_skin", new Row { { "ends", "room" } });
    line("yourmod", "thick_skin", "taken", new Row { { "side", "foe" }, { "state", "thick_skin" } }, -4);   // Loses 4 less per hit
    affix("yourmod", "thick_skin", new Row
    {
        { "name", "thick_skin" },
        { "desc", "thick_skin_desc" },
        { "desc_nums", 4 },
        { "gives", "last_stand" },      // Plus a built-in effect
        { "grudge", true },             // The Old Grudge enemy can draw it too
        { "state", "thick_skin" },      // Put on him
    });
}
```

**Making it appear**:

- Write `affix` on your own enemy and he is an elite from the start: the short name for your own, one of the nine words under `gives` for The Long Night's, `"mod_id:name"` for another mod's. His health is what you wrote, or that of whoever he copies.
- With `grudge`, the enemy from the Old Grudge starting trait can draw it as well, along with The Long Night's four.
- `needs_ally` also applies to that enemy: without a deployable ally brought from the start, he cannot draw this affix.
- `gun` and `melee` are for random elites in ordinary rooms, which The Long Night has not released yet.

```csharp
private static Row Brute()
{
    return new Row
    {
        { "source", "yourmod" },
        { "like", "scavenger" },
        { "name", "yourmod:brute" },
        { "affix", "thick_skin" },                   // An elite from the start, with this affix
        { "hp", 120 },
    };
}
```

`register_elite_affix(string source, string name, Dictionary<string, object> fields)`. Registering the same `source` and `name` again replaces the affix.

| Field | What to write |
|---|---|
| `name` | (required) Name of the affix, shown on the mark over his head, a localization key |
| `desc` | (required) Description shown when you point at the mark, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `gives` | Built-in effects, one or a list: shield less damage from the front, pierce_cover ignores half cover when shooting, retaliate hits back in melee, swift moves further, frenzy acts more when his people fall, overwatch his people never surrender, cover his people take bullets for him, last_stand acts more at low health, wrecker goes for your allies first |
| `gun` | Whether elites with guns can draw it, default true |
| `melee` | Whether melee elites can draw it, default true |
| `needs_ally` | true: only drawn on trips where the player brought something that can be deployed as an ally |
| `grudge` | true: the enemy from the Old Grudge trait can draw it as well; default false |
| `state` | Your own state (on = unit) put on him, for your stat lines and moments to look at; it stays when he goes down |

- **Register the `state` first**, on people, with `ends` set to `"room"`. With anything shorter it is removed at that point and not put back.
- **If the player turns your mod off**: saved elites are still elites, without the affix.

## Let your code decide how enemies fight

Each turn, before enemies show their intent, The Long Night hands your function the cards each of them can play and the cells each card can stop on. You pick, and hand it back. This works on The Long Night's own enemies too, such as the meat rat in a boss room. Available from interface version 6.

**When to use it**: you want a group to work together, for example closing in from several sides or falling back behind cover, or you want your own AI to do the thinking.

**How far it goes**: you choose among things it could already do. The card must still be in what is left of its deck, and the cell must be one that card can reach. For other cards, write a `deck` for your own enemy.

### Example: zombies close in from all sides

```csharp
// Spit acid when it can; otherwise come in from the far side, so several zombies end up around the player
static object Lead(Row ctx)
{
    var orders = new List<Row>();
    bool spat = false;                                                                    // only one wind-up at a time in a room
    foreach (Row foe in (Row[])ctx["foes"])
    {
        Row acid = Card(foe, "yourmod.acid"), chase = Card(foe, "pursue");
        if (acid != null && !spat) { spat = true; orders.Add(new Row { { "who", foe["id"] }, { "card", "yourmod.acid" } }); }
        else if (chase != null)
        {
            Row[] cells = Array.FindAll((Row[])chase["cells"], c => (bool)c["hits"]);     // cells from which it can hit the player
            Array.Sort(cells, (a, b) => (int)b["steps"] - (int)a["steps"]);               // the longest walk first
            orders.Add(new Row { { "who", foe["id"] }, { "card", "pursue" }, { "cells", cells } });
        }
    }
    return orders;                                                                        // anyone you leave out acts on their own
}

static Row Card(Row foe, string name) { return Array.Find((Row[])foe["cards"], c => (string)c["card"] == name); }
```

Register it:

```csharp
private static void RegisterLead(Func<string, object> lookup)
{
    var command = lookup("register_commander") as Action<string, string, Row, Func<Row, object>>;
    if (command == null) return;                          // The Long Night is missing, or its interface version is below 6
    command("yourmod", "zombie_lead", new Row { { "foes", new[] { "yourmod.zombie" } } }, Lead);
}
```

Put this in `ModHook.OnModItemDirectoryInit`. `lookup` is `name => ModHelper.Lookup<Delegate>("nightrun", name)`.

**How to check it**: put a few more zombies in the Old Depot. They split up around the player instead of crowding one side.

### How to register a commander

```csharp
register_commander(string yourModId, string name, Dictionary<string, object> fields, Func<Dictionary<string, object>, object> function)
```

| Field | What to write | If left out |
|---|---|---|
| `foes` | Which enemies, one name or several: names from the "Who `like` can copy" table, `ledger_boss` for the ledger boss, or an enemy ID you registered | The whole entry is refused |
| `sites` | Only these sites, by site ID | All sites |
| `boss_only` | `true`: only boss rooms | All rooms |

- `trader` and `scavenger` are the same enemy, and `merc_plate` and `merc_heavy` count as `merc_rifle`.
- **In one room, one kind of enemy answers to one mod**: first the mod that made the enemy, then one that names this site, then by mod ID order. The others are not called, and the log says so.

### What your function receives

| Key | Type | What it is |
|---|---|---|
| `foes` | array of dictionaries | The enemies you command this turn that have a choice, one entry each, see the next table |
| `units` | array of dictionaries | Everyone in the room, the player first. A [dictionary of a person](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dictionary-of-a-person) plus `foe` its name (use this one, not `kind`, in the `foes` field), `hostile` whether it has turned on the player, `facing`, `holds` what it carries, and `sees` the ids it can see |
| `map` | array of strings | The terrain, one string per row: `.` floor, `h` half cover, `#` wall or full cover, `D` closed door, `A` alarm box, a space where there is no floor |
| `round`, `site`, `boss`, `difficulty` | number, string, bool, string | Round number, site, whether it is a boss room, and `normal` `expert` `master` |
| `smoke`, `pools`, `foe_traps` | array of dictionaries | Smoke, patches left on the ground, and traps thrown by scavengers, each with `x` and `y` |
| `later` | function | For network calls, see [Wait for a reply](#wait-for-a-reply) |

One entry in `foes`:

| Key | What it is |
|---|---|
| `id` | The number to put in `who` |
| `foe` | Its name |
| `x`, `y` | The cell it stands on |
| `cards` | The cards it can play, one entry each: `card` the name, `cells` where it can stop |
| `target` | Who The Long Night means this enemy to attack this turn (a unit id on your side) |

Each entry in `cells` has `x`, `y`, `steps` how far the walk is, `hits` whether it can hit the player from there (always `false` for `move`, `dash` and `devour`, which do not attack; work it out from the player's position), `cover` whether that cell has cover against the player, and `seen` whether the player can see it. When `cells` is empty you can pick the card but not the cell, as with ultimates, charges and pounces.

Besides cards you will meet three more names:

- `move`: walks and does not attack. Offered whenever the card can be changed.
- `dash`: the turn a rat runs off after biting. You can only choose where it runs.
- `devour`: the turn a meat rat eats one of its own. You can only choose which rat it eats. Its cells carry a `target`, the id of the rat to eat.

### What to hand back

One dictionary per order, in an array or a `List`. Return `null` to let everyone act on their own.

| Key | What to write | If left out |
|---|---|---|
| `who` | Who, an `id` from `foes` | The order is dropped |
| `card` | Which card, a name from `cards` | The one it drew |
| `cells` | Where to stop, best first, each with `x` and `y`; you can pass entries from `cells` straight back | It picks |
| `hold` | `true`: only go to your cells | Hitting the player comes first |
| `target` | Who to attack: the id of a standing unit on your side (interface version 9) | The Long Night picks |

- **Hitting comes first**: it goes to the first of your cells it can reach and hit the player from. If there is none but its own choice can hit, it uses its own. If nothing can, it goes to the first of your cells it can reach. When the player moves away it picks again in the same order. For flanking or falling back, write `hold`.
- **`move` does not change**: the cell shown is the cell he goes to, even if the player walks away.
- **One enemy per cell**: lower ids claim first and later ones take the next cell in the list, so you can hand the same cells to everybody.
- **When it is too far away**, a gunman may walk closer or use the gunstock instead. Your cells do not count then.
- **Only one ultimate can wind up in a room at a time**: if you give it to several enemies, the lowest id does it and the others act on their own.
- When a rat plays the swarm charge, every rat in the room charges, and orders for them do not count that turn.
- Re-planning after suppression uses what was already decided this turn; you are not asked again. Extra actions of elites are not yours to command: they draw their own card.

An example of `target`: while an ally is standing, every enemy goes for it.

```csharp
private static object GoForDog(Row ctx)
{
    // If an ally is standing, send everyone after it; otherwise they act on their own
    Row dog = Array.Find((Row[])ctx["units"], u => (bool)u["ours"] && !(bool)u["hero"] && !(bool)u["down"]);
    if (dog == null) return null;
    var orders = new List<Row>();
    foreach (Row foe in (Row[])ctx["foes"]) orders.Add(new Row { { "who", foe["id"] }, { "target", dog["id"] } });
    return orders;
}
```

### Wait for a reply

Call `later` once inside your function with the longest wait in seconds, 1 to 10. Return `null`, and later pass the orders to the function it gave you:

```csharp
private static object AskServer(Row ctx)
{
    var later = (Func<int, Action<object>>)ctx["later"];
    Action<object> answer = later(8);                  // wait up to 8 seconds
    MyServer.Ask(ctx, orders => answer(orders));       // call it from any thread when the reply arrives
    return null;                                       // no orders yet
}
```

`MyServer` is your own network code. `ctx` is a copy, so you can keep it and read it on another thread.

- **A reply is read as two things only**: an order is a `Dictionary<string, object>`, and a number is an `int` or `long`. Objects from a JSON library and `double` values are dropped, so convert them first.
- Network access needs the `network` permission in your own `manifest.xml`.
- While waiting, enemies show "……" over their heads. The player sees the seconds left and can click "Skip wait".
- If no reply comes in time, they act on their own this turn. A late reply is ignored.
- The question goes out while the enemy turn is still playing, so a quick reply is not noticeable.
- Several mods wait at the same time.

### When a commander goes wrong

When an order is not followed, the log line starts with `[指挥]` and says who and why; that order is dropped and the enemy acts on its own. A refused registration, a function that threw, and a late reply start with `[登记]`. If your function throws, it is not called again in that room.

- You are asked once per turn. Hovering and previews never call your function.
- To list the cells, The Long Night first works through the enemies' turn on a copy. Modifier functions you registered are called then as well.

**Cards you only meet when commanding**

| Card | What it does |
|---|---|
| `rat_screech` | Screeches: other rats move further next turn |
| `rat_burrow` | Burrows and comes up next to you to bite |
| `rat_swarm` | Ultimate: winds up a turn, then every rat in the room charges |
| `meat_call` | Calls rats out of the holes |
| `scav_truce` | Offers a truce: does not attack, waits for food or water |
| `scav_call` | Calls for help |
| `captain_reckon` | Gate Captain only: no counters this turn, fires once per thing you did |
| `cartel_rally` | Hits and rallies: his people move one cell further next turn |
| `cartel_shutter` | Goes to close a shutter |
| `cartel_gun_drug` | Ultimate: numbs his own pain, shoots next turn if he sees you |
| `cartel_powder` | Throws drug powder |
| `cartel_inject` | Walks to one of his people and injects him, numbing his pain |
| `cartel_weld` | Goes to weld a shutter closed |
| `cartel_binge` | Ultimate: winds up a turn, everyone on his side takes drugs |
| `cartel_lever` | Ledger boss pulls the lever: every shutter flips next turn |
| `cartel_open` | Ledger boss has a shutter opened |
| `cartel_push` | Ledger boss urges his people on: they move further |
| `gun_cross` | Shoots, preferring a cell that catches you in a crossfire |
| `gun_band` | Suppressive fire along a line |
| `merc_guard_two` | Guards two lines; you get shot when you step into either |
| `merc_relocate` | Sniper changes position, does not shoot |
| `merc_grab_hard` | On hit, holds you hard; breaking free costs 2 AP |
| `merc_smoke` | Throws smoke and advances behind it |
| `use_item` | Uses the consumable he carries |
| `flee` | Flees towards the door |
| `move` | Repositions without attacking; not in the pile, only a commander can pick it |

## What you cannot do yet

- Change the numbers of The Long Night's own enemies, or place yours in its own sites.
- New intent cards for guns, enemies that summon others or open doors, or choosing which lever or shutter the ledger boss uses.
- Use your own icon for a new card.

If you need one of these, see [Versions and Requests](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md).

# Allies

An ally is another person or thing on the player's side. The player can control it, or it acts by itself the way your code says. Available from interface version 6.

**When to use it**: for companions, pets, machines, or devices put down on the floor.

**What you end up with**: in any room, the hero has a new "Release robot dog" button. Press it, pick an empty adjacent tile, and a robot dog appears there. After you end the turn it runs at the enemy and bites, and only then do the enemies act.

## The parts

| Part | How to make it | What it is |
|---|---|---|
| Ally | `register_ally` | How much health and AP a kind of ally has, how far it walks, and who controls it. |
| Button | `register_action` | An extra command at the bottom left for the hero or an ally. It is how allies are placed and how they attack. |
| Acting by itself | The ally's `brain` field | Your function, which decides where it walks next or which button it presses. |
| Actions | `ctx` of button and moment functions | `place` puts an ally down, `take_back` takes it back, `strike` hits, `shift` moves a person, `strike_line` strafes, `strike_blast` bombs, `drop_item` air drops, `use_item` uses up a carried item, `lay` puts things on tiles. |

Register inside `ModHook.OnModItemDirectoryInit`. Nothing is accepted while the player is in a room.

## Your first ally: a robot dog

This is the ally in the sample mod, in full in [GuideAlly.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideAlly.cs).

### Step 1: write the dog

```csharp
static Row Dog()
{
    return new Row
    {
        { "name", "yourmod:dog" },                    // text is always "mod ID:localization key"
        { "desc", "yourmod:dog_desc" },
        { "picture", "yourmod:zombie" },              // borrows a sample picture, use your own
        { "hp", 30 },
        { "ap", 3 },                                  // 3 AP each turn
        { "move", 3 },                                // 3 tiles per move
        { "control", "self" },                        // acts by itself
        { "brain", new Func<Row, object>(Hunt) },
        { "plan", new Func<Row, object>(ctx => "yourmod:dog_plan") },
        { "down", "gone" },                           // gone once it goes down
    };
}
```

All text the player sees on allies and buttons is written as "mod ID:localization key". Pictures go in your mod's `Textures/Items/` and are written as "mod ID:picture name". The sample borrows the zombie's picture.

### Step 2: write how it acts

```csharp
// Only go after people who turned hostile: bite when it can, otherwise move next to the nearest one
static object Hunt(Row ctx)
{
    // biting a neutral bystander costs standing
    Row[] foes = Array.FindAll((Row[])ctx["units"], u => (bool)u["hostile"] && !(bool)u["down"]);
    Row bite = Array.Find((Row[])ctx["acts"], a => (string)a["act"] == "bite" && Array.Exists(foes, f => (int)f["id"] == (int)a["target"]));
    if (bite != null) return bite;                                   // hand an entry back as it is
    Row best = null;
    int least = Far((Row)ctx["who"], foes);                          // only move if it gets closer
    foreach (Row move in (Row[])ctx["moves"])
    {
        int far = Far((Row)move["move"], foes);
        if (far < least) { best = move; least = far; }
    }
    return best;                                                     // null ends its turn
}

// Tiles to the nearest enemy, a diagonal step counts as one
static int Far(Row from, Row[] foes)
{
    int least = int.MaxValue;
    foreach (Row foe in foes) least = Math.Min(least, Math.Max(Math.Abs((int)foe["x"] - (int)from["x"]), Math.Abs((int)foe["y"] - (int)from["y"])));
    return least;
}
```

This example picks tiles by straight-line distance only, so it stops at a wall that stands in the way. To walk around, find a path yourself with `ctx["map"]`.

### Step 3: write the bite button

```csharp
static Row BiteButton()
{
    return new Row
    {
        { "name", "yourmod:bite" },
        { "who", "dog" },                             // only the dog has this button
        { "pick", "unit" },                           // pick a person
        { "range", 1 },                               // adjacent only
        { "ap", 2 },                                  // one move still leaves enough for a bite
    };
}

static void Bite(Row ctx)
{
    var strike = (Func<Row, Row>)ctx["strike"];
    strike(new Row { { "target", ctx["target"] }, { "melee", true }, { "damage", 12 }, { "hit", 85 } });
}
```

### Step 4: let the hero put it down

```csharp
static Row ReleaseButton()
{
    return new Row
    {
        { "name", "yourmod:release_dog" },
        { "desc", "yourmod:release_dog_desc" },
        { "who", "hero" },                            // the hero's button
        { "pick", "near" },                           // pick an empty adjacent tile
        { "ap", 1 },
        // one dog per room
        { "can", new Func<Row, object>(ctx => ((Row)ctx["room"]).ContainsKey("dog_out") ? "yourmod:dog_out" : null) },
    };
}

static void ReleaseDog(Row ctx)
{
    var place = (Func<Row, Row>)ctx["place"];
    Row placed = place(new Row { { "kind", "dog" }, { "cell", ctx["cell"] } });
    if (!(bool)placed["ok"]) { ((Func<Row, Row>)ctx["refuse"])(new Row()); return; }    // refund if it could not be placed
    ((Func<Row, Row>)ctx["set_state"])(new Row { { "name", "dog_out" } });
}
```

"One dog per room" is remembered with a state on the room, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#reference-register-state).

### Step 5: register

```csharp
public static void Register(Func<string, object> lookup)
{
    var ally = lookup("register_ally") as Action<string, string, Row>;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    var state = lookup("register_state") as Action<string, string, Row>;
    // The Long Night is missing, or its interface version is below 6
    if (ally == null || action == null || state == null) return;
    ally("yourmod", "dog", Dog());
    action("yourmod", "bite", BiteButton(), Bite);
    state("yourmod", "dog_out", new Row { { "on", "room" }, { "ends", "room" } });
    action("yourmod", "release_dog", ReleaseButton(), ReleaseDog);
}
```

`lookup` is `name => ModHelper.Lookup<Delegate>("nightrun", name)`. Put the text in your localization tables, `zh.csv` too:

```text
dog,"Robot dog"
dog_desc,"Runs at the nearest enemy and bites"
dog_plan,"Pounce"
bite,"Bite"
release_dog,"Release robot dog"
release_dog_desc,"Put a robot dog down next to you"
dog_out,"Already released in this room"
```

## How to register an ally

```csharp
register_ally(string yourModId, string name, Dictionary<string, object> fields)
```

A field marked "may be a function" also takes a `Func<Row, object>`. The function receives `who` (the ally itself), `hero`, `round` and `room`. It is also called for previews and mouse hovering, so it may only read, never change anything.

| Field | What to write | If omitted |
|---|---|---|
| `name` | Name, a localization key. | Required. Without it the whole entry is refused. |
| `picture` | Picture on the battlefield. May be a function, to switch pictures by its states. | Required. Without it the whole entry is refused. |
| `desc` | Description, a localization key. May be a function. | No description. |
| `body` | An animated figure, see [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md). With it, `picture` is not drawn. May be a function. Interface version 16 and up. | `picture` is drawn. |
| `body_width` | Body width in hundredths of a cell, 10 to 300, without tail or held items. Used for the aiming circle, cover and stray bullets. Interface version 16 and up. | Same as a person, 56. |
| `body_height` | Body height in hundredths of a cell, 10 to 300. Anyone taller than 125 crouches to 125 beside a box; a box is 80 high. Interface version 16 and up. | Same as a person, 170. |
| `icon` | Small picture for the bottom bar, also drawn on the battlefield when `picture` is unusable. | `picture` scaled down. |
| `hp` | Health, 1 to 1000000. May be a function, asked once when it is placed. | 10. |
| `armor` | Armor worn, one or a list: `light`, `standard`, `special`, `heavy`, `old`, `lining`, or your own `{ prot, eff, dur, max, temp }`: protection, efficiency in percent, durability, full durability, temporary health. Write at least one of `dur` and `max`, above 0, or the field is dropped. May be a function. | No armor. |
| `armor_plain` | `true`: armor only blocks damage. No weight class, no temporary health from medium armor, no change to hit chance or dodge. | Armor works as usual. |
| `dodge` | Constant dodge in points, -100 to 100. May be a function. | 0. |
| `ap` | AP given each turn. May be a function. | Same as the hero. |
| `ap_keep` | `true`: unspent AP carries over to the next turn. May be a function. | It is cleared. |
| `ap_max` | Most AP it can hold. May be a function. | 99. |
| `ap_start` | AP on the turn it is placed. May be a function. | Same as `ap`. |
| `stun_keeps` | `true`: a stunned ally keeps its remaining AP and only skips that turn's income. | It is cleared. |
| `move` | Tiles per move, 0 means it cannot walk. May be a function. | 0. |
| `head` | The small line above its head: a localization key, or `[key, numbers...]`. May be a function. | No line. |
| `tip` | Extra tooltip lines, same as `head`, or a list of those. May be a function. | No extra lines. |
| `down_head` | The small line over it while it is down, same as `head`. May be a function. Interface version 12. | No line. |
| `sounds` | Its own sounds: a table with `place` (put down), `back` (taken back), `hurt` (loses health), `down` (goes down) and `move` (one walk); each value is the name of a sound in your mod. Interface version 12. | The usual ones; nothing for place, back and move. |
| `eats` | The only states that affect it: `pain`, `bleed`, `stun`, `hobble`, `trip`, `hold`, `suppress`, `flash`, `ash`, `powder`, or `"mod_id:state"`. | With neither this nor `eats_not`, none do. |
| `eats_not` | Every state affects it except these. Cannot be combined with `eats`. | As `eats` says. |
| `on_hit` | Trial. It works out its own HP loss when hit; see [Working out its own damage](#working-out-its-own-damage). | Normal damage. |
| `control` | Who controls it: `none` (nobody), `player`, or `self` (acts by itself, also needs `brain`). May be a function. | `none`. |
| `brain` | What to do next when it acts by itself, see [Let it act by itself](#let-it-act-by-itself). | A `self` ally just stands. |
| `plan` | Text above its head at the start of the turn saying what it is about to do. | Nothing. |
| `down` | After it goes down: `stay` (stays there without blocking) or `gone` (vanishes). With `stay`, the picture for lying down is the picture name plus `_body`; without that file a flat block is drawn. | `stay`. |
| `robbable` | `true`: it can be robbed or disarmed. | It cannot. |
| `unseen` | What an enemy does on seeing it while nobody has noticed you: `you` (as if it saw you), `look` (walks over to check) or `ignore`. | `you`. |
| `leave` | When the player leaves the room: `gone` (it is gone), `follow` (it comes along, but stays behind if it is down) or `stay` (it stays and is still there when the player returns). In corridors `stay` follows too. | `gone`. |

- States you registered yourself can always be put on it. They do not need to be listed in `eats`.
- An ally going down does not lose the fight; only the player going down does.
- Enemies attack allies.
- Modifiers leave allies out by default. To include them, set `side` to `ally`, `ours` or `all`, see [modifier options](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#modifier-options).
- Moments are not called for allies by default. To have them called, set `who`, see [moment options](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#moment-options).

## Let the player control it

Set `control` to `player`. No `brain` is needed:

```csharp
private static void MakeControllable(Row dog)
{
    dog["control"] = "player";                            // the player controls it, no brain needed
}
```

- A squad bar appears at the bottom left. Click its slot there, or left-click it on the map, to control it.
- It can only walk and press the buttons you registered for it.
- If it still has AP when you end the turn, you get the same warning as for the hero.
- A `self` ally cannot be selected, is not in the squad bar, and does not count as someone with unspent AP.

`control` may be a function. This one switches on whether the hero has one of your states:

```csharp
private static void SwitchByState(Row dog)
{
    // player-controlled while the hero has the remote state
    dog["control"] = new Func<Row, object>(ctx => ((Row)((Row)ctx["hero"])["states"]).ContainsKey("remote") ? "player" : "self");
}
```

While it acts by itself, `control` is asked again before every step. If it answers something else midway, `brain` is not called again this turn.

## Let it act by itself

An ally whose `control` is `self` and that has a `brain` acts after the player ends the turn and before the enemies do. Several allies go one at a time, in the order they were placed. `brain` returns one step, The Long Night carries it out and calls it again with the new situation, until it returns `null` or there is nothing it can do. One ally is asked at most 20 times a turn. An ally placed after the turn was ended does not act that turn. Mouse previews and trial runs never call `brain`.

**A loop in your function that spins without calling any action freezes the game, and The Long Night cannot stop it.**

### What the function receives

| Key | Type | What it is |
|---|---|---|
| `who` | dictionary | The ally itself, with the same keys as in `units` below. |
| `hero` | dictionary | The hero, with the same keys as in `units` below. |
| `units` | array of dictionaries | Everyone in the room, the same as `units` for commanders, see [what your function receives](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#what-your-function-receives). |
| `room` | dictionary | Your states on this room: state name to fields. |
| `ap`, `stamina` | integer | The AP and stamina it has left. |
| `moves` | array of dictionaries | The tiles it can reach this time, one each: `move` (`x`, `y`), `steps` walked, `ap` cost. Tiles farther away are not listed. Nor are the room's entrance and exit tiles (it can walk through them but not stop there). Neither are tiles it could only reach by stepping on something that hurts it, unless there is no other way to a hostile unit (or to the hero, when nobody is hostile). |
| `acts` | array of dictionaries | The buttons it can press now, one each: `act`, `ap`, `stamina`, plus one of `target`, `cell` or `dir`. |
| `map`, `smoke`, `pools`, `foe_traps` | as for commanders | Terrain, smoke, areas left on the ground, traps. |
| `round`, `site`, `boss`, `difficulty` | as for commanders | Round number, site, whether it is a boss room, difficulty. |
| `step` | integer | How many times it has been asked this turn. Not the same as `steps` in `moves`. |
| `later` | function | For network use, see below. |
| `next_to` | function | Only asks about adjacency: pass `target` (a person dictionary or id) and `cell` (where it stands if left out), returns `ok`, by the same rule as [next_to](#next_to) below. Use it to pick where to walk. |

`brain` has no `controlled` key.

### What to return

| What you return | Meaning |
|---|---|
| One entry of `moves` or `acts`, as it is | Do that. |
| `{ move = {x, y} }` | Walk to that tile. |
| `{ act = button name, target / cell / dir }` | Press that button. `target` is a number or that person's dictionary, `cell` has `x` and `y`, `dir` is `up`, `down`, `left` or `right`; a button with `pick = "dir8"` also takes `up_left`, `up_right`, `down_left` and `down_right`. |
| `null` | Done for this turn. |

A step has either `move` or `act`, not both. A step that cannot be done is not done, this ally's turn ends, and the next one goes.

### What it plans to do

`plan` is optional. It is called once at the start of the player's turn and receives the same as `brain`, without `step` and `later`. Return a localization key or `[key, numbers...]` to show above its head, or `null` for nothing.

### Waiting for a network reply

Used as in [wait for a reply](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#wait-for-a-reply) for commanders:

```csharp
private static object AskServer(Row ctx)
{
    var later = (Func<int, Action<object>>)ctx["later"];
    Action<object> answer = later(5);                 // wait at most 5 seconds
    MyServer.Ask(ctx, step => answer(step));          // call it from any thread when the reply arrives
    return null;                                      // no step yet
}
```

Three things differ from commanders:

- All steps of all allies together can wait at most 10 seconds a turn.
- With no reply, this ally does nothing more this turn. The Long Night does not act for it.
- When the player presses "skip waiting" once, the allies after it do not wait either.

## Working out its own damage

From interface version 10. **Trial**: names may still change. Set `on_hit` to a `Func<Row, Row>` and the ally decides how much HP each hit costs it.

When it is called: after armor and temporary HP, right before HP is taken; also when it is healed. Damage forecasts call it too, and an answer for the same situation is remembered instead of asked again, so only compute in there. One shot from one gun is one call, with all pellets together. It is called for allies only, never for the hero. After one error the function is switched off and damage works as usual.

It receives:

| Key | Type | Meaning |
|---|---|---|
| `who` | dictionary | The ally itself, same keys as `units` when commanding enemies; `hp` is its HP before this hit. |
| `hero` | dictionary | The hero. |
| `round` | int | Round number. |
| `room` | dictionary | States you registered that are on the room. |
| `hits` | `int[]` | The damage (or healing) it would take, one number per bullet; a shotgun gives one per pellet. |
| `heal` | `bool` | Whether this is healing. |
| `area` | `bool` | Whether it is area damage. |
| `pellets` | `bool` | Whether these are pellets. |
| `from` | `string` | Where it comes from: `gun`, `melee`, `blast`, `hole`, `mod`, `wound`. |
| `by` | dictionary | The attacker. The key is absent when there is none. |

Return a dictionary, or `null` for normal damage:

| Key | Value | Omitted |
|---|---|---|
| `lose` | Total HP lost, an integer. When healing, write `gain` instead: HP added. | Required; without it this hit works as usual. |
| `states` | What its states become: state name to variables, `null` removes one. Only states you registered for people. | Unchanged. |
| `gone` | `true`: it leaves at once and does not count as downed. `"room"`: it leaves, and the item it was released with cannot be used again in this room, even after leaving and coming back; for an ally not released by an item this is the same as `true`. Ignored when healing. | It stays. |
| `say` | A line added to the combat log, written like `head`. | None. |
| `sound` | A sound name. | No sound. |

Example: the robot dog loses at most 8 per bullet and pulls out when it would be left below 10 HP. To use it, add `{ "on_hit", new Func<Row, Row>(TakeHit) }` to its fields.

```csharp
        // The guide's on_hit starts here
        // At most 8 damage per bullet; below 10 HP afterwards it pulls out
        static Row TakeHit(Row ctx)
        {
            if ((bool)ctx["heal"]) return null;                  // healing works as usual
            int lose = 0;
            foreach (int hit in (int[])ctx["hits"]) lose += Math.Min(hit, 8);
            var back = new Row { { "lose", lose } };
            int left = (int)((Row)ctx["who"])["hp"] - lose;
            if (left > 0 && left < 10) back["gone"] = true;      // leaves, not counted as downed
            return back;
        }
        // The guide's on_hit ends here
```

## Change its looks and sounds

Interface version 12. The description changes with its health, putting it down and going down use your own sounds, and a small line shows over it while it is down:

```csharp
private static void LookAndSound(Row dog)
{
    // sound files live in Sounds/, written by name
    dog["sounds"] = new Row { { "place", "hum" }, { "down", "hum" } };
    dog["desc"] = new Func<Row, object>(at => (int)((Row)at["who"])["hp"] < 10 ? "yourmod:dog_hurt" : "yourmod:dog_desc");
    dog["down_head"] = "yourmod:dog_broken";              // small line over it while it is down
}
```

`hum` is a sound in the sample mod's `Sounds` folder. Put `dog_hurt` and `dog_broken` into your localization tables.

## After it goes down

Interface version 12. An ally with `down` set to `stay` remains where it fell. It can be brought back, and it can act one last time as it goes down.

### Bring it back

With `fallen` set to `true`, `heal` makes a fallen ally stand up once it gains health, with no AP. Enemies and the hero cannot be brought back this way. If someone stands on its tile, `ok` is false and `why` is `cell`. The button needs `fallen` too, or the fallen one cannot be picked.

```csharp
private static void RegisterRevive(Action<string, string, Row, Action<Row>> action)
{
    var row = new Row { { "name", "yourmod:fix_dog" }, { "who", "hero" }, { "pick", "unit" }, { "side", "ally" }, { "range", 1 }, { "fallen", true } };
    action("yourmod", "fix_dog", row, ctx =>
    {
        Row got = ((Func<Row, Row>)ctx["heal"])(new Row { { "target", ctx["target"] }, { "amount", 15 }, { "fallen", true } });
        if ((int)got["done"] == 0) ((Func<Row, Row>)ctx["refuse"])(new Row());     // nothing healed, refund
    });
}
```

### Act as it goes down

In a `downed` moment where `who` is the fallen ally, `strike`, `strike_line` and `strike_blast` still work for it.

```csharp
private static void RegisterLastShot(Action<string, string, string, Row, Action<Row>> moment)
{
    // the dog explodes as it goes down
    moment("yourmod", "dog_bang", "downed", new Row { { "who", "dog" } }, ctx =>
        ((Func<Row, Row>)ctx["strike_blast"])(new Row { { "x", ((Row)ctx["who"])["x"] }, { "y", ((Row)ctx["who"])["y"] }, { "damage", 30 }, { "radius", 1 } }));
}
```

The dog now deals 30 damage around itself as it goes down. For how moments are written, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#reference-register-moment).

## Mend armor

Interface version 12. `mend_armor` restores durability of the armor an ally wears, in button functions and moment functions.

| Argument | What to write | If omitted |
|---|---|---|
| `target` | Which ally. | Whoever pressed the button; `who` in moment functions. |
| `amount` | Points to restore, 0 to 9999. | 0. |
| `piece` | Which piece, counted from 0. | The most worn one. |
| `cap` | Highest durability to restore each piece to: a whole number, or a list (`int[]`) in the order of the pieces. | Full. |

Returns `done` (points restored) and `piece` (which one, -1 if none).

```csharp
private static void RegisterMend(Action<string, string, Row, Action<Row>> action)
{
    var row = new Row { { "name", "yourmod:mend_dog" }, { "who", "hero" }, { "pick", "unit" }, { "side", "ally" }, { "range", 1 } };
    action("yourmod", "mend_dog", row, ctx =>
    {
        Row got = ((Func<Row, Row>)ctx["mend_armor"])(new Row { { "target", ctx["target"] }, { "amount", 20 } });
        if ((int)got["done"] == 0) ((Func<Row, Row>)ctx["refuse"])(new Row());     // armor is full, or there is none
    });
}
```

## Buttons

A button appears in the command bar of whoever is being controlled, in the order of registration.

```csharp
register_action(string yourModId, string name, Dictionary<string, object> fields, Action<Dictionary<string, object>> function)
```

A wrong `name`, `who`, `state`, `items` or `pick` refuses the whole button. A wrong value in any other field only drops that field.

| Field | What to write | If omitted |
|---|---|---|
| `name` | Name, a localization key. | Required. |
| `desc` | Description: a localization key, or `[key, numbers...]`. May be a function, to fill in the current damage or range. The tooltip already starts with the name, cost and reach, and puts the reason on its own line when the button cannot be pressed, so leave those out. | No description. |
| `icon` | Picture on the button. | The name is shown. |
| `who` | Who has it: `hero`, `ally` (every ally), an ally's registered name, or a list. An ally of another mod is `"mod_id:name"`. | `hero`. |
| `state` | Only while this state is on the person or the room, written like `state` for modifiers. Gun states are not accepted; to check a gun, read `guns` on the `hero` in `can`. | No state needed. |
| `items` | Only while holding or slotting one of these item IDs. Slots know what The Long Night accepts and what `register_slot_item` adds; anything giving `dazzle` also counts as a flashlight, `pry` as a crowbar. The backpack does not count. | No item needed. |
| `pick` | What to pick after pressing: `none`, `unit` (a person), `near` (an empty adjacent tile), `cell` (a tile), `dir` (up, down, left or right), `dir8` (those plus the four diagonals), `thing` ([something on a tile, a tile or a person](#buttons-on-things)). | `none`. |
| `on` | With `pick` = `thing`: which kinds it applies to, one or a list, see below. | Required with `thing`. |
| `at` | With `cell` in `on`: which tiles, a list of `{x, y}` or a function returning one. Interface version 9. | Required with `cell`. |
| `others` | `true`: also shows on things other mods laid. | Only on your own. |
| `group` | Group name, a localization key. Buttons of one mod with the same group [share one button](#grouping-and-placing-buttons). | A button of its own. |
| `group_icon` | Picture of the group button; write it on the first button of the group. | A built-in lightning picture. |
| `place` | Trial. `left`, `middle` or `right`: bottom left, bottom middle or bottom right, see [Grouping and placing buttons](#grouping-and-placing-buttons). Interface version 12. | `middle`. |
| `side` | (Also with `unit` in `on`.) Who can be picked: `foe`, `ally`, `ours` (hero and allies) or `any`. | `foe`. |
| `range` | Farthest pick in tiles. May be a function. | Unlimited; with `pick` = `thing`, adjacent only (diagonals included). |
| `sight` | `false`: people and tiles out of sight can be picked too. | Must be visible. |
| `fallen` | `true`: the fallen can be picked too. | They cannot. |
| `camera` | The view once someone is picked: `shoulder`, over the hero's shoulder with the aiming circle; `high`, a higher view with you and everyone the function's `strike` would hit in frame; `side`, the two of you from the side. Only with `pick` = `unit`; `shoulder` and `high` also need a gun in hand. Interface version 17. | No change. |
| `keeps_target` | `true`: the enemy already selected stays selected afterwards, as when reloading. Only with `pick` = `none`. Interface version 17. | The selection is dropped. |
| `ap` | AP cost. May be a function. | 1. |
| `stamina` | Stamina cost. May be a function. Only the hero has stamina: leave this out of an ally's button, or it can never be pressed. | 0. |
| `noise` | How loud, as `noise` of `sound`. May be a function. | Silent. |
| `can` | Whether it can be pressed now, a function: `null` or `true` for yes, `false` for no, a localization key or `[key, numbers...]` for no with that reason. | Can be pressed. |
| `cells` | Tiles to mark red while aiming, a function returning a list of `{x, y}`. Add `soft = true` to a tile to paint it light blue instead, for areas in reach. | None marked. |

For fields that may be a function, and for `can` and `cells`, the function receives `actor` (whoever presses), `hero`, `controlled`, `target`, `cell`, `dir`, `round`, `room`, `ap`, `stamina` and `look`, and from interface version 10 also `trip_get` and `cash`. Before anything is picked there is no `target`, `cell` or `dir`. It is asked once per situation and may only read.

### Grouping and placing buttons

Many buttons crowd the bar. `group` folds several into one: clicking it opens a small menu with each name and its AP cost, and picking one is the same as pressing that button. Entries that cannot be used are greyed out, with the reason shown on hover.

```csharp
row["group"] = "yourmod:support";       // also the name shown when pointing at the group
row["group_icon"] = "yourmod:radio";    // on the first button of the group
row["place"] = "left";                  // bottom left
```

- The group button shows only the picture, no name.
- A group with no available button is not drawn; with one left it is still a group.
- `place` (trial, interface version 12) picks which block at the bottom of the map holds the button, for hero and ally buttons alike: `left` sits to the right of the backpack and Leave column, two per column, top to bottom then left to right; `middle` (the default) is the centre, after the gear skills for the hero and after Move for an ally; `right` sits to the left of the Undo and intent column, two per column, top to bottom then right to left. The older `leave` means `left`.
- Buttons keep registration order, with no limit on either side. When the screen runs out of width, the left and right blocks stack higher.
- A group counts as one button and is placed by the `place` of its first button.

### Buttons on things

A button with `pick` = `thing` is not on the bar. It shows in the small menu next to a matching thing when the player clicks it. `on` lists the kinds:

| In `on` | What |
|---|---|
| `box` | This mod's containers. The first menu entry is Search. |
| `mine`, `cover` | The built-in [things on tiles](#things-on-tiles). |
| Your ground kind names | Another mod's as `"modid:name"`. |
| `cell` | The tiles written in `at`; walls and cover work too. Interface version 9. |
| `unit` | A person, filtered by `side` (enemies by default); add `fallen` for those on the ground. Never the one pressing. Interface version 9. |

In the function and in fields such as `can` and `ap`, `ctx["thing"]` is what was clicked: `kind`, `x`, `y`, plus `no`, `rounds`, `mine` for things on the ground, or `id` for a person (then `ctx["target"]` is that person). Allies that act by themselves are not offered these buttons.

- An item that cannot be used is greyed out with the reason. Pointing at such a tile or person adds the button's name and description under the info box.
- Whatever a click already did there comes first in the menu: "Search" for a crate, "Attack" for an enemy (and "Give" if they accept things), "Control" for an ally you can switch to, "Bandage" for someone bleeding. Clicking an already selected enemy still confirms the attack.
- Closed doors, switches, shelves and alarms keep their own behaviour, even if `at` names them.
- No menu while aiming, picking a tile or target, or while an animation plays.
- Tiles and people with no button behave as before.

A terminal in a wall, and a shot for a downed squadmate:

```csharp
var hack = new Row { { "name", "yourmod:terminal" }, { "pick", "thing" }, { "on", "cell" },
    { "at", new[] { new Row { { "x", 8 }, { "y", 10 } }, new Row { { "x", 9 }, { "y", 10 } } } } };
action("yourmod", "terminal", hack, ctx =>
    ((Func<Row, Row>)ctx["sound"])(new Row { { "x", ((Row)ctx["cell"])["x"] }, { "y", ((Row)ctx["cell"])["y"] }, { "noise", 2 } }));          // ctx["cell"] is the clicked tile

var patch = new Row { { "name", "yourmod:patch" }, { "pick", "thing" }, { "on", "unit" }, { "side", "ally" }, { "fallen", true } };
action("yourmod", "patch", patch, ctx =>
    ((Func<Row, Row>)ctx["heal"])(new Row { { "target", ctx["target"] }, { "amount", 20 }, { "fallen", true } }));   // ctx["target"] is the clicked person
```

```csharp
// A "clear" button on your own gas
var row = new Row { { "name", "yourmod:clear" }, { "pick", "thing" }, { "on", "gas" }, { "ap", 1 } };
action("yourmod", "clear", row, ctx =>
    ((Func<Row, Row>)ctx["lift"])(new Row { { "thing", ctx["thing"] } }));
```

### What a button function can use

`ctx` has `actor`, `hero`, `controlled`, `round`, `room`, `ap`, `stamina`, and `target`, `cell` or `dir` for what was picked. When a person was picked, `cell` is the tile they stand on. Buttons on things get `cell` and `thing`. `hero` is the hero and `controlled` is the one the player is controlling now; both are a [dictionary of a person](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dictionary-of-a-person). All [actions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#actions) of moment functions work except `revive` and `stop`, plus one more:

| Action | Input | Returns | What it does |
|---|---|---|---|
| `refuse` | `why`, a localization key or `[key, numbers...]` | `ok` | For when it turns out it cannot be done: the cost is refunded. Not accepted once another action has done something. |

- For previews The Long Night runs your function in a copy of the room, and `preview` is true then. Skip things like giving items or saving.
- `tell` looks up the button's name plus `.log` and `.float` in your localization table.

## Place, take back, strike, move

These four work in button functions and moment functions. All are `Func<Row, Row>`.

### place

| Argument | What to write |
|---|---|
| `kind` | The ally's registered name, or `"mod_id:name"` for one of another mod. |
| `cell`, or `x` and `y` | The tile. |
| `states` | States it arrives with: state name to fields. Only states you registered. |
| `hp`, `ap` | Health and AP on arrival, from the registration if omitted. |

Returns `ok` and `id`. If it cannot be placed, `ok` is false and `why` is `kind` (not registered), `cell` (the tile cannot take it) or `state` (a wrong state).

### take_back

Takes an ally back. This is not going down, and `downed` is not called. A fallen ally can be taken back too. Argument: `target`. Returns `ok`, `who` (how it was before) and `ap` (AP left).

```csharp
private static void RegisterRecall(Action<string, string, Row, Action<Row>> action)
{
    var row = new Row { { "name", "yourmod:recall_dog" }, { "who", "hero" }, { "pick", "unit" }, { "side", "ally" }, { "fallen", true } };
    action("yourmod", "recall_dog", row, ctx =>
    {
        Row taken = ((Func<Row, Row>)ctx["take_back"])(new Row { { "target", ctx["target"] } });
        if (!(bool)taken["ok"]) ((Func<Row, Row>)ctx["refuse"])(new Row());
    });
}
```

### strike

Hits an enemy once. Hit chance, armor, cover and enemies turning hostile work as with an ordinary shot or strike. `melee` set to `true` is a melee hit, otherwise it is a shot.

| Argument | What to write | If omitted |
|---|---|---|
| `target` | Whom to hit. | `who` in moment functions. |
| `by` | Who does it, the hero or an ally only. | Whoever pressed the button; `who` in moment functions. |
| `damage` | Damage per hit, 0 to 9999. | 0 in melee; a shot uses an ordinary SMG. |
| `hit` | Hit chance in percent at the best distance; 1000 always hits. | The Long Night's melee hit chance; a shot uses the SMG. |
| `bleed` | Percent chance to make the target bleed. | 0. |
| `blade` | Melee: `true` for a blade. | Blunt. |
| `reach` | Melee: reach in tiles, 1 or 2. | 1. |
| `shots` | Shooting: number of shots, 1 to 60. | 1. |
| `ammo` | Shooting: `standard`, `piercing` or `non_lethal`. | `standard`. |
| `caliber` | Shooting: which caliber armor treats it as. | 10. |
| `gun_class` | Shooting: gun class, as in `register_gun`, but no shotguns or grenade launchers. | `smg`. |
| `range` | Shooting: best distance in tiles. | As the SMG. |
| `recoil` | Shooting: recoil in percent. | 100. |
| `suppress`, `through` | Shooting: `true` to suppress, or to shoot through boxes. | Neither. |
| `noise` | Shooting: loudness, as `noise` of `gun_stats`. | As that gun class. |
| `say` | A line that floats over the attacker before the attack: a localization key, or `[key, numbers...]`. Interface version 12. | Nothing. |

```csharp
private static void Shout(Row ctx)
{
    var strike = (Func<Row, Row>)ctx["strike"];
    strike(new Row { { "target", ctx["target"] }, { "damage", 8 }, { "say", "yourmod:dog_say" } });    // a line floats up before the shot
}
```

Returns `ok`, `hit` (whether it landed), `lost` (health taken) and `down`. If nothing was done, `ok` is false and `why` is `over` (the fight is over), `by`, `target`, `gun` (wrong gun arguments), `sight` (not visible, or fully hidden behind a box or wall), `reach` or `guard` (the attacker was first put down by an enemy on overwatch). In previews nothing is really hit and the likelier outcome is returned.

```csharp
private static void Shoot(Row ctx)
{
    var strike = (Func<Row, Row>)ctx["strike"];
    Row result = strike(new Row { { "target", ctx["target"] }, { "damage", 8 }, { "hit", 60 }, { "shots", 3 } });
    if (!(bool)result["ok"]) ((Func<Row, Row>)ctx["refuse"])(new Row());     // nothing was fired, refund
}
```

### shift

Moves a person, on either side.

| Argument | What to write | If omitted |
|---|---|---|
| `how` | `push`, `pull`, `walk` (walks there) or `blink` (teleports). | Required. |
| `target` | Whom to move. | Whoever pressed the button; `who` in moment functions. |
| `by` | Who does it, the hero or an ally only. | Same. |
| `cells` | Tiles to move for `push` and `pull`, most tiles to walk for `walk`. | 1 for `push` and `pull`, unlimited for `walk`. |
| `dir` | `push` only: which way. | Along the line from `by` to `target`. |
| `heavy` | `true`: moves people in heavy armor too. | Heavy armor does not move. |
| `cell` | `walk` and `blink`: where to. | Required. |

Returns `ok`, `cells` (tiles moved), `stop` (what blocked it: `heavy`, `person`, `door`, `alarm`, `cover`, `wall`, `cut`, empty when nothing did), `bumped` (number of who was bumped into, -1 for nobody) and `cell` (where the person is now). If nothing was done, `ok` is false and `why` is `how`, `over`, `by`, `target`, `walking` (someone halfway through a move cannot be moved), `line` (`pull` needs a straight or exactly diagonal line), `dir`, `cell`, `held` (an enemy is holding them), `blocked` (someone on your side did not move at all, see `stop`, which is empty when pulling someone already adjacent) or `guard`.

- `walk` only lets a button function make the one who pressed the button walk. It goes around things and can be waylaid or trapped like ordinary walking, but costs no movement AP.
- Moving an enemy counts as your side acting against them, and one who has not noticed you turns hostile. `push`, `pull` and `blink` do not set off traps or waylays on the way.

```csharp
private static void Push(Row ctx)
{
    var shift = (Func<Row, Row>)ctx["shift"];
    shift(new Row { { "target", ctx["target"] }, { "how", "push" }, { "cells", 2 } });
}
```

### next_to

Asks whether someone is adjacent, by the same rule as melee and a button whose `range` is 1: diagonals count, except when both tiles beside the corner are walls. It only asks and does nothing.

| Argument | What to write | If left out |
|---|---|---|
| `target` | Adjacent to whom. | Whoever pressed the button; `who` in a moment function. |
| `cell` | The tile to ask from. | Where `by` stands now. |
| `by` | Whose adjacency to ask about: the player or an ally only (for an enemy, write `cell`); ignored when `cell` is written. | Whoever pressed the button; `who` in a moment function. |

Returns `ok`. A button that walks up to someone and acts can use it to pick the tile to stand on.

## Call for support: strafing, bombing, air drop

These three actions need interface version 7. All work in button functions and moment functions, and all are `Func<Row, Row>`. To have them happen only when the player presses a button, call them from a button function only.

### strike_line

Fires a straight line. Everyone standing on it is hit once: it always hits, and armor applies. By default it starts next to `by`, and walls, closed doors and boxes stop it.

| Argument | What to write | If omitted |
|---|---|---|
| `by` | Who gets the credit; without `start` it is also fired from them. The hero or an ally only. | Whoever pressed the button; `who` in moment functions. |
| `dir` | `up`, `down`, `left`, `right`, `up_left`, `up_right`, `down_left`, `down_right`. | On a button with `pick` `dir` or `dir8`, the direction picked; required elsewhere. |
| `range` | Longest distance in tiles, 1 to 60. With `start`, the start tile counts as the first. | 8. |
| `start` | The tile to fire from, `{ x, y }`. That tile is included and may be a wall. | Starts next to `by`. |
| `over` | `true`: comes from above, so walls, closed doors and boxes do not stop it; it goes to `range` or the edge of the map. | Stopped as usual. |
| `damage` | Damage to each person. | 0. |
| `through` | `true`: shoots through boxes. | Stops at boxes. |
| `more` | Percent extra damage to each for every additional person on the line. | 0. |
| `wear` | Extra armor durability burned off. | 0. |
| `spare` | `hero` spares the hero, `ours` spares the hero and allies. | Both sides are hit. |
| `sound` | Plays a sound from your mod. | Silent. |
| `look` | `laser` draws it as a laser. | A thin line. |
| `say` | A line that floats over `by` before it fires, like `say` of `strike`. Interface version 12. | Nothing. |

Returns `ok`, `hit` (people on the line) and `cells` (tiles covered). If nothing was done, `why` is `over`, `by`, `dir`, `cell` (`start` is not a tile of the room) or `guard`.

With `start`, `by` is only bookkeeping (who did it, who is spared): the line does not depend on where they stand, they do not turn, and they are hit if they stand on it, so write `spare` to leave them out. To strafe from a tile in the left wall across the room without borrowing anyone's position, write `start` and `over`, with `dir` `right` and `range` 60.

### strike_blast

Explodes on a tile and counts like a thrown explosive: full damage in the middle, a third less for each ring outward, nothing behind walls, cover gives evasion, armor applies, and shutters are damaged too. There is no scatter and no range or sight check; limit it with the button's `range` and `sight`. To drop several bombs at random, pick the tiles with `roll` and call it once per bomb.

| Argument | What to write | If omitted |
|---|---|---|
| `cell`, or `x` and `y` | The tile. | Required. |
| `by` | Who it counts as, the hero or an ally only. | Whoever pressed the button; `who` in moment functions. |
| `damage` | Damage in the middle, 0 to 9999. | 0. |
| `radius` | Rings outward, 0 to 2. | 1. |
| `spare` | `hero` spares the hero, `ours` spares the hero and allies. | Both sides are hit, including the one who called it. |
| `noise` | How loud, 0 to 4. | 4, heard across the whole room. |
| `sound` | Plays a sound from your mod when it explodes. | An explosion. |

Returns `ok`, `hit` (people caught) and `cells` (tiles covered). If nothing was done, `why` is `over`, `by`, `cell` (a wall, a gap, a closed door or outside the map) or `guard`.

### drop_item

Drops items onto the room's ground. They count as loot of this trip and are not stolen. You lose them if you go down. When you get out, only what you carry comes home; what is left on the ground stays behind (machines the backpack cannot hold, such as hydroponics racks or furnaces, are sent home anyway).

| Argument | What to write | If omitted |
|---|---|---|
| `item` | Item ID, from the base game, The Long Night or your own mod. | Required. |
| `count` | How many, 1 to 10. | 1. |
| `cell`, or `x` and `y` | Which tile it is shown falling on. The items go to the ground panel regardless. | The tile of whoever pressed the button. |
| `sound` | Plays a sound from your mod when it lands. | A dull thud. |

Returns `ok`, which only means it was recorded. If not, `why` is `over`, `item` (missing or not text) or `cell` (given but outside the map).

- The items are created when the animation reaches that moment; previews create nothing.
- What does not fit on the ground is kept and added to Spoils when you leave the room.
- At most 30 items are dropped each time you enter a room; the rest are not dropped.
- A wrong item ID writes a line in the log and gives nothing. AP is not refunded.

### carried and use_item

`carried` lists what the hero carries and takes no arguments. It covers the backpack, pockets, both hands and the utility slots, including things in boxes inside the backpack. Locked boxes, the ground, worn armor, attachments fitted to guns and ally items placed in the room are left out. Functions in button rows such as `can` and `ap` can call it too. Interface version 9 and up.

It returns `ok` and `items`, one dictionary per item or stack:

| Key | What it is |
|---|---|
| `no` | The item's number. It stays the same when the item is moved, changes hands or is loaded from a save, so it tells two identical cards apart. |
| `id` | Item ID. |
| `count` | How many are in the stack. |
| `uses` | Uses left: for the game's items with a use count, salve and rubbing alcohol, and rounds for ammo. -1 for items without uses. |
| `where` | `left` or `right` hand, `utility`, `backpack` or `pocket` (also first aid vest slots and pockets added by other mods). Also `pocket` for a [registered grid](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#count-a-grid-on-armor-as-carried). |
| `grid` | The registered grid it is in: `"mod id:name"`, such as `"yourmod:pouch"`, or an empty string. A registered grid on a backpack is named too. Interface version 19 and up. |

`use_item` uses up an item, or some of its uses. It first checks that the item is still there and that there is enough of it.

| Argument | What to write | If omitted |
|---|---|---|
| `item` | The number, or an entry from `carried`. | Required. |
| `count` | How many to use up. | 1. |
| `uses` | How many uses or rounds to take. Write either this or `count`. | Goes by `count`. |

Returns `ok`, `count` and `uses` (what is left of the stack). If nothing was taken, `why` is `item` (no longer carried), `few` (not enough, or a bad number), `uses` (the item has no uses), `holds` (something is inside and would be lost with it) or `over`.

- If it takes nothing, call `refuse` to refund the action points. Use the item up first, then do the rest.
- You can call it in previews as usual; nothing real is taken.
- To take several of the same item, use [take_item](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).
- Counts the mod keeps itself, such as bandages and ammo, go down with it. Using up a held item leaves that hand empty; using up a gun also uses up the rounds in its magazine.
- Nothing is written to the battle log. Use `tell` if the player should see a line.
- The game's hacked keycard counts charges per department. Those are not in `uses`; the card can only be used up whole.

```csharp
static void RegisterHub(Action<string, string, Row, Action<Row>> action)
{
    var row = new Row { { "name", "yourmod:start_hub" }, { "ap", 1 },
        { "can", new Func<Row, object>(ctx => Module(ctx) == null ? "yourmod:need_module" : null) } };
    action("yourmod", "start_hub", row, ctx =>
    {
        Row module = Module(ctx);
        // nothing used up: refund and stop here
        if (module == null || !(bool)((Func<Row, Row>)ctx["use_item"])(new Row { { "item", module["no"] } })["ok"]) { ((Func<Row, Row>)ctx["refuse"])(new Row()); return; }
        ((Func<Row, Row>)ctx["heal"])(new Row { { "amount", 5 } });
    });
}

// the first module carried, or null
static Row Module(Row ctx)
{
    foreach (Row thing in (Row[])((Func<Row, Row>)ctx["carried"])(new Row())["items"])
        if ((string)thing["id"] == "yourmod.module") return thing;
    return null;
}
```

### Ask which tiles are covered

Functions of fields such as `cells` and `can` have two more read-only actions: `line` takes `dir` (`all` means all eight directions), `range`, `through`, `from`, `start` and `over`, and `blast` takes `cell` and `radius`. Both return `ok` and `cells`, exactly matching what would really be hit. Button functions and moment functions can use them too; in a moment with no person in it, `line` needs `from` or `start`.

### Example: call support once per trip

Pick a tile: shell it, strafe toward it, then drop two boxes of ammo. It works once per trip, remembered by a state whose `ends` is `trip`.

```csharp
static Row SupportButton()
{
    return new Row
    {
        { "name", "yourmod:support" },
        { "desc", "yourmod:support_desc" },
        { "who", "hero" },
        { "pick", "cell" },                           // pick a tile
        { "sight", false },                           // tiles out of sight are fine
        { "ap", 1 },
        // unavailable once used this trip
        { "can", new Func<Row, object>(ctx => ((Row)((Row)ctx["hero"])["states"]).ContainsKey("support_used") ? "yourmod:support_used" : null) },
        { "cells", new Func<Row, object>(SupportCells) },
    };
}

// painted while aiming: the blast area plus the strafing line
static object SupportCells(Row ctx)
{
    var blast = (Func<Row, Row>)ctx["blast"];
    var cells = new List<Row>((Row[])blast(new Row { { "cell", ctx["cell"] }, { "radius", 1 } })["cells"]);
    string dir = Toward((Row)ctx["hero"], (Row)ctx["cell"]);
    if (dir != null) cells.AddRange((Row[])((Func<Row, Row>)ctx["line"])(new Row { { "dir", dir }, { "range", 8 } })["cells"]);
    return cells.ToArray();
}

static void Support(Row ctx)
{
    // shell first: refund if this tile cannot be shelled
    var boom = (Func<Row, Row>)ctx["strike_blast"];
    Row hit = boom(new Row { { "cell", ctx["cell"] }, { "damage", 60 }, { "radius", 1 }, { "spare", "hero" } });
    if (!(bool)hit["ok"]) { ((Func<Row, Row>)ctx["refuse"])(new Row()); return; }

    // then strafe toward it
    string dir = Toward((Row)ctx["hero"], (Row)ctx["cell"]);
    if (dir != null) ((Func<Row, Row>)ctx["strike_line"])(new Row { { "dir", dir }, { "range", 8 }, { "damage", 20 }, { "spare", "hero" } });

    // drop two boxes of ammo onto the room's ground
    ((Func<Row, Row>)ctx["drop_item"])(new Row { { "item", "nightrun.ammo_45" }, { "count", 2 }, { "cell", ctx["cell"] } });

    ((Func<Row, Row>)ctx["set_state"])(new Row { { "name", "support_used" } });
}

// which of the eight directions; null on the hero's own tile
static string Toward(Row from, Row to)
{
    int dx = (int)to["x"] - (int)from["x"], dy = (int)to["y"] - (int)from["y"];
    string across = dx != 0 && Math.Abs(dx) * 2 >= Math.Abs(dy) ? (dx > 0 ? "right" : "left") : null;
    string along = dy != 0 && Math.Abs(dy) * 2 >= Math.Abs(dx) ? (dy > 0 ? "down" : "up") : null;
    return along == null ? across : across == null ? along : along + "_" + across;
}

public static void Register(Func<string, object> lookup)
{
    var version = lookup("api_version") as Func<int>;
    // these three need interface version 7
    if (version == null || version() < 7) return;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    var state = lookup("register_state") as Action<string, string, Row>;
    // once per trip: a state on the hero that lasts until the trip ends
    state("yourmod", "support_used", new Row { { "on", "unit" }, { "ends", "trip" } });
    action("yourmod", "support", SupportButton(), Support);
}
```

## Things on tiles

Register a kind of thing that stays on tiles (gas, traps, cover) with `register_ground`, then put it down with `lay` from a button or moment function. The Long Night has two you can use as they are: `mine` (enemies who step on it set off a small blast, and it is gone) and `cover` (deployable cover that blocks the way and bullets). Check that `lookup("register_ground")` exists first; older versions do not have it (available from interface version 8).

`register_ground(mod ID, name, columns)`:

**Fields of a thing on tiles**

| Field | What to write |
|---|---|
| `name` | (required) Localization key, the name players see |
| `desc` | Trial, item, cover and tall only. Localization key of an extra line in the box shown when the mouse is over it |
| `form` | patch, an area on the floor (default); item, an object on the floor; cover, waist high, blocks the way and bullets but not sight; tall (trial), taller than a person, blocks sight too |
| `picture` | Picture name. Your mod's pictures are searched first, then The Long Night's; item:item ID uses the picture of that item. A patch can have one too (trial): it is laid on the floor at its own size, 48 pixels to a tile; for patches that join up, add 47 pictures named with _ and the sum of the neighbours: up 1, up right 2, right 4, down right 8, down 16, down left 32, left 64, up left 128, where a diagonal only counts when both tiles beside it are there. Trial: it can also be a list of names (new[] { "scrap_a", "scrap_b" }); one is picked by the tile position, the same one every time, and with four or more no two neighbouring tiles look alike. A list is never joined up. A small square if left out; a patch is only coloured |
| `color` | Colour of a patch, written like #7FBF3F, pale green if left out. Not painted when a patch has only a picture |
| `bleed` | Trial. true: whoever is hurt bleeds |
| `side` | Who triggers it by walking in or standing there: any (default), foe, ours, none |
| `once` | true: gone after it triggers once; it stays if left out |
| `damage` | HP lost per trigger, none if left out |
| `pain` | Pain added per trigger, none if left out |
| `radius` | 0 to 2. Blasts this many rings, worked out like strike_blast; only whoever stepped on it if left out |
| `spare` | Who the blast leaves out: hero, ours; everyone is hit if left out |
| `leave` | When you leave the room: gone, it disappears (default); stay, it is still there when you return |
| `avoid` | Trial, patch only. true: enemies it would hurt walk around it and step in only when there is no other way; they ignore it and walk through if left out |
| `stands` | Trial, patch only. true: the picture is something standing up (a chair, a lamp post, a sign) and is drawn with a shadow; if left out it lies flat on the floor (a rug, a pallet) and has none. cover and tall always have one |
| `width` | Trial, cover and tall only. How many tiles wide it is, 1 (default) or 2, see "Cover two tiles wide" below |
| `sturdy` | Trial, cover only. true: the enemy card that blasts cover away cannot remove it, same as crates, use it for things that can be searched; one blast removes it if left out |
| `topple` | Trial, tall only. It can be pushed or shot over, a dictionary, see "Things that topple" below; it cannot topple if left out |
| `enter` | Function: called when someone triggers it |
| `gone` | Function: called when it is gone; why in ctx is time, used, broken, lifted or toppled |

The `ctx` of `enter` and `gone` has `cell`, `thing` (`no`, `kind`, `x`, `y`) and, for whoever stepped on it, `who`. It can use the same actions as a moment function.

Actions in button and moment functions:

| Action | Pass | Returns | What it does |
|---|---|---|---|
| `lay` | `kind`, `cell` or `cells`, optionally `rounds`, `damage`, `pain`, `radius`, `spare`, `look`, `leave` | `ok`, `things`, `why` | Puts it down. `rounds` is how many round ends until it goes, 1 to 99; without it, it stays. The later columns change this one only. |
| `can_lay` | Same as `lay` | `ok`, `cells`, `why` | Only asks whether it fits; changes nothing. |
| `lift` | `thing` (a number, or a dictionary with `no`) or `cell` | `ok`, `rounds`, `why` | Takes it away. Only things your mod laid. |
| `ground` | Nothing | `ok`, `things` | What is on the floor now: `kind`, `no`, `x`, `y`, `width`, `rounds`, `mine`. |

- When it does not fit, `why` is `cell` (walls, doors, entrances and the like), `blocked` (cover would cut off a path or sit on a patrol route), `limit` (the room is full), `kind` (not registered) or `over` (the fight is over).
- A tile holds at most one patch and one object. A new patch replaces the old one; a patch replaced or covered this way does not call `gone`.
- A room holds at most 12 pieces of cover (`tall` counts too), 20 other objects and 60 tiles of patches.
- Enemy commander functions also receive `ground`, in the same form as the `ground` action.
- To have it there from the start, skip `lay` and write it in the `legend` of your site (trial), see [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md). It is still there when the player comes back. A patch that would hurt the hero is not laid on the tile the hero starts on.
- Enemies that have not noticed the player (on patrol, wandering, or checking a noise) also walk around `avoid`. When there is no way around, enemies take the path with the fewest harmful tiles. Straight-line charges do not go around, and anyone pushed or dragged into a patch still sets it off.

### Cover two tiles wide

Trial, needs interface version 10. With `width` set to 2 it takes two tiles side by side. It can only lie sideways:

- It is one object. Pointing at either half highlights all of it, buttons work on and next to either half, and when it goes both tiles clear. A blast that covers both halves, or a `strike_line` that crosses both, counts once.
- Hiding behind a half and bullets hitting a half work like cover one tile wide.
- `cell` in `lay` is the left tile, and both tiles must be free. `x` and `y` in `things` and `ground` are the left tile too; `cells` from `can_lay` lists both.
- In the `legend` of a site, write its character twice in a row for one piece, four times for two.
- `picture` is stretched to two tiles, so draw it 96 pixels wide. Without a picture it looks like two pieces of cover side by side.
- A room holds at most 12 pieces of cover, and a wide one counts as one. Things that topple can only be one tile wide.

### Things that topple

Trial: names may still change. Needs interface version 10. The `topple` field is a dictionary.

**What goes in `topple`**

| Field | What to write |
|---|---|
| `cells` | Tiles it lands on, 1 to 3, default 2 |
| `pain` | Pain added to anyone under it, 0 to 100, default 0 |
| `stun` | Rounds anyone under it is stunned, 0 to 3, default 0 |
| `ap` | AP to push it, 0 to 9, default 1 |
| `hit` | Whether bullets and explosions knock it over, default true |
| `into` | What the tiles it lands on become: cover (default), or a name you registered. One piece per tile |
| `into_wide` | What it becomes when it falls sideways onto two free tiles: the name of something you registered with width 2. When it falls up or down, or one of the tiles is taken, into is used; always into if left out |

- Stand above, below, left or right of it, click it and choose "Topple". With `hit`, anyone holding a gun can also choose "Shoot".
- It falls away from whoever pushes or hits it. With a wall right behind, it cannot fall and stays up even when shot. A wall or anything standing stops it, so it lands on fewer tiles.
- It lands on friend and foe alike. A tile with someone on it stays clear; only empty tiles change.
- The whole room hears it, and pushing it counts as attacking.

### Example: release gas

```csharp
static Row GasButton()
{
    return new Row
    {
        { "name", "yourmod:gas" },
        { "desc", "yourmod:gas_desc" },
        { "who", "hero" },
        { "pick", "cell" },
        { "ap", 1 },
        // paint the tiles the gas can go on
        { "cells", new Func<Row, object>(ctx => ((Func<Row, Row>)ctx["can_lay"])(new Row { { "kind", "gas" }, { "cells", Around((Row)ctx["cell"]) } })["cells"]) },
    };
}

// the tile and its four neighbours
static Row[] Around(Row c)
{
    int x = (int)c["x"], y = (int)c["y"];
    return new[] { Tile(x, y), Tile(x - 1, y), Tile(x + 1, y), Tile(x, y - 1), Tile(x, y + 1) };
}

static Row Tile(int x, int y) { return new Row { { "x", x }, { "y", y } }; }

static void Gas(Row ctx)
{
    Row put = ((Func<Row, Row>)ctx["lay"])(new Row { { "kind", "gas" }, { "cells", Around((Row)ctx["cell"]) }, { "rounds", 3 } });
    // refund if nothing fits
    if (!(bool)put["ok"]) ((Func<Row, Row>)ctx["refuse"])(new Row());
}

public static void Register(Func<string, object> lookup)
{
    // older versions do not have this function
    var ground = lookup("register_ground") as Action<string, string, Row>;
    if (ground == null) return;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    // hurts anyone who walks in, and again if they end the round there
    ground("yourmod", "gas", new Row { { "name", "yourmod:gas_name" }, { "form", "patch" }, { "color", "#7FBF3F" }, { "side", "any" }, { "damage", 10 } });
    action("yourmod", "gas", GasButton(), Gas);
}
```

### Example: a stack that topples

```csharp
// a stack taller than a person
static Row StackButton() { return new Row { { "name", "yourmod:stack" }, { "desc", "yourmod:stack_desc" }, { "who", "hero" }, { "pick", "cell" }, { "ap", 1 } }; }

static void Stack(Row ctx)
{
    Row put = ((Func<Row, Row>)ctx["lay"])(new Row { { "kind", "stack" }, { "cell", ctx["cell"] } });
    if (!(bool)put["ok"]) ((Func<Row, Row>)ctx["refuse"])(new Row());
}

public static void RegisterStack(Func<string, object> lookup)
{
    // topple needs interface version 10
    var version = lookup("api_version") as Func<int>;
    if (version == null || version() < 10) return;
    var ground = lookup("register_ground") as Action<string, string, Row>;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    // a push or a shot topples it the other way: two tiles, 40 pain, stunned for one round
    ground("yourmod", "stack", new Row { { "name", "yourmod:stack_name" }, { "form", "tall" }, { "topple", new Row { { "cells", 2 }, { "pain", 40 }, { "stun", 1 } } } });
    action("yourmod", "stack", StackButton(), Stack);
}
```

## Give rats new traits

From interface version 10. Rats have three kinds of traits: rolled, filler and grown from food. The built-in ones are registered the same way, and yours are rolled, inherited and shown together with them.

```csharp
register_trait(string yourModId, string name, Dictionary<string, object> fields)
```

- **Rolled**: write `chance`. Rats that are found, trapped or born can roll it, and each parent that has it passes it on half of the time. For every 2 of these on the parents, the litter is one smaller.
- **Filler**: write `filler` as well as `chance`. A separate group with its own roll, which does not make litters smaller.
- **Grown from food**: write `food`. Two such meals in a row give the rat this trait. It is not inherited, and a rat has only one at a time.

The name is stored on the rat, so do not change it after release. While your mod is off, the name stays on the rat but does nothing and is not shown. It works again when the mod is back.

| Field | What to write | If left out |
|---|---|---|
| `name` | The name, a localization key. | Required. |
| `tip` | One line in the tooltip: a localization key, or `[key, numbers...]`. May be a function; it receives `item`, the rat. | Required. |
| `chance` | How common it is, 1 to 1000000, compared only with its own group. The built-in rolled traits add up to 100; the eight built-in fillers are 1 each. | Write exactly one of this and `food`. |
| `filler` | `true`: it belongs to the filler group. | The rolled group. |
| `food` | `protein`, `sweet`, `greasy`, or a `Func<object, bool>` that receives the food item and returns whether it counts. | Not grown from food. |
| `food_order` | When one food fits several traits, the lowest number wins. The built-in greasy one is 1, sweet 2 and protein 3. | 0, ahead of those. |
| `not_with` | Traits it cannot be combined with, one or a list. Another mod's as `"modid:name"`, a built-in one as `"nightrun:name"`. One side is enough. | None. |
| `life_pct` | Lifespan change in percent, -90 to 1000. | 0. |
| `grow_pct` | Extra growth per night in percent. May be a function; it receives `age` in days and `grams`. | 0. |
| `litter` | Expected litter size, plus or minus, -10 to 20. Only the mother counts. | 0. |
| `hunger_pct` | Hunger rate change in percent, -90 to 1000. | 0. |
| `immunity_pct` | Immunity change in percent, -90 to 1000. | 0. |
| `fertility_pct` | Fertility change in percent, -90 to 1000. | 0. |
| `max_health_pct` | Max health change in percent, -90 to 1000. Its HP in battle changes with it. | 0. |
| `likes` | What it eats first from the same grid, written like `food`. | Not picky. |
| `clean` | `true`: leaves no droppings. | It does. |
| `restless` | `true`: moves to another spot every night when left loose. | Only sometimes. |
| `calls` | `true`: squeaks more when picked up or when the pack is released. | As usual. |
| `night` | A function called each night after the rat has grown. It receives `item` (the rat), `age`, `grams` and `traits`, the names of all its traits. | Nothing. |
| `weight_pct` | How much more or less this rat counts in bites and pins, in percent. May be a function; it receives `age`. | 0. |
| `take_order` | While nobody is hurt, -1 is hit first and 1 is hit last. | 0. |
| `pack` | A function called when the numbers of the pack are worked out, see below. Read only. | No change. |
| `on_death` | A function called when rats with this trait die, see below. | Nothing. |

`pack` receives `count` (living rats in the pack with this trait), `alive` (all living rats), `pct` (their share in percent) and `fresh` (whether this is the turn the pack was first released in this room). Return a table with only the keys you need, or `null` for no change:

| Key | What it is |
|---|---|
| `damage` | Extra damage per bite, negative for less |
| `bleed` | Extra chance in percent that a bite causes bleeding |
| `turns` | Extra turns a pinned enemy needs to break free |
| `cells` | Extra tiles per move |

`on_death` is called after the attack that killed them is over, once even if several died. It receives `actor` (the pack), `dead` (how many died), `way` (`gun`, `melee`, `blast`, `hole`, `mod` or `wound`), `near` (whether the killer stands next to the pack) and `by` (the killer; missing if there is none). All [actions of moment functions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#actions) work. It is also called for the blow that makes the whole pack hide or wipes it out: the pack has already left the board by then, `strike` still works, and adjacency is judged from the cell it stood on.

In battle each trait is also a state on the pack, named after the trait, and its `count` is how many living rats have it. A button with `"nightrun:ratpack"` in `who` and the trait's name in `state` is there only while the pack has the trait. `trait_fields` lists all the fields.

Example: `tough` lives shorter but takes more, bites harder when at least half the pack has it, and bites its killer one last time; `choco` grows from chocolate cat bars; and while a rat with `tough` is alive, the pack has one more button.

```csharp
// 3 more damage per bite when at least half the pack has it
static Row Tough(Row ctx) { return (int)ctx["pct"] >= 50 ? new Row { { "damage", 3 } } : null; }

// One last bite: the killer loses 5 health if they stand next to the pack
static void LastBite(Row ctx)
{
    if (!(bool)ctx["near"]) return;
    ((Func<Row, Row>)ctx["lose_hp"])(new Row { { "target", ((Row)ctx["by"])["id"] }, { "amount", 5 } });
}

static void Screech(Row ctx) { ((Func<Row, Row>)ctx["break_attack"])(new Row { { "target", ctx["target"] } }); }

public static void Register(Func<string, object> lookup)
{
    var trait = lookup("register_trait") as Action<string, string, Row>;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    if (trait == null || action == null) return;

    // Born with it, passed on to its young
    trait("yourmod", "tough", new Row
    {
        { "name", "yourmod:tough" }, { "tip", "yourmod:tough_tip" }, { "chance", 10 },
        { "life_pct", -20 }, { "max_health_pct", 20 },
        { "pack", new Func<Row, Row>(Tough) }, { "on_death", new Action<Row>(LastBite) },
    });

    // Grown from two chocolate cat bars in a row
    trait("yourmod", "choco", new Row
    {
        { "name", "yourmod:choco" }, { "tip", "yourmod:choco_tip" },
        { "food", new Func<object, bool>(item => ((GameItem)item).identifier == "cat_bar") },
        { "grow_pct", 50 }, { "hunger_pct", 20 },
    });

    // A button the pack has only while a rat with tough is alive
    var row = new Row { { "name", "yourmod:screech" }, { "desc", "yourmod:screech_desc" }, { "who", "nightrun:ratpack" }, { "state", "tough" }, { "pick", "unit" }, { "range", 1 }, { "ap", 1 } };
    action("yourmod", "screech", row, Screech);
}
```

Mods that create rats themselves read traits with `traits_of` and write them with `set_traits`. `set_traits` replaces the whole set and takes full names:

```csharp
public static void MakeTough(GameItem rat)
{
    var read = ModHelper.Lookup<Func<GameItem, string[]>>("nightrun", "traits_of");
    var write = ModHelper.Lookup<Action<GameItem, string[]>>("nightrun", "set_traits");
    if (read == null || write == null) return;
    write(rat, new[] { "yourmod:tough", "nightrun:clean" });
    Debug.Log("[yourmod] " + string.Join(", ", read(rat)));
}
```

## Troubleshooting

Open The Long Night's log and search for your mod ID. See [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md). The log is in Chinese.

| In the log | Why | What to do |
|---|---|---|
| `[登记]` with `整条不收` | A required field is missing or wrong. | Fix the field it names. |
| `还在试用，这一版没开放` | That field or action has not been released yet. | Leave it out until this guide covers it. |
| `[登记]` with `这一栏不算` | That field's value is wrong; the rest is fine. | See the two tables above. |
| `[登记]` with `没写 control` | There is a `brain` but `control` is not `self`, so it only stands. | Add `control`. |
| `[登记]` with `brain` and `出错` | The function threw. This kind of ally stops acting in this room and recovers in the next. | Fix the function. |
| `[登记]` with `plan` and `出错` | The function threw. No plan is shown for this kind of ally in this room. | Fix the function. |
| `[友方]` with `做不了` | The returned step cannot be done now, and this ally's turn ended. | Pick from `moves` and `acts`. |
| `[友方]` with `没等到回复` | The network reply took too long. | Shorten your request. |
| `[友方登记]` with `没有` and `这张图` | Wrong picture name, or the picture is not installed. | Check `Textures/Items/`. |

# Figures and Motions

This page explains how to make your enemies, allies and station people move limb by limb, and how to write motions of your own. Interface version 16 and up. **Trial**: field and action names may still change; check the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) before publishing your mod.

What you do: draw your figure as four base pictures and register it once. To change how it walks, swings or falls, or to play a motion from a button, register motions too. If an enemy only needs its own picture and does not have to move, `picture` is enough, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#pictures).

**What it looks like when done**: your zombie lifts its legs to walk, turns around, rocks when hit and falls to the floor when it dies, and The Long Night draws the weapon in its hand. It walks with the shamble you wrote. The hero's bar gets a "Wave" button, and pressing it makes the hero wave.

The code below is in the sample mod's [GuideFigure.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideFigure.cs). The four base pictures are `zombie_side.png`, `zombie_front_back.png`, `zombie_step_front.png` and `zombie_step_back.png` in `Textures/Items`.

## Step 1: draw four base pictures

| Field | Size | What to draw |
|---|---|---|
| `side` | 64×64 | Side view facing right, both arms straight out to the right, legs apart, empty hands |
| `front_back` | 128×64 | Front on the left half, back on the right half, arms straight out to both sides |
| `step_front` | 64×64 | Front view taking a step |
| `step_back` | 64×64 | Back view taking a step |

Put the pictures in your mod's `Textures/Items` and write them in code as "mod ID:picture name". Save them at original size or scaled up by a whole number (the height is a multiple of 64).

The Long Night cuts the pictures into pieces along cut lines and turns the pieces at the joints. These are the cut lines and joints of the built-in figure `nightrun:man`. Place your figure the same way, with head, body, arms and legs in the same spots, and you do not have to change any cuts.

![Cut lines and joints of nightrun:man](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/figure_cuts.png)

The head of the front view is cut from `step_front`, and legs and boots are cut from the two step pictures: `leg` is the leg, `bootg` the planted boot, `bootl` the lifted boot. Only one side is drawn and The Long Night flips it for the other. Whatever the hand holds in a step picture is not cut out.

## Step 2: register the figure

```csharp
static Row ZombieBody()
{
    return new Row
    {
        { "like", "nightrun:man" },                                 // cut lines, joints and motions follow the built-in man
        { "side", "yourmod:zombie_side" },                          // Textures/Items/zombie_side.png
        { "front_back", "yourmod:zombie_front_back" },              // twice as wide
        { "step_front", "yourmod:zombie_step_front" },              // one view each
        { "step_back", "yourmod:zombie_step_back" },                // one view each
        { "motions", new Row { { "walk_melee", "yourmod:lurch" } } },  // replaces the unarmed walk
    };
}
```

`like` names the registered figure to copy; every field you leave out follows it. The built-in ones are `nightrun:man`, `nightrun:rat` and `nightrun:dog`. Your figure's ID is "mod ID:name", here `yourmod:zombie`.

Then give it to an enemy by adding one field to the enemy's entry:

```csharp
{ "body", "yourmod:zombie" },         // an animated figure (interface 16); older versions draw the picture above
```

`register_ally` and `register_person` have `body` too, written the same way. With `body`, `picture` is not drawn and The Long Night draws the weapon in hand. Older versions of The Long Night do not know `body` and draw `picture`, so keep `picture`.

## Step 3: write your own walk

A motion is a list of key frames, 40 ms per frame, and the frames between are filled in evenly. A key frame is `[frame, pose]`, and only what the pose names moves. Coordinates are measured from the hips, x to the right, y down, one unit per pixel of the base picture.

```csharp
// a key frame: the frame number and the pose on it
static object[] Key(int frame, Row pose) { return new object[] { frame, pose }; }

// a foot or a hand: [x, y] or [x, y, third number]
static double[] P(params double[] v) { return v; }

static Row Lurch()
{
    return new Row
    {
        { "frames", 16 },                  // 40 ms per frame
        { "loop", true },                  // a walk repeats
        { "side", new[]
        {
            Key(0, new Row { { "lean", 4 }, { "head", P(1, 2) }, { "hand", P(14, 2) }, { "off", P(12, 4) }, { "feet", new Row { { "near", P(7, 0, 0) }, { "far", P(-6, 0, 0) } } } }),
            Key(8, new Row { { "lean", 6 }, { "head", P(2, 3) }, { "hand", P(14, 0) }, { "off", P(12, 2) }, { "feet", new Row { { "near", P(-4, 0, 0) }, { "far", P(4, -2, 10) } } } }),
            Key(15, new Row { { "lean", 4 }, { "head", P(1, 2) }, { "hand", P(14, 2) }, { "off", P(12, 4) }, { "feet", new Row { { "near", P(6, 0, 0) }, { "far", P(-5, 0, 0) } } } }),
        } },
        { "front", Shamble() },
        { "back", Shamble() },
    };
}

// front and back: a foot is [x, y, lifted]
static object[] Shamble()
{
    return new[]
    {
        Key(0, new Row { { "lean", -2 }, { "hand", P(-2, 6) }, { "off", P(2, 6) }, { "feet", new Row { { "left", P(-5, 0, 0) }, { "right", P(5, -2, 1) } } } }),
        Key(8, new Row { { "lean", 2 }, { "hand", P(-2, 7) }, { "off", P(2, 7) }, { "feet", new Row { { "left", P(-5, -2, 1) }, { "right", P(5, 0, 0) } } } }),
        Key(15, new Row { { "lean", -2 }, { "hand", P(-2, 6) }, { "off", P(2, 6) }, { "feet", new Row { { "left", P(-5, 0, 0) }, { "right", P(5, -2, 1) } } } }),
    };
}
```

`hand` is the hand holding the weapon and `off` the other one, both measured from the shoulder. The names under `feet` are the skeleton's limb names: `near` (the closer leg) and `far` in side view, `left` and `right` in front and back views.

## Step 4: make a motion and put it on a button

```csharp
static Row Wave()
{
    return new Row
    {
        { "frames", 30 },
        { "side", new[]
        {
            Key(0, new Row { { "hand", P(6, 8) }, { "off", P(3, 9) }, { "empty", true } }),   // nothing drawn in hand
            Key(6, new Row { { "hand", P(17, -6) } }),
            Key(12, new Row { { "hand", P(19, 2) } }),
            Key(18, new Row { { "hand", P(17, -6) } }),
            Key(24, new Row { { "hand", P(19, 2) } }),
            Key(29, new Row { { "hand", P(6, 8) } }),
        } },
        { "front", new[]
        {
            Key(0, new Row { { "hand", P(2, 10) }, { "off", P(-2, 10) }, { "empty", true } }),
            Key(6, new Row { { "hand", P(5, -11) } }),
            Key(12, new Row { { "hand", P(10, -8) } }),
            Key(18, new Row { { "hand", P(5, -11) } }),
            Key(24, new Row { { "hand", P(10, -8) } }),
            Key(29, new Row { { "hand", P(2, 10) } }),
        } },
    };
}
```

Register the button with `register_action` (see [Buttons](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#buttons)) and play the motion from its function with `play` and `motion`:

```csharp
static Row WaveButton()
{
    return new Row
    {
        { "name", "yourmod:wave" },
        { "desc", "yourmod:wave_desc" },
        { "who", "hero" },
        { "ap", 0 },
    };
}

static void DoWave(Row ctx)
{
    // without by it is whoever pressed; "by" with an id makes someone else do it, enemies too
    ((Func<Row, Row>)ctx["play"])(new Row { { "motion", "yourmod:wave" } });
}
```

## Step 5: register and check

```csharp
public static void Register(Func<string, object> lookup)
{
    var body = lookup("register_body") as Action<string, string, Row>;
    var motion = lookup("register_motion") as Action<string, string, Row>;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    // The Long Night is missing, or its interface version is below 16
    if (body == null || motion == null || action == null) return;
    motion("yourmod", "lurch", Lurch());
    motion("yourmod", "wave", Wave());
    body("yourmod", "zombie", ZombieBody());
    action("yourmod", "wave", WaveButton(), DoWave);
}
```

`lookup` is `name => ModHelper.Lookup<Delegate>("nightrun", name)`; call these from `ModHook.OnModItemDirectoryInit`. Your localization table needs the button's `wave` and `wave_desc` keys.

Open a room with the zombie in it: it is drawn limb by limb and shambles when it moves, and the bar has "Wave". If nothing changed, see [When something is wrong](#when-something-is-wrong).

## Common tasks

### Replace the walk, the swing or the fall

`motions` in `register_body` maps a slot to a motion name; write only what you replace. Hit and fall motions are replaced the same way. Slots you leave out follow the `like` figure.

| Slot | Long gun | Handgun | Melee, unarmed |
|---|---|---|---|
| Standing | `idle_long` | `idle_hand` | `idle_melee` |
| Walking | `walk_long` | `walk_hand` | `walk_melee` |
| Attacking | `fire_auto` for automatic fire, `fire_heavy` for single shots | `fire_hand` | `swing` to slash, `stab` to thrust; misses are `swing_miss`, `stab_miss` |
| Reloading | `reload_long` | `reload_hand` | none |

`throw` (throwing), `search` (searching) and `hit` (being hit) are shared by all three. Falling is `fall`, plus `fall_blast` (killed by a blast), `fall_slash` (killed by a blade) and `fall_flip` (flipped over); the ones you leave out use `fall`.

A slot with nothing registered uses a close one: `fire_heavy` and `fire_hand` use `fire_auto`, `stab` uses `swing`, `swing_miss` uses `swing`, `reload_hand` uses `reload_long`, and standing and walking with guns use the melee ones.

Light attacks with short blades and bare hands have a shorter, faster set of their own: `swing_light`, `stab_light`, `swing_miss_light`, `stab_miss_light`, `hit_light` for being hit by a light attack, and `punch_light`, `punch_miss_light` when unarmed. A light slot only counts when written alongside its heavy one (the heavy slots for `punch_light` and `punch_miss_light` are `swing` and `swing_miss`, and for `hit_light` it is `hit`): replace `swing` without `swing_light` and light attacks play your `swing` too; replace neither and you get those of the `like` figure. If that figure registered a light slot itself and you replace only the heavy one, light attacks still play its light one.

The high-power shock uses `shock` (the attacker: jab, hold while the current runs, pull back; the current starts on frame 8) and `shocked` (the one being shocked). When not registered, `shock` falls back to `stab` and `shocked` to `hit`. A shock that misses plays `stab_miss`.

### Switch figures by what is in hand

`body` may be a function that returns the figure's name. The Long Night passes it `gun` (holds a gun), `weapon` (its kind) and `plate` (wears a plate), plus `who` and `hero` for allies. It is asked when the person is placed and when what is in hand or worn changes.

### Arm angles in a motion

Instead of hand positions, the weapon arm can use `arm`: `[upper arm, elbow bend, weapon past the forearm]`. The angles themselves are filled in evenly, which suits slashes and thrusts. With `arm` you cannot write `hand` or `wang`. A side-only motion with `arm` is turned into front and back views. A side-only motion without `arm` is drawn from the side whichever way the person faces.

### Add to the standing pose instead of replacing it

With `add` set to `true`, the numbers in the motion are added to the standing pose. The rocking when hit is written this way. A motion with `add` cannot be used as a standing pose.

## How it works

- The Long Night puts your figures, motions and skeletons together when the room changes, filling in whatever you left out from the `like` figure.
- Motions are for the screen only. They change no rules and cost no action points; the battle waits until the motion is done. `play` is shown to the player and skipped in previews.
- `by` may name an enemy, who has to have `body`.
- A motion belongs to a skeleton: one written for `nightrun:man` cannot play on a rat.
- If a picture is missing or a piece cuts to nothing, the figure is drawn like the `like` one; if that cannot be drawn either, the old single picture is used. The person never disappears.

## Reference: register_body

`register_body(mod ID, name, table)`. `body_fields` returns the fields below.

**Fields of a body**

| Field | What to write |
|---|---|
| `like` | (required) Which registered body to copy; every field left out follows it. The built-in ones are nightrun:man, nightrun:rat and nightrun:dog. Naming itself starts a new body that follows nobody, and then skeleton must be written too |
| `side` | Side view: 64x64, both arms straight out to the right, legs apart, empty hands; same format as picture in register_enemy; original size or scaled up 3 times |
| `front_back` | Front and back: 128x64, front on the left, back on the right, arms straight out; same format as picture in register_enemy; original size or scaled up 3 times |
| `step_front` | Front view taking a step: 64x64; same format as picture in register_enemy; original size or scaled up 3 times |
| `step_back` | Back view taking a step: 64x64; same format as picture in register_enemy; original size or scaled up 3 times |
| `kneel_front` | Legs kneeling, front view: 64x64, only below the hips is used, outlined in #292234 (that color is skipped). If left out, the copied body's in this body's colors; same format as picture in register_enemy; original size or scaled up 3 times |
| `kneel_back` | Legs kneeling, back view, as above; same format as picture in register_enemy; original size or scaled up 3 times |
| `shoulder` | Close-up of the upper body seen over the shoulder, 128x128, no arms, same key colors as the other pictures; not copied from like. The small back view is enlarged if left out |
| `shoulder_arms` | Arms for the close-up, three picture names: long gun, handgun, one in each hand; same size as shoulder |
| `parts` | How each piece is cut: a table each for side, front and back, piece name to src, poly, a, b, at, fill, dark, soft, mirror; only what differs. Piece names are in limbs and fixed of the skeleton |
| `bones` | Limb name to [upper length, lower length] |
| `colors` | Colors for gaps: sleeve, pants, shin, skin (hands), vest, as #RRGGBB; also writing skirt draws the lower part of a long coat. Taken from the pictures if left out |
| `scale` | Size in percent, 60 to 200 |
| `carry` | Something held while not hostile, a picture name; drawn at its own size and replaced by the weapon once hostile |
| `carry_grip` | The point [x, y] of the carry picture held in one hand; if left out it is held in both arms (set motions idle_long and walk_long to nightrun:carry_idle and nightrun:carry_walk) |
| `skeleton` | Which skeleton to use; follows like if left out |
| `motions` | Motions to replace, slot to motion name: idle_long, idle_hand, idle_melee, walk_long, walk_hand, walk_melee, fire_auto, fire_heavy, fire_hand, swing, stab, swing_miss, stab_miss, throw, search, hit, fall, fall_blast, fall_slash, fall_flip, reload_long, reload_hand, swing_light, stab_light, swing_miss_light, stab_miss_light, hit_light, punch_light, punch_miss_light, shock, shocked |

**One piece in `parts`**

| Field | What to write |
|---|---|
| `src` | Which picture to cut from: side, front_back, step_front, step_back, kneel_front, kneel_back |
| `poly` | Outline to cut along, points on the picture: [x, y, x, y...], at least three |
| `a` | Joint nearer the body, on the picture, [x, y]; the only one for a piece that is just stuck on |
| `b` | The other joint |
| `at` | Where a goes on the body, [x, y] from the hips; from the skeleton if left out |
| `fill` | Color added after cutting, a list of [x0, y0, x1, y1, color]; the lower right corner is excluded, color is #RRGGBB or a name from colors |
| `dark` | Keep dark lines inside the piece; removed by default |
| `soft` | Turn dark lines inside the piece into a darker shade of this color, a name from colors |
| `mirror` | Use it flipped around the middle of the picture, for legs drawn on one side only |

`parts` is split by facing: `{ "side", { piece name, {…} } }`, `front`, `back`. Write only the pieces you change; you may also add a swaying one.

## Reference: register_motion

`register_motion(mod ID, name, table)`. `motion_fields` returns the fields below.

**Fields of a motion**

| Field | What to write |
|---|---|
| `frames` | (required) How many frames, 40 ms each, 1 to 250 |
| `side` | (required) Key frames in side view: a list of [frame, pose]; see pose. |
| `front` | Key frames in front view. If left out, a side view with arm is turned; without arm the whole motion is played in side view |
| `back` | Key frames in back view, as above |
| `skeleton` | Which skeleton it is for; defaults to nightrun:man |
| `loop` | true: starts over at the end, as a walk does. How many cells one round covers depends on `frames` and the skeleton's `cell`: a person takes 0.13 seconds per cell, so a 16-frame round covers about 5 cells |
| `add` | true: numbers are added to the standing pose instead of replacing it |
| `flash` | Frames with a muzzle flash, a list of frame numbers |

**What goes in a pose**

| Field | What to write |
|---|---|
| `bob` | hips down |
| `lean` | upper body forward; sideways in front and back views |
| `head` | head offset [x, y] |
| `hand` | weapon hand from its shoulder [x, y]; front and back may add the elbow [x, y, elbow x, elbow y] |
| `off` | the other hand, like hand |
| `wang` | weapon angle, 0 forward, 90 down |
| `arm` | three angles of the weapon arm: [upper arm, elbow bend, weapon past the forearm]; replaces hand and wang |
| `out` | how far those three open outward, used when turned to front or back |
| `turn` | how much the upper arm and the weapon follow the aim angle; defaults to [1, 0] |
| `chest` | in front view, share of the held-across-the-chest pose, 0 to 1 |
| `kick` | recoil |
| `jerk` | muzzle climb in degrees, negative is up |
| `low` | gun lowered |
| `reach` | how far a pistol is held out in side view |
| `point` | front and back: how far a pistol is pointed at the target, 0 to 1 |
| `carry` | carried, not aimed: the muzzle angle in side view, 1 in front and back |
| `swing` | arm swing while walking, front and back |
| `coat` | swing of the loose piece in degrees |
| `rot` | whole body rotation around the feet, negative falls backward |
| `move` | whole body offset [x, y] |
| `drop` | where the dropped weapon lies [x, y, angle]; not drawn in hand then |
| `empty` | true: nothing in hand |
| `mag` | true: the other hand holds a magazine |
| `kneel` | true: kneeling legs in front and back views |
| `feet` | limb name to foot position [x, y, toe angle]; in front and back views [x, y, lifted] |
| `parts` | piece or limb name to [x, y, extra angle, swap] to move it alone; the last two are optional; limbs move at the root and do not turn; swap 1 uses the piece named by alt in the skeleton |

## Reference: register_skeleton

Anything other than two or four legs (insects, machines) needs a skeleton first, named in the `skeleton` field of `register_body`. `register_skeleton(mod ID, name, table)`; `skeleton_fields` returns the fields below. For four legs, check first whether `like` set to `nightrun:rat` or `nightrun:dog` is enough.

**Fields of a skeleton**

| Field | What to write |
|---|---|
| `limbs` | (required) Limbs: a table each for side, front and back, limb name to from (Where it grows from [x, y]), parts (Pieces for the two halves, the one nearer the body first; a single piece never bends), bones (Length of the two halves; required with two pieces), joints (Radius of the discs at the root and the joint), colors (Colors of the joints and middle discs, names from colors; required with them), rest (Point the foot position is measured from [x, y]; leave out for hands, which use the shoulder), rest_up (The same for a lifted foot), end (Piece at the end; two are planted and lifted), pad (Piece over the joint), bend (Which way the joint bends: 1 or -1), upper (true: moves with the upper body; all arms do), root_on_top (true: the half nearer the body is drawn over the other), middle (Radius of the disc between the legs), like (Front and back: which side-view limb this is, used when a side motion is turned). With side only, side view is drawn whichever way it faces |
| `fixed` | Pieces stuck on the body, again three tables, name to at (Where it goes [x, y]), part (Which piece; the one with the same name if left out), alt (Piece used when parts in the pose asks to swap, such as an open mouth), upper (false: does not lean with the upper body), head (true: this is the head and follows head in the pose), swing (Share of coat in the pose it swings by) |
| `order` | (required) What each view draws, back to front: limb or piece names; several separated by spaces share one outline; several joined with a vertical bar are drawn farthest first; [name, percent] darkens. hands is both hands with the weapon, hands_behind the part hidden by the body, skirt the lower part of a coat |
| `hold` | Which hands hold the weapon, again three tables: main (Limb that holds the weapon), off (The other hand), butt (Where the butt of a long gun rests [x, y]: from the shoulder in side view, from the hips otherwise), shift (Front and back: how far the butt moves per aim step); no weapon is drawn if left out |
| `colors` | Which piece each gap color is taken from, again three tables: name to piece, or [piece, outline] |
| `skirt` | Lower part of a coat, again three tables: [waist left, waist right, waist y, hem left, hem right, hem y, gap] |
| `cell` | Seconds to walk one cell, 0.05 to 2; defaults to 0.13 |
| `motions` | (required) Which motion each slot uses, idle_melee at least: idle_long, idle_hand, idle_melee, walk_long, walk_hand, walk_melee, fire_auto, fire_heavy, fire_hand, swing, stab, swing_miss, stab_miss, throw, search, hit, fall, fall_blast, fall_slash, fall_flip, reload_long, reload_hand, swing_light, stab_light, swing_miss_light, stab_miss_light, hit_light, punch_light, punch_miss_light, shock, shocked |

**One limb in `limbs`**

| Field | What to write |
|---|---|
| `from` | (required) Where it grows from [x, y] |
| `parts` | (required) Pieces for the two halves, the one nearer the body first; a single piece never bends |
| `bones` | Length of the two halves; required with two pieces |
| `joints` | Radius of the discs at the root and the joint |
| `colors` | Colors of the joints and middle discs, names from colors; required with them |
| `rest` | Point the foot position is measured from [x, y]; leave out for hands, which use the shoulder |
| `rest_up` | The same for a lifted foot |
| `end` | Piece at the end; two are planted and lifted |
| `pad` | Piece over the joint |
| `bend` | Which way the joint bends: 1 or -1 |
| `upper` | true: moves with the upper body; all arms do |
| `root_on_top` | true: the half nearer the body is drawn over the other |
| `middle` | Radius of the disc between the legs |
| `like` | Front and back: which side-view limb this is, used when a side motion is turned |

**One piece in `fixed`**

| Field | What to write |
|---|---|
| `at` | Where it goes [x, y] |
| `part` | Which piece; the one with the same name if left out |
| `alt` | Piece used when parts in the pose asks to swap, such as an open mouth |
| `upper` | false: does not lean with the upper body |
| `head` | true: this is the head and follows head in the pose |
| `swing` | Share of coat in the pose it swings by |

**What goes in `hold`**

| Field | What to write |
|---|---|
| `main` | (required) Limb that holds the weapon |
| `off` | (required) The other hand |
| `butt` | Where the butt of a long gun rests [x, y]: from the shoulder in side view, from the hips otherwise |
| `shift` | Front and back: how far the butt moves per aim step |

## When something is wrong

Mistakes are in the log; search for `[登记]`, see [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md). The log is in Chinese.

| Log line | Why | Fix |
|---|---|---|
| `yourmod 的人 zombie：没有 sied 这一栏，不看它` (no such field, ignored) | A field name is misspelled | Use the names in the tables above |
| `yourmod 的动作 wave：没有 side[1].hnad 这一项，不看它` (no item side[1].hnad, ignored) | A name inside a key frame is misspelled | Fix it as in the motion table below |
| `yourmod:zombie：没有 yourmod:zombie_side 这张图，照 nightrun:man 画` (no such picture, drawn like nightrun:man) | The picture name does not match a file, or the file is not in `Textures/Items` | Fix the name or add the file |
| `yourmod:zombi：没有登记过这个人` (this figure was never registered) | The name in `body` differs from the one in `register_body` | Make them the same |
| `yourmod:wav：没有登记过这个动作` (this motion was never registered) | The name in `motion` or `motions` differs from the one in `register_motion` | Make them the same |
| `yourmod:wave：是给骨架 nightrun:man 的，nightrun:rat 用的是 nightrun:rat，不放` (made for another skeleton, not played) | The motion and the figure use different skeletons | Write a separate motion with that skeleton in `skeleton` |

# Upgrade Trees and Turret Parts

This page shows how to register an upgrade tree for an item, and how to add upgrades, board extensions and parts to The Long Night's Portable Turret. Available from interface version 12.

**When to use it**: you want an item to be upgraded step by step in the shop with materials, or you want to add something to the turret. To only change the numbers of a gun, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

**What you get**: double-click your drill in the shop and an upgrade window opens with two nodes, Motor and Drill Bit. Click Motor to put electronics in; when there are enough, it goes up a level.

## Your first upgrade tree

This is the example from the sample mod; the whole file is [GuideUpgrade.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideUpgrade.cs).

### Step 1: have an item

Any item can carry an upgrade tree. Make one the vanilla way, with `dir.Add("yourmod.drill", Drill)` in `ModHook.OnModItemDirectoryInit`:

```csharp
public static GameItem Drill()
{
    GameItem item = ItemDirectory.CreateEmptyItem("yourmod.drill");
    item.SetSpriteAndShape("Items/items_misc", "manual1");    // a vanilla picture; use your own
    item.name = ModHelper.GetLocalized("yourmod", "drill_name");
    item.SetValue(120);
    return item;
}
```

### Step 2: write the tree and its upgrades

Register the tree first: which item it belongs to and what the window is called. Then register the upgrades one by one.

```csharp
static void RegisterDrill(Action<string, string, Row> tree, Action<string, string, string, Row> upgrade)
{
    tree("yourmod", "drill", new Row { { "item", "yourmod.drill" }, { "title", "yourmod:drill_tree" } });
    upgrade("yourmod", "drill", "motor", new Row
    {
        { "name", "yourmod:motor" },
        { "desc", new object[] { "yourmod:motor_desc", 20 } },    // {0} in the text is 20
        { "need", 2 },                                            // 2 common electronics per level
        { "levels", 2 },
        { "on_upgrade", new Action<Row>(Upgraded) },
    });
    upgrade("yourmod", "drill", "bit", new Row
    {
        { "name", "yourmod:bit" },
        { "desc", "yourmod:bit_desc" },
        { "material", "rare" },
        { "col", 1 },                                             // drawn one column to the right
        { "after", new[] { new Row { { "upgrade", "motor" }, { "level", 1 } } } },   // needs motor level 1
    });
}

// called after each level
static void Upgraded(Row x)
{
    var item = (GameItem)x["item"];
    int level = (int)x["level"];
    item.ModifyTag("yourmod.motor", t => t.Enable().SetInt(level), true);    // kept on the item for the rest of your mod to read
    item.SyncModifiedState();
}
```

Text of trees and upgrades is written as `"mod ID:localization key"`.

### Step 3: register

```csharp
public static void Register(Func<string, object> lookup)
{
    var tree = lookup("register_upgrade_tree") as Action<string, string, Row>;
    var upgrade = lookup("register_upgrade") as Action<string, string, string, Row>;
    var piece = lookup("register_board_piece") as Action<string, string, Row>;
    var part = lookup("register_turret_part") as Action<string, string, Row>;
    // The Long Night is missing, or its interface version is below 12
    if (tree == null || upgrade == null || piece == null || part == null) return;
    RegisterDrill(tree, upgrade);
    RegisterTurretUpgrade(upgrade);
    RegisterBoard(piece);
    RegisterSmallParts(part);
    RegisterWeaponPart(part);
}
```

`lookup` is `name => ModHelper.Lookup<Delegate>("nightrun", name)`. The turret pieces in there are covered in [Add an upgrade to the turret's tree](#add-an-upgrade-to-the-turret-s-tree) and the sections after it. Put the text into your localization tables, both `zh.csv` and `en.csv`:

```text
drill_name,"Sample Drill"
drill_tree,"Drill Modification"
motor,"Motor"
motor_desc,"+{0} power per level."
bit,"Drill Bit"
bit_desc,"Fit a carbide bit."
```

### Step 4: try it

```csharp
// For testing: puts one in your store on every load
public static void PutDrillInStore()
{
    ModHook.OnGameLoadedLate += () =>
    {
        GameItem drill = ModHelper.SpawnItem("yourmod.drill");
        if (drill != null) ModHelper.MoveItemToInventory(drill);
    };
}
```

Call `PutDrillInStore()` once in your mod's `Init`. After loading a save there is one more drill in the store; double-click it to see the two nodes. Without electronics in the store the nodes cannot be clicked. After a level, the item has the tag `yourmod.motor`. Remove the call when you are done.

## Add an upgrade to the turret's tree

Write `nightrun:turret` as the tree name, and `nightrun:name` when you follow one of The Long Night's upgrades:

```csharp
static void RegisterTurretUpgrade(Action<string, string, string, Row> upgrade)
{
    upgrade("yourmod", "nightrun:turret", "paint", new Row
    {
        { "name", "yourmod:paint" },
        { "desc", "yourmod:paint_desc" },
        { "col", 0 },
        { "row", 3.5 },                                           // The Long Night's own go down to row 2.5
        { "need", 2 },
        { "after", new[] { new Row { { "upgrade", "nightrun:hp" }, { "level", 1 } } } },   // needs Max HP level 1
        { "on_upgrade", new Action<Row>(Painted) },
    });
}

static void Painted(Row x)
{
    var turret = (GameItem)x["item"];
    turret.ModifyTag("yourmod.paint", t => t.Enable().SetInt((int)x["level"]), true);
    turret.SyncModifiedState();
}
```

The Turret Modification window now has a Paint node at the bottom left. It opens once Max HP is at level 1.

The Long Night's turret tree has these upgrades. `col` and `row` are the places they take in the window:

| Name | In the game | Levels | `col`, `row` | Fork name |
|---|---|---|---|---|
| `hp` | Max HP | 3 | 0, 0.5 | none |
| `board` | Larger Part Grid | 2 | 0, 2.5 | none |
| `shield` | Shield | 1 | 1, 0 | `nightrun:hit` |
| `mend` | Field Repair | 1 | 1, 1 | `nightrun:hit` |
| `guard` | Overwatch | 1 | 1, 2 | `nightrun:rest` |
| `wait` | Standby | 1 | 1, 3 | `nightrun:rest` |
| `overload` | Overload | 1 | 2, 1 | `nightrun:down` |
| `reboot` | Reboot | 1 | 2, 2 | `nightrun:down` |

Write one of The Long Night's fork names in `fork` and your upgrade becomes another choice of that fork. While the player has picked yours, The Long Night's two do nothing. Give it the `col` and `row` of either one: yours goes to the bottom of the frame, and whatever was below moves down a row.

## Add a board extension to the turret

The turret's part board starts at 3x3. Each level of Larger Part Grid adds one extension. The player picks a registered shape, and decides which side it goes on and how it is turned.

```csharp
static void RegisterBoard(Action<string, string, Row> piece)
{
    piece("yourmod", "corner", new Row
    {
        { "board", "turret" },
        { "name", "yourmod:corner" },
        { "cells", new[] { At(0, 0), At(0, 1), At(0, 2), At(1, 2) } },   // an L of 4 cells
    });
}

static Row At(int x, int y) { return new Row { { "x", x }, { "y", y } }; }
```

`cells` is only the shape, written as `{ x, y }` counted from 0. The page where extensions are placed now offers one more, Corner.

If your mod is removed, the parts on those cells go back to the store inventory.

## Register a turret part

A part is an item you make yourself. `register_turret_part` tells The Long Night how many cells it takes and what it does once mounted. After registering, the item can be put into the turret's part board in the shop.

```csharp
public static GameItem Cap() { return PartItem("yourmod.spare_cap", "spare_cap", 60); }      // 16x16 pixels, 1x1 cells
public static GameItem Scrap() { return PartItem("yourmod.scrap_plate", "scrap_plate", 40); } // 32x16 pixels, 2x1 cells
public static GameItem Buzzer() { return PartItem("yourmod.buzzer", "buzzer", 150); }        // 32x16 pixels, 2x1 cells

static GameItem PartItem(string id, string picture, int value)
{
    GameItem item = ItemDirectory.CreateEmptyItem(id);
    item.SetSpriteAndShapeFromMod("yourmod", picture);        // Textures/Items/
    item.name = ModHelper.GetLocalized("yourmod", picture + "_name");
    item.shortDescription = ModHelper.GetLocalized("yourmod", picture + "_desc");
    item.SetValue(value);
    return item;
}
```

The item's shape must match the registered `size`. Add all three with `dir.Add`, as in step 1.

### Add numbers to the turret, or armor

`gives` adds to the turret's numbers and `armor` makes the part block damage; one part may have both:

```csharp
static void RegisterSmallParts(Action<string, string, Row> part)
{
    part("yourmod", "yourmod.spare_cap", new Row
    {
        { "size", new Row { { "w", 1 }, { "h", 1 } } },
        { "gives", new Row { { "most", 1 } } },                   // holds 1 more AP
        { "lines", new Func<Row, object>(x => new[] { new object[] { "yourmod:spare_cap_line", 1 } }) },
    });
    part("yourmod", "yourmod.scrap_plate", new Row
    {
        { "size", new Row { { "w", 2 }, { "h", 1 } } },
        { "armor", new Row { { "prot", 10 }, { "dur", 80 } } },   // protection 10, durability 80
    });
}
```

A turret draws 2 AP per turn and holds at most 4. With the Spare Capacitor it holds 5.

### Weapon parts

A part with a `button` is a weapon part: once mounted, the turret gets a button for it, one per mounted part.

```csharp
static void RegisterWeaponPart(Action<string, string, Row> part)
{
    part("yourmod", "yourmod.buzzer", new Row
    {
        { "size", new Row { { "w", 2 }, { "h", 1 } } },
        { "ap", 2 },
        // one number, the damage; 5 more per adjacent booster
        { "data", new Func<Row, object>(x => new[] { 10 + 5 * (int)x["boosts"] }) },
        { "line", new Func<Row, object>(x => new object[] { "yourmod:buzz_line", ((int[])x["data"])[1] }) },
        { "button", new Row
            {
                { "name", "yourmod:buzz" },
                { "desc", new Func<Row, object>(at => new object[] { "yourmod:buzz_desc", Damage(at) }) },
                { "pick", "unit" },
                { "range", 4 },
            }
        },
        { "act", new Func<Row, object>(Buzz) },
    });
}

// data[0] is the AP cost, yours follow
static int Damage(Row at) { return ((int[])((Row)at["part"])["data"])[1]; }

static object Buzz(Row ctx)
{
    var strike = (Func<Row, Row>)ctx["strike"];
    Row hit = strike(new Row { { "target", ctx["target"] }, { "damage", Damage(ctx) }, { "hit", 80 } });
    return (bool)hit["ok"];                                   // false refunds the AP
}
```

Put the Buzzer into the part board, take the turret out and place it. While controlling the turret there is a Buzz button: 2 AP, one enemy within 4 cells, 10 damage.

## How it works

- Upgrading happens in the shop only. During a Night Run a double-click opens the window to look at, without upgrading.
- An item without a window of its own opens the upgrade window on double-click, or when a material it needs is dragged onto it. An item with its own window opens it only by dragging a material.
- Levels are stored on the item. They stay when the mod is removed and work again when it is back.
- Your code receives the level of an upgrade in `on_upgrade`.
- Only one upgrade of a fork works; the player switches by clicking another one. The Long Night does not call you on a switch, and there is currently no way to read which one is picked.
- When two upgrades are drawn in the same place, the later one moves down; within a fork it goes to the bottom of that fork.
- Several weapon parts of one kind each have their own button. Every further use of the same part in a turn costs 1 more AP.

## Reference: register_upgrade_tree

```csharp
register_upgrade_tree(string source, string name, Dictionary<string, object> row)
```

Both fields are required.

| Field | What to write |
|---|---|
| `item` | Which item, by item ID. |
| `title` | Name of the upgrade window, a localization key. |

## Reference: register_upgrade

```csharp
register_upgrade(string source, string tree, string name, Dictionary<string, object> row)
```

`tree` is the name of your own tree, or `"mod_id:name"` for another mod's.

| Field | What to write | If omitted |
|---|---|---|
| `name` | Name, a localization key. | Required. |
| `desc` | Description: a localization key, or `[key, numbers...]`. | No description. |
| `material` | What it takes: `common`, `rare` or `hypertech` electronics, or any item ID. For two materials write `[[item, count], [item, count]]`; `need` is then ignored. | `common`. |
| `need` | Items per level, 1 to 20. | 1. |
| `levels` | Number of levels, 1 to 20. | 1. |
| `after` | What it comes after; all are required. A list of upgrade names, each at its top level; write `{ upgrade, level }` to ask for fewer levels, and a nested list where any one of several is enough. Upgrades of other mods are `"mod_id:name"`. | Open from the start. |
| `fork` | Fork name. Of the upgrades sharing it only one works. Another mod's fork is `"mod_id:name"`. | Not in a fork. |
| `fork_name` | Text on the fork's frame, a localization key. One upgrade of the fork is enough. | "Only One Active". |
| `col` | Column it is drawn in, 0 to 5. | 0. |
| `row` | Row it is drawn in, 0 to 5, halves allowed. | 0. |
| `board` | `turret`: this upgrade extends the turret's part board. Only in the tree of `nightrun.turret`. | No extension. |
| `on_upgrade` | `Action<Row>`, called after each level with `item` (the game item) and `level`. | Nothing is called. |

## Reference: register_board_piece

```csharp
register_board_piece(string source, string name, Dictionary<string, object> row)
```

| Field | What to write | If omitted |
|---|---|---|
| `board` | Which board; only `turret`. | Required. |
| `name` | Name, a localization key. | Required. |
| `cells` | Its shape: a list of 1 to 5 `{ x, y }`, not necessarily connected. | Required. |

The player decides where it goes: it has to share an edge with the original board or another extension, and may reach at most 5 cells out on each side. If you change `cells` later, extensions already placed keep their old shape.

## Reference: register_turret_part

```csharp
register_turret_part(string source, string item, Dictionary<string, object> row)
```

`item` is an item ID. Fields written as functions below are `Func<Row, object>`.

| Field | What to write | If omitted |
|---|---|---|
| `size` | Cells it takes lying flat: `{ w, h }`, 1 to 3 each. Same as the item's shape. | Required. |
| `ap` | AP one use of a weapon part costs, 1 to 99. | 1. |
| `button` | The button of a weapon part, same fields as [Buttons](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#buttons) without `who`, `ap` and `state`. It makes the part a weapon part. Fields written as functions also get `part`. | Not a weapon part. |
| `act` | What the button does. Gets the `ctx` of a button function plus `part`. Return `false` or call `refuse` to refund. | Required with `button`. |
| `data` | The numbers of this weapon; return `int[]`. Gets `ap`, `level`, `boosts` (adjacent boosters) and `caliber`. | The AP cost is the only number. |
| `presses` | Which number of `data` says how many presses count as one use. | Every press counts. |
| `ahead` | What it could reach from the cell being pointed at while placing the turret. Gets `cell`, `part` and `line`; return a list of `{ x, y, soft }`. | Nothing is drawn. |
| `line` | Its tooltip line. Gets `data`; return `[key, numbers...]`. | No line. |
| `boost_line` | Shown in a booster's tooltip: what this part gains next to it. A localization key, or `[key, numbers...]`. | Nothing. |
| `armor` | An armor part: `{ prot, eff, dur, temp }` for protection, efficiency (percent), full durability and temporary health. It is armor only if `dur` is above 0. | Blocks nothing. |
| `gives` | Adds to the turret: `{ gain, most, save_pct, move }`, AP drawn per turn, AP held, percent of power saved, cells moved per AP. The highest `move` counts, the others add up. May be a function that gets `level`. | Nothing. |
| `next` | For each adjacent weapon part: `{ ap, boost }`, AP saved (at least 1 is paid) and how many boosters it counts as. A part with a level also counts diagonally. | Nothing. |
| `levels` | Highest level reached by dragging common electronics onto it, 1 to 9. | Cannot be upgraded. |
| `level_dur` | Durability an armor part gains per level. | 0. |
| `level_line` | Tooltip line for what a level adds. A localization key, or `[key, numbers...]`. | Nothing. |
| `lines` | Further tooltip lines. Gets `level`; return a list of `[key, numbers...]`. | Nothing. |

`part` is a dictionary: `no` (which part of this kind), `data` (its numbers: the AP cost first, then what the `data` field returned) and `used` (uses this turn).

The `caliber` given to `data` is a function: pass `{ caliber = number }` and get `damage` and `recoil` of one shot of that caliber.

## Troubleshooting

When a registration is refused, the log has a line starting with `[登记]` (registration) that ends with the reason:

| The log says | Why | What to do |
|---|---|---|
| `没写接在哪棵树上，不收` (no tree given) | `tree` of `register_upgrade` is empty. | Write the tree name. |
| `那个位置已经有一格了，往下挪` (place taken, moved down) | Two upgrades have the same `col` and `row`. | Pick another place. |
| `没有这种盘，只有 turret` (no such board) | `board` says something else. | Write `turret`. |
| `写了 button 要写 act，整条不收` (button needs act) | A weapon part has no `act`. | Add it. |
| `data 要交回 int[]，这一件没有按钮` (data must return int[]) | `data` returned another type. | Return `int[]`. |
| `on_upgrade 出错` (on_upgrade failed) | Your function threw. | Fix it according to the exception that follows. |

# Queries and Messages

Ask The Long Night something from code, or get told when a Night Run starts or ends, an item is destroyed or a boss prize is opened. Queries and messages are available from The Long Night 0.3.1. `read_config` and the functions that list fields are available from 0.3.7 (interface version 3).

**When to use it**: your mod should react to a Night Run. For example, show a gun's Night Run damage in your own window, or hold back a popup while the player is on a Night Run.

**When not to**: to change Night Run numbers, register instead. See [Home](https://nightrun-wiki.pages.dev/en/Gun_Mod_Compatibility_Guide.md#three-ways-to-connect).

| What you want to know | Use |
|---|---|
| Whether The Long Night is there and new enough | [api_version](#api_version) |
| Whether the player is on a Night Run | [in_run](#in_run) |
| Whether the player is in a Night Run room | [in_battle](#in_battle) |
| Whether an item is a gun the player can use on a Night Run | [is_gun](#is_gun) |
| A gun's Night Run damage, hit chance, magazine and so on | [gun_stats](#gun_stats) |
| What The Long Night adds to an item's tooltip | [item_tooltip](#item_tooltip) |
| The numbers a gun would have with other parts | [preview_gun_stats](#preview_gun_stats) |
| Whether a part fits | [can_fit_attachment](#can_fit_attachment) |
| What a part itself changes | [attachment_definition](#attachment_definition) |
| Whether numbers you saved are out of date | [rules_revision](#rules_revision) |
| How many people a weapon has taken down | [weapon_kills](#weapon_kills) |
| Which gear is worn or held now | [gear_item](#gear_item) |
| The value of one of The Long Night's settings | [read_config](#read_config) |
| Which fields a registration takes | [Functions that list fields](#functions-that-list-fields) |
| When a Night Run starts and ends | [Messages](#messages) |
| When the player changes gear, what they destroyed, and which boss prize they opened | [Messages](#messages) |

Three functions work the other way round: when your mod changes a gun, call [gun_changed](#gun_changed) to tell The Long Night. To keep some items when the player goes down, use [register_keepsake](#keep-items-when-the-player-goes-down). To count a grid on armor as carried, use [register_carried_grid](#count-a-grid-on-armor-as-carried). To read and write the traits of a rat, use `traits_of` and `set_traits`, see [Give rats new traits](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits).

## Ask once

Every query takes the same three steps: get the function, check for `null`, call it.

```csharp
private static void PrintGun(GameItem gun)
{
    var stats = ModHelper.Lookup<Func<GameItem, Row>>("nightrun", "gun_stats");
    if (stats == null) return;                           // The Long Night is not there
    Row s = stats(gun);
    if (s == null) return;                               // This item is not a gun
    Debug.Log("[yourmod] damage " + s["damage"] + ", shots " + s["shots"]);
}
```

`Row` is short for `Dictionary<string, object>`. Declare it at the top of the file: `using Row = System.Collections.Generic.Dictionary<string, object>;`.

The examples on this page are in [QueryExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/QueryExamples.cs) in the sample mod.

### What it means when Lookup returns null

`ModHelper.Lookup` is part of the game. When it cannot find something it returns `null` without an error. There are five possible reasons:

| Why it is `null` | What to do |
|---|---|
| The player does not have The Long Night, or has not enabled it | Normal. Skip |
| The Long Night is too old to have this function | Normal. Skip |
| You called too early, before The Long Night loaded | Call it in `ModHook.OnModItemDirectoryInit` or later, not in `Init` |
| The name is misspelled | Copy it from this page. Names are lowercase with underscores |
| The type in the angle brackets is wrong | Copy the signature from each entry. Every type has to match |

A `null` from `Lookup` is not the same as a `null` from the function itself. `gun_stats`, for example, returns `null` when you hand it an item that is not a gun. The example checks for both.

### Check the version first

`api_version` returns an integer. It goes up by one when functions or fields are added. Existing ones are never renamed or removed. See the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) for what each version added.

```csharp
private static bool NightRunReady()
{
    var version = ModHelper.Lookup<Func<int>>("nightrun", "api_version");
    return version != null && version() >= 3;            // False without The Long Night, or below 3
}
```

Below 3, skip the Night Run part and add your own items as usual:

```csharp
private static void Register(ModItemDirectory dir)
{
    // Add your own items as usual; this does not affect them
    if (!NightRunReady()) return;                        // Below 3, skip the Night Run part
    // Register guns, fire modes and sites here
}
```

- **If you only use one or two functions**, you do not need the version. Checking `Lookup` for `null` is enough.
- **If you use a field that was added later**, check the version. An older version has the function but does not know the field, and only writes a line to the log.

## Reference: queries

You can call all of them at any time, not only during a Night Run. Only `gun_changed` changes anything. The rest just read.

### api_version

Returns the interface version.

```csharp
Func<int>
```

- **Returns**: an integer.
- **Example**: see [Check the version first](#check-the-version-first).

### in_run

Whether the player is on a Night Run.

```csharp
Func<bool>
```

- **Returns**: true from the moment the player arrives and the objective board opens, through the route map, the rooms and the summary. False once they are back in the store.

```csharp
private static bool OnNightRun()
{
    var inRun = ModHelper.Lookup<Func<bool>>("nightrun", "in_run");
    return inRun != null && inRun();
}
```

### in_battle

Whether the player is in a Night Run room, the screen with tiles where they walk and shoot.

```csharp
Func<bool>
```

- **Returns**: true in a room, also after every enemy is down and the player has not left yet. False on the objective board and the route map.

```csharp
private static bool InRoom()
{
    var inBattle = ModHelper.Lookup<Func<bool>>("nightrun", "in_battle");
    return inBattle != null && inBattle();
}
```

### is_gun

Whether The Long Night treats an item as a usable gun.

```csharp
Func<GameItem, bool>
```

| Parameter | What to pass |
|---|---|
| 1st | The item |

- **Returns**: true for a gun. False for anything else, and for `null`.
- For what counts as a gun, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

```csharp
private static bool UsableGun(GameItem item)
{
    var isGun = ModHelper.Lookup<Func<GameItem, bool>>("nightrun", "is_gun");
    return isGun != null && isGun(item);
}
```

### gun_stats

A gun's Night Run numbers, the same ones the tooltip and the gun stats panel show.

```csharp
Func<GameItem, Dictionary<string, object>>
```

| Parameter | What to pass |
|---|---|
| 1st | The gun |

- **Returns**: a dictionary with the keys below. Every key is always there, so you do not need to check for it.
- **Keys added in 0.3.7**: `shot_ap`, `single_ap`, `modes`, `suppresses`, `overflow_pct`, `overflow_unaimed`, `bolt_ap`, `cells`, `cell_per_shot` and `care_loss`. To support older versions of The Long Night, check that the interface version is 3.
- **Returns `null`** when the item is not a gun, or is `null`.
- **Changing the dictionary** does not change the gun. To change a gun's numbers, use `register_gun`, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

**Example**: the total damage of one burst if everything hits.

```csharp
private static int FullBurstDamage(GameItem gun)
{
    var stats = ModHelper.Lookup<Func<GameItem, Row>>("nightrun", "gun_stats");
    Row s = stats != null ? stats(gun) : null;
    if (s == null) return 0;
    int pellets = Math.Max(1, (int)s["pellets"]);        // pellets is 0 unless it is a shotgun
    return (int)s["damage"] * (int)s["shots"] * pellets;
}
```

With `damage` 40 and `shots` 3, it returns 120.

**Firing**

| Key | Type | What it is | Which guns |
|---|---|---|---|
| `damage` | `int` | Damage per shot. Per pellet for shotguns; at the center of the blast for grenade launchers | All |
| `shots` | `int` | Shots per burst | All. 1 for sniper rifles and grenade launchers |
| `pellets` | `int` | Pellets per shot | Shotguns; 0 for the rest |
| `hit` | `int` | Base hit chance in percent. For shotguns, the percentage of pellets that hit a person at optimal range | All |
| `range` | `int` | Optimal range, in tiles | All |
| `falloff` | `int` | Falloff: how fast hit chance drops beyond the optimal range. Higher is faster, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#how-distance-affects-hit-chance) | All |
| `shot_ap` | `int` | AP cost of a burst | All |
| `single_ap` | `int` | AP cost of a single shot | All. Whether it has Single is in `modes` |
| `modes` | `string[]` | The fire modes it can switch to, as mode IDs, for example `Single`, `Burst`, `yourmod.two_shots` | All |
| `suppresses` | `bool` | Whether bursts suppress enemies | All |
| `overflow_pct` | `int` | When the hit chance goes over its cap, the extra damage in percent for each point over | All |
| `overflow_unaimed` | `bool` | Whether that also counts without aiming | All |
| `free_aims` | `int` | How many aims per turn cost no AP | All |
| `bolt_ap` | `int` | AP to work the bolt, 0 when there is no bolt to work | Bolt-action sniper rifles; 0 for the rest |

**Magazine and maintenance**

| Key | Type | What it is | Which guns |
|---|---|---|---|
| `caliber` | `int` | Caliber number, for example 762. If the player changed the caliber in The Long Night's settings, this is the changed one | All |
| `caliber_unadapted` | `bool` | True when The Long Night does not know the caliber and uses 10mm numbers | Can be true for new calibers |
| `magazine` | `int` | Rounds in a full magazine. Guns that run on energy cells ignore it and go by the charge left in the cell | All |
| `reload_cost` | `int` | AP to reload | All |
| `cells` | `bool` | Whether it runs on energy cells | All |
| `cell_per_shot` | `int` | Energy per shot. 0 means it depends on the kind of cell | Guns that run on energy cells |
| `jam_permille` | `int` | Jam chance per thousand: 25 is 2.5%. Leaves out the part that comes from low maintenance | All |
| `care` | `int` | Maintenance per thousand: 1000 is full | All |
| `care_loss` | `int` | Maintenance lost per shot, per thousand | All |

During a Night Run, `care` stays at the value it had on departure. What this trip's shots cost is added once the player is back in the store.

**Size and sound**

| Key | Type | What it is | Which guns |
|---|---|---|---|
| `kind` | `string` | Class: `Pistol`, `Smg`, `Shotgun`, `Rifle`, `Sniper` or `Mg` | All |
| `two_handed` | `bool` | Whether it takes both hands | All |
| `long` | `bool` | Whether it is a large gun, which is easier to notice in hand | All |
| `bulk` | `int` | Size: the vanilla size plus the number of external attachments | All |
| `noise` | `int` | Loudness: 0 is silent, 1 carries 3 tiles, 2 and 3 carry 6 tiles, 4 fills the room | All |
| `suppressed` | `int` | 0 for no suppressor, 1 for a makeshift suppressor, 2 for a suppressor | All |
| `kills` | `int` | How many people it has taken down, same as [weapon_kills](#weapon_kills) | All |
| `slots` | `Dictionary<string, object>[]` | Mod slots, one entry each: `id`, `type`, `open` (whether this gun has it), `item` (ID of the fitted part, empty if none). From version 21; slot names under [preview_gun_stats](#preview_gun_stats) | All |

**The six stats**

| Key | Type | What it is |
|---|---|---|
| `firepower` | `int` | Firepower |
| `accuracy` | `int` | Accuracy |
| `recoil` | `int` | Recoil control; higher is steadier |
| `reliability` | `int` | Reliability |
| `ergonomics` | `int` | Ergonomics |
| `style` | `int` | Style |

All six include attachments but not the multipliers of the gun's class. For those, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

### item_tooltip

The part The Long Night adds at the end of an item's tooltip, the lines that start with "[Night Run]".

```csharp
Func<GameItem, string>
```

| Parameter | What to pass |
|---|---|
| 1st | The item; it does not have to be a gun |

- **Returns**: the full expanded text without color markup, one entry per line, in the game's language.
- **Returns an empty string** when The Long Night adds nothing, or for `null`. It never returns `null`.

```csharp
private static string NightRunText(GameItem item)
{
    var tooltip = ModHelper.Lookup<Func<GameItem, string>>("nightrun", "item_tooltip");
    return tooltip != null ? tooltip(item) : "";
}
```

### weapon_kills

How many people a weapon has taken down on Night Runs. Guns and melee weapons both count.

```csharp
Func<GameItem, int>
```

| Parameter | What to pass |
|---|---|
| 1st | The weapon |

- **Returns**: the number of people. 0 when there are none, or for `null`.
- **Not counted**: people knocked out, scared off, downed by bleeding, or downed by something thrown.
- **Where it is stored**: in the integer tag `nightrun.kills` on the item. It is saved with the game and stays after the item is sold or refitted. Without The Long Night you can still read it with `item.ReadTagInt("nightrun.kills")`.

```csharp
private static int Kills(GameItem weapon)
{
    var kills = ModHelper.Lookup<Func<GameItem, int>>("nightrun", "weapon_kills");
    return kills != null ? kills(weapon) : 0;
}
```

### gear_item

The item in a gear slot now, such as the armor being worn.

```csharp
Func<string, GameItem>
```

| Parameter | What to pass |
|---|---|
| 1st | Which slot: `nightrun_left`, `nightrun_right`, `nightrun_armor`, `nightrun_armor2`, `nightrun_utility` or `nightrun_utility2` |

- **Returns**: the item. `null` when the slot is empty, when the player is not on a Night Run, or when the name is wrong.
- Available from interface version 19.

```csharp
private static GameItem WornArmor()
{
    var worn = ModHelper.Lookup<Func<string, GameItem>>("nightrun", "gear_item");
    if (worn == null) return null;
    return worn("nightrun_armor") ?? worn("nightrun_armor2");
}
```

### gun_changed

Tells The Long Night that a gun has changed, so that it works out the numbers again.

```csharp
Action<GameItem>
```

| Parameter | What to pass |
|---|---|
| 1st | The gun you changed |

- **When to call it**: your mod added or removed an attachment outside the vanilla gun modding window, or changed a tag on the gun. Changes made in the vanilla window do not need it.
- **What it does**: if the player has the gun with them on a Night Run, the next shot uses the new numbers, also in the middle of a room. The gun stats panel refreshes too.
- **No return value**. Passing `null` does nothing.
- **If the magazine got smaller**, rounds that no longer fit are lost.
- **For a gun with a new caliber**, damage, noise, optimal range and falloff keep their old values for the rest of the trip.

```csharp
private static void AfterRefit(GameItem gun)
{
    var changed = ModHelper.Lookup<Action<GameItem>>("nightrun", "gun_changed");
    if (changed != null) changed(gun);
}
```

### read_config

Reads one of The Long Night's settings by name, for example the AP cost of a normal attack. Read only.

```csharp
Func<string, object>
```

| Parameter | What to pass |
|---|---|
| 1st | The name of the setting, case-sensitive, for example `"CostAttack"` |

- **Returns**: an `int`, a `bool`, a `string` or an `int[]`, depending on the setting. Check the type before you use it.
- **Returns `null`** when there is no such setting, and writes a line to the log.
- Settings come and go with balance changes, so have a default of your own ready.

```csharp
private static int AttackCost()
{
    var read = ModHelper.Lookup<Func<string, object>>("nightrun", "read_config");
    object v = read != null ? read("CostAttack") : null;
    return v is int ? (int)v : 2;                        // Falls back to your own default
}
```

`CostAttack` is the AP cost of a normal attack, 2 at the moment.

### Functions that list fields

The Long Night can list the fields a registration takes. Print them during development and compare them with this guide.

| Function | Signature | What to pass | Returns |
|---|---|---|---|
| `gun_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_gun` takes |
| `fire_mode_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields of a fire mode definition |
| `stat_fields` | `Func<string, Dictionary<string, string>>` | The name of a number, for example `"hit"` | The keys you can use with it. With `null` or any other word, all the numbers |
| `site_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields of a site |
| `site_moment_fields` | `Func<string, Dictionary<string, string>>` | The name of a site moment | The keys that moment gives you |
| `locked_box_fields` | `Func<Dictionary<string, string>>` | Nothing | Trial. Fields of a locked box |
| `enemy_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_enemy` takes |
| `card_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_card` takes |
| `ally_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_ally` takes |
| `action_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_action` takes |
| `challenge_button_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_challenge_button` takes |
| `tonight_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_tonight` takes |
| `challenge_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_challenge` takes |
| `elite_affix_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_elite_affix` takes |
| `slot_item_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_slot_item` takes |
| `trait_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_trait` takes |
| `ground_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_ground` takes |
| `turret_part_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_turret_part` takes |
| `board_piece_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_board_piece` takes |
| `upgrade_tree_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_upgrade_tree` takes |
| `upgrade_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_upgrade` takes |
| `event_fields` | `Func<Dictionary<string, string>>` | Nothing | The fields `register_event` takes |
| `person_fields` | `Func<Dictionary<string, string>>` | Nothing | Trial. The fields `register_person` takes |
| `job_fields` | `Func<Dictionary<string, string>>` | Nothing | Trial. The fields `register_job` takes |

Each dictionary maps a name to a description, Chinese first and English after the vertical bar.

```csharp
private static void PrintGunFields()
{
    var fields = ModHelper.Lookup<Func<Dictionary<string, string>>>("nightrun", "gun_fields");
    if (fields == null) return;
    foreach (KeyValuePair<string, string> f in fields()) Debug.Log(f.Key + ": " + f.Value);
}
```

## Preview a refit (nothing is changed)

These four functions exist from version 21. All are read-only: the gun and parts are not changed, no save ids are used up, no sound plays.

### preview_gun_stats

The numbers a gun would have when fitted the way you describe.

```csharp
Func<object, Dictionary<string, object>, Dictionary<string, object>>
```

| Argument | What to pass |
|---|---|
| 1st | The gun: a `GameItem` or the gun's item ID |
| 2nd | The slots to change: slot name → part (`GameItem` or ID), `null` removes. Slots you leave out stay as they are; pass `null` for the whole dictionary to change nothing; add `{ "bare", true }` to start from an empty gun |

Slot names are fixed: `stock`, `rail`, `barrel`, `magazine`, `under_rail`, `special_1`, `special_2`, `special_3`. Extra slots another mod adds to its own gun are `other_1` and up.

- **Returns**: every key of [gun_stats](#gun_stats), plus `vanilla` (the six stats on the base game's panel, same key names; the top-level ones are those used on a Night Run) and `tooltip` (what `item_tooltip` would say after fitting).
- **If any part does not fit**: only `refused` is returned, with no numbers. It is an array, one entry per part, with the keys of [can_fit_attachment](#can_fit_attachment).
- **Returns `null`** when the 1st argument is not a gun.
- **Cost**: about 20 to 25 ms per call on the development PC. Call it when the player changes a choice, not every frame.

```csharp
private static int DamageWith(GameItem gun, string muzzleId)
{
    var preview = ModHelper.Lookup<Func<object, Row, Row>>("nightrun", "preview_gun_stats");
    Row s = preview != null ? preview(gun, new Row { { "barrel", muzzleId } }) : null;
    if (s == null || s.ContainsKey("refused")) return -1;
    return (int)s["damage"];
}
```

### can_fit_attachment

Whether a part fits this gun.

```csharp
Func<object, Dictionary<string, object>, string, object, Dictionary<string, object>>
```

| Argument | What to pass |
|---|---|
| 1st, 2nd | As for [preview_gun_stats](#preview_gun_stats) |
| 3rd | The slot. It is treated as empty first, so swapping a part never conflicts with the old one. `null` means any slot |
| 4th | The part: a `GameItem` or ID |

| Returned key | Type | Meaning |
|---|---|---|
| `fits` | `bool` | Whether it fits |
| `slot` | `string` | The slot it goes into |
| `why` | `string` | Empty when it fits. `no_slot` the gun has not opened that slot, `wrong_slot` not a part for that kind of slot, `conflict` clashes with a part in another slot, `not_for_gun` this gun does not take it, `not_attachment` not a part |
| `with` | `string[]` | For `conflict`, the slots it clashes with |

It only says whether the gun and the part go together, not whether the player can touch them right now. If the combination in the 2nd argument does not fit by itself, you get the reason for that part. The base game has no part rule based on caliber; such limits are all in whether the gun takes the part.

```csharp
private static bool Fits(GameItem gun, string partId)
{
    var canFit = ModHelper.Lookup<Func<object, Row, string, object, Row>>("nightrun", "can_fit_attachment");
    Row r = canFit != null ? canFit(gun, null, null, partId) : null;
    return r != null && (bool)r["fits"];
}
```

### attachment_definition

```csharp
Func<string, Dictionary<string, object>>
```

Pass a part's item ID. Returns `null` if it is not a part.

| Returned key | Type | Meaning |
|---|---|---|
| `type` | `string` | Slot kind: `stock`, `rail`, `barrel`, `magazine`, `under_rail`, `special` |
| `suppressor` | `int` | 0 not a suppressor, 1 makeshift suppressor, 2 suppressor |
| `magazine` | `int` | Rounds held, 0 if not a magazine |
| `group` | `string` | The base game's exclusive group name, empty if none |
| `pct`, `flat` | `Dictionary<string, object>` | Percent and flat bonuses to the base game's six stats (key names as in `gun_stats`) |
| `atlas`, `sprite` | `string` | The item's sprite atlas and sprite name |
| `melee_slots` | `int` | Slots it takes as a melee mod, 0 if it cannot be one |

```csharp
private static string SlotTypeOf(string partId)
{
    var define = ModHelper.Lookup<Func<string, Row>>("nightrun", "attachment_definition");
    Row d = define != null ? define(partId) : null;
    return d != null ? (string)d["type"] : null;
}
```

### rules_revision

A short string that tells you whether numbers you saved need recalculating.

```csharp
Func<string, string>
```

Pass `"gun"`, `"attachment"`, `"melee"` or `"armor"`; anything else returns `null`. If two reads are equal, the same items give the same numbers. It can be compared across versions: a Long Night update that only changes art, interface or text keeps it.

- It changes when the player changes the own-guns or caliber settings, or another mod registers a gun, and the [nightrun:rules_changed](#nightrun-rules-changed) message is sent.
- **Not covered**: if another mod changes the numbers on its own parts, the string stays the same; check that mod's version. The string is built from samples, so recalculate important builds with `preview_gun_stats`.
- It is computed on the first call, taking some tens of milliseconds, then remembered.

```csharp
private static bool Outdated(string savedGunRevision)
{
    var revision = ModHelper.Lookup<Func<string, string>>("nightrun", "rules_revision");
    return revision != null && revision("gun") != savedGunRevision;
}
```

Higher is better for the six stats; lower is better for `falloff`, `jam_permille`, `reload_cost`, `shot_ap` and `care_loss`.

## Functions for registering

Get these with `Lookup` too. The page on the right explains how to use them.

| Function | Signature | What it does | Page |
|---|---|---|---|
| `register_gun` | `Action<string, Row>` | Changes a gun's Night Run numbers | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| `register_with_config` | `Action<string, Action<Func<string, object>, Action<string, Row>>>` | Registers numbers that follow The Long Night's settings | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| `register_fire_mode` | `Action<string, string, Row, Action<Row>>` | Adds a fire mode | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md) |
| `register_stat_line` | `Action<string, string, string, Row, object>` | Raises or lowers hit chance, damage, AP and so on | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| `register_state` | `Action<string, string, Row>` | Adds a state | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| `register_moment` | `Action<string, string, string, Row, Action<Row>>` | Does something at a certain moment | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| `put_state` | `Func<string, string, Row, bool>` | Puts a registered state on the player or the room | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| `drop_state` | `Func<string, string, bool>` | Removes it | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| `register_site` | `Action<string, Row>` | Adds a site | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) |
| `register_site_moment` | `Action<string, string, string, string, Row, Action<Row>>` | Does something when the player sets out for your site, enters a room, or finishes | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) |
| `register_challenge_button` | `Action<string, string, Row, Action<Row>>` | Adds your own button to the challenge window | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#buttons-in-the-challenge-window) |
| `register_tonight` | `Action<string, string, Row>` | Adds one of tonight's events | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#events-for-tonight) |
| `register_challenge` | `Action<string, string, Row>` | Adds a challenge | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#challenges) |
| `register_elite_affix` | `Action<string, string, Row>` | Adds an elite affix | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#elite-affixes) |
| `register_slot_item` | `Action<string, string, Row>` | Lets an item go in the utility slots | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#items-for-the-utility-slots) |
| `register_locked_box` | `Action<string, string, Row>` | Trial. Adds a kind of locked box | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#place-a-locked-box) |
| `register_event` | `Action<string, Row>` | Adds a "?" event | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-register_event) |
| `register_person` | `Action<string, Row>` | Trial. Adds a person who stands in a room | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-register_person) |
| `register_job` | `Action<string, Row>` | Trial. Adds a job someone can give the player | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#reference-register_job) |
| `register_enemy` | `Action<string, Row>` | Adds a kind of enemy | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-an-enemy) |
| `register_card` | `Action<string, Row>` | Adds an enemy intent card | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-a-new-intent-card) |
| `register_commander` | `Action<string, string, Row, Func<Row, object>>` | Decides what enemies do each turn | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-a-commander) |
| `register_ally` | `Action<string, string, Row>` | Adds a kind of ally | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#how-to-register-an-ally) |
| `register_action` | `Action<string, string, Row, Action<Row>>` | Adds a battle button | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#buttons) |
| `register_ground` | `Action<string, string, Row>` | Adds something that lies on a tile | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#things-on-tiles) |
| `register_trait` | `Action<string, string, Row>` | Adds a rat trait | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits) |
| `register_keepsake` | `Action<string, string, Func<GameItem, bool>>` | Decides which items are kept when the player goes down | [Keep items when the player goes down](#keep-items-when-the-player-goes-down) |
| `register_carried_grid` | `Action<string, string, Func<GameInventory[]>>` | Counts a grid on armor as carried | [Count a grid on armor as carried](#count-a-grid-on-armor-as-carried) |

## Keep items when the player goes down

When the player goes down on a Night Run, everything found is lost, and without insurance so is everything they brought. Register a function and The Long Night asks it about one item at a time. Items you say yes to are sent back to the store. Available from interface version 6.

**When to use it**: your mod protects some items, for example a hidden pouch in the backpack or a locked case.

Register once, in `ModHook.OnModItemDirectoryInit`. You do not need to register again after loading a save, and nothing is written to the save.

If the pouch is an item of its own, return true for that item. Everything inside it is kept too:

```csharp
private static void KeepPouch()
{
    var keep = ModHelper.Lookup<Action<string, string, Func<GameItem, bool>>>("nightrun", "register_keepsake");
    if (keep == null) return;                            // No Long Night, or below version 6
    keep("yourmod", "pouch", item => item.identifier == "yourmod.pouch");
}
```

If the pouch is an extra grid you added to the backpack, check whether the item is in that grid. Keep `_layer` pointing at the grid in use now: set it again every time you create or find the grid. After loading a save or changing backpacks the grid is a new object. If `_layer` still points at the old one, the function always answers no, and no error is shown.

```csharp
private static GameInventory _layer;                    // The extra grid you added to the backpack. Set it again after a load or a new backpack

private static void KeepLayer()
{
    var keep = ModHelper.Lookup<Action<string, string, Func<GameItem, bool>>>("nightrun", "register_keepsake");
    if (keep == null) return;
    keep("yourmod", "layer", item => _layer != null && item.parentInventory == _layer);
}
```

### register_keepsake

```csharp
Action<string, string, Func<GameItem, bool>>
```

| Parameter | What to pass |
|---|---|
| 1st | Your mod ID |
| 2nd | A name you choose, without colons or vertical bars. Registering the same name again replaces the earlier one |
| 3rd | The function. It gets one item and returns true to keep it |

**When it is called**

- **When the player goes down**: with or without insurance, at most once per item. All items are asked about before any of them is moved, so carried items are still in their original grids. On extraction, or when the player gives up, it is not called for carried items.
- **When the premium is worked out**: for every item carried, when the objective board shows the premium and when the player pays it on departure. Items you keep, and anything inside them, do not count toward the premium.
- **When an item has been taken**: for that item, when the enemy holding it runs out of the room, or when the run ends and it has not been recovered. If you keep it, it goes back to the store however the run ends.

**Which items**: those in equipment slots, the backpack and pockets, anything inside them, items on the ground, and items taken by enemies and not recovered. Items the player brought, found or stole all count. Items left in a searched box are not asked about.

**What happens to kept items**

- They go back to the store, and a notice says where. If the store is full they go to the Temporary Storage Bay. If that is full too, they are lost. With insurance, the player's own items that are still being carried are safe anyway: they come home as usual, with no notice.
- If you keep a container, everything inside it is kept. You do not have to answer yes for each item. To keep a grid, check whether the item's `parentInventory` is that grid, as in [Keep a whole grid when the player goes down](#keep-a-whole-grid-when-the-player-goes-down).
- Stolen goods that are kept still cost reputation. When the player goes down or gives up, only the ones that were kept count.
- The number of lost items in the summary leaves out the ones that were kept.

**What the function can read**: anything on the item, such as `identifier`, its tags, `parentInventory` (the grid it is in) and `parentInventory.GetParentItem()` (the item holding it). An item taken by an enemy, or left on the ground in another room, is not in any grid, so its `parentInventory` is `null`. Check for that first.

**What the function should not do**: only look. Do not move, destroy or change items. It is called repeatedly while the premium is on screen, so keep it fast.

**If it fails**: when the function throws an exception, that item is not kept and the other items are still asked about. One line goes to the log; the same error is only logged once. Once the player turns your mod off, it is no longer called.

## Count a grid on armor as carried

Your mod adds a grid to armor, for example a magazine pouch on a vest. Once you register it, the ammo and medicine inside count the same as in the backpack. Without this, The Long Night treats them as parts fitted to the armor, and reloading cannot find them. Available from interface version 19.

**When to use it**: the grid is on an item in a gear slot, such as armor. A grid on the backpack itself already counts and does not need this.

Register once, in `ModHook.OnModItemDirectoryInit`. The function returns the grids that exist now. The Long Night calls it whenever it counts items, so you do not need to register again after a load or a change of armor:

```csharp
// Your grid on the armor worn now. Look it up every time, do not store it
private static GameInventory[] PouchGrids()
{
    var worn = ModHelper.Lookup<Func<string, GameItem>>("nightrun", "gear_item");
    var grids = new List<GameInventory>();
    if (worn == null) return grids.ToArray();            // No Long Night, or below version 19
    foreach (string slot in new[] { "nightrun_armor", "nightrun_armor2" })
    {
        GameItem armor = worn(slot);
        if (armor == null) continue;                     // Nothing worn in this slot
        GameInventory pouch = FindPouch(armor);
        if (pouch != null) grids.Add(pouch);
    }
    return grids.ToArray();
}

// Replace with your own way to tell your grid. This one looks for a 4 by 1 grid on the armor
private static GameInventory FindPouch(GameItem armor)
{
    foreach (GameGridInventory grid in GraphUtils.FindAllChildrenType<GameGridInventory>(armor))
        if (grid.GetParentItem() == armor && grid.inventoryShape.width == 4 && grid.inventoryShape.height == 1) return grid;
    return null;
}

private static void CarryPouch()
{
    var carry = ModHelper.Lookup<Action<string, string, Func<GameInventory[]>>>("nightrun", "register_carried_grid");
    if (carry == null) return;
    carry("yourmod", "pouch", PouchGrids);
}
```

### register_carried_grid

```csharp
Action<string, string, Func<GameInventory[]>>
```

| Parameter | What to pass |
|---|---|
| 1st | Your mod ID |
| 2nd | A name you choose, without colons or vertical bars. Registering the same name again replaces the earlier one |
| 3rd | The function. It returns the grids that exist now, or an empty array or `null` if there are none |

**Once registered, items in the grid**

- Count as spare ammo and are used when reloading. Medicine, food and drink can be used by double-clicking. Spare cells, key cards, 25 mm grenades, fabric, gun parts and tools all count as carried.
- Count toward the insurance premium and can be stolen by a thief. They are lost when the player goes down without insurance. To keep them, also register a [register_keepsake](#keep-items-when-the-player-goes-down) function.
- Show up in [carried](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#carried-and-use_item) in button functions, with the grid named in `grid`, and `use_item` can use them up.
- Include what is inside a box in the grid. A locked box is left out.

**After the armor is taken off**: if it goes into the backpack or a pocket, its contents still count, the same as a box in the backpack. If it goes back to the store or is gone, they do not. If a grid is returned twice, its items count once.

**The Long Night never puts items in it**: things picked up automatically go to the backpack, pockets or ground. The player drags items into your grid.

**What the function should not do**: only look for grids. Do not move, destroy or change items. It is called often, so keep it fast.

**If it fails**: when the function throws an exception, it counts as having no grids, and one line goes to the log.

### Keep a whole grid when the player goes down

Use the same function that finds the grid:

```csharp
private static void KeepArmorPouch()
{
    var keep = ModHelper.Lookup<Action<string, string, Func<GameItem, bool>>>("nightrun", "register_keepsake");
    if (keep == null) return;
    keep("yourmod", "armor_pouch", item => item.parentInventory != null && Array.IndexOf(PouchGrids(), item.parentInventory) >= 0);
}
```

### Let a grid take only some items

Set the game's own `mayInventoryAddItemFunc` on the grid. The game asks it before placing anything. If the answer is no, it tries the next place:

```csharp
private static void FilterPouch(GameInventory pouch)
{
    // Only answer yes or no. Show no message here
    pouch.mayInventoryAddItemFunc = (item, grid) => GeneralHelper.IsItemOwned(item) && item.IsGameItemType("AMMO");
}
```

**Do not show a message in this function**. As soon as the player picks an item up, the game asks every open grid, so it can highlight where the item fits. A "does not fit" message here appears for every item picked up, even when the item ends up in the backpack. Only answer yes or no.

### When to look for the grid again

- After a load: the game's own `ModHook.OnGameLoadedLate`.
- On arrival at the Night Run: the [nightrun:arrived](#nightrun-arrived) message. The ground, pockets and backpack are ready by then, and a backpack brought from the store is already in its slot.
- When armor is put on or taken off: the [nightrun:gear_changed](#nightrun-gear_changed) message.
- To see what is worn now: [gear_item](#gear_item).
- On the way home: the [nightrun:left](#nightrun-left) message. Everything in the armor, pockets and backpack is back in the store by then. Items left on the ground are not cleared yet.

The game builds the ground, pockets and backpack slot before a save is loaded, and uses the same ones for the whole game. They are not rebuilt each night. To add something to the outing window, add it once after a load.

### Identify a grid

The game itself answers these. You do not need The Long Night for them:

| To find out | Write |
|---|---|
| Whether it is the ground of an outing | `grid == EmporiumEntry.Instance.afterhourInventory`. Other night locations use the same grid; check `in_run` too if you only want the Night Run |
| Which item it is attached to | `grid.GetParentItem()`, `null` if it is not attached to an item |
| Whether the player may put items in | `GeneralHelper.MayPlayerInsertInto(grid)` |
| Whether it can be sorted | `InventorySortHelper.MaySort(grid)`, takes a `GameGridInventory` only |

### Pockets added to the outing window

A single-slot pocket (`GameSlotInventory`) added directly to `EmporiumEntry.Instance.afterhourWindow` counts as a normal pocket. You do not need to register it. The Long Night also sends its contents back to the store. A grid with more cells (`GameGridInventory`) only counts when it is attached to an item.

## Messages

The Long Night sends a message when a Night Run starts, when it ends, when the player changes gear, when an item is destroyed and when a boss prize is opened. Subscribe with the game's `ModHelper.OnMessage` in your mod's `Init`, once. Without The Long Night nothing arrives and nothing breaks.

```csharp
ModHelper.OnMessage(string listenerModId, string channel, Action<string, object> handler)
```

| Parameter | What to pass |
|---|---|
| `listenerModId` | Your own mod ID, not someone else's |
| `channel` | `"nightrun:arrived"`, `"nightrun:left"`, `"nightrun:gear_changed"`, `"nightrun:item_destroyed"` or `"nightrun:boss_prize"` |
| `handler` | The function to call. Its 1st argument is the mod that sent the message, always `nightrun`. The 2nd is the content, a `Dictionary<string, object>` |
If the player reloads and plays the trip again, the same event is sent again. Keep anything you record (tokens granted, unlocks) in the save, so it rolls back with it.

### nightrun:arrived

The player has arrived and the objective board is about to open. `in_run` is already true, and no site has been picked yet.

- **Content**: an empty dictionary.

```csharp
private static void ListenArrived()
{
    ModHelper.OnMessage("yourmod", "nightrun:arrived", (sender, payload) =>
    {
        Debug.Log("[yourmod] the Night Run begins");
    });
}
```

### nightrun:left

The player has left the Night Run. `in_run` is already false.

| Key | Type | What it is |
|---|---|---|
| `departed` | `bool` | Whether they actually set out. False if they looked at the objective board and went back |
| `location` | `string` | The ID of the site they went to, for example `nightrun.thieves_den`. An empty string when there is none |
| `stale` | `string` | Only there when the player loaded a save, quit to the menu or started a new game in the middle of a Night Run. Holds the reason in Chinese. `departed` is then always false and `location` always empty |

When `stale` is there, the trip did not end normally and the save is back to before it. Do not count it as a trip. Check only whether the key exists, not what it says.

```csharp
private static void ListenLeft()
{
    ModHelper.OnMessage("yourmod", "nightrun:left", (sender, payload) =>
    {
        var p = (Row)payload;
        if (p.ContainsKey("stale")) return;              // A save was loaded or the player quit to the menu; this trip does not count
        if (!(bool)p["departed"]) return;                // Came back from the objective board without setting out
        Debug.Log("[yourmod] back from " + p["location"]);
    });
}
```

### nightrun:gear_changed

An item was put in or taken out of a gear slot. When the player swaps items, one message says the slot is empty and the next one names the new item. Nothing is sent when the gear window closes and the items go back to the store. Do not move items in gear slots from this function. Available from interface version 19.

| Key | Type | What it is |
|---|---|---|
| `slot` | `string` | Which slot: `nightrun_left`, `nightrun_right`, `nightrun_armor`, `nightrun_armor2`, `nightrun_utility` or `nightrun_utility2` |
| `item` | `GameItem` | The item there now, or `null` if the slot is empty |

```csharp
private static void ListenGear()
{
    ModHelper.OnMessage("yourmod", "nightrun:gear_changed", (sender, payload) =>
    {
        var p = (Row)payload;
        var item = (GameItem)p["item"];                  // null when the slot is empty
        if (item != null) Debug.Log("[yourmod] " + p["slot"] + " now holds " + item.identifier);
    });
}
```

### nightrun:item_destroyed

The player pressed Destroy in the destroy window and the item is gone. One message per item: things inside a box and attachments on a gun each send their own. Nothing is sent for things left on the ground, thrown away on the way home, or lost when going down. Available from interface version 7.

| Key | Type | What it is |
|---|---|---|
| `id` | `string` | The item ID |
| `value` | `long` | The estimated value of this item alone, without what is inside it |
| `count` | `int` | How many are in the stack, 1 if it is not stacked |

- **The `value`s of the messages from one destroy add up to the estimated value in the outermost item's tooltip.** Just add them; nothing is counted twice.
- **Stacks**: the destroy slot holds only one of a stack; dragging a stack in splits one off and leaves the rest where it was, so an item put straight into the slot has `count` 1. A stack inside a box arrives with `count` above 1: `value` is the price of one, and the box's tooltip also counts only one. For the whole stack, multiply by `count`.
- **Boxes whose tooltip ignores the contents**: for boxes that come with a lock (the security crate, for example), locked or not, the tooltip value leaves out what is inside, so each thing inside has a `value` of 0.

```csharp
private static void ListenDestroyed()
{
    ModHelper.OnMessage("yourmod", "nightrun:item_destroyed", (sender, payload) =>
    {
        var p = (Row)payload;
        Debug.Log("[yourmod] destroyed " + p["id"] + ", value " + (long)p["value"] + ", count " + (int)p["count"]);
    });
}
```

### nightrun:boss_prize

The player opened the prize of a boss fight. Sent once per room or chest; nothing is sent when the roll fails or there is no prize. Available from interface version 7.

| Key | Type | What it is |
|---|---|---|
| `location` | `string` | The site ID, for example `nightrun.thieves_den` |
| `gate` | `int` | Which gate of the upper district: 0, 1 or 2. -1 at other sites |
| `item` | `string` | The item ID of the prize |

When it is sent:

- **The boss rooms of the rat storage, the scavenger camp, the thieves' den and the cartel stash**: after clearing the room and leaving it, when the loot window holding the prize opens.
- **The upper district**: when the player swipes open the prize chest outside the captain's gate. It is sent again when a later chest holds a prize.
- **Sites registered by other authors**: as in the first line. A registered site has no prize of The Long Night's own; it drops a vanilla attachment only when the player turns "custom prizes" off in the mod settings, and only then is the message sent.

```csharp
private static void ListenBossPrize()
{
    ModHelper.OnMessage("yourmod", "nightrun:boss_prize", (sender, payload) =>
    {
        var p = (Row)payload;
        Debug.Log("[yourmod] prize " + p["item"] + " at " + p["location"] + ", gate " + (int)p["gate"]);
    });
}
```

### nightrun:rules_changed

The player changed a setting that affects the numbers, and a [rules_revision](#rules_revision) you asked for really changed. From version 21.

The payload is a dictionary: `kinds` (`string[]`) lists the ones that changed. It is not sent when the game starts; compare then yourself.

```csharp
private static void ListenRules()
{
    ModHelper.OnMessage("yourmod", "nightrun:rules_changed", (sender, payload) =>
    {
        var kinds = (string[])((Row)payload)["kinds"];
        Debug.Log("[yourmod] recalculate " + string.Join(",", kinds));
    });
}
```

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for the text below. The log is in Chinese.

| Log line | Why | What to do |
|---|---|---|
| `[接口] 给别的 mod 的公开接口已挂上（版本 10）` (the public interface for other mods is ready, version 10) | The Long Night is ready. The number is the interface version | Nothing. If the line is missing, The Long Night did not load |
| `!! [接口] gun_stats 出错（只记这一次）：…` (gun_stats failed, logged only once) | Reading the item caused an error, and the query treated it as not a gun. Each function logs only its first error | Read the error that follows. Most often the gun lacks a vanilla tag |
| `[登记枪] read_config 没有这个配置：XX` (no such setting) | The name is misspelled, or this version no longer has the setting | Check upper and lower case, and fall back to your own default |
| `[登记] yourmod 的 pouch：倒下不丢的函数出错，这件当作不留：…` (the function failed, this item is not kept) | Your `register_keepsake` function threw an exception | Read the error that follows. Most often `parentInventory` was `null` and the code did not check for it |
| `[登记] yourmod:pouch：交格子的函数出错，当作没有：…` (the function failed, no grids are counted) | Your `register_carried_grid` function threw an exception | Read the error that follows. Most often a slot had no armor in it and the code did not check for that |

If your own function fails when a message arrives, the reason is in `Player.log`, two folders up. Search for `message handler on 'nightrun:`.

Nothing in the log, but something is off:

| What you see | Why |
|---|---|
| `Lookup` is always `null` | See [the table above](#what-it-means-when-lookup-returns-null) |
| `InvalidCastException` | A value from the dictionary was cast to the wrong type. Use the type in the table. `suppressed`, for example, is an `int`, not a `bool` |
| `cannot subscribe for` | `listenerModId` is not your own mod ID |

# Log Messages

When a registration has no effect, or something is wrong during a Night Run, The Long Night writes the reason to its log. This page shows how to find the line and which page explains the fix.

## Open the log

The Long Night's log is here. Open it in Notepad:

```text
%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt
```

- It is rewritten every time the game starts and only covers the latest session.
- To read it while the game is running, switch away from the game window first. The newest lines are written at that moment.
- The log is in Chinese, even when the game is in English. The tables in this guide give the English meaning of each line.
- `Player.log`, two folders up, is the game's own log. Look there if your mod did not load or an item failed to create.

## What to search for

Search for your mod ID first, for example `yourmod`. Then look at the word in square brackets:

| In brackets | What it is about | Page |
|---|---|---|
| `[登记枪]` | Registering a gun | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#troubleshooting) |
| `[登记模式]` | Fire modes | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md#troubleshooting) |
| `[登记]` | Modifiers, states and moments, and functions that failed while running, commanders included | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#troubleshooting) |
| `[登记]` with `倒下不丢的函数` | A `register_keepsake` function threw an exception | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |
| `[登记]` with `交格子的函数` | A `register_carried_grid` function threw an exception | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |
| `[登记] 射击模式` | A fire function threw an exception | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md#troubleshooting) |
| `[地点登记]` | Registering a site | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[敌人登记]`, `[意图卡登记]` | Registering enemies and intent cards | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-an-enemy) |
| `[指挥]` | An order to an enemy was not followed | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#when-a-commander-goes-wrong) |
| `[友方]`, `[友方登记]` | A step an ally wanted to take was not done, or a picture is missing | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#troubleshooting) |
| `[登记]` and your site ID | A site function threw an exception | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[环境音]` | A site's background sound has a wrong name or a missing file | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[投掷物]` | Throwable tags | [Melee, Plates and Throwables](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Melee,_Plates_and_Throwables.md#troubleshooting) |
| `[接口]` | A query failed | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |

Mistakes in tags on melee weapons, armor plates, and most guns and ammo are not logged. Use the Troubleshooting section of each page.

## How to read a line

```text
[登记模式] yourmod.two_shots：没有 fixed_shot 这一栏，不收
```

From left to right: the kind of registration, the ID, what is wrong, and what The Long Night did about it. This one says "no field named fixed_shot, refused". The correct name is `fixed_shots`.

The end of the line tells you what happened:

| End of the line | Meaning |
|---|---|
| `不收` (refused) | The thing named before it was not registered. If that is a field, the other fields still count; if it is the whole entry, none of it does |
| `丢掉`, `不看它`, `不管它` (dropped, ignored) | Only this item is missing. The rest still counts |
| `按 8 算`, `照 100 算` (treated as 8, as 100) | The number was out of range and was replaced with the nearest limit |
| `这间房剩下的不叫它` (not called again in this room) | The function threw an exception. It is off in this room and back in the next |

## The log says nothing

Then your registration code did not run, or it did not get The Long Night's function. Check from top to bottom:

1. Does the log have `[接口] 给别的 mod 的公开接口已挂上（版本 6）` (public interface ready, version 6)? If not, The Long Night is not activated. If the version is below 3, it is too old. Registering enemies and intent cards needs 4; commanders, allies and buttons need 6.
2. Is your mod activated under "Mods" in the main menu? The game has to be restarted after activating it.
3. Is the `.dll` in the `Mods` folder the one you just built?
4. Is the registration inside `ModHook.OnModItemDirectoryInit`? In `Init`, The Long Night may not be loaded yet.
5. Is the type in the angle brackets of `Lookup` exactly the one in this guide? If anything differs you get `null`, with no error.

For 4 and 5, one line of logging tells you which it is:

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
Debug.Log("[yourmod] register_gun: " + (gun != null));    // goes to Player.log
```

`True` means you have the function, `False` means you do not, and no line at all means the code did not run.

## Still stuck

Ask in the [guide thread](https://steamcommunity.com/workshop/filedetails/discussion/3844631228/574934781721234290/) or on [Discord](https://discord.gg/9dgCnWkU8Y). Attach `probe_latest.txt` and the code of your registration.

# Versions and Requests

Which names will stay the same, what is not possible yet, and how to ask for something that is missing.

## Names that will not change

We only add to these. Nothing is removed or renamed:

- The tags in this guide, such as `nightrun.gun_class`.
- The names of the register and query functions, and the fields a registration takes.
- The names of the messages and the keys inside them.
- The four loot tables The Long Night adds to the vanilla loot tables: `nightrun.rat_storage`, `nightrun.scav_camp`, `nightrun.thieves_den` and `nightrun.cartel_stash`. Their contents change with balance.
- The window names of the Night Run gear slots: `nightrun_left`, `nightrun_right`, `nightrun_armor`, `nightrun_armor2`, `nightrun_utility` and `nightrun_utility2`.
- The item tag `nightrun.kills`, see [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md).

These will change, so do not use them:

- `nightrun.` tags and window names that this guide does not mention. Do not read or write them.
- `nightrun.loot_grenade_25` and `nightrun.loot_used_casing` in the loot tables. They are placeholders, not items, and cannot be spawned.
- The Long Night's own methods. A patch on them, or a direct reference to `NightRun.dll`, may break in the next update.

Numbers change with balance. The in-game tooltip is always current. To read the numbers from code, use `gun_stats`.

## Interface version

`api_version` returns the interface version. It goes up by one when functions or fields are added. Check it before you use something new, as shown in [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md).

| Interface version | The Long Night | What was added |
|---|---|---|
| 1 | 0.3.1 | Queries such as `is_gun`, `gun_stats` and `item_tooltip`, and two messages |
| 3 | 0.3.7 | Registering guns, fire modes, modifiers, states, moments and sites. Version 2 was never released on its own; everything in it is part of this one |
| 4 | 0.3.7.1 | Registering enemies and intent cards; `legend` on a site, and enemies in `people`; the `card_played` moment |
| 6 | 0.3.8 | `register_commander`: your code decides how enemies fight each turn. `register_keepsake`: decide which items are kept when the player goes down. `register_ally` and `register_action`: allies and buttons. The `place`, `take_back`, `strike` and `shift` actions; `who` on moments; `ally`, `ours` and `all` on modifiers; lists of integers in states. Version 5 was never released on its own; everything in it is part of this one |
| 7 | 0.3.9 | Two messages: `nightrun:item_destroyed` (an item was destroyed) and `nightrun:boss_prize` (a boss prize was opened); the `strike_line`, `strike_blast` and `drop_item` actions; `line` and `blast` to ask about tiles in functions such as a button's `cells` |
| 8 | 0.3.10 | Things on tiles: `register_ground`, the `lay` and `lift` actions, `ground` and `can_lay`; `start` and `over` on `strike_line` and `line` |
| 9 | 0.3.10 | The `play` action; `target` for enemy commanders; `was` on a site; `trip_get` and `trip_set` in button and moment functions. The `break_attack` action: stops an enemy's attack for this round while they still move, flee and heal. The `fired`, `reloaded` and `hurt` moments; `gun`, which tells one gun from another; `gun` for `on` in `register_state`. `on` of a button also takes `box`, `cell` and `unit`, with the new `at` field. `carried` lists what the hero carries, `use_item` uses up an item or some of its uses. `look` in `register_gun` changes the picture drawn in hand to match this one gun's rounds, mode and states. A new `pierce` field in `register_gun` |
| 10 | 0.3.10 | Allies: the `next_to` adjacency question; `register_trait` and `trait_fields` register rat traits, `traits_of` and `set_traits` read and write them, see [Give rats new traits](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits); Sites (trial): `zones` with `name`, `color` and `loot`; `name`, `zone`, `vault`, `never_blocks`, the `stop` kind and `events` on stations; `entry_exit` and `shortcut_after` on maps; `send_home` on layouts. The `arrive` and `room_done` moments; the `absent`, `complete`, `route_note`, `no_challenge`, `let_go`, `people`, `notice`, `not_theft` and `send_home` actions, where those that change a room also work in `arrive` with a `room`; `spotted` and `masked` in `ctx`, `entered` in `rooms`. `register_event` and `event_fields` register an event on the route. `register_person` and `person_fields` register a person to talk to, brought in by `people` on a station, `people_at` in a layout and `set_people` in `depart`. `register_job` and `job_fields` register a job; `jobs` on a site and `set_jobs` in `depart` set how many people offer one tonight; the `job_info`, `job_step`, `job_keep` and `job_drop` actions; `jobs` in the `ctx` of a person. `tiles` on zones; `card_text` and `special` on stations; `kind` and `hostile` in `look`. `theft_seen` and `steal` in buttons and moments. `add_rep` also works in `arrive`, `room_done` and battle, added when the trip is settled. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md). Trial: `tall` for `form` in `register_ground`, with the new `avoid`, `topple`, `width`, `sturdy` and `bleed` fields, and `picture` on a `patch`; things on tiles in the `legend` of a site; `neutral` for `attitude` of an enemy, with the new `pack`, `guard`, `rout_pct`, `head`, `carries` and `runs_when_alerted` fields and `guard_at` in a layout; `on_hit` of `register_ally`; the `dropped` moment and the `turn_hostile` action; `register_locked_box`, locked boxes in the `legend` of a site and the `locked_box` action. Trial: the `show_dialog`, `cash`, `pay`, `earn`, `take_item`, `give_item` and `draw_loot` actions, plus `carried` in `arrive` and `room_done` of sites, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial); the `open_trade` and `open_handover` actions (with `worth_pct` and `stolen`), see [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial) |
| 11 | 0.3.10.1 | A new `stolen_line` field in `open_handover`: what they say when refusing something stolen from this site |
| 12 | 0.3.10.2 | `ground_fields` lists the fields `register_ground` takes; upgrade trees and turret parts: `register_upgrade_tree`, `register_upgrade`, `register_board_piece`, `register_turret_part`, see [Upgrade Trees and Turret Parts](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Upgrade_Trees_and_Turret_Parts.md); allies: `fallen` of `heal`, action `mend_armor`, acting while going down, `say` of `strike` and `strike_line`, `ap`, `stunned` and `armor_dur` in `look`, `sounds` and `down_head` of `register_ally`; 0.4.0 (trial): `left`, `middle` and `right` for `place` of `register_action` |
| 13 | 0.3.10.2 | Sites: every field used by The Long Night's own five sites is open. Ambushes (`ambush`), themed rooms (`themes`, `box_kinds`), people who change places (`spots`, `watch_sets`), people placed by budget (`budget`), the first-clear `prize`, `challenges` and `tonight` for some sites, `unlock`, `bring`, `house_rule`, `alert_order` and more; numbers can be `"config:Name"`; card doors, shutters, machines, shelves and back doors in layouts; five new kinds of people. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#ambushes-themed-rooms-and-people-who-move-around) |
| 14 | 0.4.0 | Buttons in the challenge window: `register_challenge_button`, `challenge_button_fields`. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#buttons-in-the-challenge-window); Alert and Stamina: modifiers `alert_gain` and `stamina_gain`, action `add_stamina`, `alert` and `alert_max` in `look`, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| 15 | 0.4.0 | Hold-W explanations: `register_ponder`, `ponder_fields`, `ponder` in `ctx`. See [Ponder](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Ponder.md) |
| 16 | 0.4.0 | Trial. Animated figures and your own motions: `register_body`, `register_motion`, `register_skeleton` with `body_fields`, `motion_fields`, `skeleton_fields`; `body` for enemies, allies and people at stations; `motion` in the `play` action; body size of enemies and allies, `body_width` and `body_height`. See [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md) |
| 17 | 0.4.0 | Views: `camera` for fire modes and buttons, `keeps_target` for buttons; `register_solid`, `solid_fields`: give your boxes and barrels thickness when the view is low, see [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#boxes-and-barrels-in-the-low-view); trial: `desc` of `register_ground`, an extra line when the mouse is over the thing |
| 18 | 0.4.1 | Tonight's events `register_tonight` and challenges `register_challenge`, see [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#events-for-tonight); elite affixes `register_elite_affix` and `affix` of an enemy, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#elite-affixes); utility slot items `register_slot_item`, `only` of `break_attack`, `bleeding` of a person and the `cleared` moment, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#items-for-the-utility-slots) |
| 19 | 0.4.1 | Grids on armor that count as carried: `register_carried_grid`, and `grid` in `carried`; `gear_item` returns the item in a gear slot; the `nightrun:gear_changed` message. See [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#count-a-grid-on-armor-as-carried) |
| 20 | 0.4.2 | The `cells` stat has a new way, `my_step`: the steps before and after Point-Blank, and free tiles. See [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| 21 | 0.4.3 | Refit previews and part queries: `preview_gun_stats`, `can_fit_attachment`, `attachment_definition`, `rules_revision`, the `nightrun:rules_changed` message, and `slots` in `gun_stats`. See [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#preview-a-refit-nothing-is-changed). The camp's order list: `register_camp_order`, `camp_order_fields`, `camp_orders`; `options` of a person can be a function, and a button can set `first`; dialog button text can show an item's name. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#add-to-the-camp-order-list); `cover_search` of utility slot items (searchable cover), see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#items-for-the-utility-slots) |

Tags do not depend on the interface version:

| Tag | Available from |
|---|---|
| Revolver feed, `nightrun.gun_revolver_feed` | 0.3.2 |
| Multi-barrel guns, `nightrun.gun_barrels`, and throwables, `nightrun.throw` | 0.3.3 |
| Attachment effects, `nightrun.part_fx`; linking melee weapons, `nightrun.melee_link` | 0.4.3 |

## Not possible yet

| Goal | Today |
|---|---|
| Place your enemies in The Long Night's own sites, or change the numbers of its own enemies | Not yet. You can place them in your own sites, and decide how its own enemies fight each turn, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) |
| A new caliber whose damage changes in steps with distance | Not yet. You can set one damage number, the optimal range, and the falloff |
| Set the armor piercing of one caliber | Not yet. It follows the group the caliber falls into, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Enemy guns that use your new caliber | Not yet. `pool_base` only takes built-in calibers, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#how-attachments-work) |
| Have your gun turn up in Night Run boxes | Not yet at The Long Night's own sites. Your own [site](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) can list a gun in its loot |

If you need one of these, ask for it as shown below.

## Request something new

If the interface cannot do what you want, tell me and I will look at adding it. Reply in the [guide thread](https://steamcommunity.com/workshop/filedetails/discussion/3844631228/574934781721234290/) on the Workshop, or find me on [Discord](https://discord.gg/9dgCnWkU8Y).

- Requests that other mods can use too come first. Something only one mod needs is case by case, with no promises.
- What you ask for is split into functions that other mods can use too, so the names and usage may differ from your request. Check the guide once they are done.
- Anything added goes into this guide, and its name will not change after that.
- I cannot add everything, or say when something will be ready. If I cannot add it, I will tell you why.

These details make a request quickest to add:

| What to write | Why |
|---|---|
| Your mod: name, mod ID, Workshop link | To try the new function with it |
| What the player will see | Sometimes an existing function already does it |
| What is blocking you: what you tried and what is missing | So that the new function is enough |
| The function you want: when it calls you, what it gives you, what you need to do | It decides the name and the fields |
| Special cases | For example a full box, loading a save, or whether previews should call you |

### Sample request

The mod and the numbers are made up. `box_opened` and `add_item` do not exist today.

```text
[Interface request] Call my function when a box is searched

Mod: Scrap Finder, ID scrapfinder, Workshop link ...

What the player will see:
While carrying a Metal Detector, each box searched has a 10% chance of one extra metal part.

What is blocking me:
register_moment has no moment for searching a box. I tried stepped, but it only tells me which tile the player is on, not whether a box was opened.

The function I want:
A new register_moment moment, box_opened, called once when the player first searches a box.
ctx gives me: the box position x, y and the kind of box.
I need to: roll a chance (the existing roll works) and add an item to that box with add_item (item ID, count).

Special cases:
If the box is full, add nothing. Closing and reopening the same box does not call it again. Mouse previews do not call it.
```

## Other notes

- **Compatibility written for one specific mod** is maintained case by case, with no promises. Today that covers cell swapping for Vanilla Gun Expansion's energy guns, Diet Needs, Abyssal Halo Station: Transit Quota, and Probably Stolen: Claims & Uprisings.
- **Lin Heavy Industries** is The Long Night's exclusive partner mod. Its guns' Night Run numbers and special effects are worked out with its author.
- **Translations**: a translation mod can add other languages to The Long Night. See [TRANSLATING.md](https://raw.githubusercontent.com/Eric-szh/nightrun/main/TRANSLATING.md).
- **The backpack window**: The Long Night places it during a Night Run. Once another mod has moved it three times, The Long Night stops placing it until the Night Run gear window closes.

# Sample mod source

## SampleMod.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <!--
    编译 | Build:  dotnet build -c Release
    游戏不在默认位置就加 | If the game is elsewhere, add:  -p:Game="D:\SteamLibrary\steamapps\common\Probably Stolen"
    编好的整个模组在 build\ | The finished mod is in build\
  -->
  <PropertyGroup>
    <Game>C:\Program Files (x86)\Steam\steamapps\common\Probably Stolen</Game>
    <GameManaged>$(Game)\Probably Stolen_Data\Managed</GameManaged>
    <TargetFramework>netstandard2.1</TargetFramework>
    <AssemblyName>YourMod</AssemblyName>
    <RootNamespace>YourMod</RootNamespace>
    <LangVersion>8.0</LangVersion>
    <Nullable>disable</Nullable>
    <DebugType>none</DebugType>
    <GenerateDependencyFile>false</GenerateDependencyFile>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <OutputPath>build\</OutputPath>
  </PropertyGroup>

  <!-- 只引用游戏自带的程序集，不引用长夜的 | Only the game's own assemblies, not The Long Night's -->
  <ItemGroup>
    <Reference Include="Assembly-CSharp"><HintPath>$(GameManaged)\Assembly-CSharp.dll</HintPath><Private>false</Private></Reference>
    <Reference Include="UnityEngine"><HintPath>$(GameManaged)\UnityEngine.dll</HintPath><Private>false</Private></Reference>
    <Reference Include="UnityEngine.CoreModule"><HintPath>$(GameManaged)\UnityEngine.CoreModule.dll</HintPath><Private>false</Private></Reference>
  </ItemGroup>

  <ItemGroup>
    <None Include="manifest.xml" CopyToOutputDirectory="PreserveNewest" />
    <None Include="Localization\*.csv" CopyToOutputDirectory="PreserveNewest" />
    <None Include="Textures\Items\*.png" CopyToOutputDirectory="PreserveNewest" />
    <None Include="Sounds\*" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

</Project>
```

## manifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<Manifest>
  <ID>yourmod</ID>
  <Name>The Long Night Sample Mod</Name>
  <Author>you</Author>
  <ModVersion>1.0</ModVersion>
  <Description>One gun, one fire mode and one night site for Probably Stolen: The Long Night.</Description>
  <GameVersions>
    <Version>1.0</Version>
  </GameVersions>
  <Prerequisites />
  <Assemblies>
    <Assembly>YourMod.dll</Assembly>
  </Assemblies>
  <Capabilities />
</Manifest>
```

## SampleMod.cs

```csharp
using System;
using NightRunSample;
using UnityEngine;

namespace YourMod
{
    /// <summary>
    /// 模组的入口。物品和登记都放在 ModHook.OnModItemDirectoryInit 里：开游戏后第一次进店时跑一次。
    /// The entry point. Items and registrations go in ModHook.OnModItemDirectoryInit, which runs once, the first time a store loads.
    /// </summary>
    public class SampleMod : IMod
    {
        public void Init(ModManifest manifest)
        {
            ModHook.OnModItemDirectoryInit += Register;
            // TestGun.PutInStore();    // 试枪用：读档后往店里放一把 | For testing: puts one in your store after loading
            // GuideUpgrade.PutDrillInStore();    // 试升级树用 | For trying the upgrade tree
        }

        public void OnEnable() { }
        public void OnDisable() { }

        private static void Register(ModItemDirectory dir)
        {
            if (dir == null) return;
            dir.Add("yourmod.sealed_parcel", Parcel);
            dir.Add("yourmod.rangefinder", Rangefinder);
            SampleGun.Register(dir);
            dir.Add("yourmod.drill", GuideUpgrade.Drill);
            dir.Add("yourmod.spare_cap", GuideUpgrade.Cap);
            dir.Add("yourmod.scrap_plate", GuideUpgrade.Scrap);
            dir.Add("yourmod.buzzer", GuideUpgrade.Buzzer);

            // 没装长夜，或者版本太旧，Lookup 返回 null | Lookup returns null without The Long Night, or with an old version
            Func<string, object> nightrun = name => ModHelper.Lookup<Delegate>("nightrun", name);
            if (nightrun("register_site") == null || nightrun("register_site_moment") == null) { Debug.Log("[yourmod] The Long Night (interface version 3) not found"); return; }
            if (nightrun("register_enemy") == null || nightrun("register_card") == null) { Debug.Log("[yourmod] The Long Night interface version 4 not found"); return; }
            GuideFigure.Register(nightrun);   // 接口版本 16，旧版它自己不登记 | Interface version 16; does nothing on older versions
            GuideFoe.Register(nightrun);
            GuideSite.Register(nightrun);
            GuideChallengeButton.Register(nightrun);   // 接口版本 14，旧版它自己不登记 | Interface version 14; does nothing on older versions
            GuideAlly.Register(nightrun);
            GuideGround.RegisterStack(nightrun);
            GuideGround.Register(nightrun);   // 旧版没有 register_ground，它自己不登记 | Does nothing on older versions
            GuideSupport.Register(nightrun);   // 接口版本 7，旧版它自己不登记 | Interface version 7; does nothing on older versions
            GuideSupport.RegisterExtras(nightrun);
            GuideRats.Register(nightrun);   // 接口版本 10，旧版它自己不登记 | Interface version 10; does nothing on older versions
            GuideUpgrade.Register(nightrun);   // 接口版本 12，旧版它自己不登记 | Interface version 12; does nothing on older versions
            GuideNight.Register(nightrun);   // 接口版本 18，旧版它自己不登记 | Interface version 18; does nothing on older versions
            GuidePonder.Register(nightrun);   // 接口版本 15，旧版它自己不登记 | Interface version 15; does nothing on older versions
        }

        /// <summary>那个地点的货里有一件自己的物品 | The site's loot includes one item of our own</summary>
        private static GameItem Parcel()
        {
            GameItem item = ItemDirectory.CreateEmptyItem("yourmod.sealed_parcel");
            item.SetSpriteAndShape("Items/items_misc", "manual1");
            item.name = ModHelper.GetLocalized("yourmod", "parcel_name");
            item.SetValue(45);
            return item;
        }

        /// <summary>放进辅助格的测距仪，效果在 GuideNight.cs | The rangefinder for the utility slot; its effect is in GuideNight.cs</summary>
        private static GameItem Rangefinder()
        {
            GameItem item = ItemDirectory.CreateEmptyItem("yourmod.rangefinder");
            item.SetSpriteAndShapeFromMod("yourmod", "spare_cap");   // 借用备用电容的图 | Borrows the spare capacitor's picture
            item.name = ModHelper.GetLocalized("yourmod", "rangefinder_name");
            item.SetValue(90);
            return item;
        }
    }
}
```

## SampleGun.cs

```csharp
using System;
using System.Collections.Generic;
using NightRunBuiltIn;
using Row = System.Collections.Generic.Dictionary<string, object>;

namespace YourMod
{
    /// <summary>
    /// 一把 7.62 步枪，带一档自己写的射击模式。敌人也会带着它，打赢了能缴获。
    /// A 7.62 rifle with a fire mode of its own. Enemies carry it too, so you can take one from them.
    /// </summary>
    internal static class SampleGun
    {
        private const string Rifle = "yourmod.rifle", Tap = "yourmod.tap";
        // 火力、精准度、后坐力控制、可靠性、人机工效、风格 | firepower, accuracy, recoil control, reliability, ergonomics, style
        private static readonly int[] Stats = { 90, 70, 60, 90, 50, 40 };

        public static void Register(ModItemDirectory dir)
        {
            dir.Add(Rifle, Create);

            // 先登模式，再把它的 id 写进枪的 modes | Register the mode, then list its id in the gun's modes
            var mode = ModHelper.Lookup<Action<string, string, Row, Action<Row>>>("nightrun", "register_fire_mode");
            var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
            if (mode == null || gun == null) return;
            mode("yourmod", Tap, new Row
            {
                { "name_key", "yourmod.tap" }, { "label_key", "yourmod.tap" }, { "tip_key", "yourmod.tap_tip" }, { "icon", "tap" }, { "ap", 3 }, { "min_shots", 2 },
            }, DoubleTap);
            gun(Rifle, new Row
            {
                { "source", "yourmod" },
                { "gun_class", "rifle" },
                { "one_hand", false },
                { "damage_pct", 110 },
                { "modes", new[] { "Single", Tap } },     // 连发总有，不用写 | Burst is always there
                { "pool_base", new Row                    // 敌人拿的那把 | The one enemies carry
                    {
                        { "caliber", 762 },
                        { "stats", Stats },
                        { "slots", new[] { "Rail", "Magazine" } },
                    }
                },
            });
        }

        /// <summary>
        /// 先打两发：第一发打倒了人，第二发换给离你最近的人；两发都没打倒，有三成几率再补一枪。
        /// Two shots. If the first downs the target, the second goes to the nearest enemy; if neither does, 30% for one more.
        /// </summary>
        private static void DoubleTap(Row raw)
        {
            var x = new FireContext(raw);
            if (x.Pull(2) == 0) return;
            bool down = x.Read(x.Shoot(x.Aim)).Down;
            int next = down ? Nearest(x) : -1;
            if (!down) down = x.Read(x.Shoot(x.Aim)).Down;
            else if (next >= 0) x.Shoot(next);
            if (!down && x.Roll(300) && x.Pull(1) > 0) x.Shoot(x.Aim);
        }

        private static int Nearest(FireContext x)
        {
            int best = -1, near = 9999;
            foreach (Row u in x.Look())
            {
                if ((bool)u["ours"] || (bool)u["down"]) continue;
                object hostile;
                if (u.TryGetValue("hostile", out hostile) && !(bool)hostile) continue;   // 没翻脸的不打，打中立者要扣声望 | leave the calm ones alone; shooting a neutral costs standing
                int dx = (int)u["x"] - (int)x.Shooter["x"], dy = (int)u["y"] - (int)x.Shooter["y"], d = dx * dx + dy * dy;
                if (d < near) { near = d; best = (int)u["id"]; }
            }
            return best;
        }

        /// <summary>照原版的办法造一把枪，长夜没启用时它就是一把普通的枪 | An ordinary vanilla gun; it works without The Long Night</summary>
        private static GameItem Create()
        {
            // 改枪窗口：能拖、居中、最少 5 格宽。Item1 窗口，Item2 枪托，Item3 导轨，Item4 弹匣，Item5 下挂，Item6 枪管，Item7 到 Item9 特殊
            // The modding window: draggable, centered, at least 5 wide. Item1 window, Item2 stock, Item3 rail, Item4 magazine, Item5 underbarrel, Item6 barrel, Item7 to Item9 special
            var window = GunModHelper.CreateGunModWindow(true, true, 5);
            GameItem item = ItemDirectory.CreateEmptyItem(Rifle);
            item.SetContentWindow(window.Item1);
            item.SetSpriteAndShape("Items/items_misc", "manual1");     // 换成你自己的图 | Use your own sprite here
            item.name = ModHelper.GetLocalized("yourmod", "rifle_name");
            item.SetGameItemType("WEAPON");
            item.SetGameItemType("FIREARM");
            AudioHelper.InitGun(item);
            // 火力、风格、可靠性、后坐力控制、人机工效、精准度、口径、可修复性、能不能改装 | firepower, style, reliability, recoil, ergonomics, accuracy, caliber, repairability, moddable
            GunHelper.InitGun(item, Stats[0], Stats[5], Stats[3], Stats[2], Stats[4], Stats[1], 762, 100, true);
            GunModHelper.EnableRailSlot(window.Item3);
            GunModHelper.EnableMagazineSlot(window.Item4, "pistol_reload");     // 换弹匣的声音 | The reload sound
            item.SetValue(300);
            GunHelper.SetEquipmentCondition(item, ItemFeatureList.EquipmentCondition.Good);
            return item;
        }
    }
}
```

## GuideSite.cs

```csharp
using System;
using System.Collections.Generic;
using Row = System.Collections.Generic.Dictionary<string, object>;

namespace NightRunSample
{
    /// <summary>
    /// 一个最小的夜行地点：一张图三站、两张布局、三个函数。和《附属模组指南》“地点”一页的例子是同一份。
    /// The smallest useful night site: one map with three stations, two layouts, three functions. Same code as the example in the guide.
    /// </summary>
    public static class GuideSite
    {
        public const string ModId = "yourmod", SiteId = ModId + ".depot";

        // 指南的例子从这里开始 | The guide's example starts here
        // [site_texts]
        static Row Depot()
        {
            return new Row
            {
                { "source", "yourmod" },              // 你的模组 ID | your mod ID
                { "name", "yourmod:depot_name" },     // 字都写"模组 ID:字表键" | text is always "mod ID:localization key"
                { "who", "yourmod:depot_who" },
                { "dangers", "yourmod:depot_dangers" },
                { "loot_text", "yourmod:depot_loot" },
                { "story", "yourmod:depot_story" },
                { "picture", "yourmod:depot_card" },  // Textures/Items/depot_card.png
                { "ambience", "yourmod:hum" },        // Sounds/hum.ogg
                { "tier", 0 },
                { "people", "scavengers" },
        // [/site_texts]
                // [site_map]
                { "maps", new[] { new Row
                    {
                        { "id", "main" },
                        // 入口 -> 0 清场 -> 1 休整 -> 2 取货（核心）-> 撤离点 | entry -> 0 clear -> 1 rest -> 2 fetch (core) -> exit
                        { "stations", new[]
                            {
                                new Row { { "col", 1 }, { "row", 1 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                                new Row { { "col", 2 }, { "row", 1 }, { "kind", "rest" } },
                                new Row { { "col", 3 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
                            }
                        },
                        { "entries", new[] { new[] { 0, 1 } } },
                        { "exits", new[] { new Row { { "col", 4 }, { "row", 1 }, { "goods", "parts" } } } },
                        { "links", new[]
                            {
                                new Row { { "a", "E0" }, { "b", 0 } },
                                new Row { { "a", 0 }, { "b", 1 } },
                                new Row { { "a", 1 }, { "b", 2 } },
                                new Row { { "a", 2 }, { "b", "X0" } },
                            }
                        },
                    } }
                },
                // [/site_map]
                // [site_rooms]
                { "rooms", new Row
                    {
                        { "yard", new[] { new Row { { "map", new[]
                            {
                                "..........C",
                                "..h...w....",
                                "P.........E",
                                "....h..s...",
                                "...........",
                            } } } }
                        },
                        { "store", new[] { new Row { { "map", new[]
                            {
                                "......#...",
                                "..h...D..M",
                                "P.....#...",
                                "....s.#..C",
                                "......#...",
                            } } } }
                        },
                    }
                },
                // [/site_rooms]
                // [site_loot]
                { "loot", new Row
                    {
                        { "common", new Dictionary<string, int> { { "screwdriver", 30 }, { "wire", 20 }, { "yourmod.sealed_parcel", 20 } } },
                        { "good", new Dictionary<string, int> { { "metal_ingot", 20 }, { "common_medical", 20 } } },
                        { "hot", new Dictionary<string, int> { { "surgery_tool", 10 } } },
                        { "jackpot", new Dictionary<string, int> { { "portable_water_purifier", 1 } } },
                        { "classes", new Row
                            {
                                { "parts", new Row { { "name", "yourmod:goods_parts" }, { "items", new[] { "screwdriver", "wire", "metal_ingot" } } } },
                            }
                        },
                        { "prices", new Dictionary<string, int> { { "yourmod.sealed_parcel", 45 } } },   // 你自己的物品要写价 | your own items need a price
                    }
                },
            };
        }
                // [/site_loot]

        // [site_depart]
        // 出发：抽一间多两个人，记下是哪间 | On departure: pick a room, add two people, remember which
        static void Depart(Row ctx)
        {
            var open = new List<int>();
            foreach (Row room in (Row[])ctx["rooms"]) if ((string)room["kind"] != "rest") open.Add((int)room["id"]);
            int id = open[(int)Do(ctx, "pick", new Row { { "n", open.Count } })["at"]];
            Do(ctx, "extra_people", new Row { { "room", id }, { "n", 2 } });
            Do(ctx, "trip_set", new Row { { "name", "guarded" }, { "value", id + 1 } });   // 没写过是 0，所以存 id + 1 | unset reads as 0, so store id + 1
        }
        // [/site_depart]

        // [site_room_setup]
        // 进房前：那一间停电 | Before a room: cut the power in that one
        static void RoomSetup(Row ctx)
        {
            int guarded = (int)Do(ctx, "trip_get", new Row { { "name", "guarded" } })["value"] - 1;
            if ((int)((Row)ctx["room"])["id"] == guarded) Do(ctx, "dark", null);
        }
        // [/site_room_setup]

        // [site_trip_end]
        // 一趟结束：走出去的加 1 点下层区声望 | End of the trip: walking out gives 1 standing with the lower levels
        static void TripEnd(Row ctx)
        {
            if ((string)ctx["way"] == "left") Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 1 }, { "name", "yourmod:depot_thanks" } });
        }
        // [/site_trip_end]

        // [site_button]
        // 喊话：一趟一次 | Call out: once per trip
        static void Radio(Row ctx)
        {
            if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.radio" } })["value"] == 1) { Do(ctx, "refuse", new Row()); return; }
            Do(ctx, "trip_set", new Row { { "name", "yourmod.radio" }, { "value", 1 } });
            Do(ctx, "play", new Row { { "sound", "radio" } });   // 换成你模组里声音的名字 | use the name of a sound in your mod
        }
        // [/site_button]

        // [site_do]
        static Row Do(Row ctx, string act, Row args) { return ((Func<Row, Row>)ctx[act])(args); }
        // [/site_do]
        // 指南的例子到这里 | The guide's example ends here

        /// <summary>lookup 就是 name => ModHelper.Lookup&lt;Delegate&gt;("nightrun", name) | Called from SampleMod.cs</summary>
        public static void Register(Func<string, object> lookup)
        {
            Row depot = Depot();
            GuideFoe.PutInYard(depot);   // 指南“敌人”一页的第 3 步；没做敌人就删掉这一行 | Step 3 of the Enemies page; delete this line if you have no enemy
            ((Action<string, Row>)lookup("register_site"))(SiteId, depot);
            var moment = (Action<string, string, string, string, Row, Action<Row>>)lookup("register_site_moment");
            moment(ModId, "guard", SiteId, "depart", null, Depart);
            moment(ModId, "power", SiteId, "room_setup", null, RoomSetup);
            moment(ModId, "thanks", SiteId, "trip_end", null, TripEnd);
            var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;   // 旧版没有 | older versions lack it
            if (action != null) action(ModId, "radio", new Row { { "name", "yourmod:radio_name" }, { "desc", "yourmod:radio_desc" }, { "ap", 1 } }, Radio);
        }
    }
}
```

## FireContext.cs

```csharp
using System;
using System.Collections.Generic;

namespace NightRunBuiltIn
{
    /// <summary>
    /// 开火函数的帮手：把传进来的那份字典包成好写的几个方法。只用 .NET 自带的类型，别的作者整份抄进自己的工程就能用。
    /// 目标可以是人的编号，也可以直接写 Aim（玩家点的那个）。别吞掉 NightRunStop 那种异常：框架靠它停住转个没完的循环。
    /// Helper for fire functions: wraps the dictionary you are given. Built-in .NET types only, so copy the whole file into your project.
    /// A target is a unit id, or Aim (what the player picked). Do not swallow exceptions around these calls: the game stops runaway loops with one.
    /// </summary>
    public sealed class FireContext
    {
        /// <summary>一发（或整下开一次）的结果 | What one shot (or one whole blast) did</summary>
        public struct Result
        {
            /// <summary>fired 打出、held 停火、dud 哑了、jammed 卡了、empty 空了、unreachable 打不到、done 这一下打完了 | fired, held back, dud, jammed, empty, unreachable, or done (no shots left in this pull)</summary>
            public string Fired;
            /// <summary>实际打的谁，−1 没有；掉了几点血 | Who it went to, -1 for nobody; HP lost</summary>
            public int At, Damage;
            public bool Hit, Down;
        }

        private readonly Dictionary<string, object> _c;
        public FireContext(Dictionary<string, object> c) { _c = c; }

        /// <summary>长夜照这把枪算的一下打几发 | Shots per action the game works out for this gun</summary>
        public int Shots { get { return (int)_c["shots"]; } }
        /// <summary>是在算预告还是真打。两边要做一样的动作，它只给写日志、记自己的统计用 | Forecast or the real shot. Do the same actions either way; use it only for your own logs or counters</summary>
        public bool Preview { get { return (bool)_c["preview"]; } }
        /// <summary>打法：bullets 一颗颗子弹，pellets 霰弹，shell 榴弹，under 下挂榴弹，barrels 几管。不是 bullets 的只能 FireWhole | Anything but bullets can only use FireWhole</summary>
        public string Shape { get { return (string)Gun["shape"]; } }
        /// <summary>id、hand、mode、loaded、rounds（每发扣几颗 | rounds per shot）、shape</summary>
        public Dictionary<string, object> Gun { get { return (Dictionary<string, object>)_c["gun"]; } }
        /// <summary>id、ours、x、y</summary>
        public Dictionary<string, object> Shooter { get { return (Dictionary<string, object>)_c["shooter"]; } }
        /// <summary>玩家点的目标：人（id）或格子（x、y）；点地的档另有 line | What the player picked: a unit (id) or a cell (x, y); ground modes also have line</summary>
        public Dictionary<string, object> Aim { get { return (Dictionary<string, object>)_c["aim"]; } }
        /// <summary>点地的档那条线的两头 from、to；没有是空 | Both ends of the line in ground modes, else null</summary>
        public Dictionary<string, object> Line { get { object v; return Aim.TryGetValue("line", out v) ? (Dictionary<string, object>)v : null; } }

        /// <summary>
        /// 扣一次扳机，打算打 n 发。返回这一下最多还能打几发。rounds 是每发扣几颗，0 照定义；plan 是每发打算打谁。
        /// Pull the trigger for n shots; returns how many you may fire. rounds = rounds per shot, 0 = as registered; plan = who each shot is meant for.
        /// </summary>
        public int Pull(int n, int rounds = 0, bool jam = true, int[] plan = null)
        {
            var a = new Dictionary<string, object> { { "n", n }, { "jam", jam } };
            if (rounds > 0) a["rounds"] = rounds;
            if (plan != null) a["plan"] = plan;
            return Num(Call("pull", a), "can", 0);
        }

        /// <summary>朝一个人打这一下的下一发，返回编号，结果用 Read 读 | Fire the next shot at someone; read what happened with Read</summary>
        public int Shoot(object target, int hitAdd = 0, int dmgPct = 100)
        {
            return Num(Call("shoot", new Dictionary<string, object> { { "target", target }, { "hit_add", hitAdd }, { "dmg_pct", dmgPct } }), "shot", -1);
        }

        /// <summary>照这把枪整下开一次：几管、霰弹、榴弹、下挂 | One whole blast: barrels, pellets, grenades, underbarrel</summary>
        public int FireWhole(object target) { return Num(Call("fire_whole", new Dictionary<string, object> { { "target", target } }), "shot", -1); }
        /// <summary>压地上一段，只有点地的档能用 | Fire along a line of cells, ground modes only</summary>
        public int FireLine(object from, object to) { return Num(Call("fire_line", new Dictionary<string, object> { { "from", from }, { "to", to } }), "shot", -1); }

        public Result Read(int shot)
        {
            Dictionary<string, object> d = Call("result", new Dictionary<string, object> { { "shot", shot } });
            object f;
            return new Result { Fired = d.TryGetValue("fired", out f) ? (string)f : "", At = Num(d, "at", -1), Damage = Num(d, "damage", 0), Hit = Yes(d, "hit"), Down = Yes(d, "down") };
        }

        /// <summary>掷一次，千分之 chance 是真。要随机只用它 | True chance times in a thousand. Use nothing else for randomness</summary>
        public bool Roll(int chance) { return Yes(Call("roll", new Dictionary<string, object> { { "chance", chance } }), "yes"); }
        /// <summary>枪没卡、子弹够打一发 | The gun works and has enough rounds for one shot</summary>
        public bool CanFireOnce(int rounds = 0) { return Yes(Call("can_fire_once", new Dictionary<string, object> { { "rounds", rounds } }), "yes"); }
        /// <summary>照扇射的排法，n 发各打谁 | Who n shots go to, spread the way Sweep does it</summary>
        public int[] SweepTargets(object target, int n) { return (int[])Call("sweep_targets", new Dictionary<string, object> { { "target", target }, { "n", n } })["targets"]; }
        /// <summary>现在战场上的每个人：id、ours、x、y、down、hp、armor、aiming | Everyone in the room right now</summary>
        public Dictionary<string, object>[] Look() { return (Dictionary<string, object>[])Call("look", new Dictionary<string, object>())["units"]; }
        /// <summary>
        /// 给这次开火打中过的人挂状态：stun 晕（turns 几回合）、bleed 流血，或者你用 register_state 登过的（vars 是要改的变量）。
        /// 没打中过的人挂不上，所以不用先看打没打中：直接写在 Shoot 后面，牌子上就列得出“命中后”。
        /// Only people hit by this action get it, so call it right after Shoot without checking: that way the hit card can list it. what: stun, bleed, or your own state.
        /// </summary>
        public bool Status(object target, string what, int turns = 1, Dictionary<string, object> vars = null)
        {
            var a = new Dictionary<string, object> { { "target", target }, { "what", what }, { "turns", turns } };
            if (vars != null) a["vars"] = vars;
            return Yes(Call("status", a), "ok");
        }
        /// <summary>在一格弄出声音，noise 是档位：1 传 3 格，2、3 传 6 格，4 起整间房 | Make a sound; noise is a level: 1 carries 3 tiles, 2 and 3 carry 6, 4 and up fills the room</summary>
        public void Sound(int x, int y, int noise) { Call("sound", new Dictionary<string, object> { { "x", x }, { "y", y }, { "noise", noise } }); }

        private Dictionary<string, object> Call(string name, Dictionary<string, object> args) { return ((Func<Dictionary<string, object>, Dictionary<string, object>>)_c[name])(args); }
        private static int Num(Dictionary<string, object> d, string key, int none) { object v; return d.TryGetValue(key, out v) && v is int ? (int)v : none; }
        private static bool Yes(Dictionary<string, object> d, string key) { object v; return d.TryGetValue(key, out v) && v is bool && (bool)v; }
    }
}
```

## Localization/zh.csv

```text
# 枪 | gun
rifle_name,"样板步枪"
yourmod.tap,"点射两发"
yourmod.tap_tip,"花 3 点行动点打两发。第一发打倒了人，第二发转打最近的敌人；两发都没打倒，有 30% 几率再补一发。"
# 地点 | site
parcel_name,"封好的包裹"
depot_name,"旧仓库"
depot_who,"拾荒客"
depot_dangers,"潜在的警报"
depot_loot,"零件、药品"
depot_story,"一座废弃的转运仓库，拾荒客占了它。"
depot_thanks,"旧仓库：有人记着你的好"
goods_parts,"零件"
# 敌人 | enemy
zombie,"僵尸"
zombie_desc,"没有痛觉，不会逃跑"
acid,"吐酸"
acid_desc,"朝你所在的位置喷出一片酸液"
acid_pool,"酸液"
# 友方 | ally
dog,"机器狗"
dog_desc,"自己冲上去咬最近的敌人"
dog_plan,"扑咬"
bite,"咬"
release_dog,"放出机器狗"
release_dog_desc,"在身边放下一只机器狗"
dog_out,"这间房已经放过了"
recall_dog,"收回机器狗"
# 呼叫支援 | support
support,"呼叫支援"
support_desc,"对选中的格子依次扫射、轰炸，并空投两份弹药；每趟一次"
support_used,"本趟已经呼叫过"
radio,"电台"
clear,"清掉"
# 毒气 | gas
gas,"放毒气"
gas_desc,"在选中的格子和它四周放毒气，三回合"
gas_name,"毒气"
# 杂物垛 | stack
stack,"堆杂物"
stack_desc,"在选中的格子堆一垛杂物，推倒后压住对面两格"
stack_name,"杂物垛"
terminal,"接入终端"
patch,"急救"
radio_name,"喊话"
radio_desc,"喊一嗓子，一趟只能喊一次"
start_hub,"启动中枢"
need_module,"没带模块"
# 对话框和柜台 | dialog and counter
keeper,"守夜人"
keeper_hello,"外面不太平，进来说。"
keeper_offer,"我缺线缆，你有就拿来换。"
keeper_trade,"给他两卷线缆"
keeper_reward,"换一件好东西"
keeper_buy,"花 30 信用点买两卷绷带"
keeper_poor,"信用点不够"
keeper_leave,"离开"
keeper_no_wire,"两卷线缆，少一卷都不行。"
keeper_shop,"看看吧，都是能用的。"
keeper_errand,"灯坏了，帮我凑点东西。"
keeper_errand_pays,"30 信用点"
# person
mechanic_name,"修理工"
mechanic_hello,"要修东西？"
mechanic_story,"这里以前是座转运仓。"
mechanic_again,"还有事？"
mechanic_refuse,"我不和你做生意。"
mechanic_shop,"看看吧。"
mechanic_patch,"买一卷线缆"
mechanic_patch_price,"花费 30 信用点"
mechanic_poor,"信用点不足"
# job
clear_name,"清房间"
clear_line,"修理工：清房间 {0}/{1}"
clear_offer,"里面太乱，去清两间。"
clear_busy,"还没清完。"
clear_ready,"清完了？拿着。"
clear_pay,"200 信用点，下层区声望"
wire_name,"找线缆"
wire_line,"修理工：交两卷线缆"
wire_offer,"我缺两卷线缆。"
wire_busy,"线缆带来了吗？"
# 老鼠的特性
tough,"皮实"
tough_tip,"寿命少 20%，最大健康值多 20%；占一半以上时每口多 3 点伤害"
choco,"巧克力肚"
choco_tip,"每晚多长 50%，饥饿速度多 20%"
screech,"尖叫"
screech_desc,"打断挨着的一个敌人这一回合的攻击"
# 只供抄的例子用到的 | used by the copy-only examples
courier,"信使"
guard,"看守"
hound,"猎犬"
wild_dog,"野狗"
lunge,"猛扑"
drip,"滴液"
drip_desc,"在地上留一条黏液"
goo,"黏液"
slam,"砸地"
slam_desc,"蓄力砸一圈，把人推开"
crate,"铁皮箱"
depot_job,"清掉 1 号房"
zone_square,"广场"
zone_inside,"仓库里面"
room_store,"储藏间"
porter_name,"搬运工"
porter_line,"要我拉掉一间屋子的电吗？"
porter_cut_power,"拉电闸"
porter_cut_power_note,"一间屋子停电"
porter_scared,"他吓得不敢干了"
porter_pass,"不用了"
# 升级树和炮塔零件 | upgrades and turret parts
drill_name,"样板电钻"
drill_tree,"电钻改造"
motor,"电机"
motor_desc,"每级功率 +{0}。"
bit,"钻头"
bit_desc,"换上硬质合金钻头。"
paint,"喷漆"
paint_desc,"给炮塔喷一层漆。"
corner,"拐角"
spare_cap_name,"备用电容"
spare_cap_desc,"炮塔零件：最多攒的行动点 +1。"
spare_cap_line,"最多攒的行动点 +{0}"
scrap_plate_name,"废铁板"
scrap_plate_desc,"炮塔零件：装甲。"
buzzer_name,"电击器"
buzzer_desc,"炮塔零件：武器。"
buzz,"电击"
buzz_desc,"电击 4 格内的一名敌人，伤害 {0}。"
buzz_line,"电击伤害 {0}"
dog_hurt,"受了重伤的机器狗"
dog_broken,"坏了"
fix_dog,"修好机器狗"
mend_dog,"修补护甲"
dog_say,"汪！"
# 挑战窗口的按钮 | challenge window button
settings,"样板设置"
settings_desc,"改样板模组的设置。"
# 思索 | ponder
ponder_tap,"点射两发"
ponder_tap_1,"点射两发：扣一次扳机打两发，花 {s1.cost} 点行动点。"
ponder_tap_2,"头一发扣了 {s1.dealt} 点生命。"
ponder_support,"呼叫支援"
ponder_support_1,"选一格，先轰炸，再朝那边扫射。"
ponder_support_2,"这一格和挨着它的人都会挨炸。"
# 人和动作 | figures and motions
wave,"挥手"
wave_desc,"朝对面挥挥手，不花行动点"
# 今晚情况、挑战、词条、辅助格物品 | tonight's event, challenge, affix, slot item
leak,"管道漏气"
leak_desc,"蒸汽弥漫，双方开枪的命中 -{0}%。今晚这里比平时多 1 个人。"
tired,"腿脚发沉"
tired_desc,"你每次移动少走 {0} 格，敌人的生命 +{1}%。"
thick_skin,"皮糙肉厚"
thick_skin_desc,"每次受到的伤害 -{0}，生命较低时每回合多行动一次。"
rangefinder_name,"测距仪"
rangefinder_slot,"枪的最合适距离 +{0}，你开枪的命中 +{1}%。"
```

## Localization/en.csv

```text
# gun
rifle_name,"Sample Rifle"
yourmod.tap,"Double tap"
yourmod.tap_tip,"Spend 3 AP to fire 2 shots. If the first downs the target, the second goes to the nearest enemy; if both fail, 30% chance of one more shot."
# site
parcel_name,"Sealed parcel"
depot_name,"Old Depot"
depot_who,"Scavengers"
depot_dangers,"Possible alarms"
depot_loot,"Parts, medicine"
depot_story,"An abandoned transfer depot, now held by scavengers."
depot_thanks,"Old Depot: someone remembers the favor"
goods_parts,"Parts"
# enemy
zombie,"Zombie"
zombie_desc,"Feels no pain and never flees"
acid,"Acid Spit"
acid_desc,"Sprays acid over the spot where you stand"
acid_pool,"Acid"
# ally
dog,"Robot dog"
dog_desc,"Runs at the nearest enemy and bites"
dog_plan,"Pounce"
bite,"Bite"
release_dog,"Release robot dog"
release_dog_desc,"Put a robot dog down next to you"
dog_out,"Already released in this room"
recall_dog,"Recall robot dog"
# support
support,"Call support"
support_desc,"Strafe and bomb the chosen cell, then air drop two lots of ammunition; once per trip"
support_used,"Already called this trip"
radio,"Radio"
clear,"Clear"
# gas
gas,"Release gas"
gas_desc,"Fill the chosen tile and its neighbours with gas for three rounds"
gas_name,"Gas"
# stack
stack,"Pile up junk"
stack_desc,"Pile junk on the chosen tile; topple it onto the two tiles behind"
stack_name,"Junk stack"
terminal,"Use terminal"
patch,"Patch up"
radio_name,"Call out"
radio_desc,"Call out; once per trip"
start_hub,"Start the hub"
need_module,"No module carried"
# dialog and counter
keeper,"Night keeper"
keeper_hello,"It's rough out there. Come in."
keeper_offer,"I'm short on wire. Trade me some if you have it."
keeper_trade,"Give two coils of wire"
keeper_reward,"For something good"
keeper_buy,"Buy two bandages for 30 credits"
keeper_poor,"Not enough credits"
keeper_leave,"Leave"
keeper_no_wire,"Two coils of wire, no less."
keeper_shop,"Take a look. It all works."
keeper_errand,"My lights are out. Help me gather a few things."
keeper_errand_pays,"30 credits"
# person
mechanic_name,"Mechanic"
mechanic_hello,"Need something fixed?"
mechanic_story,"This place used to be a transit depot."
mechanic_again,"Anything else?"
mechanic_refuse,"I do not deal with you."
mechanic_shop,"Take a look."
mechanic_patch,"Buy a coil of wire"
mechanic_patch_price,"Costs 30 credits"
mechanic_poor,"Not enough credits"
# job
clear_name,"Clear rooms"
clear_line,"Mechanic: clear rooms {0}/{1}"
clear_offer,"It is a mess in there. Clear two rooms."
clear_busy,"Not done yet."
clear_ready,"All done? Here."
clear_pay,"200 credits and lower deck standing"
wire_name,"Find wire"
wire_line,"Mechanic: bring two coils of wire"
wire_offer,"I am two coils of wire short."
wire_busy,"Got the wire?"
# rat traits
tough,"Tough"
tough_tip,"Lifespan -20%, max health +20%; bites deal 3 more damage when at least half the pack has it"
choco,"Chocolate Belly"
choco_tip,"Grows 50% more per night, hunger rate +20%"
screech,"Screech"
screech_desc,"Interrupts one adjacent enemy's attack this turn"
# 只供抄的例子用到的 | used by the copy-only examples
courier,"Courier"
guard,"Guard"
hound,"Hound"
wild_dog,"Wild Dog"
lunge,"Lunge"
drip,"Drip"
drip_desc,"Leaves a line of goo on the floor"
goo,"Goo"
slam,"Slam"
slam_desc,"Winds up, hits everything around and pushes it away"
crate,"Crate"
depot_job,"Clear room 1"
zone_square,"Square"
zone_inside,"Inside"
room_store,"Storeroom"
porter_name,"Porter"
porter_line,"Want me to cut the power in one of the rooms?"
porter_cut_power,"Cut the power"
porter_cut_power_note,"One room goes dark"
porter_scared,"He is too scared now"
porter_pass,"No thanks"
# upgrades and turret parts
drill_name,"Sample Drill"
drill_tree,"Drill Modification"
motor,"Motor"
motor_desc,"+{0} power per level."
bit,"Drill Bit"
bit_desc,"Fit a carbide bit."
paint,"Paint"
paint_desc,"Give the turret a coat of paint."
corner,"Corner"
spare_cap_name,"Spare Capacitor"
spare_cap_desc,"Turret part: holds 1 more AP."
spare_cap_line,"Holds +{0} AP"
scrap_plate_name,"Scrap Plate"
scrap_plate_desc,"Turret part: armor."
buzzer_name,"Buzzer"
buzzer_desc,"Turret part: weapon."
buzz,"Buzz"
buzz_desc,"Shocks an enemy within 4 cells for {0} damage."
buzz_line,"Buzz damage {0}"
dog_hurt,"A badly damaged robot dog"
dog_broken,"Broken"
fix_dog,"Repair robot dog"
mend_dog,"Mend armor"
dog_say,"Woof!"
# 挑战窗口的按钮 | challenge window button
settings,"Sample settings"
settings_desc,"Change the sample mod's settings."
# 思索 | ponder
ponder_tap,"Double tap"
ponder_tap_1,"Double tap: one pull of the trigger fires two shots for {s1.cost} AP."
ponder_tap_2,"The first shot took {s1.dealt} HP."
ponder_support,"Call support"
ponder_support_1,"Pick a tile: it is shelled, then strafed."
ponder_support_2,"Everyone on that tile and next to it gets hit."
# 人和动作 | figures and motions
wave,"Wave"
wave_desc,"Wave at them. Costs no AP"
# 今晚情况、挑战、词条、辅助格物品 | tonight's event, challenge, affix, slot item
leak,"Leaking Pipes"
leak_desc,"Steam everywhere: everyone's guns have {0}% less hit chance. One more person is here tonight."
tired,"Heavy Legs"
tired_desc,"Each of your moves covers {0} fewer tile. Enemies have {1}% more health."
thick_skin,"Thick Skin"
thick_skin_desc,"Takes {0} less damage from each hit, and acts once more per turn at low health."
rangefinder_name,"Rangefinder"
rangefinder_slot,"Best distance of guns +{0}. Your hit chance with guns +{1}%."
```
