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
