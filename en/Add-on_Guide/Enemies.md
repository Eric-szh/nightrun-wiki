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
