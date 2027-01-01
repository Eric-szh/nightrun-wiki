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

Vigilance, scouting, the schedule, tonight's conditions, challenges and standing all follow The Long Night's own rules. You do not write them. High vigilance makes the loot cheaper; to add people as well, write `alert_order` on the map.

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
        { "ambience", "yourmod:hum" },        // Sounds/hum.ogg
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

A map with a shortcut must have a core room, or `shortcut_after` set to `"boss"` and a Gauntlet. Every station must be reachable from at least one entry by normal links alone, so the link from station 0 to the side branch cannot be left out.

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

## Keeping numbers in buttons and moments

`trip_get` and `trip_set` also work in button functions (`register_action`) and moment functions (`register_moment`). They read and write the same numbers as site functions. Interface version 9. This button works once per trip:

```csharp
// Call out: once per trip
static void Radio(Row ctx)
{
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.radio" } })["value"] == 1) { Do(ctx, "refuse", new Row()); return; }
    Do(ctx, "trip_set", new Row { { "name", "yourmod.radio" }, { "value", 1 } });
    Do(ctx, "play", new Row { { "sound", "radio" } });   // use the name of a sound in your mod
}
```

All mods share these numbers within a trip, so start names with your mod id. Numbers written in previews and scouting are not kept.

## Zones, stations without a fight, and rules per room (trial)

From interface version 10. **Trial**: field and action names may still change, so check the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) before you release.

### Give some rooms their own rules

`zones` splits the map, and `zone` on each station says which one it belongs to. Fields you leave out keep the usual rules.

```csharp
private static Row SquareMap(Row site)
{
    site["zones"] = new[]
    {
        new Row { { "id", "square" }, { "name", "yourmod:zone_square" }, { "color", "#529A97" }, { "spotted", false }, { "crowd", false }, { "alarm", false }, { "needs", false }, { "headscarf_anytime", true } },   // The square is a public place
        new Row { { "id", "inside" }, { "name", "yourmod:zone_inside" }, { "color", "#C87145" } },              // Inside: the usual rules
    };
    return new Row
    {
        { "id", "square" },
        { "entry_exit", true },                      // You can leave the way you came in
        { "stations", new[]
            {
                new Row { { "col", 1 }, { "row", 1 }, { "kind", "trade" }, { "danger", 1 }, { "rooms", "market" }, { "zone", "square" }, { "never_blocks", true } },
                new Row { { "col", 2 }, { "row", 1 }, { "kind", "fetch" }, { "danger", 3 }, { "rooms", "store" }, { "zone", "inside" }, { "name", "yourmod:room_store" }, { "vault", true } },   // No core room; the best loot is here
                new Row { { "col", 1 }, { "row", 2 }, { "kind", "stop" }, { "zone", "square" } },   // A station without a fight
            }
        },
        { "entries", new[] { new[] { 0, 1 } } },
        { "exits", new[] { new Row { { "col", 3 }, { "row", 1 }, { "goods", "parts" } } } },
        { "links", new[]
            {
                new Row { { "a", "E0" }, { "b", 0 } },
                new Row { { "a", 0 }, { "b", 1 } },
                new Row { { "a", 0 }, { "b", 2 } },
                new Row { { "a", "X0" }, { "b", 1 } },
            }
        },
    };
}
```

- **`name` and `color` on a zone**: the name is written on the route map. Lines inside the zone and the title bars of its cards use the colour, and lines between two zones are grey. A zone without a colour does not count as one: its lines to another zone use that zone's colour. Drawn as usual if no zone has one.
- **`loot` on a zone**: containers in this zone draw from it. It is written like the site's `loot`, with only `common`, `good`, `hot` and `jackpot`. Tier odds, items per container and junk come from the site, and so do exit goods and job rewards.
- **`name` on a station**: the title of its card, instead of the kind of room. On a core or Gauntlet room it also replaces that label.
- **`never_blocks`**: after the first visit the player can walk on without completing the room. It does not count toward the rooms completed and does not unlock extracting at any time.
- **`vault`**: on a map without a core room, this marks the room that holds the guaranteed loot.
- **`shortcut_after`**: with `"boss"`, beating the Gauntlet opens the shortcuts, and no core room is needed.
- **`headscarf_anytime`**: putting it on in front of people turns those waiting to trade or challenging the player hostile. If someone in that room has already seen the player, they still count as recognized there.
- **A map without a core room** never counts as beaten, unless `shortcut_after` is `"boss"`.

### Add a station without a fight

Set `kind` to `stop` and leave out `rooms` and `danger`. When the player gets there, The Long Night calls your function registered on `arrive`.

```csharp
// Registered on depart: the station is missing on half of the trips
private static void MaybeAway(Row ctx)
{
    if ((bool)Do(ctx, "roll", new Row { { "chance", 500 } })["yes"]) Do(ctx, "absent", new Row { { "room", 2 } });
}

// Registered on arrive: take on a job and show a line in the right column
private static void TakeJob(Row ctx)
{
    if ((bool)ctx["preview"]) return;
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 0) return;   // Already taken
    Do(ctx, "trip_set", new Row { { "name", "yourmod.job" }, { "value", 1 } });
    Do(ctx, "trip_set", new Row { { "name", "yourmod.pass" }, { "value", 1 } });   // People inside let you pass once
    Do(ctx, "route_note", new Row { { "name", "job" }, { "text", "yourmod:depot_job" } });
    Do(ctx, "complete", null);
}

// Registered on room_done: room 1 completed, job done, line removed
private static void JobDone(Row ctx)
{
    if ((bool)ctx["preview"] || (int)((Row)ctx["room"])["id"] != 1) return;
    if ((int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 1) return;
    Do(ctx, "trip_set", new Row { { "name", "yourmod.job" }, { "value", 2 } });
    Do(ctx, "route_note", new Row { { "name", "job" } });
}
```

Without `complete` the station is not completed: you cannot pass through it, so the stations behind it stay unreachable. `arrive` is called on every visit, before and after completing it. `text` in `route_note` is a localization key, and `{0}` in it becomes `n`. For dialogs, money and giving items, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).

### Change the rules of one room

These go in `room_setup` and only affect that room.

```csharp
// Registered on room_setup: with the job, the first person to see you lets you pass
private static void KnownFace(Row ctx)
{
    if ((int)((Row)ctx["room"])["id"] != 1) return;
    Do(ctx, "no_challenge", null);                   // Hostile on sight, no challenge first
    Do(ctx, "let_go", new Row { { "name", "yourmod.pass" } });   // As many times as the number in yourmod.pass
    Do(ctx, "people", new Row { { "n", -1 } });      // One person fewer
    Do(ctx, "notice", new Row { { "n", 1 } });       // Everyone notices from 1 tile farther
    Do(ctx, "send_home", new Row { { "item", "furnace" } });   // A furnace that stays put; complete the room and it is sent to the store on extraction
}
```

- **`let_go`**: each time someone lets you pass, that number goes down by 1. They leave you alone, but you count as spotted on this trip. It does not work while a headscarf is worn.
- **`people`** is settled on the first visit. Leaving and coming back does not change it.
- **`not_theft`**: opening containers here is not theft, whatever `private` in the layout says.
- **`send_home`** puts an item in this room, just like the layout field. You decide which room gets it: for example, roll once on departure, keep the result with `trip_set`, then check `room["id"]`.

### Place a locked box

A box you have to take apart to open. Clicking it opens a panel where the player removes screws, wires and batteries one by one. A mistake is noisy and destroys some of the items.

```csharp
// Register it with the site, before register_site
private static void RegisterCrate(Func<string, object> lookup)
{
    var box = lookup("register_locked_box") as Action<string, string, Row>;
    if (box == null) return;                         // The Long Night is older than API version 10
    box("yourmod", "crate", new Row
    {
        { "name", "yourmod:crate" },
        { "layers", new[]
            {
                new Row { { "steps", new[] { 5, 7 } }, { "goods", new Row { { "any", 2 } } } },   // Outer layer: 2 items at ordinary odds
                new Row { { "steps", new[] { 5, 7 } }, { "goods", new Row { { "good", 1 }, { "hot", 1 } } } },   // Inner layer: 1 good and 1 hot item
            }
        },
        { "on_take", (Action<Row>)TookFromCrate },
    });
}

// L in a layout is this box
private static Row CrateLegend() { return new Row { { "L", "yourmod:crate" } }; }

// Registered on room_setup: hired by the owner, you may open the one in room 2; other containers there are still theft
private static void HiredToOpen(Row ctx)
{
    if ((int)((Row)ctx["room"])["id"] != 2 || (int)Do(ctx, "trip_get", new Row { { "name", "yourmod.job" } })["value"] != 1) return;
    Do(ctx, "locked_box", new Row { { "kind", "yourmod:crate" }, { "not_theft", true } });
}

// Called for each item taken out
private static void TookFromCrate(Row ctx)
{
    if ((bool)((Row)ctx["box"])["not_theft"]) Do(ctx, "trip_set", new Row { { "name", "yourmod.kept" }, { "value", 1 } });   // Remember it and settle up in trip_end
}
```

- **Placing it**: put it in the `legend` of the site, or place it on a tile with the `locked_box` action in `room_setup`. It does not count as a `C` or `M` in the layout; those work as before.
- **Opening it**: the player has to stand next to it, and opening the panel costs no AP. The outer layer is an access panel held by screws. The innermost one holds red locks; while a lock has power, nothing connected to it may be touched. The parts are placed at random for each box, and every panel can be solved.
- **Two red locks**: the panel with the red lock has two of them, each on its own circuit, and both must be taken off to open it. A layer that rolls 2 or 3 steps has no room for two and gets one.
- **`layers`**: with 1 layer there is only the panel with the red lock. With 2, the outer one opens first; the player takes its items and decides whether to go on.
- **Mistakes and prying**: they destroy items in the current layer only, rounded up. A crowbar needs no other tool, but every try is noisy and may fail.
- **The number of steps left** is not shown anywhere in the game. Do not give it away in your own text either.
- **Half-finished work** stays as it is when the player closes the panel, or leaves the room and comes back. If the turn ends because the player ran out of AP, the panel reopens on their next turn, unless they were spotted, challenged, attacked or approached in between.
- **Theft** depends on the room. To allow just this box, use `not_theft` in `locked_box`.
- **Items** are rolled from the loot table of the room, the same `loot` as in [Reference: site fields](#reference-site-fields). Use `items` for things that are always there.

**Fields of a locked box**

| Field | What to write |
|---|---|
| `name` | (required) Name, a localization key; also the title of the panel window |
| `layers` | (required) Layers of locks from outside in, 1 or 2, one dictionary each: steps is [fewest, most] steps, 2 to 10; goods says how many items it rolls when opened: any uses the odds of an ordinary container, common, good, hot and jackpot take that tier, all from the room's loot table; items is a list of item ids that are always there. goods and items can both be left out. With two layers the outer one is an access panel held by screws, without power; the innermost holds two red locks, each wired to a battery (one if the layer rolls 2 or 3 steps) |
| `picture` | Picture of the box: one name, looked up the same way as picture in register_ground; the built-in red chest by default |
| `steps_per_ap` | Steps you get for 1 AP, 1 to 6, default 2. Unused ones are lost at the end of the turn |
| `screwdriver` | Item you need for screws and for the red lock, default screwdriver (a parts organizer also counts for it); "" for none |
| `wire_cutter` | Item you need for wires, default wire_cutter (a wire spooler also counts for it); "" for none |
| `wrong_ruin` | Percent of this layer's items destroyed by a mistake, rounded up, default 50 |
| `pry_ruin` | Percent of this layer's items destroyed by prying it open, rounded up, default 50 |
| `pry_ap` | AP for one try with a crowbar, 1 to 9, default 2 |
| `pry_chance` | Percent chance that one try opens it, default 50; 0 means it cannot be pried |
| `noise` | Tiles a mistake or a try with the crowbar can be heard, 0 to 20, default 6: like prying a lock, people who have not noticed you raise the alertness bar; 0 is silent |
| `on_step` | Called after each part comes off; part in ctx says which: screw, wire, battery, lock or cover |
| `on_open` | Called after a layer opens; how in ctx is clean, wrong (sprung by a mistake) or pry |
| `on_wrong` | Called after a mistake, before on_open |
| `on_pry` | Called after each try with the crowbar; opened in ctx says whether it worked |
| `on_take` | Called when one of its items is taken out, including when it is stacked onto one you carry, and again if it is put back and taken once more. item in ctx is the item id. This function only gets look, trip_get, trip_set, route_note, get_state, set_state, drop_state and tell |

### Let a station show a registered event

An event is registered on its own and is not tied to a site. A `stop` station with `events` draws one of them on departure. Your events can also appear at sites from The Long Night or other mods, as long as they have such a station.

```csharp
// Register it along with your site; a station with { "kind", "stop" }, { "events", true } can draw it
private static void RegisterEvents()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_event");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.lost_porter", new Row
    {
        { "source", "yourmod" },
        { "sites", new[] { "yourmod.depot" } },   // Leave out to allow every site
        { "weight", 2 },
        { "when", (Func<Row, bool>)(ctx => (int)ctx["day"] >= 3) },
        { "still", (Func<Row, bool>)(ctx => Unseen(ctx) >= 0) },   // If every room has been entered, the next event takes its place
        { "who", "yourmod:porter_name" },
        { "lines", new[] { "yourmod:porter_line" } },
        { "choices", new[]
            {
                new Row
                {
                    { "text", "yourmod:porter_cut_power" }, { "pays", "yourmod:porter_cut_power_note" },
                    { "can", (Func<Row, string>)(ctx => (bool)ctx["spotted"] ? "yourmod:porter_scared" : null) },   // Greyed out with a reason once spotted
                    { "act", (Action<Row>)(ctx => Do(ctx, "dark", new Row { { "room", Unseen(ctx) } })) },
                },
                new Row { { "text", "yourmod:porter_pass" } },   // Does nothing
            }
        },
    });
}

// The first room with a fight that has not been entered; -1 if there is none
private static int Unseen(Row ctx)
{
    foreach (Row room in (Row[])ctx["rooms"])
        if (!(bool)room["entered"] && (string)room["kind"] != "stop" && (string)room["kind"] != "rest") return (int)room["id"];
    return -1;
}
```

- **How they are drawn**: on departure, events whose `when` holds are put in order by `weight`. Each station gets one, with no repeats on a trip. Scouting shows the same result as the real trip.
- **No event at all**: the station is missing on that trip. If other places can only be reached through it, it stays and completes on arrival. To make the station itself rare, keep using `absent` in `depart`.
- **On arrival**: `still` is asked first. If it does not hold, the next event in order takes its place. If none hold, the station counts as completed.
- **After a choice**: `act` is called once and the station is completed. A "Leave" is always added at the end; it does not count as a choice, and the same event is there next time. For how dialogs work and what a choice can do, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).
- **`when`, `still` and `can` only answer questions**: their ctx has the values plus `roll`, `pick`, `trip_get` and `log`. Asking again at the same station gives the same rolls.
- **Changing other rooms**: in `act` and `arrive`, call `dark`, `people` and the like with an extra `room`. Only rooms with a fight that have not been entered can be changed, and it takes effect on entering.
- **A station with `events` does not call `arrive`**.
- **On the route map**: until the player gets there, the card shows only "?" and its lines are dashed purple. A `name` on the station appears after that.

### Put someone to talk to in a room

A person is registered on their own and belongs to a group. A station with a room has `people`: how many of which group come. Every layout it uses has `people_at`: where that group stands. Who comes is drawn on departure. Clicking a person opens a dialog.

```csharp
// Register along with your site; the station has { "people", new Row { { "vendor", 1 } } } and the layout has { "people_at", new Row { { "vendor", new[] { new[] { 4, 1 } } } } }
private static void RegisterPeople()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_person");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.mechanic", new Row
    {
        { "source", "yourmod" }, { "group", "vendor" },
        { "sites", new[] { "yourmod.depot" } },
        { "name", "yourmod:mechanic_name" }, { "look", "maleScav1" }, { "piece", "yourmod:mechanic" },   // Textures/Items/mechanic.png
        { "enemy", "scavenger" },   // Fights like a scavenger
        { "weight", 3 },
        { "hello", new[] { "yourmod:mechanic_hello", "yourmod:mechanic_story" } },   // One page each
        { "again", "yourmod:mechanic_again" },
        { "refuse", (Func<Row, object>)(ctx => (int)((Row)ctx["standing"])["lower"] < 0 ? "yourmod:mechanic_refuse" : null) },   // Refuses while standing with the lower deck is negative
        { "trade", new Row   // The "Trade" button opens a counter
            {
                { "lines", "yourmod:mechanic_shop" }, { "goods", new object[] { "wire", new Row { { "tier", "good" } } } },
                { "sell", 120 }, { "buy", 70 }, { "budget", 200 },
            }
        },
        { "options", new[]
            {
                new Row
                {
                    { "text", "yourmod:mechanic_patch" }, { "pays", "yourmod:mechanic_patch_price" },
                    { "can", (Func<Row, string>)(ctx => (int)Do(ctx, "cash", null)["value"] >= 30 ? null : "yourmod:mechanic_poor") },   // Greyed out with a reason when short of money
                    { "act", (Action<Row>)(ctx => { if ((bool)Do(ctx, "pay", new Row { { "amount", 30 } })["ok"]) Do(ctx, "give_item", new Row { { "item", "wire" } }); }) },
                },
            }
        },
    });
}
```

- **How they are drawn**: on departure, everyone whose `sites` and `when` fit is considered. Those with `always` take their places first, then others are drawn by `weight` up to the number on the station. One person is in only one place per trip. If nobody fits, the room simply has no one. Scouting shows the same result as the real trip.
- **More of them on this trip**: call `set_people` in `depart`.
- **Clicking**: a left click starts the talk. It costs no AP, but the person must be in sight. A right click opens the small menu, where the player can attack.
- **`hello` and `again`**: the first click on a trip says `hello`, later clicks say `again`. When these are functions, they can also call actions such as `route_note`.
- **`trade` and `swap`**: these open the counter from the shop, see [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial) for the format. The name of the stall, the name and the portrait default to the person's own. A function is called on every click, and `null` means no button: use it for better goods at higher standing, or for no business on this trip. `swap` works `times` times per trip, then the button is greyed out.
- **Buttons**: same format as `choices` in `register_event`, and `can` is asked again on every click. "Trade" and "Swap" come first, buttons with `first` go before them, and a "Leave" is always added at the end. To decide on each click which buttons to show, make `options` a function that returns the list. For how dialogs work and what a choice can do, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial).
- **The ctx of these functions**: the same as for a button (see [What a button function can use](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#what-a-button-function-can-use)), with the person as `target`, plus three values: `first` (first talk on this trip; always false in `act`), `standing` (standings on departure) and `day`.
- **If attacked**: every neutral person in the room turns hostile and fights as the `enemy` you chose. They stay hostile for the rest of the trip, even if you leave the room and come back, with no more talk or trade.
- **When your mod is off**: the person does not appear and takes no place.

### Add to the camp order list

API version 21, experimental. The vendors in the Scavenger Camp keep an order list: the player pays up front and picks the goods up on the next visit. The list has four classes, and you can add your own items:

```csharp
private static void RegisterOrders()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_camp_order");
    if (add == null) return;   // The Long Night is too old
    add("yourmod.soap", new Row { { "source", "yourmod" }, { "class", "daily" }, { "item", "yourmod_soap" }, { "markup", 40 } });
}
```

- `id` is `"your mod id.name"`. The Long Night's own twenty items are registered the same way and come first.
- Name and price come from the item: the player pays the base price plus `markup` percent, one kind of item per order, the total rounded up.
- A class with more than 4 items is split into pages.
- If your mod is off when the player comes to collect, the money paid is refunded.
- `camp_orders`, a `Func<Dictionary<string, object>[]>`, returns what is on the list now: `id`, `source`, `class`, `item`, `markup` for each.

**Fields of an order item**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `class` | Required: Which class: daily (household), food, medicine or material |
| `item` | Required: Item id |
| `markup` | Markup over the base price in percent, 0 to 500, default 25 |

### Let a person give jobs

A job is registered on its own and names who gives it. That person comes from `register_person` in the section above. Who has a job to offer is drawn on departure. The dialog with that person then has one more button.

```csharp
// Register along with the person above
private static void RegisterJobs()
{
    var add = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_job");
    if (add == null) return;   // The Long Night is too old
    // Clear two rooms, then go back to him for the money
    add("yourmod.clear_rooms", new Row
    {
        { "source", "yourmod" }, { "who", "yourmod.mechanic" },
        { "name", "yourmod:clear_name" }, { "line", "yourmod:clear_line" },   // {0} is the progress, {1} the goal
        { "lines", new Row { { "offer", "yourmod:clear_offer" }, { "busy", "yourmod:clear_busy" }, { "ready", "yourmod:clear_ready" } } },
        { "goal", 2 }, { "pay", "yourmod:clear_pay" },
        { "reward", (Action<Row>)(ctx =>
            {
                Do(ctx, "earn", new Row { { "amount", 200 } });
                Do(ctx, "add_rep", new Row { { "faction", "lower" }, { "n", 2 }, { "name", "yourmod:depot_thanks" } });
            })
        },
    });
    // Wants two coils of wire
    add("yourmod.bring_wire", new Row
    {
        { "source", "yourmod" }, { "who", "yourmod.mechanic" },
        { "name", "yourmod:wire_name" }, { "line", "yourmod:wire_line" },
        { "lines", new Row { { "offer", "yourmod:wire_offer" }, { "busy", "yourmod:wire_busy" } } },
        { "wants", new Row { { "wants", new object[] { new Row { { "item", "wire" }, { "count", 2 } } } } } },
        { "reward", (Action<Row>)(ctx => Do(ctx, "earn", new Row { { "amount", 90 } })) },
    });
}

// Registered on room_done; does nothing while the job is not taken
private static void CountRoom(Row ctx) { Do(ctx, "job_step", new Row { { "id", "yourmod.clear_rooms" } }); }
```

- **The list**: accepted jobs stay across trips with no time limit, also after going down or pulling out. They are saved together with the player's money: quit without saving and both go back.
- **At most 3 at a time**: all jobs in the game count together. When full, "Accept" is greyed out. Jobs with `slot` set to `false` do not count.
- **Who offers tonight**: from the people present who have a job, as many as `jobs` on the site says, or all of them if left out. A person with several jobs offers one, drawn by `weight`. While the player holds a normal job of theirs, they offer no other. `extra` jobs are on top of this and are offered whenever the person is there and `when` fits. To change the number for one trip, call `set_jobs` in `depart`.
- **Progress**: you decide what counts, and call `job_step` once each time. It does nothing while the job is not taken or already done, so there is no need to check first. Site functions, button functions and [battle moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) can all call it, except `hurt`.
- **Jobs that want goods**: write `wants` and leave out `goal` and `job_step`. "Hand in" opens the counter from the shop, with the format of `open_handover` in [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial). Handing the goods over completes the job.
- **Handing in**: go back to the person and choose "Hand in". With `hand_in` set to `now`, the job is handed in the moment it is done, and `reward` gets the `ctx` of that moment. A job that is only completed in `trip_end` is not handed in on the spot; the player goes back to the person. How many jobs a person takes back per trip is `jobs_a_trip` on that person.
- **`reward`**: called once when handed in. Give items, money and standing there. Its `ctx` also has `job`, the same dictionary as `job_info` returns, and `job_end`, which keeps a word on how it ended. Handing in shows a receipt window by itself (with `hand_in` set to `now`, the person first says the `ready` lines in a dialog) with the job name and whatever `reward` gave (items and money); anything else, such as standing, goes in `job_end(lines = [...])` (text keys, or `[key, number…]`). `pay` is only the text on the button and gives nothing by itself.
- **`taken` and `dropped`**: called once when the job is accepted or given up. Lend and take back a tool there. Giving up has no penalty.
- **Numbers kept with a job**: `job_keep` stores whole numbers, and `keep` from `job_info` reads them. They are gone once the job is handed in or given up.
- **The person remembers**: `hello`, `options` and the other functions of a person have `jobs` in their `ctx`: `total` jobs handed in to this person, `last` the id of the latest, `last_end` the word it ended with, `times` how often each was handed in, and `any` whether there is a job to talk about right now (offered tonight, or one of theirs already taken); use it to pick a greeting that does not hint at a job when there is none.
- **When your mod is off, or the person is not registered**: its jobs are not shown and take no slot. They stay on the list and go on when it is back.

## Ambushes, themed rooms and people who move around

From interface version 13. The Long Night's own five sites are registered with `register_site` too. Every field they use is open to you.

### Get stopped on the way

```csharp
private static void AddAmbush(Row site)
{
    site["ambush"] = new Row
    {
        { "fight", new[] { "scavenger", "thief_knife" } },   // The first is a scavenger, the second has a knife, any more use the first name
        { "question", "scavenger" },         // Someone who questions you
        { "fight_count", new[] { 2, 3 } },   // Two or three people in a fight
        { "rooms", new[] { new Row
            {
                { "map", new[]
                    {
                        "....h.......",
                        "P..........E",
                        ".....h...h..",
                    }
                },
                { "fight", new[] { new[] { 7, 0 }, new[] { 9, 1 }, new[] { 7, 2 } } },   // Where they stand in a fight
                { "talk", new[] { new[] { 4, 1 } } },   // Where the one who questions you stands
            } }
        },
    };
}
```

While walking between two rooms, the player may be stopped in a corridor. Whether that happens, and which kind it is, follows The Long Night's own odds. It only happens on ground already covered: between two finished rooms, or between a finished room and the entrance. The last stretch to an unfinished room is always safe.

- **Four kinds**: `sneak`, someone is on patrol and you can slip past; `fight`, straight into a fight; `question`, someone questions you; `pass`, someone walks by. A kind only happens if you write who is in it, and every corridor must mark where they stand.
- **Questioning**: use people who challenge you first; for your own enemies, set `attitude` to `territorial`. They let you pass for food or drink, and cartel people only for chemicals that are pure enough. With people who attack on sight, the player can only fight or run.
- **Do not draw people in the corridor**: exactly one `P` and one `E`; where people stand goes in `sneak`, `fight`, `talk` and `pass`.
- Rats are allowed here.

### Add a themed room

```csharp
private static void AddColdStore(Row site)
{
    // Two kinds of containers: a fridge, and a safe for the vault
    site["box_kinds"] = new[]
    {
        new Row { { "id", "yourmod.fridge" }, { "name", "yourmod:fridge_name" }, { "picture", "fridge" } },   // Textures/Items/fridge.png and fridge_open.png
        new Row { { "id", "yourmod.safe" }, { "name", "yourmod:safe_name" }, { "picture", "safe" } },
    };
    site["themes"] = new[] { new Row
        {
            { "id", "yourmod.cold_store" }, { "name", "yourmod:cold_store_name" },
            { "rules", new[] { "cold" } },           // Standing still hurts
            { "card", "med" },                       // The card door takes a medical card
            { "item_box", new Row { { "common_medical", "yourmod.fridge" }, { "blood_bag", "yourmod.fridge" } } },
            { "loot", new Row
                {
                    { "common", new Dictionary<string, int> { { "common_medical", 1 } } },
                    { "good", new Dictionary<string, int> { { "blood_bag", 1 } } },
                    { "tier_basis", new[] { 7000, 3000, 0, 0 } },   // Tiers with odds of 0 can be left out
                }
            },
            { "vault", new Row
                {
                    { "box", "yourmod.safe" },
                    { "loot", new Row { { "hot", new Dictionary<string, int> { { "surgery_tool", 1 } } }, { "tier_basis", new[] { 0, 0, 10000, 0 } } } },
                }
            },
        } };
    ((Row)site["rooms"])["cold"] = new[] { new Row
        {
            { "map", new[]
                {
                    "C...#..C",
                    "P...d...",
                    "..s.#...",
                }
            },
            { "box_kinds", new[] { "yourmod.fridge", "yourmod.safe" } },   // Left to right, top to bottom
        } };
}

// The station names its theme
private static Row ColdStation()
{
    return new Row { { "col", 2 }, { "row", 1 }, { "kind", "clear" }, { "danger", 2 }, { "rooms", "cold" }, { "theme", "yourmod.cold_store" } };
}
```

- **A theme** sets the loot, containers and rules of a room. A station uses it by naming it in `theme`. Write the name as `"your_mod_id.name"`.
- **Kinds of containers**: with `box_kinds` on the layout, each container has its own name and picture, and items are sorted by `item_box`. Items you do not list go in the container that already holds the most items.
- **The vault**: containers of the kind named in `vault` hold the vault's own loot. Close it off with a card door, `d`. Do not put target containers, exits, switches or people inside, and do not let anyone move there, so that players without a card can still finish the room. Using a card alerts everyone in the room and turns them hostile.
- **A site made only of themed rooms**: set `by_theme` to `true` in `loot`. The four tiers in `loot` are then not needed, and every station with a fight needs a `theme`. Classes of goods for the exits still go in `loot`.
- With `look` set to a name such as `upper_med`, the room belongs to that zone: the card takes the zone's colour and the route map draws it as part of the zone. For the floor, walls and furniture to change as well, set the site's `look` to `upper`.

### Same layout, different places each trip

```csharp
// Add to the layout in HallRooms()
private static void MovePeople(Row layout)
{
    layout["spots"] = new[]
    {
        // The person at column 9, row 1 patrols or looks around there, or stands at column 8, row 4
        new Row { { "who", new[] { 9, 1 } }, { "can", new[] { "patrol", "look" } }, { "also", new[] { new Row { { "at", new[] { 8, 4 } }, { "can", new[] { "look" } } } } } },
        new Row { { "who", new[] { 6, 5 } } },
    };
    // A single set: one stands guard, the other watches them
    layout["watch_sets"] = new[] { new[]
        {
            new Row { { "who", new[] { 6, 5 } }, { "do", "post" } },
            new Row { { "who", new[] { 9, 1 } }, { "do", "watch" }, { "target", new[] { 6, 5 } }, { "away", "up" } },
        } };
}
```

- **`who`** is always the person's cell on `map`, even when they stand somewhere else.
- **Anyone who can patrol** needs a route: in `patrols` for the original cell, in `patrol` of the other place for the rest.
- **People with guns do not move.** They stay in their original cell even with `also`, and never watch or check on others.
- **`watch_sets`**: one set is drawn each trip, and everyone in it must be in `spots` first. Someone on watch turns away now and then, which is your chance to get past. If the person they watch goes down, they notice.

### Follow The Long Night's numbers

Most fields that take a number also take `"config:Name"`, which reads The Long Night's setting when it is needed. When a player changes a setting or The Long Night is rebalanced, your site changes with it.

```csharp
private static void FollowTheCamp(Row site)
{
    site["normal_fewer"] = "config:NormalFewerScav";     // People fewer on normal difficulty
    Row loot = (Row)site["loot"];
    loot["core_hot"] = "config:CoreHotScav";             // Guaranteed hot items in the core room
    loot["per_box"] = "config:LootPerBoxScav";           // Items per container
}
```

- Names are the same as for [read_config](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#read_config), which are the names in the settings file. An unknown name rejects the whole site.
- The value is used as it is. `junk_pct` is normally a percentage, but a `config:` setting for it is in hundredths of a percent.
- Not accepted in: `tier`, `danger`, coordinates, `holes`, `ground_junk`, `jobs`, `prices`, `picture_focus`, `cost` inside `budget`, `specials` on a map, `mid` on a line, the counts in `people` and `extras`, and the weights of items in the four tiers.

### A few more

- **Challenges and tonight's conditions**: the ones found everywhere already work at your site. Name the ones that only some sites have in `challenges` and `tonight`. With `armed`, use `armed_swap` to say who gets a gun.
- **More people at high vigilance**: write `alert_order` on the map. To add rats as in the rat-infested storage, write `extra_from_holes` as well, and draw a rat hole, `o`, in the layouts of those stations. `fresh_trash`, one of tonight's conditions, also brings rats out of holes, and rooms without a hole get none.
- **First-clear prize**: `prize` in `boss` always drops the first time the room is beaten.
- **People placed by budget**: with `budget`, The Long Night draws people from your list by threat and places them on the cells marked in `spots` and `budget_spots`. Your own enemies need a `cost`.
- **Brutes**: you can write `grunts` already, but The Long Night has not released them, so nobody comes yet.

## Events for tonight

Interface version 18 and up. "Tonight" on the objective board, such as Packed or Power Outage, can have events of your own. They are drawn together with The Long Night's, at most one per site each night.

What an event does comes from two places, and you can use both: built-in effects (more people, a blackout, some people with guns), which are fields; and your own, through `state`, which your modifiers, moments and buttons look for. This one brings one more person and takes 10 off everyone's hit chance with guns:

```csharp
private static void Leak(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var tonight = (Action<string, string, Row>)lookup("register_tonight");
    state("yourmod", "leak", new Row { { "on", "room" }, { "ends", "room" } });
    // Steam blocks the view: 10 less hit chance for everyone's guns
    line("yourmod", "leak_hit", "hit", new Row { { "side", "all" }, { "ways", new[] { "gun" } }, { "state", "leak" }, { "row", "leak" } }, -10);
    tonight("yourmod", "leak", new Row
    {
        { "name", "leak" },
        { "desc", "leak_desc" },
        { "desc_nums", 10 },                                              // Fills {0} in the description
        { "sites", new[] { "nightrun.rat_storage", "yourmod.depot" } },   // The rat site and your own
        { "more", 1 },                                                    // One more person on the whole site
        { "state", "leak" },                                              // Put on every room
    });
}
```

**How to tell it works**: look at the rat site or your own site on the objective board. On a night when it is drawn, "Tonight" says Leaking Pipes, and the description ends with the name of your mod. Shoot in a room and the hit preview has a -10 line.

`register_tonight(string source, string name, Dictionary<string, object> fields)`. Registering the same `source` and `name` again replaces the event.

| Field | What to write |
|---|---|
| `name` | (required) Name on the objective board, a localization key |
| `desc` | (required) Description on the objective board, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `sites` | Where it can happen: a site ID or a list of them; "listed" means only at sites whose register_site names it under `tonight`; everywhere if left out |
| `news` | Vanilla news event IDs it goes with, one or a list; on such a day the draw is among the matching ones, not the general ones. General if left out |
| `more` | How many more people; more rats where extras come out of holes, for the whole location, 0 to 20 |
| `fewer` | How many fewer people, for the whole location, 0 to 20 |
| `fewer_who` | Who is missing: any (default) or thieves |
| `come_back` | The missing ones return a few turns in, carrying goods. Whoever returns is a thief with a pipe, so use it with `fewer_who` = `thieves` |
| `door_guards` | How many more people in the room with containers next to the entrance, for the whole location, 0 to 20. They are people, not rats, even where extras come out of holes |
| `to_gun` | How many melee people carry a gun instead, for the whole location, 0 to 20 |
| `to_pipe` | How many thieves with pistols carry a pipe instead, for the whole location, 0 to 20; nobody else changes |
| `dark` | Blackout |
| `wary` | Everyone inside is wary from the start |
| `barter` | People waiting to talk trade goods for food and drink |
| `high` | Cartel guards are high: shorter sight, more health. Nobody else changes |
| `empty_box` | One container is empty |
| `goods` | One more item in the core room's container, drawn from these item IDs, one or a list |
| `pack_goods` | Part of the goods is moved to the container next to the entrance |
| `state` | Your own state (on = room) put on every room except the boss room, for your stat lines, moments and buttons to look at |

- Numbers such as `more` and `to_gun` can also be `"config:name"`, which follows The Long Night's settings.
- **Tied to the news**: with `news`, it only happens on a day when the paper has that story, and the board shows the headline too.
- **A wrong required field, `sites` or `news` rejects the whole event.** Any other wrong field is dropped on its own, with the reason in the log.
- **Register the `state` first**, with `on` set to `"room"`. If it is missing or belongs on people, only this field is ignored and the log says so once.
- If the player turns your mod off, a trip that already drew the event still plays through, without your effects.

## Challenges

Interface version 18 and up. Adds an option to the challenge window. Its points and supplies follow The Long Night's own rules.

```csharp
private static void Tired(Func<string, object> lookup)
{
    var state = (Action<string, string, Row>)lookup("register_state");
    var line = (Action<string, string, string, Row, object>)lookup("register_stat_line");
    var challenge = (Action<string, string, Row>)lookup("register_challenge");
    state("yourmod", "tired", new Row { { "on", "room" }, { "ends", "room" } });
    line("yourmod", "tired_walk", "cells", new Row { { "side", "you" }, { "ways", new[] { "my_walk" } }, { "state", "tired" } }, -1);
    challenge("yourmod", "tired", new Row
    {
        { "name", "tired" },
        { "desc", "tired_desc" },
        { "desc_nums", new[] { 1, 10 } },
        { "points", 2 },
        { "hp_pct", 10 },        // Enemies have 10% more health
        { "state", "tired" },    // Put on every room of a trip with this checked
    });
}
```

`register_challenge(string source, string name, Dictionary<string, object> fields)`. Registering the same `source` and `name` again replaces the challenge.

| Field | What to write |
|---|---|
| `name` | (required) Name in the challenge window, a localization key |
| `desc` | (required) One-line description in the challenge window, a localization key |
| `desc_nums` | Numbers for {0}, {1}... in the description, one or a list |
| `points` | (required) Points per level, 1 to 5; more points mean more supplies and a higher cap |
| `levels` | Number of levels, 1 to 5, default 1; the numbers below are per level |
| `sites` | Where it can happen: a site ID or a list of them; "listed" means only at sites whose register_site names it under `challenges`; everywhere if left out |
| `need_lookout` | Where people are not hostile by default, the lookout challenge has to be picked first |
| `more` | More people in the whole location; more rats where extras come out of holes, per level, 0 to 20 |
| `to_gun` | How many melee people carry a gun instead, per level, 0 to 20 |
| `armored` | How many people wear armor plates, per level, 0 to 20 |
| `hp_pct` | Extra enemy health in percent, per level, 0 to 200 |
| `damage_pct` | Extra enemy damage in percent, per level, 0 to 200 |
| `hit` | Percentage points added to enemy hit chance, per level, 0 to 50 |
| `move` | Extra cells enemies move each turn, per level, 0 to 5 |
| `heal_cut_pct` | Percent less healing from your medical items; the total is capped, per level, 0 to 100 |
| `wound_pct` | Percent of your maximum health missing at the start; at least 1 point is left, per level, 0 to 100 |
| `wary` | Everyone inside is wary from the start, and nobody trades on this trip |
| `enemy_first` | Enemies act once more as soon as they enter combat |
| `firepower` | Guns of armed enemies are half a tier better per level, two levels at most in total |
| `no_insurance` | No insurance for this trip |
| `light` | One weapon in both hands together, not to be changed during the trip |
| `state` | Your own state (on = room) put on every room, for your stat lines, moments and buttons to look at; if it has a level variable, the picked level is written there |

- **Levels**: with `levels`, every number is per level, so three levels give three times as much. To make your `state` follow the level, give the state a variable called `level`; The Long Night writes the picked level into it.
- **Several at once**: the same effect from different challenges adds up. Healing stops dropping at The Long Night's own limit, and guns get at most two levels better.
- **Where it goes**: after The Long Night's own and before Expert and Master, with your mod's name in brackets. Expert and Master never lock it.
- **If the player turns your mod off**: what they picked is kept but neither counted nor shown, and it is still picked when the mod is back.
- **A wrong required field, `levels` or `sites` rejects the whole challenge.** Any other wrong field is dropped on its own.

## Buttons in the challenge window

Interface version 14 and later. When the player clicks "Challenge" on the target board, your button can sit in the challenge window, left of the page controls, and open your own settings window.

```csharp
private static bool _saved, _draft;   // the saved setting and the one being edited

public static void Register(Func<string, object> lookup)
{
    var button = (Action<string, string, Row, Action<Row>>)lookup("register_challenge_button");
    if (button == null) return;   // interface version 14 and later
    button("yourmod", "settings", new Row
    {
        { "name", "yourmod:settings" },
        { "desc", "yourmod:settings_desc" },
        { "sites", new[] { "nightrun.rat_storage", "yourmod.depot" } },   // the rat site and your own
        { "closed", new Action<Row>(Closed) },
    }, Clicked);
}

private static void Clicked(Row ctx)
{
    _draft = !_draft;   // open your own settings window here
    Debug.Log("[yourmod] " + ctx["site"] + " " + ctx["difficulty"] + " " + _draft);
}

private static void Closed(Row ctx)
{
    // keep it only if the window was confirmed
    if ((bool)ctx["confirmed"]) _saved = _draft;
    else _draft = _saved;
}
```

`register_challenge_button(string source, string name, Row options, Action<Row> clicked)`. Registering the same `source` and `name` again replaces the button. Fields of `options` (`challenge_button_fields` lists them):

| Field | What to write | If missing |
|---|---|---|
| `name` | Text on the button, a localization key | Required |
| `sites` | Which sites show it: a site ID or a list of them, The Long Night's own or ones a mod registered | Every site |
| `desc` | Description in the tooltip, a localization key | Only the name and the mod's name |
| `changed` | Function: the player switched difficulty in the window | Not told |
| `closed` | Function: the challenge window closed | Not told |

A bad `name` or `sites` rejects the whole button; any other bad field is just dropped. The `ctx` the three functions get:

| Key | Type | What it is |
|---|---|---|
| `site` | `string` | Site ID |
| `difficulty` | `string` | Difficulty selected in the window right now: `normal`, `expert` or `master`. Given as ticked even before "Confirm"; `normal` while the site's boss room has not been cleared |
| `confirmed` | `bool` | Only in `closed`: `true` if closed with "Confirm", `false` any other way |

- Buttons from several mods line up to the right and narrow together when they run out of room.
- `changed` is called only when the difficulty really changes. `closed` is called once each time the window opens.
- Your own window has to cover the challenge window and catch the mouse: the challenge window does not close by itself while yours is open.
- `closed` also arrives when a save is loaded or the player returns to the main menu; do not touch anything in the store then.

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
| `shortcut` | The Maintenance Shaft. Open for good after this map's core room has been beaten, or see `shortcut_after` |

- **Each exit has exactly one link.** The player can leave from it when standing in the room it links to, once that room is completed (or visited, with `never_blocks`). Leaving this way adds goods of the class in `goods`; how many is the first number in `per_box`.
- **Each entry has at least one link.** If you write several, one is drawn on departure. A player who has scouted the site chooses.

The six kinds of station, and when each counts as completed:

| `kind` | Name in the game | Completed when | The layout needs |
|---|---|---|---|
| `clear` | Clear | No enemies are left, including rats still in their holes | |
| `fetch` | Retrieve | Every target container `M` has been searched | At least one `M` |
| `sneak` | Sneak | The player reaches the `E` on the other side | An `E` |
| `trade` | Trade | Everyone waiting to trade has been given something, or is down | People waiting to trade, `w` |
| `rest` | Rest | On entering. Restores some health, and fills food and water | No layout; leave out `rooms` |
| `stop` | A station without a fight | Your `arrive` function calls `complete` | No layout; leave out `rooms` |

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
- **An item that stays put**: `send_home` is an item id. The item is on the ground on the first visit, and the player cannot pick it up or open it. Complete the room and it is sent to the store on extraction. It is lost if the room is not completed, the player goes down, or they give up. It is not drawn on the board.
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
| `R` | Meat rat, boss rooms only, more than one is fine |
| `B` | Camp boss, boss rooms only, at most one |
| `b` | The camp boss's crew, boss rooms only |
| `Q` | The counting room's boss, boss rooms only; the room must be drawn as nine cells, three by three |
| `G` | Thief with a 10mm pistol |
| `T` | Thug from the thieves' den, lead pipe |
| `K` | Thug from the thieves' den, cleaver |
| `c` | Carrier: runs for the back door X with a crate, so the layout needs an X; if he turns up in a room without one (from people or extras) he just stands there |
| `d` | Card door, opened with a keycard; which department's is set by card on the theme, security if the room has no theme |
| `1` | Drug lab machine, heating plate: half cover, runs two turns and rests two, and while it runs, noise made within 4 cells of it carries 3 cells less |
| `2` | Drug lab machine, evaporator; otherwise the same |
| `3` | Drug lab machine, finisher; otherwise the same |
| `Z` | Shutter, raised with a switch; can also be pried or broken; needs an S |
| `S` | Shutter switch, counts as half cover; switches says which shutters it works |
| `X` | Back door that only carriers can use; at most one |
| `F` | Shelf: blocks movement and bullets; can be pushed over in rooms whose theme has shelf_tip; it currently looks like a wall |

What the table does not make clear:

- **`w` is a scavenger waiting to trade with the player**, with no special weapon. He does not challenge the player, and does not attack unless the player starts it. A trade room needs him; with only other people in the room, there is no one to trade with.
- **`s`, `y` and `q` challenge the player first** and attack a little later. While they have not noticed the player, they do not stop a clear room from being completed. Hurting a scavenger costs standing with the lower levels, and hurting the cartel costs standing with the black market.
- **`t`, `k`, `g` and mercenaries attack as soon as they notice the player.** Use them when a room has to be fought through. The clear room in the Old Depot only has `s` and `w`, so a player who comes in unnoticed can leave right away.
- **`B` and `b` are hostile from the start.**
- Upper and lower case mean different things for `s` and `S`, `r` and `R`, `b` and `B`, `h` and `H`, `i` and `I`.
- **Mechanisms**: a shutter, `Z`, needs a switch, `S`, that can be reached from the entry. Do not put target containers, exits, switches or people behind a card door, `d`.
- To place your own enemies, or if you run out of characters, give the site a `legend`, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).

## The five moments

A moment is a point at which The Long Night calls your function. You name it when you call `register_site_moment`.

| Moment | When it is called | What it is for |
|---|---|---|
| `depart` | On departure, right after the map and layouts are drawn | Decide what this trip is like and store a few numbers |
| `room_setup` | Before every room entry, except rest rooms. Leaving and coming back calls it again, with `first` set to false | Change the room using the stored numbers |
| `arrive` | When the player reaches a station without a fight, every time | Do something there and mark it completed |
| `room_done` | When a room is completed for the first time and the player walks out; the fight is over by then. Not called for rest rooms, `stop` stations or rooms with `never_blocks` | Track progress of a job |
| `trip_end` | When a trip ends, after standing has been worked out. Walking out, going down and giving up all count | Change standing, write your own save data |

`depart` and `room_setup` are also called at other times. `preview` is true then, and it is not a real trip:

| When | How often |
|---|---|
| The dry run at registration | 24 times per route map for `depart`, and 24 times per room for `room_setup`, rest rooms excepted; `arrive` and `room_done` likewise, 24 times per station |
| The site is scouted and selected on the objective board | Once each, and again whenever something like challenges or vigilance changes |
| Departing for a scouted site | One extra run for the route map, besides the real one |

So do not open windows, write save data or hand out items in these functions. If you have to, check `(bool)ctx["preview"]` first and skip when it is true. `trip_end` is called once per trip and never ahead of time.

- **Storing numbers**: all functions of a site can read what `trip_set` stored. For example, `depart` stores `guarded` and `room_setup` reads it.
- **Changing values in `ctx` does nothing.** They are copies. Only the actions change the game.
- **`ctx` only works during that one call.** Saving it and calling an action later has no effect.
- **If your function throws**: it is logged and not called again on this trip. What it already did stays, and the site keeps working. If it throws during registration, the site is accepted without that function.
- **At most 500 actions per call.** Past that it is stopped. An endless loop that calls no action freezes the game, and The Long Night cannot stop it.
- **Several functions on one moment** are called in the order you registered them.

## Boxes and barrels in the low view

When the player picks an enemy to shoot or strike, the view drops to eye level. Your pictures show up without any registration, as standing sheets of paper. Use `register_solid` to say which part of the picture is the front and which is the top, and the thing gets thickness. Interface version 17.

```csharp
private static void RegisterCrate()
{
    var solid = ModHelper.Lookup<Action<string, string, Row>>("nightrun", "register_solid");
    if (solid == null) return;                       // Interface version 17
    solid("yourmod", "yourmod:crate", new Row
    {
        { "front", new[] { 5, 13, 37, 19 } },        // The front in the picture: left, top, width, height
        { "top", new[] { 9, 1, 32, 12 } },           // The top in the picture
        { "deep", 70 },                              // 0.7 tiles deep
    });
}
```

The second argument is the picture, written as "mod ID:picture name". A thing with several pictures (a crate shut and open) needs one call per picture.

| Field | What to write | If omitted |
|---|---|---|
| `front` | Which part is the front: `[left, top, width, height]` in pixels, at the original size of 48 per tile. For pictures saved enlarged, count as if shrunk back. | Required. |
| `shape` | `box`; `round`, an eight-sided barrel; `board`, a thin panel that keeps its direction, for signs and screens. | `box`. |
| `top` | Which part is the top. For `round`, the round opening; not used by `board`. | Filled with the colors of the front's top row. |
| `side` | Which part is the side, `box` only. | The front is used. |
| `rise` | What still stands on top: flames in a barrel, a lamp on a cabinet. Not used by `board`. | Nothing. |
| `high` | Height in percent of a tile, 5 to 300. Ignored on waist-high cells that stop bullets (boxes, cover): a registered thing there is drawn 0.8 tile high, as the rules block. Unregistered paper sheets are stretched up to 0.8 if lower, and pressed down by at most 15% if taller. | 80. |
| `wide` | Width in percent of a tile, 5 to 300. | 90. |
| `deep` | Depth in percent of a tile, 5 to 100. Not used by `board`. | 90. |
| `glow` | `true`: stays bright in the dark, for lamps and screens. | Darkens with the room. |

`solid_fields` returns these fields in code, as "field name → description".

## Names you cannot change after release

| Name | What happens if you change it |
|---|---|
| The site ID, such as `yourmod.depot` | Gauntlet records, vigilance and shortcuts all start over |
| A route map's `id` | Shortcuts opened on that map close again |

Everything else can change: text, group names, class keys, function names. When a site's contents change, players lose their scouting of it and have to scout again. Changing only the code inside a function does not affect scouting.

When a player disables your mod, the site disappears from the objective board. Its records stay in the save and are used again once the mod is back on.

If your mod was renamed and the site id changed with it, set `was` so that the records in old saves carry over:

```csharp
private static void Renamed(Row site)
{
    site["was"] = "oldmod.depot";   // the mod used to be oldmod: records in old saves carry over to this site
}
```

## What is checked at registration

After a save loads, The Long Night does a dry run of every site on all three difficulties, a little each frame so the game does not freeze. A site registered during a trip waits until the trip is over.

**One problem rejects the whole site.** The log says which map, station or layout it was. If The Long Night itself fails while reading or testing a site (the log says `收的时候出错`), only that site is rejected and the others are still accepted. The same goes for enemies and intent cards. There are only three exceptions, where the site is still accepted:

- A field name that does not exist is ignored.
- An item ID the game does not have is dropped. If that empties a tier or a class of goods, the whole site is rejected.
- A room group that no station uses is dropped.

What is checked:

- Fields: all required ones are there, with the right type and in range.
- Maps: the rules in [Drawing a route map](#drawing-a-route-map). Normal links alone must reach every station from at least one entry, and at least one exit from every entry. With rubble counted, every entry must reach every station.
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
| `people` | Required: Who reinforcements and extra people are: scavengers, thieves, cartel, mercs, or rats (as in the rat-infested storage: scavengers still come, the rats need extra_from_holes); or one enemy (the name of one of The Long Night's enemies, listed on the Enemies page, or the id of an enemy you registered), or a list of enemies picked at random, repeat one to make it more likely; not rats or boss-room-only enemies |
| `legend` | Legend: one character in your layouts to an enemy (the name of one of The Long Night's enemies, listed on the Enemies page, or the id of an enemy you registered), or to something on the ground (mine, cover, or "mod_id:name" from register_ground; there from the start, and still there when you come back), or to a locked box ("mod_id:name" from register_locked_box). Any character works; if it clashes with the character list, yours wins in this site. Leave out to use only the character list |
| `maps` | Required: One or more route maps |
| `zones` | Splits the map into zones with their own rules, one dictionary each; the whole map is one zone if left out |
| `rooms` | Required: Room groups: group name to its layouts |
| `loot` | Required: Loot |
| `box_kinds` | Kinds of containers here, one dictionary each, see below; layouts that use them give each container its own name and picture, and items are sorted by the theme's item_box |
| `themes` | Themed rooms, one dictionary each, see below: their own loot, containers, vault and rules. Set theme on a station to use one |
| `was` | The id this site used to have (if your mod was renamed): alert level, chosen challenges, clear records, shortcuts and the schedule saved under it carry over (who and what you scouted is rolled again). Once shipped, keep it |
| `source_name` | Mod name to show, defaults to your mod's own name |
| `picture` | Card picture as "mod_id:picture", from Textures/Items in your mod; a plain block if left out |
| `deck` | Which deck it is drawn on: lower (default) or upper |
| `sweep` | true = sweep (criminals and pests), false = infiltration (default) |
| `owner` | Which faction owns the goods: lower, upper, security, black_market, revolution; none if left out |
| `look` | Art set: common (default), den (different cover and containers), cartel (different floor, walls, cover and containers) or upper (the Upper Levels' floor, walls, doors, light and furniture; each themed room has its own) |
| `ambience` | Ambience: a vanilla name, or "mod_id:sound" (a file in your mod's Sounds folder); none if left out |
| `alarm_pct` | Percent of eligible rooms with an alarm, default 0; at most 100 |
| `ground_junk` | Pieces of junk on the floor, default 0; at most 50 |
| `jobs` | How many people offer a job (register_job) tonight, 0 to 50, drawn from those present who have one; all of them if left out |
| `boss` | Boss room settings; without a station that has boss = true they do nothing |
| `armed_swap` | Who gets a gun on Armed to the Teeth (challenge or tonight's event): scavenger, trader, thief, thief_knife, cartel_melee, one or a list; nobody if left out |
| `challenges` | Which of the challenges that only some sites have can be picked here: armed, lookout, firepower, or one registered earlier with register_challenge and sites = listed (in full, mod_id:name, if another mod has it); none if left out, the other challenges are always there |
| `tonight` | Which of tonight's events that only some sites have can happen here: armed, lower_blackout, mob_justice, new_guns, gun_buyers, pickpockets, barter, relief, fresh_trash, packed, testing, or one registered earlier with register_tonight and sites = listed (in full, mod_id:name, if another mod has it); none if left out, the other events are always possible |
| `tonight_text` | Tonight's event to its description on the objective board, a localization key; the same names as tonight, and the ones that happen everywhere (crowded, sparse, blackout) |
| `grunts` | Brutes, extra people in large rooms, a dictionary, see below; none if left out. The Long Night has not released brutes yet, so nobody comes for now |
| `grudge` | Whether the enemy from the Old Grudge trait comes: none (default), common with an ordinary good gun, cartel with one from the cartel |
| `normal_fewer` | People fewer in ordinary rooms on normal difficulty, default 0; at most 20 |
| `challenge_extra_pct` | Extra items per container for each challenge point, in hundredths of an item: 50 is half an item per point, with less for high totals; default 0, at most 100 |
| `erratic_pct` | Percent of trips with one person whose movements are erratic, picked from people whose can in a layout's spots has erratic; default 0 |
| `calm_people` | Write true if the people here are not hostile by default: fighting challenges then need the lookout challenge first. It does not change how they behave; default false |
| `extra_from_holes` | Extra people are rats that come out of the holes, in the order of alert_order on the map; default false |
| `cartel_free` | The mod setting that lets players raid the cartel without losing reputation covers this site as well, default false |
| `box_taken` | The line shown when you open the container that someone emptied tonight, a localization key; the general line if left out |
| `picture_focus` | Which part of the card picture the tooltip shows: [percent from the left, percent from the top], default [50, 50]; whole numbers only |
| `unlock` | Has to be unlocked on the contacts panel first, a dictionary, see below; always open if left out |
| `day_one` | Always open on day 1; if several sites have it they take the places in list order, Rat-Infested Storage first; default false |
| `bring` | Useful things to bring, with a reminder if the player has none of them, a dictionary, see below; no reminder if left out |
| `house_rule` | One rule of the place, shown before going, a dictionary, see below; none if left out |
| `trip_items` | Item ids that only exist on the trip, a list: taken away at the end and never brought back. Only your own items ("your_mod_id.name"), and it happens at the end of a trip to any site |
| `ambush` | Being stopped on the way, a dictionary, see below; never if left out |
| `budget` | Places people by a threat budget, a dictionary, see below; placed as drawn if left out |

- **`tier`** is the number of skulls on the card. It does not make enemies stronger. At 1 or more, the trip uses up food and water. At 0, it only does after the player has been to the Thieves' Den.
- **`people`** has five values. `rats` works like Rat-Infested Storage: scavengers still come, and the rats need `extra_from_holes`. `scavengers` are `s`, `thieves` are thieves with a pipe, `t`, and `cartel` are cartel members with melee weapons, `y`. `mercs` are mercenaries armed in the same proportions as the ones in that layout, or with pistols if it has none.
- **`people`** also takes the name of an enemy, or a list of names, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#placing-him-in-a-room).
- **`sweep`** only changes whether the card says "Clear-Out" or "Infiltration".
- **`owner`**: taking goods from a `private` room counts as stealing from this faction and costs standing with it.
- **`ambience`** is the background sound played while you are at the site; going home brings the shop's back. It takes two kinds of value:
  - One of the three vanilla tracks: `dumping_ground`, `commissary` or `dr_jackson` (the inventor).
  - A sound from your own mod: write `"yourmod:hum"` (mod id, colon, file name without extension) and put the file in your mod's `Sounds/` folder. Use ogg or wav (mp3 leaves a small gap at the loop point). It loops for as long as you stay, so make it join end to start; 1 to 5 minutes is a good length, shorter ones audibly repeat. It follows the game's background volume setting; keep it quiet, around -35 to -45 dB RMS like the vanilla tracks.
  - If the name is wrong or the file is missing, the sound stays as it was, and the log has an `[环境音]` line with the site and the name you wrote.
- **`deck`**: one page of the objective board holds four sites on the lower deck and one on the upper deck. The rest go to the next page.

**One zone in `zones`**

| Field | What to write |
|---|---|
| `id` | Required: Name of the zone, used by zone on a station; unique within the site |
| `name` | Name written on the route map, a localization key; none if left out. Needs color as well |
| `color` | Colour of the zone on the route map, written like #529A97: used for lines inside the zone and the title bars of its cards; lines between two zones are grey. Drawn as usual if left out |
| `tiles` | Floor and wall set for rooms in the zone, given as the start of the picture names: depot looks for depot_floor000 to depot_floor311 (one tile each; the digits are variant 0-3, left/right, top/bottom), depot_wall_top0-3 (144x144) and depot_wall_front0-3 (144x66). Your mod's pictures first, then the ones in The Long Night; the common set fills in anything missing |
| `loot` | This zone's own loot table for containers, a dictionary; the site's loot if left out. Tier odds, items per container and junk come from the site, and so do exit goods and job rewards |
| `armed_swap` | Which enemies get guns here on Armed to the Teeth, overriding the site's armed_swap; takes the same names |
| `spotted` | Whether being spotted, seen or recognized here counts for the trip, default true |
| `deaths` | Whether deaths here count as deaths on the trip, default true |
| `crowd` | Whether difficulty, challenges and tonight's events add people or gear here, default true |
| `lookout` | Whether the Lookout challenge applies here, default true |
| `alarm` | Whether rooms here can have an alarm; if false, an alarm raised elsewhere does not add people here either. Default true |
| `headscarf_wear` | Whether witnesses here wear down the headscarf, default true |
| `headscarf_anytime` | Whether the headscarf can be taken off and put on at any time, even with people around, default false |
| `needs` | Whether each round here costs food, default true; entering a room and walking there still do |

**`loot` of one zone**

| Field | What to write |
|---|---|
| `common` | Required: Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Required: Good tier |
| `hot` | Required: Hot tier |
| `jackpot` | Required: Jackpot tier |

**One map in `maps`**

| Field | What to write |
|---|---|
| `id` | Required: Map name, unique within the site, lowercase letters, digits and _ only; it is part of a save key, so never change it after release |
| `stations` | Required: Stations, one dictionary each |
| `links` | Required: Links, one dictionary each |
| `entries` | Required: Entry positions: a list of [column, row], 1 to 10; column and row at most 20 |
| `exits` | Required: Exits, one dictionary each |
| `alert_order` | Each level of vigilance adds one person, to these stations in this order: a list of station numbers, starting over at the end; nobody is added if left out. With extra_from_holes they are rats in the holes, so those layouts need a hole |
| `specials` | How many of the stations with special are special each trip; default 1 |
| `entry_exit` | You can also extract through the entry you came in by, default false (the other entries always work as exits) |
| `shortcut_after` | Which room opens the shortcuts once beaten: core (default) or boss |

**One station in `stations`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, from 0, at most 20 |
| `row` | Required: Row on the map, from 0, at most 20 |
| `kind` | Required: clear, fetch, rest, sneak, trade, or stop (no fight: your arrive function runs when you get there) |
| `danger` | Danger, 1 to 4; only shown to the player on the route map, it does not change enemies; required except for rest and stop |
| `rooms` | Which room group to draw the layout from; required except for rest and stop. A list of groups draws one of them each trip first |
| `special` | Room group for the special room: among the stations that have it, a few (specials on the map) use this group each trip, the others use rooms |
| `core` | Core room: holds the guaranteed target container (unless a station has vault) and uses the core-room alarm reinforcements; default false |
| `vault` | The most valuable room: the guaranteed items and the larger target container go here, and extra people are placed here first; its layouts need a target container M. At most one per map; the core room if left out |
| `zone` | Which zone it belongs to: an id from zones; required on every station if the site has zones |
| `name` | Name of the station, the title of its card on the route map, a localization key; the kind of room if left out. A station with events shows only a question mark until the player gets there |
| `card_text` | The line under the name on the card, a localization key, e.g. "Trade · Jobs"; replaces the kind icon and the danger skulls. Default: icon and skulls |
| `never_blocks` | Never blocks the way: after the first visit you can walk on and use the exit in front of it without completing it; it never counts as a completed room. Default false |
| `events` | Only on stop: this station shows one event registered with register_event instead of calling your arrive function; if there is none, the station is missing on that trip, or stays and completes on arrival if other places need it to be reachable. Default false |
| `people` | People registered with register_person who stand in this room: group name to how many, 0 to 10; those with always come on top. Drawn from the ones who can come to this site, nobody if there are none. Only on stations with a room, whose layouts need people_at |
| `theme` | Which themed room it is, an id from themes; an ordinary room if left out |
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
| `kind` | normal (default), rubble, or shortcut (opens after the core room is beaten, or see shortcut_after); links to an entry or exit must be normal |
| `path` | How the line bends from a to b: hv (default), vh, hvh, vhv |
| `mid` | Where the middle part of hvh or vhv runs, in half tiles: 5 means column (row) 2.5; default 0 |

**One exit in `exits`**

| Field | What to write |
|---|---|
| `col` | Required: Column on the map, at most 20 |
| `row` | Required: Row on the map, at most 20 |
| `goods` | Which class of goods it gives: a key of loot.classes; nothing extra if left out |

**One layout in `rooms`**

| Field | What to write |
|---|---|
| `map` | Required: One string per row, all the same length; see the character list; at most 40 rows of 40 characters |
| `private` | Someone's home: opening containers counts as theft, default false; reputation only drops if board has an owner |
| `holes` | Rats still waiting in the holes, default 0; at most 50. Only matters if the layout has a hole (o) |
| `patrols` | Patrols: a list of [x1, y1, x2, y2]; someone must stand at the start |
| `guard_at` | Trial. The cell that enemies with guard watch over: [x, y]; defaults to the middle of where the pack stands |
| `people_at` | Where registered people stand: group name to a list of [x, y], filled in order; extra people do not fit. Each must be empty floor, and all of them together must not block the way |
| `extras` | Who reinforcements and extra people in this room are, overriding the site's people: one enemy or a list of enemies |
| `send_home` | Put one item in the room that cannot be picked up or opened, an item id; complete the room and it is sent to the store on extraction |
| `spots` | People stand in different places each trip: one dictionary per person, see below; placed as drawn if left out |
| `watch_sets` | People who look out for each other: write a few sets, one is drawn each trip; a set is a list of dictionaries, see below. Everyone in it must be in spots first |
| `switches` | Which switch works which shutters: a list of [switch x, switch y, shutter x, shutter y, …]; a switch not listed works every shutter in the room |
| `budget_spots` | Cells for people placed by budget, one dictionary each, see below, added to the cells in spots; an empty list uses only those; left out, this layout stays as drawn |
| `box_kinds` | The kind of each container (C, M), ids from box_kinds, counted left to right, row by row; list all of them or none, and stations using it need a theme |

**`loot`**

| Field | What to write |
|---|---|
| `common` | Required: Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Required: Good tier |
| `hot` | Required: Hot tier |
| `jackpot` | Required: Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |
| `core_hot` | Guaranteed hot items in the core room, default 1; at most 50 |
| `boss_hot` | Guaranteed hot items in the boss room, default 1; at most 50 |
| `normal_tier_pct` | Odds of better tiers in ordinary rooms, in percent, default 75; at most 100 |
| `boss_box_less` | Items fewer per container in the boss room, default 0; at most 50 |
| `target_room` | Where the guaranteed target container is: core, the core room or the one with vault (default); none for no guarantee |
| `backpack_pct` | Percent chance of a vanilla backpack in the guaranteed target container, default 0; none once the player has had them |
| `purity` | Whether drugs in containers get a purity, default false |
| `rat_meat` | Whether killed rats drop raw meat, default false |
| `classes` | Classes of goods for the exits: name to dictionary; not needed if no exit has goods |
| `prices` | Item id to base price; items The Long Night already prices are ignored |
| `by_theme` | Loot depends on each room's theme: leave out the tiers, junk, odds and counts here and write them in themes, and give every station with a fight a theme; loot that belongs to no room (corridors, pickpockets, exits) uses the first theme. Default false |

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
| `hp_expert` | Extra boss HP on expert, default 0; no effect without a boss |
| `hp_master` | Extra boss HP on master, default 0; no effect without a boss |
| `prize` | First-clear prize, an item id: always drops the first time the room is beaten, by chance after that; replaced by a vanilla gun attachment if the player turned custom prizes off |
| `extras` | Guaranteed items: item id to count, at most 50 each; write a list of dictionaries for chances and ranges, see below |
| `gun_mods` | One gun attachment from this list always drops |
| `why` | One more line on the route map card, a localization key |

**One entry when `extras` is a list**

| Field | What to write |
|---|---|
| `item` | An item id, or "config:RatMeatId"; together with count or pct |
| `count` | How many of item: a number, or [least, most]; at most 50 |
| `either` | Two lists of item ids: pct percent of the time the first, otherwise the second, and one item out of it |
| `pct` | Percent: the chance of one item, or of the first list in either |

**One person in `spots`**

| Field | What to write |
|---|---|
| `who` | Required: Which person: their cell on the map, [x, y] |
| `can` | What they can do in their original cell, a list, one is drawn each trip: patrol (patrols must have a route starting here), look, wander, erratic (only drawn if the site has erratic_pct); left out, they patrol if they have a route and stand still otherwise |
| `also` | Other places, one dictionary each; every trip draws one of these or the original cell |

**One place in `also`**

| Field | What to write |
|---|---|
| `at` | Required: The cell, [x, y] |
| `face` | Which way they face: left, right, up or down, default left |
| `can` | What they can do here, same format as above |
| `patrol` | The cell the patrol walks to, [x, y]; needed when can has patrol |

**One person in a set of `watch_sets`**

| Field | What to write |
|---|---|
| `who` | Required: Which person: their cell on the map, [x, y] |
| `at` | The cell they stand in for this set, [x, y], default their original cell |
| `do` | Required: post stands guard, watch keeps an eye on someone, check walks a loop and checks on people |
| `face` | Which way they face: left, right, up or down, default left |
| `target` | Needed for watch: who they watch, that person's cell on the map; must be in this set too |
| `away` | Which way watch looks when turned away, default left |
| `loop` | Needed for check: corners of the loop, a list of [x, y] joined end to end; neighbours must line up, and their own cell must be on the loop |
| `checks` | Needed for check: who they check on, a list of cells on the map; they must be in this set too |

**One cell in `budget_spots`**

| Field | What to write |
|---|---|
| `at` | Required: The cell, [x, y] |
| `can` | What they can do here, same format as spots |
| `gun` | Whether someone with a gun can stand here, default false |
| `melee` | Whether someone with a melee weapon can stand here, default true |
| `face` | Which way they face: left, right, up or down, default left |
| `patrol` | The cell the patrol walks to, [x, y]; needed when can has patrol |

**One kind in `box_kinds`**

| Field | What to write |
|---|---|
| `id` | Required: "your_mod_id.name", used by box_kinds on a layout and item_box on a theme; two sites cannot share one |
| `name` | Required: Its name, a localization key: shown when you point at it or open it |
| `picture` | Picture name; the one with _open added is used once searched. Looks in your mod first, then in The Long Night. Drawn as an ordinary container if there is none |
| `standing` | Stays in the room even though no loot is put in it; default false: containers that get no loot are not placed |

**One theme in `themes`**

| Field | What to write |
|---|---|
| `id` | Required: "your_mod_id.name", used by theme on a station; two sites cannot share one |
| `name` | Required: Its name, a localization key: shown when you point at the card on the route map |
| `look` | Which Upper Levels zone it belongs to: the card takes the zone colour, the route map draws it in that zone and, with look = upper on the site, floor, walls, light and decorations change too: upper_lobby, upper_med_out, upper_med, upper_sec_out, upper_sec, upper_eng_out, upper_eng, upper_ser_out, upper_ser; as the rest of the site if left out |
| `loot` | Required: What containers in these rooms hold, a dictionary, see below |
| `item_box` | Item id to the kind of container it goes in, an id from box_kinds; anything not listed, or whose kind is not in the room, goes in the fullest container |
| `vault` | A vault, a dictionary, see below; none if left out |
| `rules` | Special rules here, a list: cold, or shelf_tip (shelves, F, can be pushed over) |
| `carry` | Which consumables the mercenaries in it carry: lobby, med, sec, eng, ser; none if left out |
| `card` | Which department's card opens the card door (d) in the layout: sec (default), med, eng or ser; a command card opens any |

**`loot` of a theme**

| Field | What to write |
|---|---|
| `common` | Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Good tier |
| `hot` | Hot tier |
| `jackpot` | Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |
| `core_hot` | Guaranteed hot items in the core room, default 1; at most 50 |
| `boss_hot` | Guaranteed hot items in the boss room, default 1; at most 50 |
| `normal_tier_pct` | Odds of better tiers in ordinary rooms, in percent, default 75; at most 100 |
| `boss_box_less` | Items fewer per container in the boss room, default 0; at most 50 |
| `room_hot` | Guaranteed hot items in this room, default 0; the room with the guaranteed target container and the boss room use core_hot and boss_hot |

**`vault` of a theme**

| Field | What to write |
|---|---|
| `box` | Required: Which kind of container belongs to the vault, an id from box_kinds |
| `loot` | Required: Loot of the vault, a dictionary, see below |

**`loot` of a vault**

| Field | What to write |
|---|---|
| `common` | Common tier: item id to weight; weights in one tier add up to at most 20000, same for the tiers below |
| `good` | Good tier |
| `hot` | Hot tier |
| `jackpot` | Jackpot tier |
| `junk` | Junk, default none; zones with their own loot share it |
| `junk_pct` | Percent chance of junk, taken out of the common tier's odds and never larger than them; default 0. Needs junk as well |
| `tier_basis` | Odds of the four tiers, four numbers adding up to 10000, default 6000, 3000, 900, 100 |
| `per_box` | Items per container, per target container, per target container in the core room, default 3, 4, 4; each at most 50 |

**`ambush`**

| Field | What to write |
|---|---|
| `rooms` | Required: Corridors, one dictionary each; one is drawn when you are stopped |
| `sneak` | Who is there in a sneak ambush: an enemy name or a list, one name per person, extra people use the first. This kind never happens if left out; write at least one of the four |
| `fight` | Who is there in a fight, same format |
| `question` | Who is there when you are questioned, same format; use people who challenge you first, since they take something and let you pass |
| `pass` | Who is there when someone just passes by, one person only |
| `fight_count` | How many people in a fight, [least, most], at most 20; The Long Night's numbers if left out. Fewer come if the corridor marks fewer cells |
| `surprise` | Whether a fight is an ambush (they know you are there from the start), default true |
| `text` | The line shown when you are stopped, a localization key; a general line for each kind if left out |

**One corridor in `rooms` of `ambush`**

| Field | What to write |
|---|---|
| `map` | Required: One string per row, same as a layout; exactly one P and one E, no people in it |
| `sneak` | Where the people of a sneak ambush walk: a list of [x, y, to x, to y], one each |
| `fight` | Where the people of a fight stand: a list of [x, y] |
| `talk` | Where the people who question you stand: a list of [x, y], three or four cells from P so that they see you at once |
| `pass` | Where the passer-by stands: [x, y] |

**`unlock`**

| Field | What to write |
|---|---|
| `upgrade` | Required: Which entry of the contacts panel: a vanilla id, or one your mod added the vanilla way |
| `text` | Required: The line on the card while it is locked, a localization key |

**`bring`**

| Field | What to write |
|---|---|
| `items` | Required: A list of item ids; carrying one of them is enough |
| `board` | Required: What the objective board lists as not carried, a localization key |
| `route` | Required: The line on the route map, a localization key |

**`house_rule`**

| Field | What to write |
|---|---|
| `title` | Required: Title of the row on the objective board, a localization key |
| `text` | Required: What the rule is, a localization key; also on the route map until an alarm goes off |

**`grunts`**

| Field | What to write |
|---|---|
| `come` | Whether they come, default true |
| `guns` | Whether some of them carry guns, default false |
| `hp_melee` | Required: HP of the ones with melee weapons |
| `hp_gun` | HP of the ones with guns, same as hp_melee if left out |

**`budget`**

| Field | What to write |
|---|---|
| `base` | Required: Base number of the site; the budget of a room is the base times how deep the room is times difficulty |
| `on` | 1 turns it on (default), 0 off |
| `hiding` | In ordinary rooms gunmen take cover and can be flanked, and the core room keeps a way through for sneaking; default false |
| `room` | Who can be drawn in ordinary rooms, a dictionary, see below; placed as drawn if left out. Sites with extra_from_holes ignore the cast and only count rats |
| `boss` | Who can be drawn in the boss room, same format |

**One list in `budget`**

| Field | What to write |
|---|---|
| `kinds` | Required: Who can be drawn, one dictionary each |
| `also_drawn` | Other people in the layout that are replaced as well: an enemy name or a list |
| `fixed` | The boss who stays where the layout puts them and counts towards the budget: camp_boss; a boss not written here stays as well but is not counted |
| `gun_body` | Who carries the guns: thief_gun or cartel_gun; taken from the kind with gun if left out |
| `gun_user` | Whose gun pool the guns come from: other, merc or cartel; follows gun_body if left out |
| `gun_tiers` | Gun tiers to draw from, [from, to], 0 to 3; default [0, 1] |

**One kind in `kinds`**

| Field | What to write |
|---|---|
| `foe` | Required: An enemy name, or the id of an enemy you registered |
| `weight` | Required: Weight, higher is drawn more often; 0 is never drawn |
| `gun` | The gun is drawn from gun_tiers; only for thief_gun and cartel_gun; default false |
| `holds` | What they hold, only for camp_crew: pipe_weapon, crowbar or hatchet |
| `cost` | How much budget one of them takes; not needed for enemies The Long Night has priced, required for your own; not with gun, where the drawn gun sets it; whole numbers only |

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
| `moment` | `"depart"`, `"room_setup"`, `"arrive"`, `"room_done"` or `"trip_end"` |
| `options` | Nothing to set at present; pass `null` |
| `act` | The function; it receives a `ctx` |

- **Registering twice**: for the same site, moment and name, the last one counts.
- **Order**: a function can be registered before its site. If the site is rejected, so is the function.

## Reference: register_event

`register_event(id, fields)`, type `Action<string, Dictionary<string, object>>`. `id` is `"your mod id.name"`. `event_fields` returns the two tables below.

**Fields of an event**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `sites` | Which sites it can appear at, a list of site ids, from The Long Night or any mod; every site with event stations if left out |
| `weight` | How common it is, 1 to 1000, default 1; weighed against the other events at the site |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether it can appear on this trip; gets the same values as depart. Always possible if left out |
| `still` | A Func<Dictionary<string, object>, bool>: asked when the player gets there, whether it still holds, otherwise the next event takes its place; gets the same values as arrive. Always holds if left out |
| `look` | The portrait: an image of your mod, or the name of a base game customer portrait such as maleScav1 |
| `who` | Name of the speaker, a localization key |
| `lines` | Required: What is said, a list of localization keys, one page each |
| `choices` | Required: The choices, one dictionary each, 1 to 5; a "Leave" is always added at the end |

**One choice in `choices`**

| Field | What to write |
|---|---|
| `text` | Required: The text on the button, a localization key; with numbers, new object[] { key, number } |
| `pays` | The reward or cost, shown after the button text; none if left out |
| `can` | False, the reason it cannot be chosen (a localization key), or a Func<Dictionary<string, object>, string> asked when the player gets there: return the reason, or null if it can be chosen. Always available if left out |
| `act` | An Action<Dictionary<string, object>>: called once when chosen, can do everything arrive can. Nothing happens if left out |

## Reference: register_person

`register_person(id, fields)`, type `Action<string, Dictionary<string, object>>`, trial. `id` is `"your mod id.name"` and must differ from the ids of your enemies. `person_fields` returns the two tables below.

**Fields of a person**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `group` | Required: Which group: people on a station and people_at in a layout find people by group name |
| `name` | Required: Name, a localization key |
| `enemy` | Required: Which enemy he fights as: an enemy name of The Long Night (as in like when registering an enemy, not rats) or an enemy id you registered yourself. He is always neutral, whatever that enemy's attitude |
| `hello` | Required: What he says the first time you click him on a trip: a localization key, [key, numbers...], a list of them, or a Func<Dictionary<string, object>, object> returning one |
| `again` | What he says when clicked again on the same trip, same format; hello if left out |
| `refuse` | A Func<Dictionary<string, object>, object>: return a line (same format as hello) and he only says that, with no buttons; null as usual |
| `trade` | Trade with him: a dictionary with the parameters of open_trade (name, who and look default to his own), plus text (words on the button, Trade if left out); or a Func<Dictionary<string, object>, object> called on every click that returns one, null for no button |
| `swap` | Swap goods with him: same as trade, with the parameters of open_handover, plus times (how many swaps per trip, default 1); the button says Swap without text |
| `options` | Buttons in the dialog, one dictionary each, at most 5, same format as choices in register_event, plus first (true puts it before Trade and Swap); or a Func<Dictionary<string, object>, object> called on every click that returns a list of them, null for none |
| `look` | The portrait: an image of your mod, or the name of a base game customer portrait such as maleScav1 |
| `piece` | Battle picture as "mod_id:picture", from Textures/Items in your mod; looks like enemy if left out |
| `body` | An animated figure, same format as body in register_enemy; piece is then ignored. Follows enemy if left out |
| `sites` | Which sites he can come to, a list of site ids; every site if left out |
| `jobs_a_trip` | How many jobs can be handed in to him per trip, 1 to 10, default 1; after that he offers no more on this trip |
| `weight` | How common he is, 1 to 1000, default 1; weighed against others of the group |
| `always` | true: he is always there when his group comes, on top of the number on the station; default false |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether he can come on this trip; gets the same values as depart. Always if left out |

**One button in `options`**

| Field | What to write |
|---|---|
| `text` | Required: The text on the button, a localization key; with numbers, new object[] { key, number } |
| `pays` | The reward or cost, shown after the button text; none if left out |
| `can` | False, the reason it cannot be chosen (a localization key), or a Func<Dictionary<string, object>, string> asked when the player gets there: return the reason, or null if it can be chosen. Always available if left out |
| `act` | An Action<Dictionary<string, object>>: called once when chosen, can do everything arrive can. Nothing happens if left out |

## Reference: register_job

`register_job(id, fields)`, type `Action<string, Dictionary<string, object>>`, trial. `id` is `"your mod id.name"`. Do not change it after release: the player's list goes by it. `job_fields` returns the table below.

The Long Night draws a bubble over the person by itself: "!" when there is a job to accept, "?" when it can be handed in, a grey "?" while it is unfinished. When `wants` is written directly as a dictionary with items and counts, it counts as ready only once the player carries enough; when it is a function or asks for a value, it counts as ready as soon as it is accepted.

**Fields of a job**

| Field | What to write |
|---|---|
| `source` | Required: Your mod id, exactly as in manifest.xml |
| `who` | Required: Who gives it: ids of people registered with register_person, one or a list; one who is present is picked |
| `name` | Required: What the job is called, a localization key: the words on the button in the dialog |
| `lines` | Required: What is said, a dictionary: offer when asking you, busy while unfinished, ready when handing in, each a localization key or a list of them; no ready needed with wants |
| `line` | Required: The line in the route map's right column, a localization key; {0} is the progress, {1} the goal |
| `reward` | Required: An Action<Dictionary<string, object>>: called once when handed in, and gives the reward. Can do what other functions can at that point, plus job (same as job_info) and job_end(word, lines): word keeps a note on how it ended for hello to read later; lines are extra lines in the hand-in dialog (items and money are listed by itself) |
| `pay` | The reward shown on the accept and hand-in buttons, a localization key or [key, numbers...]; none if left out |
| `goal` | How many times it has to be done, 1 to 100, default 1; call the job_step action each time |
| `wants` | For jobs that want goods: a dictionary with the parameters of open_handover (who, look and lines default to his), or a Func<Dictionary<string, object>, object> returning one. No goal or job_step then; handing the goods over completes it |
| `hand_in` | How it is handed in: back to go back to him (default), now for right when it is done |
| `weight` | How common it is, 1 to 1000, default 1; weighed against other jobs of the same person |
| `when` | A Func<Dictionary<string, object>, bool>: asked once on departure, whether it can be offered on this trip; gets the same values as depart. Always if left out |
| `slot` | Whether it takes a slot, default true; there are 3 in the whole game |
| `extra` | true: offered on top of tonight's number whenever the person is there and it fits; default false |
| `taken` | An Action<Dictionary<string, object>>: called once when accepted, for example to lend a tool |
| `dropped` | An Action<Dictionary<string, object>>: called once when given up, for example to take the tool back |

## Reference: ctx

Cast each value to the type in this table:

| Type | Which |
|---|---|
| `string` | `site`, `moment`, `difficulty`, `way` |
| `bool` | `preview`, `boss_cleared`, `first`, `spotted`, `masked` |
| `int` | `day` |
| `int[]` | `done` |
| `Dictionary<string, object>` | `standing`, `room` |
| `Dictionary<string, object>[]` | `rooms` |

The keys of `standing` are `lower` (lower levels), `upper` (upper levels), `security`, `black_market` and `revolution`. The values are `int`.

One room in `rooms`:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | The room number, which is its position in `stations` |
| `kind` | `string` | `clear`, `fetch`, `rest`, `sneak`, `trade` or `stop` |
| `rooms` | `string` | The layout group it uses; an empty string for rest rooms and `stop` |
| `danger` | `int` | Danger |
| `core`, `side`, `boss` | `bool` | Whether it is the core room, a side branch or the Gauntlet |

**What is in `ctx`**

| Key | Moment | What it is |
|---|---|---|
| `site` | all | Site id |
| `map` | all | Id of the route map used on this trip, as written in the site's maps |
| `moment` | all | Name of this moment |
| `preview` | all | true = a preview (scouting or validation); do not open windows or write saves |
| `day` | all | Day number when the trip started |
| `difficulty` | all | normal, expert or master |
| `standing` | `depart` | Standing by faction: faction to number |
| `boss_cleared` | `depart` | Whether the boss room here was ever beaten |
| `rooms` | `depart`, `arrive` | Rooms of this trip, one dictionary each: id, kind, rooms, danger, core, side, boss, entered (visited on this trip) |
| `room` | `room_setup`, `arrive`, `room_done` | The current room, same as one entry of rooms |
| `first` | `room_setup` | First time in this room on this trip |
| `spotted` | `room_setup`, `arrive`, `room_done`, `trip_end` | Whether you were spotted on this trip; on a site with zones, only zones with spotted = true count. In room_setup: before this room |
| `masked` | `arrive`, `room_done` | Whether a headscarf is worn now (a worn-out one does not count) |
| `way` | `trip_end` | left, shed (dropped the bag), down, or gave_up (also when no room was entered) |
| `done` | `trip_end` | Ids of the rooms that were completed; stop stations are not included |

An action is a `Func<Dictionary<string, object>, Dictionary<string, object>>`: parameters go in as a dictionary, and a dictionary comes back. `pick(n) → at`, for example, means you pass `n` and read `at` from what comes back. `yes` is a `bool`; `at`, `value` and `added` are `int`. An action without parameters accepts `null`.

**Actions in `ctx`**

| Action | Moment | What it does |
|---|---|---|
| `roll(chance) → yes` | all | Roll once; chance is per mille, 0 to 1000 |
| `pick(n) → at` | all | Pick one of n; at is 0 to n-1 |
| `trip_get(name) → value` | all | Read a number kept for this trip; 0 if never written |
| `trip_set(name, value)` | all | Write a number kept for this trip; whole numbers only |
| `extra_people(room, n)` | `depart` | Put n more people in this room, 1 to 20; not in rest rooms |
| `absent(room) → ok` | `depart` | This station is missing on this trip: not drawn, not reachable. Only for stations without a fight (stop, rest); refused with ok = false if other stations or an exit would be cut off |
| `set_people(room, group, n)` | `depart` | n people of group come to this station, 0 to 10, instead of the number in its people; people with always are not counted |
| `route_note(name, text, n)` | `depart`, `room_setup`, `arrive`, `room_done` | Keep one line in the route map's right column until the trip ends; text is a localization key, {0} becomes n. Writing the same name again changes it, leaving out text removes it |
| `set_jobs(n, most, rest)` | `depart` | n people offer jobs tonight, 0 to 50, instead of the site's jobs; extra jobs are not counted. With most, the number is drawn from n to most. rest = true: whoever offered last night stays quiet tonight; tonight's offers follow the day and are kept, so leaving again the same day offers the same |
| `job_info(id) → taken done step goal who keep times` | all | How a job stands: taken, done, step and goal, who gave it, keep holds the numbers from job_keep, times is how often it was handed in |
| `log(text)` | all | Write a line to the log |
| `wary()` | `room_setup` | The people inside are hostile from the start |
| `dark()` | `room_setup` | The power is out in this room |
| `no_challenge()` | `room_setup` | Territorial people turn hostile on sight instead of challenging you |
| `let_go(name)` | `room_setup` | Challenges become letting you pass; how many times is kept in the trip_set number called name, minus 1 each time, back to normal at 0. Being seen still counts as spotted; not while a headscarf is worn |
| `calm()` | `room_setup` | Territorial people in this room treat you as a guest: no challenge, never hostile on sight, being seen or heard does not count as spotted. Attacking them or stealing in front of them still counts |
| `people(n, foe)` | `room_setup` | n more people in this room; negative for fewer, at least one stays. foe says which kind the extra ones are (the name of a Long Night enemy or the id of one you registered); the usual kind here if left out. Only counts the first time you enter, -20 to 20 |
| `notice(n)` | `room_setup` | People here notice you from n tiles farther, or nearer if negative, at least 1 tile; gun ranges stay the same. -10 to 10 |
| `not_theft()` | `room_setup` | Opening containers here is not theft (overrides private in the layout) |
| `locked_box(kind, x, y, not_theft, hired) → ok` | `room_setup` | Put a locked box on tile x, y; kind is "modid:name". The tile must be half cover in the layout, or open floor where it blocks no path. Leave out both x and y to mean the one of that kind your legend already placed, to change not_theft. not_theft true: taking it apart and taking what is inside is not theft; other containers in the room are unchanged. Call it every time you enter; when you come back the box is where it was, as far as you got, and only not_theft and hired are read. hired true: the owner asked you to open it, so taking it apart is not theft but taking what is inside still is. ok is false if it does not fit |
| `send_home(item)` | `room_setup` | Put one item in this room that cannot be picked up or opened (overrides send_home in the layout); complete the room and it is sent to the store on extraction. An empty item means none. It is only placed once |
| `complete()` | `arrive` | Mark this station as completed; it does not count toward the rooms completed and does not unlock extracting at any time |
| `wary(room)` | `arrive` | For room, one with a fight that has not been entered yet: The people inside are hostile from the start |
| `dark(room)` | `arrive` | For room, one with a fight that has not been entered yet: The power is out in this room |
| `no_challenge(room)` | `arrive` | For room, one with a fight that has not been entered yet: Territorial people turn hostile on sight instead of challenging you |
| `let_go(name, room)` | `arrive` | For room, one with a fight that has not been entered yet: Challenges become letting you pass; how many times is kept in the trip_set number called name, minus 1 each time, back to normal at 0. Being seen still counts as spotted; not while a headscarf is worn |
| `calm(room)` | `arrive` | For room, one with a fight that has not been entered yet: Territorial people in this room treat you as a guest: no challenge, never hostile on sight, being seen or heard does not count as spotted. Attacking them or stealing in front of them still counts |
| `people(n, foe, room)` | `arrive` | For room, one with a fight that has not been entered yet: n more people in this room; negative for fewer, at least one stays. foe says which kind the extra ones are (the name of a Long Night enemy or the id of one you registered); the usual kind here if left out. Only counts the first time you enter, -20 to 20 |
| `notice(n, room)` | `arrive` | For room, one with a fight that has not been entered yet: People here notice you from n tiles farther, or nearer if negative, at least 1 tile; gun ranges stay the same. -10 to 10 |
| `not_theft(room)` | `arrive` | For room, one with a fight that has not been entered yet: Opening containers here is not theft (overrides private in the layout) |
| `send_home(item, room)` | `arrive` | For room, one with a fight that has not been entered yet: Put one item in this room that cannot be picked up or opened (overrides send_home in the layout); complete the room and it is sent to the store on extraction. An empty item means none. It is only placed once |
| `job_step(id, n) → ok step done` | `arrive`, `room_done`, `trip_end` | This job was done n more times, default 1; ok is false and nothing happens if it is not taken or already done |
| `job_keep(id, name, value) → ok` | `arrive`, `room_done`, `trip_end` | Keep a whole number with this job across trips, until it is handed in or given up |
| `job_drop(id, word) → ok` | `arrive`, `room_done`, `trip_end` | This job is ruined: no reward, dropped is not called and it is not offered again on this trip. If it was not taken yet, the offer is withdrawn and ok is false; word is kept and shows up later in his jobs.last_end |
| `theft_seen() → ok` | `arrive`, `room_done` | Counts as stealing in plain sight: this trip counts as spotted and the standing lost for theft doubles, the same as being seen opening a container |
| `add_rep(faction, n, name) → ok` | `arrive`, `room_done` | Add n standing (negative to take away) when the trip is settled, caps still apply; name is the localization key of its line in the results window |
| `cash() → value` | `arrive`, `room_done` | How many credits the player has |
| `pay(amount) → ok` | `arrive`, `room_done` | The player pays amount credits; if short, nothing is paid, ok is false and why is cash |
| `earn(amount, stolen) → ok` | `arrive`, `room_done` | The player receives amount credits. stolen = true: counts as stolen goods, costs standing if you were spotted, and is lost if you go down or give up |
| `carried() → items` | `arrive`, `room_done` | What the player carries, one dictionary each: no, id, count, uses, where, grid |
| `take_item(item, count, uses, ground) → ok count uses` | `arrive`, `room_done` | Take something the player carries. item is an item id or a no from carried; count pieces or uses charges, one piece if omitted; ground = true also takes from the ground. Takes nothing when short. Returns what is left in count and uses |
| `give_item(item, count, stolen) → ok` | `arrive`, `room_done` | Give count pieces (1 to 10); they go to the ground first, the rest to the loot window. stolen = true: counts as stolen and carries heat |
| `draw_loot(tier, challenge, stolen) → ok` | `arrive`, `room_done` | Draw one item from a tier of this site's loot table and give it; tier is common, good, hot or jackpot. Challenges and alert count; challenge = false ignores challenges. stolen = true: counts as stolen and carries heat |
| `show_dialog(who, look, lines, choices) → ok` | `arrive`, `room_done` | Open a dialog; see Dialogs |
| `open_trade(name, who, look, lines, goods, sell, buy, budget, takes, refuses, stolen, counts, faction, back, table, act) → ok` | `arrive`, `room_done` | Open the store counter to trade; see Counter |
| `open_handover(who, look, lines, wants, takes, worth, worth_pct, gives, pays, refuses, stolen, stolen_line, counts, faction, back, table, act) → ok` | `arrive`, `room_done` | Open the store counter to hand things over; see Counter |
| `add_rep(faction, n, name) → added` | `trip_end` | Add n standing (negative to take away), caps still apply; name is the localization key shown in the summary. added is what really changed |

- **`roll`**: 300 is 30%, and 1000 always succeeds. Below 0 counts as 0, above 1000 as 1000.
- **`extra_people`**: several calls for one room add up; each adds 1 to 20.
- **`wary`**: people who have not noticed the player, or who would challenge first, are hostile from the start. Those waiting to trade, `w`, are not affected.
- **`dark`**: people in the room notice the player from 1 tile less, and the optimal range of every gun is 1 tile shorter. The player's gun keeps its range with a light on.
- **`add_rep`**: in `trip_end` it is added at once and `added` is what was really added. Elsewhere it is kept until the trip is settled and returns `ok`. `faction` is one of the five keys of `standing`. `n` is 1 to 1000, or -1 to -1000; 0 changes nothing and only adds the line to the results window. `name` is written as `"mod ID:key"`.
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
| `maps[0]：从哪个入口走普通的线，都走不到 #3(1,0)` (not reachable by normal links from any entry) | Only rubble or a shortcut leads there | Add a normal link |
| `maps[0]：从 E1 连塌方也算上，还是走不到 #3(1,0)` (not reachable from this entry even with rubble) | From this entry only a shortcut leads there, or nothing does | Add a normal link or rubble |
| `maps[0].exits[0]：要正好一条线，现在是 0 条` (needs exactly one link) | The exit has no link, or several | Keep exactly one |
| `maps[0]：有检修通道就要有一站 core，打通过它才开（shortcut_after）；写了 never_blocks 的不算` (a shortcut needs a core room) | The map has no core room | Set `core` on a station, or change `shortcut_after` |

Layouts and loot:

| Log line | Why | Fix |
|---|---|---|
| `rooms.yard[0]：第 1 行 10 个字，第 0 行 11 个，要一样长` (rows must be the same length) | One row is short | Fill it up |
| `rooms.yard[0]：第 0 行有“x”，不认识这个字` (unknown character) | The character is not in the table | See [Characters you can use](#characters-you-can-use) |
| `rooms.yard[0]：第 0 行有“&”，这个字没开放（…）` (character not available) | The Long Night uses it itself | Use another one |
| `rooms.yard[0]：从入口走不到 箱子 …` (container not reachable) | Walls close it off | Open a way |
| `rooms.yard[0]："B"（营地头儿，只许放在难关房）` (Gauntlet only) | An ordinary room has `R`, `B` or `b`, or shares its group with the Gauntlet | Give the Gauntlet its own group |
| `rooms.hall[0].patrols[0]：起点 (9,1) 上没有人` (no one at the start) | The patrol position is off | Count from 0, column first |
| `[地点登记] yourmod.depot loot.common：没有 wrie 这样东西，划掉` (no such item, dropped) | The item ID is wrong, or the item is not in the game yet. The site is still accepted | Correct the ID |
| `loot.hot：一样都不剩，每档至少一样` (nothing left in this tier) | Every item in this tier was dropped | Correct the IDs, or add an item |
| `boss：没有一站写了 boss = true，这一栏先用不上` (no station has boss = true, so the field does nothing) | The `boss` field is there, but no map has a Gauntlet; the site is still accepted | Set `boss` on a station, or remove the field |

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
