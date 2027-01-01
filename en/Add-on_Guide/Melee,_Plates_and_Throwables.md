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
