# Versions and Requests

Which names will stay the same, what is not possible yet, and how to ask for something that is missing.

## Names that will not change

We only add to these. Nothing is removed or renamed:

- The tags in this guide, such as `nightrun.gun_class`.
- The names of the register and query functions, and the fields a registration takes.
- The names of the messages and the keys inside them.
- The four loot tables The Long Night adds to the vanilla loot tables: `nightrun.rat_storage`, `nightrun.scav_camp`, `nightrun.thieves_den` and `nightrun.cartel_stash`. Their contents change with balance.
- The window names of the Night Run gear slots: `nightrun_left`, `nightrun_right`, `nightrun_armor`, `nightrun_armor2`, `nightrun_utility` and `nightrun_utility2`.
- The item tag `nightrun.kills`, see [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md).

These will change, so do not use them:

- `nightrun.` tags and window names that this guide does not mention. Do not read or write them.
- `nightrun.loot_grenade_25` and `nightrun.loot_used_casing` in the loot tables. They are placeholders, not items, and cannot be spawned.
- The Long Night's own methods. A patch on them, or a direct reference to `NightRun.dll`, may break in the next update.

Numbers change with balance. The in-game tooltip is always current. To read the numbers from code, use `gun_stats`.

## Interface version

`api_version` returns the interface version. It goes up by one when functions or fields are added. Check it before you use something new, as shown in [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md).

| Interface version | The Long Night | What was added |
|---|---|---|
| 1 | 0.3.1 | Queries such as `is_gun`, `gun_stats` and `item_tooltip`, and two messages |
| 3 | 0.3.7 | Registering guns, fire modes, modifiers, states, moments and sites. Version 2 was never released on its own; everything in it is part of this one |
| 4 | 0.3.7.1 | Registering enemies and intent cards; `legend` on a site, and enemies in `people`; the `card_played` moment |
| 6 | 0.3.8 | `register_commander`: your code decides how enemies fight each turn. `register_keepsake`: decide which items are kept when the player goes down. `register_ally` and `register_action`: allies and buttons. The `place`, `take_back`, `strike` and `shift` actions; `who` on moments; `ally`, `ours` and `all` on modifiers; lists of integers in states. Version 5 was never released on its own; everything in it is part of this one |
| 7 | 0.3.9 | Two messages: `nightrun:item_destroyed` (an item was destroyed) and `nightrun:boss_prize` (a boss prize was opened); the `strike_line`, `strike_blast` and `drop_item` actions; `line` and `blast` to ask about tiles in functions such as a button's `cells` |
| 8 | Next release | Things on tiles: `register_ground`, the `lay` and `lift` actions, `ground` and `can_lay`; `start` and `over` on `strike_line` and `line` |

Tags do not depend on the interface version:

| Tag | Available from |
|---|---|
| Revolver feed, `nightrun.gun_revolver_feed` | 0.3.2 |
| Multi-barrel guns, `nightrun.gun_barrels`, and throwables, `nightrun.throw` | 0.3.3 |

## Not possible yet

| Goal | Today |
|---|---|
| Place your enemies in The Long Night's own sites, or change the numbers of its own enemies | Not yet. You can place them in your own sites, and decide how its own enemies fight each turn, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) |
| A new caliber whose damage changes in steps with distance | Not yet. You can set one damage number, the optimal range, and the falloff |
| Set the armor piercing of one caliber | Not yet. It follows the group the caliber falls into, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Act only when an enemy goes down to a certain gun, or give stamina back | Not yet. `downed` says who did it (`by`) but not with what, and there is no action that restores stamina |
| Enemy guns that use your new caliber | Not yet. `pool_base` only takes built-in calibers, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#how-attachments-work) |
| Have your gun turn up in Night Run boxes | Not yet at The Long Night's own sites. Your own [site](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) can list a gun in its loot |

If you need one of these, ask for it as shown below.

## Request something new

If the interface cannot do what you want, tell me and I will look at adding it. Reply in the [guide thread](https://steamcommunity.com/workshop/filedetails/discussion/3844631228/574934781721234290/) on the Workshop, or find me on [Discord](https://discord.gg/9dgCnWkU8Y).

- Requests that other mods can use too come first. Something only one mod needs is case by case, with no promises.
- Anything added goes into this guide, and its name will not change after that.
- I cannot add everything, or say when something will be ready. If I cannot add it, I will tell you why.

These details make a request quickest to add:

| What to write | Why |
|---|---|
| Your mod: name, mod ID, Workshop link | To try the new function with it |
| What the player will see | Sometimes an existing function already does it |
| What is blocking you: what you tried and what is missing | So that the new function is enough |
| The function you want: when it calls you, what it gives you, what you need to do | It decides the name and the fields |
| Special cases | For example a full box, loading a save, or whether previews should call you |

### Sample request

The mod and the numbers are made up. `box_opened` and `add_item` do not exist today.

```text
[Interface request] Call my function when a box is searched

Mod: Scrap Finder, ID scrapfinder, Workshop link ...

What the player will see:
While carrying a Metal Detector, each box searched has a 10% chance of one extra metal part.

What is blocking me:
register_moment has no moment for searching a box. I tried stepped, but it only tells me which tile the player is on, not whether a box was opened.

The function I want:
A new register_moment moment, box_opened, called once when the player first searches a box.
ctx gives me: the box position x, y and the kind of box.
I need to: roll a chance (the existing roll works) and add an item to that box with add_item (item ID, count).

Special cases:
If the box is full, add nothing. Closing and reopening the same box does not call it again. Mouse previews do not call it.
```

## Other notes

- **Compatibility written for one specific mod** is maintained case by case, with no promises. Today that covers cell swapping for Vanilla Gun Expansion's energy guns, Diet Needs, Abyssal Halo Station: Transit Quota, and Probably Stolen: Claims & Uprisings.
- **Lin Heavy Industries** is The Long Night's exclusive partner mod. Its guns' Night Run numbers and special effects are worked out with its author.
- **Translations**: a translation mod can add other languages to The Long Night. See [TRANSLATING.md](https://raw.githubusercontent.com/Eric-szh/nightrun/main/TRANSLATING.md).
- **The backpack window**: The Long Night places it during a Night Run. Once another mod has moved it three times, The Long Night stops placing it until the Night Run gear window closes.
