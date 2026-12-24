# Enemies

Make an enemy of your own and put it in your own site. You write its name, looks, HP, weapon and the way it fights. Available from interface version 4.

**When to use it**: your site needs a person or creature The Long Night does not have, such as a zombie that spits acid.

**When not to**:

- If you only want The Long Night's enemies to carry your gun, see [Let enemies carry your gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#let-enemies-carry-your-gun).
- You cannot change The Long Night's own enemies yet, or place yours in its five built-in sites.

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
| `attitude` | What he does on seeing you: hostile attacks, territorial challenges first |
| `awake` | true: he comes for you as soon as you enter; false: he starts unaware |
| `feels_pain` | false: he feels no pain |
| `firm` | true: never surrenders, never flees from wounds or being alone |
| `mute` | true: never calls out to others |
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
| `meat_rat` | Meat rat, boss rooms only, cannot be copied |
| `camp_boss` | Camp boss, boss rooms only, cannot be copied |
| `camp_crew` | The camp boss's crew, boss rooms only, cannot be copied |

These names also work in `legend`, `people` and `deck`.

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

## What you cannot do yet

- Change The Long Night's own enemies, or place yours in its own sites.
- Write your own movement for an enemy, new intent cards for guns, or enemies that summon others or open doors.
- Use your own icon for a new card.

If you need one of these, see [Versions and Requests](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md).
