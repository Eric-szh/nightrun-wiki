# Add-on Guide

This guide is for authors who want their mod to work with Probably Stolen: The Long Night: bring your guns on a Night Run, or add new fire modes, modifiers and sites.

Written for The Long Night 0.3.10.1 (interface version 11).

## What do you want to do?

| Goal | Code needed? | Page |
|---|---|---|
| Start from zero and see a gun of your own | Yes, about ten minutes | [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md) |
| Let existing guns, ammo and magazines come along on a Night Run | Usually nothing to do | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Change a gun's Night Run damage, costs or class, or add a caliber | Tags, or registering | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md) |
| Let enemies carry your gun | Registering | [Let enemies carry your gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#let-enemies-carry-your-gun) |
| Add melee weapons, armor plates or throwables | Tags | [Melee, Plates and Throwables](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Melee,_Plates_and_Throwables.md) |
| Give a gun a new way to fire | Registering | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md) |
| Change hit chance, damage or AP, apply a state, or act at a certain moment | Registering | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md) |
| Add a site to the objective board | Registering | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md) |
| Make an enemy for your own site, or a new kind of attack | Registering | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md) |
| Let your own code decide how enemies fight each turn | Registering | [Let your code decide how enemies fight](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#let-your-code-decide-how-enemies-fight) |
| Add a companion, pet or machine, controlled by the player or acting by itself | Registering | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md) |
| Make your enemies and allies move limb by limb, and write motions of your own | Register | [Figures and Motions](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Figures_and_Motions.md) |
| Add a rat trait, inherited or grown from food | Registering | [Give rats new traits](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#give-rats-new-traits) |
| Give an item an upgrade tree, or add upgrades and parts to the turret | Registering | [Upgrade Trees and Turret Parts](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Upgrade_Trees_and_Turret_Parts.md) |
| Make hold-W explanations for your guns and buttons | Registering | [Ponder](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Ponder.md) |
| Keep some items when the player goes down, for example in a hidden pouch | Registering | [Keep items when the player goes down](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#keep-items-when-the-player-goes-down) |
| Read a gun's Night Run numbers, or find out whether the player is on a Night Run | Queries | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md) |
| Find out why a registration did nothing | | [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md) |
| Ask for something that is not here | | [Versions and Requests](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md) |

## Three ways to connect

You can combine all three.

**Do nothing**: The Long Night recognizes guns, ammo, melee weapons and armor plates made the vanilla way.

**Add a tag**: in the item's factory function, add a tag that starts with `nightrun.`. This line makes The Long Night treat the gun as a rifle:

```csharp
item.ModifyTag("nightrun.gun_class", t => t.Enable().SetString("rifle"));
```

Without The Long Night, tags do nothing and cause no errors.

**Register**: hand The Long Night a table from code. These lines raise the gun's Night Run damage to 1.5 times:

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
if (gun != null) gun("yourmod.rifle", new Row { { "source", "yourmod" }, { "damage_pct", 150 } });
```

`Row` is short for `Dictionary<string, object>`. Declare it at the top of the file: `using Row = System.Collections.Generic.Dictionary<string, object>;`. The whole guide uses it.

## How registering works

`ModHelper.Lookup` is part of the game. It gets a function that another mod has made public. Every registration takes the same three steps:

1. Get The Long Night's function with `Lookup`, for example `"register_gun"`.
2. Check for `null`. It is `null` when the player does not have The Long Night, or has an old version. Skip the rest in that case.
3. Hand it an ID and a table.

Register inside `ModHook.OnModItemDirectoryInit`. It is called once, the first time a store loads after the game starts. All mods are loaded by then, so load order does not matter. Loading a save later does not call it again, and registrations stay in effect until the game closes.

## Requirements

- **No reference to The Long Night's files**, and no permissions to declare for registering. Registering uses only types that come with .NET and the game.
- **Whether to list it as a prerequisite**: if your mod works without The Long Night, do not. If it only adds things to The Long Night, you may, and the mod menu will then tell players who do not have it.
- **Mod ID**: `source` in a registration must match the ID in `manifest.xml` exactly. The Long Night uses it to find your localization table and icons, and to remove your registrations when the player disables your mod.

## Sample mod

The public repository has a mod that builds as is: [sample_mod](https://github.com/Eric-szh/nightrun/tree/main/sample_mod). It registers a gun, a fire mode, a site, an enemy and an ally. The examples in this guide are in its `Examples` folder, and all of them compile.
