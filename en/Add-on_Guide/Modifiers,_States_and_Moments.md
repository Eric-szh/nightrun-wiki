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
