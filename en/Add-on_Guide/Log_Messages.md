# Log Messages

When a registration has no effect, or something is wrong during a Night Run, The Long Night writes the reason to its log. This page shows how to find the line and which page explains the fix.

## Open the log

The Long Night's log is here. Open it in Notepad:

```text
%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt
```

- It is rewritten every time the game starts and only covers the latest session.
- To read it while the game is running, switch away from the game window first. The newest lines are written at that moment.
- The log is in Chinese, even when the game is in English. The tables in this guide give the English meaning of each line.
- `Player.log`, two folders up, is the game's own log. Look there if your mod did not load or an item failed to create.

## What to search for

Search for your mod ID first, for example `yourmod`. Then look at the word in square brackets:

| In brackets | What it is about | Page |
|---|---|---|
| `[登记枪]` | Registering a gun | [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md#troubleshooting) |
| `[登记模式]` | Fire modes | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md#troubleshooting) |
| `[登记]` | Modifiers, states and moments, and functions that failed while running, commanders included | [Modifiers, States and Moments](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#troubleshooting) |
| `[登记]` with `倒下不丢的函数` | A `register_keepsake` function threw an exception | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |
| `[登记]` with `交格子的函数` | A `register_carried_grid` function threw an exception | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |
| `[登记] 射击模式` | A fire function threw an exception | [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md#troubleshooting) |
| `[地点登记]` | Registering a site | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[敌人登记]`, `[意图卡登记]` | Registering enemies and intent cards | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#how-to-register-an-enemy) |
| `[指挥]` | An order to an enemy was not followed | [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#when-a-commander-goes-wrong) |
| `[友方]`, `[友方登记]` | A step an ally wanted to take was not done, or a picture is missing | [Allies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#troubleshooting) |
| `[登记]` and your site ID | A site function threw an exception | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[环境音]` | A site's background sound has a wrong name or a missing file | [Sites](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Sites.md#troubleshooting) |
| `[投掷物]` | Throwable tags | [Melee, Plates and Throwables](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Melee,_Plates_and_Throwables.md#troubleshooting) |
| `[接口]` | A query failed | [Queries and Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Queries_and_Messages.md#troubleshooting) |

Mistakes in tags on melee weapons, armor plates, and most guns and ammo are not logged. Use the Troubleshooting section of each page.

## How to read a line

```text
[登记模式] yourmod.two_shots：没有 fixed_shot 这一栏，不收
```

From left to right: the kind of registration, the ID, what is wrong, and what The Long Night did about it. This one says "no field named fixed_shot, refused". The correct name is `fixed_shots`.

The end of the line tells you what happened:

| End of the line | Meaning |
|---|---|
| `不收` (refused) | The thing named before it was not registered. If that is a field, the other fields still count; if it is the whole entry, none of it does |
| `丢掉`, `不看它`, `不管它` (dropped, ignored) | Only this item is missing. The rest still counts |
| `按 8 算`, `照 100 算` (treated as 8, as 100) | The number was out of range and was replaced with the nearest limit |
| `这间房剩下的不叫它` (not called again in this room) | The function threw an exception. It is off in this room and back in the next |

## The log says nothing

Then your registration code did not run, or it did not get The Long Night's function. Check from top to bottom:

1. Does the log have `[接口] 给别的 mod 的公开接口已挂上（版本 6）` (public interface ready, version 6)? If not, The Long Night is not activated. If the version is below 3, it is too old. Registering enemies and intent cards needs 4; commanders, allies and buttons need 6.
2. Is your mod activated under "Mods" in the main menu? The game has to be restarted after activating it.
3. Is the `.dll` in the `Mods` folder the one you just built?
4. Is the registration inside `ModHook.OnModItemDirectoryInit`? In `Init`, The Long Night may not be loaded yet.
5. Is the type in the angle brackets of `Lookup` exactly the one in this guide? If anything differs you get `null`, with no error.

For 4 and 5, one line of logging tells you which it is:

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
Debug.Log("[yourmod] register_gun: " + (gun != null));    // goes to Player.log
```

`True` means you have the function, `False` means you do not, and no line at all means the code did not run.

## Still stuck

Ask in the [guide thread](https://steamcommunity.com/workshop/filedetails/discussion/3844631228/574934781721234290/) or on [Discord](https://discord.gg/9dgCnWkU8Y). Attach `probe_latest.txt` and the code of your registration.
