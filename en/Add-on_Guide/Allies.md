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
| Actions | `ctx` of button and moment functions | `place` puts an ally down, `take_back` takes it back, `strike` hits, `shift` moves a person, `strike_line` strafes, `strike_blast` bombs, `drop_item` air drops, `lay` puts things on tiles. |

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
// Bite when it can, otherwise move to the tile nearest an enemy
static object Hunt(Row ctx)
{
    Row bite = Array.Find((Row[])ctx["acts"], a => (string)a["act"] == "bite");
    if (bite != null) return bite;                                   // hand an entry back as it is
    Row[] foes = Array.FindAll((Row[])ctx["units"], u => !(bool)u["ours"] && !(bool)u["down"]);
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
| `desc` | Description, a localization key. | No description. |
| `icon` | Small picture for the bottom bar, also drawn on the battlefield when `picture` is unusable. | `picture` scaled down. |
| `hp` | Health, 1 to 1000000. May be a function, asked once when it is placed. | 10. |
| `armor` | Armor worn, one or a list: `light`, `standard`, `special`, `heavy`, `old`, `lining`, or your own `{ prot, eff, dur, max, temp }`: protection, efficiency in percent, durability, full durability, temporary health. Write at least one of `dur` and `max`, above 0, or the field is dropped. May be a function. | No armor. |
| `armor_plain` | `true`: armor only blocks damage. No weight class, no temporary health from medium armor, no change to hit chance limits. | Armor works as usual. |
| `dodge` | Constant dodge in points, -100 to 100. May be a function. | 0. |
| `ap` | AP given each turn. May be a function. | Same as the hero. |
| `ap_keep` | `true`: unspent AP carries over to the next turn. May be a function. | It is cleared. |
| `ap_max` | Most AP it can hold. May be a function. | 99. |
| `ap_start` | AP on the turn it is placed. May be a function. | Same as `ap`. |
| `stun_keeps` | `true`: a stunned ally keeps its remaining AP and only skips that turn's income. | It is cleared. |
| `move` | Tiles per move, 0 means it cannot walk. May be a function. | 0. |
| `head` | The small line above its head: a localization key, or `[key, numbers...]`. May be a function. | No line. |
| `tip` | Extra tooltip lines, same as `head`, or a list of those. May be a function. | No extra lines. |
| `eats` | The only states that affect it: `pain`, `bleed`, `stun`, `hobble`, `trip`, `hold`, `suppress`, `flash`, `ash`, `powder`, or `"mod_id:state"`. | With neither this nor `eats_not`, none do. |
| `eats_not` | Every state affects it except these. Cannot be combined with `eats`. | As `eats` says. |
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
| `moves` | array of dictionaries | The tiles it can reach this time, one each: `move` (`x`, `y`), `steps` walked, `ap` cost. Tiles farther away are not listed. |
| `acts` | array of dictionaries | The buttons it can press now, one each: `act`, `ap`, `stamina`, plus one of `target`, `cell` or `dir`. |
| `map`, `smoke`, `pools`, `foe_traps` | as for commanders | Terrain, smoke, areas left on the ground, traps. |
| `round`, `site`, `boss`, `difficulty` | as for commanders | Round number, site, whether it is a boss room, difficulty. |
| `step` | integer | How many times it has been asked this turn. Not the same as `steps` in `moves`. |
| `later` | function | For network use, see below. |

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
    var acts = (Row[])ctx["acts"];
    // replace with your own network code, then call answer
    System.Threading.ThreadPool.QueueUserWorkItem(_ => answer(acts.Length > 0 ? acts[0] : null));
    return null;                                      // no step yet
}
```

Three things differ from commanders:

- All steps of all allies together can wait at most 10 seconds a turn.
- With no reply, this ally does nothing more this turn. The Long Night does not act for it.
- When the player presses "skip waiting" once, the allies after it do not wait either.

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
| `state` | Only while this state is on the person or the room, written like `state` for modifiers. | No state needed. |
| `items` | Only while holding or slotting one of these item IDs. Slots only know what The Long Night itself accepts, and the backpack does not count. | No item needed. |
| `pick` | What to pick after pressing: `none`, `unit` (a person), `near` (an empty adjacent tile), `cell` (a tile), `dir` (up, down, left or right), `dir8` (those plus the four diagonals), `thing` ([something on a tile](#buttons-on-things)). | `none`. |
| `on` | With `pick` = `thing`: which kinds it applies to, one or a list, see below. | Required with `thing`. |
| `others` | `true`: also shows on things other mods laid. | Only on your own. |
| `group` | Group name, a localization key. Buttons of one mod with the same group [share one button](#grouping-and-placing-buttons). | A button of its own. |
| `group_icon` | Picture of the group button; write it on the first button of the group. | A built-in lightning picture. |
| `place` | `leave`: next to the Leave button at the bottom left. | With the gear skills. |
| `side` | Who can be picked: `foe`, `ally`, `ours` (hero and allies) or `any`. | `foe`. |
| `range` | Farthest pick in tiles. May be a function. | Unlimited; with `pick` = `thing`, adjacent only (diagonals included). |
| `sight` | `false`: people and tiles out of sight can be picked too. | Must be visible. |
| `fallen` | `true`: the fallen can be picked too. | They cannot. |
| `ap` | AP cost. May be a function. | 1. |
| `stamina` | Stamina cost. May be a function. Only the hero has stamina: leave this out of an ally's button, or it can never be pressed. | 0. |
| `noise` | How loud, as `noise` of `sound`. May be a function. | Silent. |
| `can` | Whether it can be pressed now, a function: `null` or `true` for yes, `false` for no, a localization key or `[key, numbers...]` for no with that reason. | Can be pressed. |
| `cells` | Tiles to mark red while aiming, a function returning a list of `{x, y}`. Add `soft = true` to a tile to paint it light blue instead, for areas in reach. | None marked. |

For fields that may be a function, and for `can` and `cells`, the function receives `actor` (whoever presses), `hero`, `controlled`, `target`, `cell`, `dir`, `round`, `room`, `ap`, `stamina` and `look`. Before anything is picked there is no `target`, `cell` or `dir`. It is asked once per situation and may only read.

### Grouping and placing buttons

Many buttons crowd the bar. `group` folds several into one: clicking it opens a small menu with each name and its AP cost, and picking one is the same as pressing that button. Entries that cannot be used are greyed out, with the reason shown on hover.

```csharp
row["group"] = "yourmod:support";       // also the name shown when pointing at the group
row["group_icon"] = "yourmod:radio";    // on the first button of the group
row["place"] = "leave";                 // next to the Leave button
```

- The group button shows only the picture, no name.
- A group with no available button is not drawn; with one left it is still a group.
- There is room for two next to Leave across all mods (a group counts as one); the rest go back after the gear skills. A group is placed by the `place` of its first button.
- `place` only applies to hero buttons. Ally buttons can be grouped but not moved.

### Buttons on things

A button with `pick` = `thing` is not on the bar. It shows in the small menu next to a matching thing when the player clicks it. `on` lists the kinds:

| In `on` | What |
|---|---|
| `box` | This mod's containers. The first menu entry is Search. |
| `mine`, `cover` | The built-in [things on tiles](#things-on-tiles). |
| Your ground kind names | Another mod's as `"modid:name"`. |

In the function and in fields such as `can` and `ap`, `ctx["thing"]` is what was clicked: `kind`, `x`, `y`, plus `no`, `rounds`, `mine` for things on the ground. Turrets and allies have no such menu; clicking them switches control as before. Allies that act by themselves are not offered these buttons.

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

Returns `ok`, `hit` (whether it landed), `lost` (health taken) and `down`. If nothing was done, `ok` is false and `why` is `over` (the fight is over), `by`, `target`, `gun` (wrong gun arguments), `sight`, `reach` or `guard` (the attacker was first put down by an enemy on overwatch). In previews nothing is really hit and the likelier outcome is returned.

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

### Ask which tiles are covered

Functions of fields such as `cells` and `can` have two more read-only actions: `line` takes `dir`, `range`, `through`, `start` and `over`, and `blast` takes `cell` and `radius`. Both return `ok` and `cells`, exactly matching what would really be hit. Button functions and moment functions can use them too.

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

| Column | What to write | If left out |
|---|---|---|
| `name` | Localization key, the name players see. Required. | The whole entry is rejected. |
| `form` | `patch` an area on the floor; `item` an object on the floor; `cover` waist high, blocks the way and bullets but not sight. | `patch`. |
| `picture` | Picture name, for items and cover. Your mod's pictures are searched first, then The Long Night's. | A small square. |
| `color` | Colour of a patch, written like `#7FBF3F`. | Pale green. |
| `side` | Who triggers it by walking in or standing there: `any`, `foe`, `ours`, `none`. | `any`. |
| `once` | Gone after it triggers once. | It stays. |
| `damage` | HP lost per trigger. | No damage. |
| `pain` | Pain added per trigger. | No pain. |
| `radius` | 0 to 2. Blasts this many rings, worked out like `strike_blast`. | Only whoever stepped on it. |
| `spare` | Who the blast leaves out: `hero`, `ours`. | Everyone is hit. |
| `leave` | When you leave the room: `gone` it disappears; `stay` it is still there when you return. | `gone`. |
| `enter` | Function: someone triggered it. | Not called. |
| `gone` | Function: it is gone; `ctx` has `why`: `time`, `used`, `broken` or `lifted`. | Not called. |

The `ctx` of `enter` and `gone` has `cell`, `thing` (`no`, `kind`, `x`, `y`) and, for whoever stepped on it, `who`. It can use the same actions as a moment function.

Actions in button and moment functions:

| Action | Pass | Returns | What it does |
|---|---|---|---|
| `lay` | `kind`, `cell` or `cells`, optionally `rounds`, `damage`, `pain`, `radius`, `spare`, `look`, `leave` | `ok`, `things`, `why` | Puts it down. `rounds` is how many round ends until it goes, 1 to 99; without it, it stays. The later columns change this one only. |
| `can_lay` | Same as `lay` | `ok`, `cells`, `why` | Only asks whether it fits; changes nothing. |
| `lift` | `thing` (a number, or a dictionary with `no`) or `cell` | `ok`, `rounds`, `why` | Takes it away. Only things your mod laid. |
| `ground` | Nothing | `ok`, `things` | What is on the floor now: `kind`, `no`, `x`, `y`, `rounds`, `mine`. |

- When it does not fit, `why` is `cell` (walls, doors, entrances and the like), `blocked` (cover would cut off a path or sit on a patrol route), `limit` (the room is full), `kind` (not registered) or `over` (the fight is over).
- A tile holds at most one patch and one object. A new patch replaces the old one; a patch replaced or covered this way does not call `gone`.
- A room holds at most 12 pieces of cover, 20 other objects and 60 tiles of patches.
- Enemy commander functions also receive `ground`, in the same form as the `ground` action.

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
