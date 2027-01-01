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
