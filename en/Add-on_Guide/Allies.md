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
