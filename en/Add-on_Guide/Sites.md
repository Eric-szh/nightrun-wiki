# Sites

Add a site of your own to the objective board. You write its route map, its rooms, and the people and loot inside. Available from The Long Night 0.3.7 (interface version 3).

**When to use it**: you want players to have one more place to go, or you want your own items to come from somewhere.

**When not to**: if you only want to change hit chance, damage or AP, or add a rule to every site, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md).

**What you end up with**: after closing the store, open the Night Run objective board and click "Next page" at the bottom left of the cross-section. There is one more station on the map. Its card shows the site name and "From: your mod's name", and players can pick it on nights when it is open.

## What a site is made of

The whole site is one dictionary that you hand to The Long Night with `register_site`. Functions are registered separately and are optional.

| Part | Fields | What it is | Where it shows in the game |
|---|---|---|---|
| Text and picture | `name`, `who`, `dangers`, `loot_text`, `story`, `picture` | Site name, three lines of intel, a short description, a picture | The card and the intel on the objective board |
| What kind of place it is | `tier`, `people` and others | Danger tier, and who any extra people are | Skulls on the card; reinforcements after an alarm |
| Route maps | `maps` | Where the rooms are, how they connect, where you enter and leave | The route map after you set out |
| Room layouts | `rooms` | Walls, containers and people in each room | The battle screen once you enter a room |
| Loot | `loot` | What containers hold and what an exit adds | Searching containers; leaving |
| Gauntlet | `boss` | Extra boss health, guaranteed drops | The room marked "Gauntlet" on the route map |
| Functions | registered with `register_site_moment` | Do something on departure, before a room, or when the trip ends | Depends on what you write |

A room on the route map is called a station. A station only says what kind of room it is and which group of layouts it uses. The layouts themselves are in `rooms`, sorted into groups. A group can hold several, and one is drawn on departure.

Vigilance, scouting, the schedule, tonight's conditions, challenges and standing all follow The Long Night's own rules. You do not write them. At your site, high vigilance only makes the loot cheaper. It adds no people.

## Your first site: the Old Depot

This site is part of the sample mod. The full code is in [GuideSite.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideSite.cs). The four pieces of code in steps 1 to 4 follow one another and form a single function, `Depot()`. Before registering, the sample also swaps a zombie into the clear room. That step is on the [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) page; skip it for now.

### Step 1: Text and picture

```csharp
static Row Depot()
{
    return new Row
    {
        { "source", "yourmod" },              // your mod ID
        { "name", "yourmod:depot_name" },     // text is always "mod ID:localization key"
        { "who", "yourmod:depot_who" },
        { "dangers", "yourmod:depot_dangers" },
        { "loot_text", "yourmod:depot_loot" },
        { "story", "yourmod:depot_story" },
        { "picture", "yourmod:depot_card" },  // Textures/Items/depot_card.png
        { "tier", 0 },
        { "people", "scavengers" },
```

Every localization key is written as `"mod ID:key"`, where the part after the colon is a key in your own table. Add these lines to `Localization/en.csv`, and the same keys to `zh.csv`:

```text
depot_name,"Old Depot"
depot_who,"Scavengers"
depot_dangers,"Possible alarms"
depot_loot,"Parts, medicine"
depot_story,"An abandoned transfer depot, now held by scavengers."
depot_thanks,"Old Depot: someone remembers the favor"
goods_parts,"Parts"
```

- **Keep the text short**: one or two lines for `depot_story`, one line each for `depot_who`, `depot_dangers` and `depot_loot`. Longer text makes the card taller, and it covers stations on the cross-section. Check every language you ship.
- **Picture**: save it as `Textures/Items/depot_card.png`. The sample is 518×294, the same size as The Long Night's own. The card only shows the middle of the picture, so keep the subject there.

### Step 2: Draw the route map

This map has three stations, left to right:

```text
column  0      1          2         3          4
row 1  [E0]--[0 clear]--[1 rest]--[2 fetch]--[X0]
```

```csharp
{ "maps", new[] { new Row
    {
        { "id", "main" },
        // entry -> 0 clear -> 1 rest -> 2 fetch (core) -> exit
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "rest" } },
                new Row { { "col", 3 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 4 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
            }
        },
    } }
},
```

- `col` and `row` are where it is drawn, counted from 0.
- From top to bottom, the entries in `stations` are station 0, station 1 and station 2. `links` uses these numbers.
- `"E0"` is the first entry in `entries`, and `"X0"` is the first exit in `exits`.
- `core` marks the core room, the most valuable room on the map.

### Step 3: Draw the rooms

```csharp
{ "rooms", new Row
    {
        { "yard", new[] { new Row { { "map", new[]
            {
                "..........C",
                "..h...w....",
                "P.........E",
                "....h..s...",
                "...........",
            } } } }
        },
        { "store", new[] { new Row { { "map", new[]
            {
                "......#...",
                "..h...D..M",
                "P.....#...",
                "....s.#..C",
                "......#...",
            } } } }
        },
    }
},
```

`"yard"` and `"store"` are group names, the same ones the stations use in `rooms`. Each character is one tile. `P` is where the player comes in, `C` a container, `M` the target container the player has to search, `h` half cover, `#` a wall, and `D` a door. `s` and `w` are scavengers, and `E` is the exit on the other side. For all of them, see [Characters you can use](#characters-you-can-use).

### Step 4: Loot

```csharp
        { "loot", new Row
            {
                { "common", new Dictionary<string, int> { { "screwdriver", 30 }, { "wire", 20 }, { "yourmod.sealed_parcel", 20 } } },
                { "good", new Dictionary<string, int> { { "metal_ingot", 20 }, { "common_medical", 20 } } },
                { "hot", new Dictionary<string, int> { { "surgery_tool", 10 } } },
                { "jackpot", new Dictionary<string, int> { { "portable_water_purifier", 1 } } },
                { "classes", new Row
                    {
                        { "parts", new Row { { "name", "yourmod:goods_parts" }, { "items", new[] { "screwdriver", "wire", "metal_ingot" } } } },
                    }
                },
                { "prices", new Dictionary<string, int> { { "yourmod.sealed_parcel", 45 } } },   // your own items need a price
            }
        },
    };
}
```

- There are four tiers, from ordinary to rare: `common`, `good`, `hot` and `jackpot`. For each item, the game first rolls the tier, then draws one item from that tier.
- The number after an item is its weight. The common tier has `screwdriver` 30, `wire` 20 and the parcel 20, 70 in total, so the chance that the first draw is a `screwdriver` is 30 in 70, about 43%.
- `classes` lists the classes of goods an exit can give. The exit in step 2 has `parts` as its `goods`, which refers to the key `parts` here.
- `yourmod.sealed_parcel` is an item of the sample mod's own. It has to be added to the game with `dir.Add` first, as in [SampleMod.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/SampleMod.cs).

### Step 5: Register it and find it on the board

```csharp
private static void RegisterDepot()
{
    var site = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_site");
    if (site == null) return;                        // The Long Night is missing or older than 0.3.7
    site("yourmod.depot", Depot());                  // Site ID: mod ID, a dot, a name
}
```

Call it inside `ModHook.OnModItemDirectoryInit`, together with the code that adds your items.

Build, restart the game, load a test save, close the store, open the objective board, and click "Next page (1/2)" at the bottom left of the cross-section.

- If the map shows "Old Depot" with "From: your mod's name" to its right, it works. The Long Night's log has a line `[地点登记] 收下 yourmod.depot` (site accepted).
- A grey station marked "Closed" is fine too. Only three sites are open each night, and yours is drawn together with The Long Night's own. Look again the next night, or double-click the item "Inside Line" in the store to open the site on a night you choose.
- If the station is missing, see [Troubleshooting](#troubleshooting).

### Step 6: Add three functions

You can skip this step. Together, the sample's three functions do this: on departure, pick one room and put two more people in it; cut the power when the player enters that room; give 1 standing with the lower levels for walking out.

`ctx` is a dictionary The Long Night gives you. It holds values you can read and actions you can call. This small helper calls an action:

```csharp
static Row Do(Row ctx, string act, Row args) { return ((Func<Row, Row>)ctx[act])(args); }
```

```csharp
// On departure: pick a room, add two people, remember which
static void Depart(Row ctx)
{
    var open = new List<int>();
    foreach (Row room in (Row[])ctx["rooms"]) if ((string)room["kind"] != "rest") open.Add((int)room["id"]);
    int id = open[(int)Do(ctx, "pick", new Row { { "n", open.Count } })["at"]];
    Do(ctx, "extra_people", new Row { { "room", id }, { "n", 2 } });
    Do(ctx, "trip_set", new Row { { "name", "guarded" }, { "value", id + 1 } });   // unset reads as 0, so store id + 1
}
```

```csharp
// Before a room: cut the power in that one
static void RoomSetup(Row ctx)
{
    int guarded = (int)Do(ctx, "trip_get", new Row { { "name", "guarded" } })["value"] - 1;
    if ((int)((Row)ctx["room"])["id"] == guarded) Do(ctx, "dark", null);
}
```

```csharp
// End of the trip: walking out gives 1 standing with the lower levels
static void TripEnd(Row ctx)
{
    if ((string)ctx["way"] == "left") Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 1 }, { "name", "yourmod:depot_thanks" } });
}
```

Register them in the same place as step 5:

```csharp
private static void RegisterDepotMoments()
{
    var moment = ModHelper.Lookup<Action<string, string, string, string, Row, Action<Row>>>("nightrun", "register_site_moment");
    if (moment == null) return;
    moment("yourmod", "guard", "yourmod.depot", "depart", null, Depart);
    moment("yourmod", "power", "yourmod.depot", "room_setup", null, RoomSetup);
    moment("yourmod", "thanks", "yourmod.depot", "trip_end", null, TripEnd);
}
```

On your next trips, one room has two more people and no power. After you walk out, the standing part of the summary window has one more line: "Old Depot: someone remembers the favor".

## Recipes

Every piece of code here is from the sample mod's [SiteExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/SiteExamples.cs). `Depot()` is the dictionary of the site above.

### Add a second route map

```csharp
private static Row BackMap()
{
    return new Row
    {
        { "id", "back" },                            // Must differ from "main", the first map
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 0 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 1 }, { "row", 2 }, { "kind", "fetch" }, { "danger", 1 }, { "rooms", "store" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
            }
        },
        { "entries", new[] { new[] { 0, 0 }, new[] { 0, 2 } } },
        { "exits", new[] { new Row { { "col", 3 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", "E1" }, { "b", 1 } },
                new Row { { "a", 0 }, { "b", 2 } },  // Across, then down
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
            }
        },
    };
}
```

Put both in `maps`: the one from step 2 and `BackMap()`. Each trip draws one of them with equal chances.

This map has two entries. One is drawn as the way in, and the other becomes an exit for that trip. Leaving through it adds no goods.

### Add a side branch and a shortcut

A side branch is a station the player can skip on the way to the core room. A shortcut is a link that opens for good once the player has beaten this map's core room. The game calls it the Maintenance Shaft.

```text
column  0      1          2         3         4
row 0         [3 side]·····shortcut····+
                 |                     :
row 1  [E0]--[0 clear]--[1 rest]--[2 core]--[X0]
```

```csharp
private static Row MapWithShortcut()
{
    return new Row
    {
        { "id", "main" },
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "clear" }, { "danger", 1 }, { "rooms", "yard" } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "rest" } },
                new Row { { "col", 3 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 2 }, { "rooms", "store" }, { "core", true } },
                new Row { { "col", 1 }, { "row", 0 }, { "kind", "fetch" }, { "danger", 1 }, { "rooms", "store" }, { "side", true } },   // The side branch
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 4 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 1 }, { "b", 2 } },
                new Row { { "a", 2 }, { "b", "X0" } },
                new Row { { "a", 0 }, { "b", 3 } },  // The normal link to the side branch
                new Row { { "a", 3 }, { "b", 2 }, { "kind", "shortcut" } },   // The shortcut: side branch straight to the core room
            }
        },
    };
}
```

On the first visit, the way to the core room goes through the clear room and the rest room. After beating it once, the player can go there straight from the side branch.

A map with a shortcut must have a core room. Every station must be reachable by normal links alone, so the link from station 0 to the side branch cannot be left out.

### Add a Gauntlet

A Gauntlet is a room with a boss. Beating it opens challenges and expert difficulty at this site, and beating it again on expert opens master difficulty. At a site without a Gauntlet, these stay locked.

```csharp
// Goes last in stations, so it is station 3
private static Row GauntletStation()
{
    return new Row { { "col", 3 }, { "row", 2 }, { "kind", "clear" }, { "danger", 3 }, { "rooms", "den" }, { "boss", true } };
}

// Goes in links: entered from the core room
private static Row GauntletLink()
{
    return new Row { { "a", 2 }, { "b", 3 } };
}

// Goes in rooms, under the group name "den"
private static Row[] GauntletRooms()
{
    return new[]
    {
        new Row { { "map", new[]
            {
                "...........",
                "...h....b..",
                "P......B..M",
                "...h....b..",
                "..........C",
            } }
        },
    };
}

// The site's boss field
private static Row GauntletSettings()
{
    return new Row
    {
        { "hp_expert", 10 },
        { "hp_master", 20 },
        { "extras", new Dictionary<string, int> { { "yourmod.sealed_parcel", 1 } } },   // One always drops
        { "gun_mods", new[] { "rds", "laser" } },    // One of the two always drops
    };
}
```

- The first two go into the map from step 2, the third into `rooms`, and the last one is the site's `boss` field.
- At most one per map. Its `kind` is `clear`, and it cannot also be the core room. It always counts as a side branch.
- The boss is `B` (camp boss) or `R` (meat rat), and a site can only use one of the two. You can also leave the boss out, but then `hp_expert` and `hp_master` are not allowed.
- On normal difficulty only the first `b` appears, counted from top to bottom and left to right. Do not start a patrol on a later one.
- On normal difficulty, at most 2 rats come out of the holes in a Gauntlet with `R`, whatever `holes` says. On expert and master they keep coming as long as the meat rat is alive, regardless of `holes`.

### Add a sneak room

The player completes it by reaching the exit on the other side, with no need to fight.

```csharp
// The station: kind is sneak
private static Row HallStation()
{
    return new Row { { "col", 1 }, { "row", 1 }, { "kind", "sneak" }, { "danger", 1 }, { "rooms", "hall" } };
}

// Goes in rooms, under the group name "hall"
private static Row[] HallRooms()
{
    return new[]
    {
        new Row
        {
            { "private", true },                     // Someone's home
            { "patrols", new[] { new[] { 9, 1, 12, 1 } } },   // The person at column 9, row 1 walks to column 12 and back
            { "map", new[]
                {
                    "......#......C",
                    "..h...#..s....",
                    "......#.......",
                    "P............E",
                    "...#......h...",
                    "...#..s.......",
                    "...#..........",
                }
            },
        },
    };
}
```

- The layout needs an `E`.
- With `private` set to true, people who have noticed the player but have not attacked yet turn hostile when they see a container being opened.
- To make theft cost standing, also give the site an `owner`. `"lower"`, for example, is the lower levels. `private` alone costs nothing.

### Put in your own items and set the odds

```csharp
private static Row OwnLoot()
{
    return new Row
    {
        { "common", new Dictionary<string, int> { { "wire", 30 }, { "yourmod.sealed_parcel", 10 } } },   // The first common item is wire 75% of the time and a parcel 25%
        { "good", new Dictionary<string, int> { { "metal_ingot", 1 } } },
        { "hot", new Dictionary<string, int> { { "surgery_tool", 1 } } },
        { "jackpot", new Dictionary<string, int> { { "portable_water_purifier", 1 } } },
        { "tier_basis", new[] { 5000, 3500, 1300, 200 } },   // Common 50%, good 35%, hot 13%, jackpot 2%
        { "per_box", new[] { 2, 3, 5 } },            // Container 2, target 3, core room target 5
        { "classes", new Row
            {
                { "parts", new Row { { "name", "yourmod:goods_parts" }, { "items", new[] { "wire", "yourmod.sealed_parcel" } } } },
            }
        },
        { "prices", new Dictionary<string, int> { { "yourmod.sealed_parcel", 45 } } },
    };
}
```

- **Repeats get rarer**: each time an item is drawn, its weight is halved for the rest of the trip, so the items in a tier even out over time. Water, food and bandages are not halved. A container holds at most 2 of the same item, and a trip has at most 1 jackpot item.
- The four numbers in `tier_basis` must add up to 10000. The default is 60%, 30%, 9% and 1%.
- Outside the core room and the Gauntlet, the odds of the three better tiers are reduced further, to 75% by default. A 35% good tier becomes about 26%, and the difference goes to the common tier. Set `normal_tier_pct` to 100 to turn this off.
- The Long Night uses the price in `prices` for vigilance and challenges. What the player sells the item for comes from the item itself. Items The Long Night already has a price for do not need one.

### Scatter junk, add alarms, change the art

```csharp
private static void Decorate(Row site)
{
    site["ground_junk"] = 3;                         // 3 pieces of junk on the floor of every room
    site["alarm_pct"] = 30;                          // Each eligible room has a 30% chance of an alarm
    site["look"] = "den";                            // Another set of cover and container art
    site["ambience"] = "dumping_ground";             // The dumping ground's ambience
}
```

Call it before you register: `var depot = Depot();`, then `Decorate(depot);`, then hand `depot` to `register_site`.

Junk means things like empty bottles and glass shards, which players can pick up and throw to draw people away. Clear, fetch and sneak rooms can have an alarm, but the Gauntlet cannot, and the room needs a suitable free tile next to a wall.

### Put two more people in one room

```csharp
private static void GuardTheCore(Row ctx)
{
    foreach (Row room in (Row[])ctx["rooms"])
        if ((bool)room["core"]) Do(ctx, "extra_people", new Row { { "room", room["id"] }, { "n", 2 } });
}
```

Register it on `depart`. The extra people are the kind you set in the site's `people`, placed on floor tiles far from the entrance. In a crowded room, not all of them may fit.

### Keep scouting and the real trip the same

After a perfect stealth trip, the next trip to that site is scouted: before leaving, the objective board shows who is in each room and what the containers hold. To do that, The Long Night runs your functions ahead of time and runs them again on the real trip. Both runs must give the same result.

So use only `roll` and `pick` for anything random. They give the same results for the same trip and room every time.

```csharp
// Registered on depart: on 30% of trips the people are on guard
private static void DecideMood(Row ctx)
{
    bool wary = (bool)Do(ctx, "roll", new Row { { "chance", 300 } })["yes"];   // 300 in a thousand
    Do(ctx, "trip_set", new Row { { "name", "wary" }, { "value", wary ? 1 : 0 } });
}

// Registered on room_setup: follow the stored number
private static void ApplyMood(Row ctx)
{
    if ((int)Do(ctx, "trip_get", new Row { { "name", "wary" } })["value"] == 1) Do(ctx, "wary", null);
}
```

With `Random`, the current time, or a saved number that changes in between, the player sees one thing and meets another.

### Change standing based on how the trip went

```csharp
private static void Reputation(Row ctx)
{
    bool left = (string)ctx["way"] == "left";
    int rooms = ((int[])ctx["done"]).Length;         // How many rooms were completed
    if (left && rooms >= 3) Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 2 }, { "name", "yourmod:depot_thanks" } });
}
```

Register it on `trip_end`. `name` is the text of the extra line in the summary window. By default, one trip adds at most 15 standing per faction, and at most 5 with security. Players can change this in the mod settings. Anything above the cap is lost, and the `added` you get back is what was really added.

### Remember a number between trips

```csharp
private static void CountTrips(Row ctx)
{
    int trips = ModHelper.GetModDataInt("yourmod", "depot_trips", 0);
    ModHelper.SetModDataInt("yourmod", "depot_trips", trips + 1);
}
```

Register it on `trip_end`. Numbers stored with `trip_set` are gone when the trip ends. To keep one, save it with the vanilla `SetModDataInt`.

## Drawing a route map

- **Columns and rows**: both count from 0, up to 20. Stations, entries and exits cannot share a spot.
- **How links bend**: a link is straight if both ends are in the same row or column. Otherwise it goes across first, then down or up.

From `a` at the top left to `b` at the bottom right, there are four ways:

```text
hv          vh          hvh         vhv
a---+       a           a-+         a
    |       |             |         +---+
    b       +---b         +-b           b
```

`mid` sets where the middle part of `hvh` or `vhv` runs, in half steps: 5 means column (or row) 2.5.

- **Not allowed**: a link that passes through another station, entry or exit, and two links that share the same stretch. Two links leaving one station in the same direction count as sharing.
- **Three kinds of link**:

| `kind` | In the game |
|---|---|
| `normal` | Always open |
| `rubble` | A cave-in. The first time through, the player chooses: force through and maybe get hurt, or clear it with a tool that may break |
| `shortcut` | The Maintenance Shaft. Open for good after this map's core room has been beaten |

- **Each exit has exactly one link.** The player can leave from it when standing in the room it links to, once that room is completed. Leaving this way adds goods of the class in `goods`; how many is the first number in `per_box`.
- **Each entry has at least one link.** If you write several, one is drawn on departure. A player who has scouted the site chooses.

The five kinds of room, and when each counts as completed:

| `kind` | Name in the game | Completed when | The layout needs |
|---|---|---|---|
| `clear` | Clear | No enemies are left, including rats still in their holes | |
| `fetch` | Retrieve | Every target container `M` has been searched | At least one `M` |
| `sneak` | Sneak | The player reaches the `E` on the other side | An `E` |
| `trade` | Trade | Everyone waiting to trade has been given something, or is down | People waiting to trade, `w` |
| `rest` | Rest | On entering. Restores some health, and fills food and water | No layout; leave out `rooms` |

## Drawing a layout

One string per row, all the same length, at most 40 rows of 40 characters.

Positions count from 0, column first, then row. In this layout, `s` is at column 4, row 3, which is `4, 3` in a patrol:

```text
column  0123456789
row 0   ......#...
row 1   ..h...D..M
row 2   P.....#...
row 3   ....s.#..C
row 4   ......#...
```

- **Everything must be reachable**: from `P`, the player must be able to walk to every floor tile and next to every container. Doors count as passable, locked ones too.
- **Patrols**: each entry in `patrols` has four numbers: start column, start row, end column, end row. Someone must stand at the start, and the end cannot be a wall.
- **Rat holes**: `o` is a hole, and `holes` is how many rats are still inside. Without an `o`, `holes` does nothing.
- **Several layouts in a group**: one is drawn with equal chances on departure. Several stations can use the same group.

### Characters you can use

| Character | Meaning |
|---|---|
| `.` | Floor |
| `h` | Half cover |
| `#` | Full cover, wall |
| space | Outside the room |
| `P` | Where you come in, exactly one |
| `E` | Exit on the other side: reinforcements arrive here and enemies flee here; at most one, required in sneak rooms |
| `D` | Door |
| `L` | Locked door |
| `o` | Rat hole |
| `C` | Container |
| `M` | Target container |
| `r` | Rat |
| `s` | Scavenger |
| `w` | Scavenger waiting to talk |
| `t` | Thief |
| `k` | Thief with a knife |
| `g` | Thief with a gun |
| `m` | Mercenary, melee |
| `p` | Mercenary, pistol |
| `a` | Mercenary, SMG |
| `i` | Mercenary, rifle |
| `v` | Mercenary, shotgun |
| `j` | Mercenary, sniper rifle |
| `I` | Mercenary, rifle, standard plate |
| `H` | Mercenary, rifle, heavy plate |
| `y` | Cartel, melee |
| `q` | Cartel, gun |
| `R` | Meat rat, boss rooms only |
| `B` | Camp boss, boss rooms only |
| `b` | The camp boss's crew, boss rooms only |

What the table does not make clear:

- **`w` is a scavenger waiting to trade with the player**, with no special weapon. He does not challenge the player, and does not attack unless the player starts it. A trade room needs him; with only other people in the room, there is no one to trade with.
- **`s`, `y` and `q` challenge the player first** and attack a little later. While they have not noticed the player, they do not stop a clear room from being completed. Hurting a scavenger costs standing with the lower levels, and hurting the cartel costs standing with the black market.
- **`t`, `k`, `g` and mercenaries attack as soon as they notice the player.** Use them when a room has to be fought through. The clear room in the Old Depot only has `s` and `w`, so a player who comes in unnoticed can leave right away.
- **`B` and `b` are hostile from the start.**
- Upper and lower case mean different things for `s` and `S`, `r` and `R`, `b` and `B`, `h` and `H`, `i` and `I`. `S` cannot be used.
- To place your own enemies, or if you run out of characters, give the site a `legend`, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).

## The three moments

A moment is a point at which The Long Night calls your function. You name it when you call `register_site_moment`.

| Moment | When it is called | What it is for |
|---|---|---|
| `depart` | On departure, right after the map and layouts are drawn | Decide what this trip is like and store a few numbers |
| `room_setup` | Before every room entry, except rest rooms. Leaving and coming back calls it again, with `first` set to false | Change the room using the stored numbers |
| `trip_end` | When a trip ends, after standing has been worked out. Walking out, going down and giving up all count | Change standing, write your own save data |

`depart` and `room_setup` are also called at other times. `preview` is true then, and it is not a real trip:

| When | How often |
|---|---|
| The dry run at registration | 24 times per route map for `depart`, and 24 times per room for `room_setup`, rest rooms excepted |
| The site is scouted and selected on the objective board | Once each, and again whenever something like challenges or vigilance changes |
| Departing for a scouted site | One extra run for the route map, besides the real one |

So do not open windows, write save data or hand out items in these two. If you have to, check `(bool)ctx["preview"]` first and skip when it is true. `trip_end` is called once per trip and never ahead of time.

- **Storing numbers**: all functions of a site can read what `trip_set` stored. For example, `depart` stores `guarded` and `room_setup` reads it.
- **Changing values in `ctx` does nothing.** They are copies. Only the actions change the game.
- **`ctx` only works during that one call.** Saving it and calling an action later has no effect.
- **If your function throws**: it is logged and not called again on this trip. What it already did stays, and the site keeps working. If it throws during registration, the site is accepted without that function.
- **At most 500 actions per call.** Past that it is stopped. An endless loop that calls no action freezes the game, and The Long Night cannot stop it.
- **Several functions on one moment** are called in the order you registered them.

## Names you cannot change after release

| Name | What happens if you change it |
|---|---|
| The site ID, such as `yourmod.depot` | Gauntlet records, vigilance and shortcuts all start over |
| A route map's `id` | Shortcuts opened on that map close again |

Everything else can change: text, group names, class keys, function names. When a site's contents change, players lose their scouting of it and have to scout again. Changing only the code inside a function does not affect scouting.

When a player disables your mod, the site disappears from the objective board. Its records stay in the save and are used again once the mod is back on.

## What is checked at registration

After a save loads, The Long Night does a dry run of every site on all three difficulties, a little each frame so the game does not freeze. A site registered during a trip waits until the trip is over.

**One problem rejects the whole site.** The log says which map, station or layout it was. If The Long Night itself fails while reading or testing a site (the log says `收的时候出错`), only that site is rejected and the others are still accepted. The same goes for enemies and intent cards. There are only three exceptions, where the site is still accepted:

- A field name that does not exist is ignored.
- An item ID the game does not have is dropped. If that empties a tier or a class of goods, the whole site is rejected.
- A room group that no station uses is dropped.

What is checked:

- Fields: all required ones are there, with the right type and in range.
- Maps: the rules in [Drawing a route map](#drawing-a-route-map). From every entry, normal links must reach every station and at least one exit.
- Layouts: the rules in [Drawing a layout](#drawing-a-layout). Exactly one `P`, at most one `E`.
- Loot: at least one item in each of the four tiers, with a weight of 1 or more. Items The Long Night has no price for need one in `prices`.

## Reference: register_site

Registers a site.

```csharp
register_site(string id, Dictionary<string, object> site)
```

| Parameter | What to pass |
|---|---|
| `id` | The site ID, `"mod ID.name"`. The name may only use lowercase letters, digits, `_` and `-` |
| `site` | The site's dictionary; its fields are in the next section |

- **Where to call it**: `ModHook.OnModItemDirectoryInit`.
- **Registering twice**: for the same ID, the last one counts. If the last one is rejected, the earlier one is removed too.
- **Changing the dictionary after registering** does nothing, because The Long Night keeps a copy. Register again instead.

## Reference: site fields

All types are built-in .NET types:

- Numbers are whole numbers. A decimal such as `1.5` rejects the site.
- Each level is a `Dictionary<string, object>`. Tables from item to number, such as `common`, `prices` and `extras`, can be a `Dictionary<string, int>`.
- Lists can be arrays or `List`. `tier_basis` and `per_box` must be `int[]`.
- true and false are `bool`.
- Localization keys are all written as `"mod ID:key"`.

To list these fields from code, use `site_fields`. It returns field name → description.

**The site**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `name` | Required: Site name, a localization key |
| `who` | Required: The Occupants line on the objective board, a localization key |
| `dangers` | Required: The Threats line, a localization key |
| `loot_text` | Required: The Loot line, a localization key |
| `story` | Required: The paragraph under the name, a localization key |
| `tier` | Required: Danger tier, 0 to 3 |
| `people` | Required: Who reinforcements and extra people are: scavengers, thieves, cartel or mercs; or one enemy (the name of one of The Long Night's enemies, the same names like takes when you register an enemy, or the id of an enemy you registered), or a list of enemies picked at random, repeat one to make it more likely; not rats or boss-room-only enemies |
| `legend` | Legend: one character in your layouts to an enemy (the name of one of The Long Night's enemies, the same names like takes when you register an enemy, or the id of an enemy you registered). Any character works; if it clashes with the character list, yours wins in this site. Leave out to use only the character list |
| `maps` | Required: One or more route maps |
| `rooms` | Required: Room groups: group name to its layouts |
| `loot` | Required: Loot |
| `source_name` | Mod name to show, defaults to your mod's own name |
| `picture` | Card picture as "mod_id:picture", from Textures/Items in your mod; a plain block if left out |
| `deck` | Which deck it is drawn on: lower (default) or upper |
| `sweep` | true = sweep (criminals and pests), false = infiltration (default) |
| `owner` | Which faction owns the goods: lower, upper, security, black_market, revolution; none if left out |
| `look` | Art set: common (default), den (different cover and containers) or cartel (different floor, walls, cover and containers) |
| `ambience` | Name of a vanilla ambience track, none if left out |
| `alarm_pct` | Percent of eligible rooms with an alarm, default 0; at most 100 |
| `ground_junk` | Pieces of junk on the floor, default 0; at most 50 |
| `boss` | Boss room settings; if present, some station must have boss = true |

- **`tier`** is the number of skulls on the card. It does not make enemies stronger. At 1 or more, the trip uses up food and water. At 0, it only does after the player has been to the Thieves' Den.
- **`people`** has four values. `scavengers` are `s`, `thieves` are thieves with a pipe, `t`, and `cartel` are cartel members with melee weapons, `y`. `mercs` are mercenaries armed in the same proportions as the ones in that layout, or with pistols if it has none.
- **`people`** also takes the name of an enemy, or a list of names, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).
- **`sweep`** only changes whether the card says "Clear-Out" or "Infiltration".
- **`owner`**: taking goods from a `private` room counts as stealing from this faction and costs standing with it.
- **`ambience`** can be `dumping_ground`, `commissary` or `dr_jackson` (the inventor).
- **`deck`**: one page of the objective board holds four sites on the lower deck and one on the upper deck. The rest go to the next page.

**One map in `maps`**

| Field | What to write |
|---|---|
| `id` | Required: Map name, unique within the site, lowercase letters, digits and _ only; it is part of a save key, so never change it after release |
| `stations` | Required: Stations, one dictionary each |
| `links` | Required: Links, one dictionary each |
| `entries` | Required: Entry positions: a list of [column, row], 1 to 10; column and row at most 20 |
| `exits` | Required: Exits, one dictionary each |

**One station in `stations`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, from 0, at most 20 |
| `row` | Required: Row on the map, from 0, at most 20 |
| `kind` | Required: clear, fetch, rest, sneak or trade |
| `danger` | Danger, 1 to 4; only shown to the player on the route map, it does not change enemies; required except for rest |
| `rooms` | Which room group to draw the layout from; required except for rest |
| `core` | Core room: holds the guaranteed target container and uses the core-room alarm reinforcements; default false |
| `side` | Side branch, default false |
| `boss` | Boss room, default false; at most one per map, must be clear, always a side branch |

- **`danger`** is the number of skulls on the route map card. It is only shown to the player and does not change enemies.
- **`core`** does four things: target containers use the third number in `per_box`; `core_hot` hot items are guaranteed; beating it opens the shortcut; and when tonight's conditions add people, this room gets them first. Mark one per map.
- **`side`** puts "Side" on the route map card.

**One link in `links`**

| Field | What to write |
|---|---|
| `a` | Required: One end: a station number from 0, or "E0" for an entry, "X1" for an exit |
| `b` | Required: The other end, same format |
| `kind` | normal (default), rubble, or shortcut (opens after the core room is beaten); links to an entry or exit must be normal |
| `path` | How the line bends from a to b: hv (default), vh, hvh, vhv |
| `mid` | Where the middle part of hvh or vhv runs, in half tiles: 5 means column (row) 2.5; default 0 |

**One exit in `exits`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, at most 20 |
| `row` | Required: Row on the map, at most 20 |
| `goods` | Required: Which class of goods it gives: a key of loot.classes |

**One layout in `rooms`**

| Field | What to write |
|---|---|
| `map` | Required: One string per row, all the same length; see the character list; at most 40 rows of 40 characters |
| `private` | Someone's home: opening containers counts as theft, default false; reputation only drops if board has an owner |
| `holes` | Rats still waiting in the holes, default 0; at most 50. Only matters if the layout has a hole (o) |
| `patrols` | Patrols: a list of [x1, y1, x2, y2]; someone must stand at the start |

**`loot`**

| Field | What to write |
|---|---|
| `common` | Required: Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Required: Good tier |
| `hot` | Required: Hot tier |
| `jackpot` | Required: Jackpot tier |
| `junk` | Junk, default none |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |
| `core_hot` | Guaranteed hot items in the core room, default 1; at most 50 |
| `boss_hot` | Guaranteed hot items in the boss room, default 1; at most 50 |
| `normal_tier_pct` | Odds of better tiers in ordinary rooms, in percent, default 75; at most 100 |
| `boss_box_less` | Items fewer per container in the boss room, default 0; at most 50 |
| `classes` | Required: Classes of goods for the exits: name to dictionary, at least one |
| `prices` | Item id to base price; items The Long Night already prices are ignored |

- **`junk_pct`** needs `junk`. With `junk_pct` alone, no junk appears.
- **`core_hot`** items are in the target containers of the core room, and each of those containers gets this many. Without a core room there are none.
- **Containers in the Gauntlet**, target or not, all hold the third number in `per_box` minus `boss_box_less`, and at least 1.

**One class in `classes`**

| Field | What to write |
|---|---|
| `name` | Required: Name of the class, a localization key |
| `items` | Required: Item ids in it |

What you list in `items` also has to be in the four tiers. On leaving, goods of this class are picked from the loot table. If the table has none of them, the goods come from the whole table.

**`boss`**

| Field | What to write |
|---|---|
| `hp_expert` | Extra boss HP on expert, default 0; only R and B use it |
| `hp_master` | Extra boss HP on master, default 0; only R and B use it |
| `extras` | Guaranteed items: item id to count; at most 50 each |
| `gun_mods` | One gun attachment from this list always drops |
| `why` | One more line on the route map card, a localization key |

## Reference: register_site_moment

Registers a function for your own site.

```csharp
register_site_moment(string source, string name, string siteId, string moment, Dictionary<string, object> options, Action<Dictionary<string, object>> act)
```

| Parameter | What to pass |
|---|---|
| `source` | Your mod ID |
| `name` | A name for this function, used in the log |
| `siteId` | The site ID; it must be your own site |
| `moment` | `"depart"`, `"room_setup"` or `"trip_end"` |
| `options` | Nothing to set at present; pass `null` |
| `act` | The function; it receives a `ctx` |

- **Registering twice**: for the same site, moment and name, the last one counts.
- **Order**: a function can be registered before its site. If the site is rejected, so is the function.

## Reference: ctx

Cast each value to the type in this table:

| Type | Which |
|---|---|
| `string` | `site`, `moment`, `difficulty`, `way` |
| `bool` | `preview`, `boss_cleared`, `first` |
| `int` | `day` |
| `int[]` | `done` |
| `Dictionary<string, object>` | `standing`, `room` |
| `Dictionary<string, object>[]` | `rooms` |

The keys of `standing` are `lower` (lower levels), `upper` (upper levels), `security`, `black_market` and `revolution`. The values are `int`.

One room in `rooms`:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | The room number, which is its position in `stations` |
| `kind` | `string` | `clear`, `fetch`, `rest`, `sneak` or `trade` |
| `rooms` | `string` | The layout group it uses; an empty string for rest rooms |
| `danger` | `int` | Danger |
| `core`, `side`, `boss` | `bool` | Whether it is the core room, a side branch or the Gauntlet |

**What is in `ctx`**

| Key | Moment | What it is |
|---|---|---|
| `site` | all | Site id |
| `moment` | all | Name of this moment |
| `preview` | all | true = a preview (scouting or validation); do not open windows or write saves |
| `day` | all | Day number when the trip started |
| `difficulty` | all | normal, expert or master |
| `standing` | `depart` | Standing by faction: faction to number |
| `boss_cleared` | `depart` | Whether the boss room here was ever beaten |
| `rooms` | `depart` | Rooms of this trip, one dictionary each: id, kind, rooms, danger, core, side, boss |
| `room` | `room_setup` | The room being set up, same as one entry of rooms |
| `first` | `room_setup` | First time in this room on this trip |
| `way` | `trip_end` | left, shed (dropped the bag), down, or gave_up (also when no room was entered) |
| `done` | `trip_end` | Ids of the rooms that were completed |

An action is a `Func<Dictionary<string, object>, Dictionary<string, object>>`: parameters go in as a dictionary, and a dictionary comes back. `pick(n) → at`, for example, means you pass `n` and read `at` from what comes back. `yes` is a `bool`; `at`, `value` and `added` are `int`. An action without parameters accepts `null`.

**Actions in `ctx`**

| Action | Moment | What it does |
|---|---|---|
| `roll(chance) → yes` | all | Roll once; chance is per mille, 0 to 1000 |
| `pick(n) → at` | all | Pick one of n; at is 0 to n-1 |
| `trip_get(name) → value` | all | Read a number kept for this trip; 0 if never written |
| `trip_set(name, value)` | all | Write a number kept for this trip; whole numbers only |
| `extra_people(room, n)` | `depart` | Put n more people in this room, 1 to 20; not in rest rooms |
| `log(text)` | all | Write a line to the log |
| `wary()` | `room_setup` | The people inside are hostile from the start |
| `dark()` | `room_setup` | The power is out in this room |
| `add_rep(faction, n, name) → added` | `trip_end` | Add n standing (negative to take away), caps still apply; name is the localization key shown in the summary. added is what really changed |

- **`roll`**: 300 is 30%, and 1000 always succeeds. Below 0 counts as 0, above 1000 as 1000.
- **`extra_people`**: several calls for one room add up; each adds 1 to 20.
- **`wary`**: people who have not noticed the player, or who would challenge first, are hostile from the start. Those waiting to trade, `w`, are not affected.
- **`dark`**: people in the room notice the player from 1 tile less, and the optimal range of every gun is 1 tile shorter. The player's gun keeps its range with a light on.
- **`add_rep`**: `faction` is one of the five keys of `standing`. `n` is 1 to 1000, or -1 to -1000. `name` is written as `"mod ID:key"`.
- **`log`** writes `[yourmod.depot] your text`. Runs ahead of time add "（预先看）" (preview) before your text, and the dry run at registration writes nothing.

To list what a moment offers from code, use `site_moment_fields`. Pass the name of the moment; it returns name → description.

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `地点登记` (site registration). For errors while a function runs, search for `[登记] yourmod.depot`. The log is in Chinese; the tables below give the meaning.

A rejected site looks like this, with one reason per line. This one says that a required `danger` is missing, and that the parcel has no price:

```text
!! [地点登记] yourmod.depot 没收（来自 yourmod）：
   maps[0].stations[2].danger：必填，没写
   loot.prices：yourmod.sealed_parcel 没有价，长夜的价目表里也没有
```

`maps[0].stations[2]` is station 2 of the first map; both count from 0. `rooms.yard[0]` is the first layout in the group `yard`.

The registration call:

| Log line | Why | Fix |
|---|---|---|
| `!! [地点登记] yourmod.depot 没收：source 要写你的模组 id` (write your mod ID in source) | The dictionary has no `source` | Add it, the same as in `manifest.xml` |
| `…没收：id 要写成 "yourmod.名字"，名字只用小写字母、数字、_、-` (the ID must be "yourmod.name", in lowercase letters, digits, _ and -) | The first part of the site ID differs from `source`, or the ID has a capital letter or one dot too many | Change the ID |
| `source：没有启用叫 yourmod 的模组` (no enabled mod has this ID) | `source` differs from the ID in `manifest.xml` | Make them the same |
| `…没收：正在跑你的函数，这时不收` (not accepted while your function runs) | You registered from inside one of your site functions | Move it to `ModHook.OnModItemDirectoryInit` |
| `存档键 … 的撞了，换个 id` (save keys clash, use another ID) | Another site leads to the same save name, such as `m.x` and `expert_m.x` | Use another site ID |

Fields:

| Log line | Why | Fix |
|---|---|---|
| `[地点登记] yourmod.depot colour：没有这一栏，不管它` (no such field, ignored) | The field name is wrong. The site is still accepted | Check the tables above |
| `tier：必填，没写` (required, missing) | The field is missing or `null` | Add it |
| `tier：要整数，给的是 1.5（Double）` (needs a whole number) | You passed a decimal or text | Pass a whole number |
| `loot：要一张表（Dictionary<string, object>），给的是 …` (needs a dictionary) | The dictionary has another type | Write `new Row { … }` |
| `maps[0].stations[0].danger：要 1 到 4，给的是 5` (must be 1 to 4) | Out of range | Change the number |

Route maps:

| Log line | Why | Fix |
|---|---|---|
| `maps[0].stations[0].rooms：没有叫 "yrad" 的房间组` (no such room group) | The group names do not match | Use the same name in both places |
| `maps[0].exits[0].goods：loot.classes 里没有 "food"` (not in loot.classes) | That class of goods does not exist | Use a key from `classes` |
| `maps[0]：#0(1,1) 和 #1(1,1) 压在一起` (these overlap) | Two stations are in the same spot. `#0(1,1)` is station 0 at column 1, row 1 | Move one |
| `maps[0]：线 … 从 #1(2,1) 身上穿过` (a link passes through a station) | The link crosses another station | Change `path`, or move the station |
| `maps[0]：线 … 和线 … 叠在同一段上` (two links share a stretch) | Two links run along the same stretch | Give one of them another `path` |
| `maps[0]：从 E0 走普通的线，走不到 #3(1,0)` (not reachable by normal links) | Only rubble or a shortcut leads there | Add a normal link |
| `maps[0].exits[0]：要正好一条线，现在是 0 条` (needs exactly one link) | The exit has no link, or several | Keep exactly one |
| `maps[0]：有检修通道就要有一站 core，它靠核心房打通过才开` (a shortcut needs a core room) | The map has no core room | Set `core` on a station |

Layouts and loot:

| Log line | Why | Fix |
|---|---|---|
| `rooms.yard[0]：第 1 行 10 个字，第 0 行 11 个，要一样长` (rows must be the same length) | One row is short | Fill it up |
| `rooms.yard[0]：第 0 行有“x”，不认识这个字` (unknown character) | The character is not in the table | See [Characters you can use](#characters-you-can-use) |
| `rooms.yard[0]：第 0 行有“d”，这个字没开放（…）` (character not available) | The Long Night uses it itself | Use another one |
| `rooms.yard[0]：从入口走不到 箱子 …` (container not reachable) | Walls close it off | Open a way |
| `rooms.yard[0]："B"（营地头儿，只许放在难关房）` (Gauntlet only) | An ordinary room has `R`, `B` or `b`, or shares its group with the Gauntlet | Give the Gauntlet its own group |
| `rooms.hall[0].patrols[0]：起点 (9,1) 上没有人` (no one at the start) | The patrol position is off | Count from 0, column first |
| `[地点登记] yourmod.depot loot.common：没有 wrie 这样东西，划掉` (no such item, dropped) | The item ID is wrong, or the item is not in the game yet. The site is still accepted | Correct the ID |
| `loot.hot：一样都不剩，每档至少一样` (nothing left in this tier) | Every item in this tier was dropped | Correct the IDs, or add an item |
| `boss：没有一站写了 boss = true` (no station has boss = true) | The `boss` field is there, but no map has a Gauntlet | Set `boss` on a station, or remove the field |

Functions:

| Log line | Why | Fix |
|---|---|---|
| `!! [地点登记] yourmod.depot 的函数 yourmod:guard@depart 不接：depart 抛了 …` (function not accepted, it threw) | Your function threw during the dry run. The site is still accepted | The error name follows; fix the function |
| `[登记] yourmod.depot 的 yourmod:guard@depart：抛了异常，这一趟不再叫它：…` (threw, not called again this trip) | It threw during a trip | Fix the function |
| `[登记] …：动作调得太多，停在这里` (too many actions, stopped) | More than 500 actions in one call | Check your loops |
| `[登记] …：extra_people：没有这间房，或这间房里不打仗，不做` (no such room, or no fighting there) | The room number is wrong, or it is a rest room | Use the `id` from `rooms`, and skip rooms whose `kind` is `rest` |
| `[登记] …：add_rep 的 name 要写成 "模组 id:键"，不做` (write name as "mod ID:key") | The mod ID and colon are missing | Write `"yourmod:depot_thanks"` |
| `[登记] …：函数返回以后又用它的 ctx，不做` (ctx used after the function returned) | You saved `ctx` and used it later | Use it only inside the function |

Nothing in the log, but something is off:

| What you see | Why |
|---|---|
| No "地点登记" in the log at all | Your registration code never ran. The mod is not enabled, or `Lookup` returned `null` |
| The card shows text like `yourmod:depot_name` | The part after the colon is not in your localization table |
| The card picture is a plain dark block | The picture is not in `Textures/Items/`, or its name is wrong. A wrong picture name is not logged |
| The player meets something other than what scouting showed | A function uses something random besides `roll` and `pick`, or reads a number that changes |
| A clear room can be left right away | It only has people who challenge first or wait to trade, see [Characters you can use](#characters-you-can-use) |
