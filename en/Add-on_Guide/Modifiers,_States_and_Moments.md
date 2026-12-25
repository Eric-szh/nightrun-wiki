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

- Enemies who bleed out or are hit by each other count too. `by` tells who did it. The function cannot tell which gun was used, so "only kills with this gun" is not possible yet.
- Stamina cannot be given back. There is no action for it.
- If an enemy goes down while the enemies are acting, the point does not last until the player's turn, because AP is dealt out again then.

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
| `state` | A state name, or `new object[] { state, field, value }` | No state needed | Only while the state is on. The second form also needs the field to equal that value. A person's state is checked on the attacker (or the one being hit), a room's state on this room |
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
| `cells` | Tiles per move, at least 0 | `add` | `my_walk`, `my_charge`, `card_walk`, `foe_walk` | No | 99 |
| `kick` | Recoil per shot | `mul` | None | Yes | |
| `shots` | Shots per action. Only the player's bullet guns, not shotguns or grenades. At least 1, and never more than what is loaded | `add` | None | Yes | 999 |
| `again` | Chance to fire again after an action, in points. Player only | `add` | None | Yes | 100 |
| `wear` | Maintenance lost by firing | `mul` | None | Yes | |
| `max_hp` | Maximum health, the player and allies only. Worked out again only on entering a room or using steroid serum, and for an ally when it is placed | `add` | None | No | 999 |
| `max_stamina` | Maximum stamina, player only | `add` | None | No | 999 |

- **Things that are free**, such as a free aim or reload, stay free. `ap` and `stamina` do not make them cost anything.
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
| `shell` | Anything that explodes: grenades and thrown items |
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
| `card_walk` | An enemy moves according to the intent card shown |
| `foe_walk` | An enemy without an intent card moves or charges, or shifts between two shots |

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
| `kick` | No | `item`, `pull` |
| `shots` | No | `item`, `hand`, `mode`, `loaded`, `per` |
| `wear` | No | `item` |

| Key | Type | What it is |
|---|---|---|
| `way` | `string` | The situation, with the names from the table above |
| `item` | `string` | Item ID of what is used. An empty string when no item is named, such as for skills, drugs and enemy melee |
| `distance` | `int` | Tiles to the target. Only for `gun`, `hand_shot`, `shell` and for `again`; not for melee or stun guns |
| `shot` | `int` | Which shot of this action, counted from 0. Missing in `late` |
| `aim_layers` | `int` | How many times aim is stacked, 0 when not aimed |
| `overflow` | `int` | Hit chance above 100 turns into damage; this is how many points were above |
| `rounds` | `string` | Ammo type: `standard`, `piercing`, `non_lethal` or `airburst` |
| `pellets` | `int` | How many pellets hit. 0 when it is not a shotgun |
| `sneak` | `bool` | Whether this is a Sneak Attack |
| `crit_pct` | `int` | Critical multiplier in percent, 100 without a critical |
| `part_pct` | `int` | Multiplier of the body part aimed at, in percent, 100 without one |
| `dodged` | `bool` | Whether the target dodged the blast. Meaningful only for `shell` |
| `hand` | `int` | Which hand: 0 left, 1 right, -1 not in hand |
| `mode` | `string` | Fire mode ID, such as `"Burst"` or `"yourmod.two_shots"` |
| `loaded` | `int` | Rounds left in the magazine |
| `per` | `int` | Rounds spent per shot |
| `pull` | `int` | Shots in this action |
| `act` | `string` | Which action, see the next table. An empty string when it is neither a skill nor melee |
| `now` | `int` | Tiles so far, before your modifier |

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
| `states` | dictionary | Your states on this person: state name to a dictionary of fields. States of other mods are not visible |

- **Outside a room**: `max_hp` and `max_stamina` are also asked on the route map, and `who` then has only `ours`, `hero`, `pain` and `states`.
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

## Reference: register_state

Registers a state. This only tells The Long Night that the state exists; putting it on someone is a separate step.

```csharp
register_state(string source, string name, Dictionary<string, object> options)
```

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `ends` | See the next table | Required | When it comes off by itself |
| `on` | `"unit"` or `"room"` | `"unit"` | Whether it goes on a person or on the room |
| `fields` | dictionary: name to integer or `int[]` | No fields | Fields and their starting values. A field can be a list of integers, for keeping a separate number for each of a group of things. With a decimal, the whole state is refused |
| `badge` | localization key | Not shown | Text on the status chip. The same key plus `_tip` is the tooltip. In both, `{0}`, `{1}` stand for the field values, in alphabetical order of field name |

| `ends` | When it comes off | For room states |
|---|---|---|
| `"turn_end"` | The player ends the turn | Yes |
| `"acted"` | This person has acted. On the player, when the turn ends. A round in which an enemy is stunned or in too much pain to act does not count, and the state stays | No |
| `"round"` | All enemies have acted, end of the round | Yes |
| `"room"` | The player leaves this room | Yes |
| `"trip"` | This trip ends | No |

When the time comes, your functions for that moment run first, and then the state comes off.

There are three ways to put a state on:

| Where | Use | On whom |
|---|---|---|
| Outside moment functions, such as in `nightrun:arrived` | `put_state` | The player, or this room |
| In a moment function | `set_state` from `ctx` | Anyone, or this room |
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
- **Returns `false`**: the state was never registered; the player is not on a Night Run; an action is being carried out, or you called it in a moment function (use `set_state` there); or it is a room state and the player is not in a room. `drop_state` also returns `false` when the state was not on.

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

- **Order within a round**: `turn_start`, `round_start`, the player acts, `turn_end`, `acting` and `acted` for each enemy, `unit_end`, `round_end`.
- **On entering a room**: `turn_start` and `round_start` of the first round are called right away.
- **`before_down`**: The Long Night's own ways to survive, such as Smelling Salts, go first. If one is used, your function is not called. If your function leaves the person with more than 0 health, they stay up and functions of later mods are not called.
- **After the fight is over**: nothing is called.
- **Allies**: a moment without `who` is called for the player and enemies only, never for allies.

### Moment options

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `state` | Same as `state` for modifiers | No state needed | Called only while `who` has this state. The three moments without `who` can only use a room state |
| `when` | `Func<Row, bool>` | Always called. Required for `stepped` and `before_down` | Your function is called only if this returns true. It can read the same keys as `ctx`, without `preview` and the actions |
| `walks` | string array | All kinds of movement | `stepped` only. Which kinds of movement it covers |
| `who` | An ally's registered name, or `"ally"` | Called for the player and enemies only | Called only for this kind of ally; `ally` means any kind. Only `turn_start`, `unit_end`, `stepped`, `before_down` and `downed` accept it |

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
| `from`, `to` | dictionary with `x`, `y` | `stepped` only | The tile left and the tile entered |
| `cell` | `int` | `stepped` only | Which tile of this move, counted from 0 |
| `walk` | `string` | `stepped` only | Kind of movement, same names as `walks` |
| `card` | `string` | Only `card_played` | Which card, by the ID it was registered with |
| `hit` | `int[]` | Only `card_played` | IDs of the people it hit. For a card with `strike` set to `false`, the people standing in its cells |

These values are from when your function was called and do not follow your actions. For current values, use `look` or `get_state`.

### Actions

All are `Func<Row, Row>`. Call them with `Do(ctx, action, args)` from step 2. Numbers must be integers; decimals and text count as not given.

For `target`, write a person's number, or the dictionary from `who` or `look`. Without it the target is `who`, except for `tell`, where it is nobody. In moments without `who` you must give a `target`, or nothing happens.

| Action | Input | Returns | What it does |
|---|---|---|---|
| `look` | Nothing | `units`: `Row[]` | Looks at everyone in the room, see the table below |
| `roll` | `chance` out of a thousand, 0 to 1000 | `yes`: `bool` | Rolls a chance. 300 is 30% |
| `sound` | `x`, `y`, `noise` | `ok` | Makes a noise on a tile. `noise` is explained below |
| `get_state` | `name`, `target` | `has`: `bool`; `vars`: dictionary | Whether a state is on, and its fields. Without the state, `vars` is empty |
| `set_state` | `name`, `target`, `vars` | `ok`: `bool` | Puts a state on. If it is already on, only the fields you give are changed |
| `drop_state` | `name`, `target` | `ok`: `bool` | Takes a state off. False if it was not on |
| `heal` | `amount` 0 to 9999, `target` | `done`: `int`, the actual amount | Restores health up to the maximum. For the player, the combat log says so |
| `lose_hp` | `amount` 0 to 9999, `target` | `ok`: `bool` | Takes health off, ignoring armor. At 0 the person goes down as usual |
| `add_pain` | `amount` -9999 to 9999, `target` | `done`: `int`, the actual amount | Adds pain; negative takes it off |
| `add_ap` | `amount` -99 to 99, `target` | `done`: `int`, the actual amount | Adds AP; negative takes it off, down to 0. Works on the player and allies, returns 0 for enemies |
| `revive` | `hp`, 1 to maximum health, 1 if omitted | `ok`: `bool` | Leaves the one going down with this much health. Only in `before_down` |
| `stop` | Nothing | `ok`: `bool` | See below |
| `tell` | `target`, `amount` | `ok`: `bool` | Writes to the combat log and shows floating text, see below |
| `place` | `kind`, `cell` | `ok`, `id` or `why` | Puts an ally on the field, see [place](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#place) |
| `take_back` | `target` | `ok`, `who`, `ap` | Takes an ally back, see [take_back](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#take-back) |
| `strike` | `target`, `damage` and more | `ok`, `hit`, `lost`, `down` or `why` | Hits an enemy once, see [strike](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#strike) |
| `shift` | `how`, `target` and more | `ok`, `cells`, `stop` and more | Moves a person, see [shift](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#shift) |

- **Room states**: `get_state`, `set_state` and `drop_state` ignore `target`.
- **`noise`**: 1 carries 3 tiles, 2 and 3 carry 6, and 4 or more fills the room. Walls halve it. Whoever hears it notices the player. There is a sound only if someone within 10 tiles of the source is not yet fighting the player. A tile outside the map makes no sound.
- **`stop`**: no later function is called at this moment, your own included. In `acting`, the enemy does nothing this round. In `stepped`, an enemy stops on this tile and does nothing more this round. It does not stop the player from moving.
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
| `没登记过这种状态，不做`<br>This state was never registered, skipped | The state name in `put_state` or `drop_state` is wrong | Same as above |
| `正在做动作，put_state、drop_state 不收；时机函数里用 ctx 的 set_state`<br>An action is being carried out, refused; use set_state from ctx | You called `put_state` in a moment function | Use `set_state` |
| `不在夜行里，put_state、drop_state 不收`<br>Not on a Night Run, refused | The player has not reached a site yet | Call it in `nightrun:arrived` |
| `房间的状态进了房间才放得了，不收`<br>Room states need a room, refused | The player is on the route map | Use `set_state` in `round_start` |
| `没登记过变量 XX，不写`<br>Field XX was never registered, not set | The field is not in `fields` | Add it when registering. This line starts with `[登记] your mod:state name：` |
| `出错，这间房剩下的不叫它：…`<br>Error, not called again in this room | Your function threw; the error name follows | Fix the function. Often it reads `vs` or `distance` when they are missing |
| `出错，这一次不算：…`<br>Error, ignored this time | Your function threw during a preview | Same as above |
| `动作调得太多，停在这里`<br>Too many actions, stopped here | A loop in the function never ends | Make the loop end |
| `函数返回以后又用它的 ctx，不做`<br>ctx was used after the function returned, skipped | You kept `ctx` and used it later | Use it only inside the function |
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
