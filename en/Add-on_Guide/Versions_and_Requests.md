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
| 8 | 0.3.10 | Things on tiles: `register_ground`, the `lay` and `lift` actions, `ground` and `can_lay`; `start` and `over` on `strike_line` and `line` |
| 9 | 0.3.10 | The `play` action; `target` for enemy commanders; `was` on a site; `trip_get` and `trip_set` in button and moment functions. The `break_attack` action: stops an enemy's attack for this round while they still move, flee and heal. The `fired`, `reloaded` and `hurt` moments; `gun`, which tells one gun from another; `gun` for `on` in `register_state`. `on` of a button also takes `box`, `cell` and `unit`, with the new `at` field. `carried` lists what the hero carries, `use_item` uses up an item or some of its uses. `look` in `register_gun` changes the picture drawn in hand to match this one gun's rounds, mode and states. A new `pierce` field in `register_gun` |
| 10 | 0.3.10 | Allies: the `next_to` adjacency question; `register_trait` and `trait_fields` register rat traits, `traits_of` and `set_traits` read and write them, see [Give rats new traits](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits); Sites (trial): `zones` with `name`, `color` and `loot`; `name`, `zone`, `vault`, `never_blocks`, the `stop` kind and `events` on stations; `entry_exit` and `shortcut_after` on maps; `send_home` on layouts. The `arrive` and `room_done` moments; the `absent`, `complete`, `route_note`, `no_challenge`, `let_go`, `people`, `notice`, `not_theft` and `send_home` actions, where those that change a room also work in `arrive` with a `room`; `spotted` and `masked` in `ctx`, `entered` in `rooms`. `register_event` and `event_fields` register an event on the route. `register_person` and `person_fields` register a person to talk to, brought in by `people` on a station, `people_at` in a layout and `set_people` in `depart`. `register_job` and `job_fields` register a job; `jobs` on a site and `set_jobs` in `depart` set how many people offer one tonight; the `job_info`, `job_step`, `job_keep` and `job_drop` actions; `jobs` in the `ctx` of a person. `tiles` on zones; `card_text` and `special` on stations; `kind` and `hostile` in `look`. `theft_seen` and `steal` in buttons and moments. `add_rep` also works in `arrive`, `room_done` and battle, added when the trip is settled. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md). Trial: `tall` for `form` in `register_ground`, with the new `avoid`, `topple`, `width`, `sturdy` and `bleed` fields, and `picture` on a `patch`; things on tiles in the `legend` of a site; `neutral` for `attitude` of an enemy, with the new `pack`, `guard`, `rout_pct`, `head`, `carries` and `runs_when_alerted` fields and `guard_at` in a layout; `on_hit` of `register_ally`; the `dropped` moment and the `turn_hostile` action; `register_locked_box`, locked boxes in the `legend` of a site and the `locked_box` action. Trial: the `show_dialog`, `cash`, `pay`, `earn`, `take_item`, `give_item` and `draw_loot` actions, plus `carried` in `arrive` and `room_done` of sites, see [Dialogs, money and items](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dialogs-money-and-items-trial); the `open_trade` and `open_handover` actions (with `worth_pct` and `stolen`), see [Counters](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#counters-trial) |
| 11 | 0.3.10.1 | A new `stolen_line` field in `open_handover`: what they say when refusing something stolen from this site |
| 12 | 0.3.10.2 | `ground_fields` lists the fields `register_ground` takes; upgrade trees and turret parts: `register_upgrade_tree`, `register_upgrade`, `register_board_piece`, `register_turret_part`, see [Upgrade Trees and Turret Parts](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Upgrade_Trees_and_Turret_Parts.md); allies: `fallen` of `heal`, action `mend_armor`, acting while going down, `say` of `strike` and `strike_line`, `ap`, `stunned` and `armor_dur` in `look`, `sounds` and `down_head` of `register_ally`; 0.4.0 (trial): `left`, `middle` and `right` for `place` of `register_action` |
| 13 | 0.3.10.2 | Sites: every field used by The Long Night's own five sites is open. Ambushes (`ambush`), themed rooms (`themes`, `box_kinds`), people who change places (`spots`, `watch_sets`), people placed by budget (`budget`), the first-clear `prize`, `challenges` and `tonight` for some sites, `unlock`, `bring`, `house_rule`, `alert_order` and more; numbers can be `"config:Name"`; card doors, shutters, machines, shelves and back doors in layouts; five new kinds of people. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#ambushes-themed-rooms-and-people-who-move-around) |
| 14 | 0.4.0 | Buttons in the challenge window: `register_challenge_button`, `challenge_button_fields`. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#buttons-in-the-challenge-window); Alert and Stamina: modifiers `alert_gain` and `stamina_gain`, action `add_stamina`, `alert` and `alert_max` in `look`, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| 15 | 0.4.0 | Hold-W explanations: `register_ponder`, `ponder_fields`, `ponder` in `ctx`. See [Ponder](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Ponder.md) |
| 16 | 0.4.0 | Trial. Animated figures and your own motions: `register_body`, `register_motion`, `register_skeleton` with `body_fields`, `motion_fields`, `skeleton_fields`; `body` for enemies, allies and people at stations; `motion` in the `play` action; body size of enemies and allies, `body_width` and `body_height`. See [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md) |
| 17 | 0.4.0 | Views: `camera` for fire modes and buttons, `keeps_target` for buttons; `register_solid`, `solid_fields`: give your boxes and barrels thickness when the view is low, see [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#boxes-and-barrels-in-the-low-view); trial: `desc` of `register_ground`, an extra line when the mouse is over the thing |
| 18 | 0.4.1 | Tonight's events `register_tonight` and challenges `register_challenge`, see [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#events-for-tonight); elite affixes `register_elite_affix` and `affix` of an enemy, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#elite-affixes); utility slot items `register_slot_item`, `only` of `break_attack`, `bleeding` of a person and the `cleared` moment, see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#items-for-the-utility-slots) |
| 19 | 0.4.1 | Grids on armor that count as carried: `register_carried_grid`, and `grid` in `carried`; `gear_item` returns the item in a gear slot; the `nightrun:gear_changed` message. See [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#count-a-grid-on-armor-as-carried) |
| 20 | 0.4.2 | The `cells` stat has a new way, `my_step`: the steps before and after Point-Blank, and free tiles. See [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| 21 | 0.4.3 | Refit previews and part queries: `preview_gun_stats`, `can_fit_attachment`, `attachment_definition`, `rules_revision`, the `nightrun:rules_changed` message, and `slots` in `gun_stats`. See [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#preview-a-refit-nothing-is-changed). The camp's order list: `register_camp_order`, `camp_order_fields`, `camp_orders`; `options` of a person can be a function, and a button can set `first`; dialog button text can show an item's name. See [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#add-to-the-camp-order-list); `cover_search` of utility slot items (searchable cover), see [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#items-for-the-utility-slots) |

Tags do not depend on the interface version:

| Tag | Available from |
|---|---|
| Revolver feed, `nightrun.gun_revolver_feed` | 0.3.2 |
| Multi-barrel guns, `nightrun.gun_barrels`, and throwables, `nightrun.throw` | 0.3.3 |
| Attachment effects, `nightrun.part_fx`; linking melee weapons, `nightrun.melee_link` | 0.4.3 |

## Not possible yet

| Goal | Today |
|---|---|
| Place your enemies in The Long Night's own sites, or change the numbers of its own enemies | Not yet. You can place them in your own sites, and decide how its own enemies fight each turn, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) |
| A new caliber whose damage changes in steps with distance | Not yet. You can set one damage number, the optimal range, and the falloff |
| Set the armor piercing of one caliber | Not yet. It follows the group the caliber falls into, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Enemy guns that use your new caliber | Not yet. `pool_base` only takes built-in calibers, see [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#how-attachments-work) |
| Have your gun turn up in Night Run boxes | Not yet at The Long Night's own sites. Your own [site](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) can list a gun in its loot |

If you need one of these, ask for it as shown below.

## Request something new

If the interface cannot do what you want, tell me and I will look at adding it. Reply in the [guide thread](https://steamcommunity.com/workshop/filedetails/discussion/3844631228/574934781721234290/) on the Workshop, or find me on [Discord](https://discord.gg/9dgCnWkU8Y).

- Requests that other mods can use too come first. Something only one mod needs is case by case, with no promises.
- What you ask for is split into functions that other mods can use too, so the names and usage may differ from your request. Check the guide once they are done.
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
