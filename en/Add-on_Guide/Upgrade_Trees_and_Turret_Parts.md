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
