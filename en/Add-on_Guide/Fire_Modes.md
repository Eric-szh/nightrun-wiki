# Fire Modes

Give a gun a way of firing that you write yourself. Available from The Long Night 0.3.7 (interface version 3).

**When to use it**: The Long Night comes with Single, Burst, Sweep, 3-Round Burst and Suppression. Write your own mode when none of them does what you want, for example "fire once, then again if the target is still up" or "stun whoever gets hit".

**When not to**: to change only the number of shots, the AP cost or the damage, set a few numbers with `register_gun` instead. See [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md).

**What you get**: the player takes your gun on a Night Run and clicks the mode button on the right until your mode comes up. When they point at an enemy, The Long Night works out hit chance, damage and shots from the function you wrote. This guide calls that table the hit preview.

| Mode button (the icon with two bullets) | Hit preview |
|---|---|
| ![Mode button](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/mode_button.png) | ![Hit preview](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/hit_preview.png) |

## The two parts of a fire mode

| Part | What it holds | Example |
|---|---|---|
| Definition | A table: its name, its AP cost, how many shots | Named "Double tap", 2 AP, 2 shots |
| Fire function | A C# function: who each shot goes to and when to stop | Both shots at the person the player picked |

The Long Night handles the rest: jams, hits, crits, armor, damage, recoil, gunshot noise, animation and how enemies react.

## Your first mode: Double tap

You need a gun that is already registered. See [Your First Gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Your_First_Gun.md).

**Step 1**: copy the helper file [FireContext.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/FireContext.cs) into your project as it is. It wraps the data The Long Night gives you in a few easy functions. Every example on this page uses it.

**Step 2**: write the fire function.

```csharp
using NightRunBuiltIn;
using Row = System.Collections.Generic.Dictionary<string, object>;

private static void TwoShots(Row raw)
{
    var x = new FireContext(raw);
    int can = x.Pull(x.Shots);                       // Pull the trigger; returns how many you may fire
    for (int i = 0; i < can; i++) x.Shoot(x.Aim);    // All at the person the player picked
}
```

`x.Shots` is how many shots this action should fire. It comes from `fixed_shots` in the definition in step 3. `Pull` returns a smaller number when the magazine runs short or the gun jams partway, so always fire the number it returns.

**Step 3**: register the mode, then list it in the gun's `modes`. Both go in `ModHook.OnModItemDirectoryInit`, next to where you register the gun.

```csharp
var mode = ModHelper.Lookup<Action<string, string, Row, Action<Row>>>("nightrun", "register_fire_mode");
if (mode == null) return;                            // The Long Night is missing or older than 0.3.7
mode("yourmod", "yourmod.two_shots", new Row
{
    { "name_key", "yourmod.two_shots" },             // Name: a localization key
    { "tip_key", "yourmod.two_shots_tip" },          // Button tooltip: a localization key
    { "icon", "tap" },                               // Button icon: Textures/Items/tap.png
    { "ap", 2 },                                     // Costs 2 AP
    { "fixed_shots", 2 },                            // Fires 2 shots
}, TwoShots);
```

```csharp
var gun = ModHelper.Lookup<Action<string, Row>>("nightrun", "register_gun");
gun("yourmod.rifle", new Row
{
    { "source", "yourmod" },
    { "modes", new[] { "Single", "yourmod.two_shots" } },    // Single and your mode; Burst is always there
});
```

Use a square image for the icon. The sample mod has `tap.png` ready.

**Step 4**: add two lines to the localization table `Localization/en.csv`, and to `zh.csv` as well.

```text
yourmod.two_shots,"Double tap"
yourmod.two_shots_tip,"Spend 2 AP to fire 2 shots."
```

**Step 5**: build, restart the game, take the gun on a Night Run and click the mode button on the right.

- If the button changes to your icon and the hit preview shows two shots when you point at an enemy, it works.
- If your icon never comes up, or the tooltip shows a key such as `yourmod.two_shots_tip`, see [Troubleshooting](#troubleshooting).

## Common recipes

Each block is a complete fire function. Swap it in for the one in step 2. The full source is in [FireModeExamples.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/Examples/FireModeExamples.cs) in the sample mod.

### Stop once the target is down, and save ammo

```csharp
private static void StopWhenDown(Row raw)
{
    var x = new FireContext(raw);
    int can = x.Pull(x.Shots);
    for (int i = 0; i < can; i++)
        if (x.Read(x.Shoot(x.Aim)).Down) return;     // Stop when down; unfired rounds go back to the magazine
}
```

With `fixed_shots` set to 3, if the first shot downs the enemy, the magazine loses only 1 round.

### One shot that is more accurate and hits harder

```csharp
private static void CarefulShot(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) > 0) x.Shoot(x.Aim, 15, 150);      // +15 points to hit, 150% damage
}
```

If the hit preview normally shows a total hit chance of 60% and 38 damage, this mode shows 75% and 57. The hit section gains a row with the name of the mode and +15.

### Stun on a hit

```csharp
private static void StunShot(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) == 0) return;
    x.Shoot(x.Aim);
    x.Status(x.Aim, "stun", 1);                      // Does nothing on a miss, so no check is needed
}
```

The hit preview gains an "On hit" row that says how many turns the stun lasts.

### A 30% chance of one more shot

```csharp
private static void MaybeMore(Row raw)
{
    var x = new FireContext(raw);
    if (x.Pull(1) == 0) return;
    x.Shoot(x.Aim);
    if (x.Roll(300) && x.Pull(1) > 0) x.Shoot(x.Aim);   // 300 in a thousand, which is 30%
}
```

When the chance is 50% or less, the hit preview shows only the first shot and does not mention that another may follow. [The Long Night runs your function first](#the-long-night-runs-your-function-first) explains why. Put the chance in the `tip_key` text so that players know about it.

### Split shots between the target and people next to them

```csharp
private static void TwoPeople(Row raw)
{
    var x = new FireContext(raw);
    int[] who = x.SweepTargets(x.Aim, x.Shots);      // Who each shot goes to, spread the way Sweep does it
    int can = x.Pull(x.Shots, plan: who);
    for (int i = 0; i < can; i++) x.Shoot(who[i]);
}
```

With another enemy on the tile next to the target and 6 shots, each of them gets 3. Shots are split between 3 people at most. Add `{ "lists_targets", true }` to the definition and the hit preview lists who each shot goes to.

### Suppress a line on the ground

```csharp
private static void GroundLine(Row raw)
{
    var x = new FireContext(raw);
    if (x.Line != null) x.FireLine(x.Line["from"], x.Line["to"]);
}
```

The definition needs `{ "ground", true }`. The player then picks two ends on the ground. The gun fires twice its usual number of shots, spread evenly along the line. The line must cover at least 2 tiles, and the mode cannot be used in a turn when the player has moved.

### Support shotguns

```csharp
private static void AnyGun(Row raw)
{
    var x = new FireContext(raw);
    if (x.Shape != "bullets") { x.FireWhole(x.Aim); return; }    // Shotguns fire as a whole
    int can = x.Pull(x.Shots);
    for (int i = 0; i < can; i++) x.Shoot(x.Aim);
}
```

A shotgun fires a spread of pellets that cannot be split into single shots, so `Pull` returns 0 for it. These guns can only fire the way they normally do, with `FireWhole`.

40mm grenade launchers only have `Burst`. Listing your mode in their `modes` does nothing, and the log says so.

## The Long Night runs your function first

The hit preview has to show the number of shots and their targets before anything is fired. To do that, The Long Night runs your function once and only notes what it wants to do. This guide calls that a trial run. There is one more trial run right before the real shot, as a check.

Trial runs and real shots use the same function, but it gets different answers:

| You call | In a real shot | In a trial run |
|---|---|---|
| `Pull` | Spends rounds and may jam | Spends nothing, never jams |
| `Read` | What the shot really did | Always a miss |
| `Roll(300)` | True 30% of the time | True only when the chance is above 50%, so false here |
| `Status` | Applies the state to whoever was hit | Adds it to the hit preview, returns false |

So the hit preview cannot always show everything. In that case it adds a line:

| Your function | Line in the hit preview |
|---|---|
| Fires again after calling `Read` | Later shots depend on earlier results |
| Fires again after a `Roll` with a chance above 50% | Later shots depend on chance |
| Fires, or applies a state, only after a `Roll` with a chance of 50% or less | None, and no "On hit" row either. Put it in the tooltip |

Follow three rules in the function:

1. **Do the same thing in the same situation.** Do not use `Random`, and do not decide by numbers you kept from last time. Use `Roll` for chance.
2. **Do nothing outside the function.** A trial run can happen every time the player moves the mouse, so handing out items, writing saves or counting here would happen many times. If you must keep a count, check `x.Preview` first and skip it when true.
3. **Do not change health, positions or items directly, and do not register anything here.** The 11 functions in the reference below are the only way to affect the game.

## Reference: register_fire_mode

Registers a fire mode.

```csharp
register_fire_mode(string source, string id, Dictionary<string, object> def, Action<Dictionary<string, object>> fire)
```

| Parameter | What to write |
|---|---|
| `source` | Your mod ID, the same as in `manifest.xml`. Names and icons are looked up in this mod |
| `id` | The ID of the mode, starting with your mod ID, for example `"yourmod.two_shots"` |
| `def` | The definition. See the next section for its fields |
| `fire` | The fire function |

- **Where to call it**: `ModHook.OnModItemDirectoryInit`. Registrations are refused while the player is in a room.
- **Registering twice**: the last one with the same `id` counts.
- **Replacing a built-in mode**: use The Long Night's own name as the `id`. With `"Triple"`, the 3-Round Burst of every gun becomes yours. The names are `Burst`, `Single`, `Sweep`, `Triple` (3-Round Burst), `Band` (Suppression), `Grenade` (underbarrel grenade), `OneBarrel`, `AllBarrels` and `Pour`.
- **Who uses it**: only the player. Enemies carrying your gun fire in their own way.
- **When the player disables your mod**: guns set to this mode go back to Single, or to Burst if they have no Single.

## Reference: definition fields

Only `name_key` is required. A field with a bad value is dropped and the rest still count; the reason goes to the log. All numbers are integers.

### Name and button

"Key" means a key in your own localization table.

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `name_key` | key | Required | Name of the mode |
| `label_key` | key | Uses `name_key` | Text on the button when there is no icon. The button is narrow, so keep it to one short word |
| `icon` | string | The button shows text | Button icon: the name of an image in your mod's `Textures/Items/`, without `.png` |
| `tip_key` | key | Uses `name_key` | Tooltip of the button |
| `tip_args` | string array | None | What `{0}`, `{1}` and so on stand for in the tooltip, see the next table |
| `one_name_key` | key | Uses `name_key` | Name on guns that fire only 1 shot per action |
| `shell_name_key` | key | Uses `name_key` | Name on shotguns. When you replace `Burst`, grenade launchers use it too |
| `class_note_key` | key | None | One more sentence in the gun's class description |
| `panel_note_key` | key | None | One more sentence on the firepower row of the gun stats panel |

Words you can use in `tip_args`. For a tooltip that reads "Costs {0} AP. Click for {1}.", write `new[] { "ap", "next" }`:

| Word | Replaced with |
|---|---|
| `next` | The mode you get with one more click |
| `ap` | The AP cost of this mode |
| `ap_now` | The AP cost if you fired right now |
| `min_spread` | This mode's `min_spread` |
| `burst_recoil_pct` | Recoil of this gun class in a burst, in percent: 50 for rifles, 100 for the rest |
| `band_shots` | How many times the usual shots Suppression fires |
| `barrel_follow_ap` | For multi-barrel guns, the AP cost of another barrel in the same turn |
| `all_barrels_stamina` | For multi-barrel guns, the stamina cost of all barrels |

### Cost and shots

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `ap` | integer 1 to 99, or the name of a Long Night setting | Same as the gun's Burst | AP cost. A setting name such as `"CostAttack"` follows The Long Night's balance |
| `costs_as_single` | true or false | false | When `ap` is not set, costs the same as the gun's Single |
| `fixed_shots` | integer 1 to 999 | The gun's shots per action | The value of `x.Shots`. Modifiers from other mods that add shots are included in `x.Shots` too |
| `rounds` | integer 1 to 999 | 1 | Rounds spent per shot. If it is larger than the magazine, the gun does not have this mode |
| `min_shots` | integer 0 to 999 | 0 | The gun must fire at least this many shots per action to have the mode. 3-Round Burst uses 3 |
| `button_from` | integer 0 to 999 | 1 | The gun must fire at least this many shots per action for this mode to bring up the mode button. 0 means it never does |

### Limits and aiming

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `once_per_round` | true or false | false | Usable once per turn. All modes with this field share that one use, even across guns |
| `needs_walk` | true or false | false | Usable only after moving this turn |
| `ground` | true or false | false | The player picks a line on the ground, not a person. Cannot be combined with the two fields above |
| `min_spread` | integer 0 to 90, or a setting name | No minimum | Shots scatter at least this many degrees to each side |
| `lists_targets` | true or false | false | The hit preview lists who each shot goes to |
| `camera` | `"shoulder"`, `"high"`, `"side"` or `"none"` | `"shoulder"` | The view after the first click on an enemy: over the hero's shoulder with the aiming circle; a higher view with you and everyone aimed at in frame; the two of you from the side; no change. Modes with `ground`, shotguns and grenades never change the view. Interface version 17 |

### Working with The Long Night's rules

| Field | Type | If omitted | What it does |
|---|---|---|---|
| `suppresses` | true or false | true | Enemies hit or grazed are suppressed and move fewer tiles next turn. Pistols, and guns without Single, never suppress |
| `class_recoil` | true or false | false | Applies the burst recoil discount of the gun class: half for rifles, no change for the rest. No discount when firing only 1 shot |
| `one_pull` | true or false | false | Counts as a single shot, so Calibrated applies. Calibrated is a gun effect: after a single shot hits someone, further single shots at them ignore box cover |
| `one_pull_if_one` | true or false | false | Counts as a single shot only on guns that fire 1 shot per action |
| `part_calibrates` | true or false | false | Calibrated also applies with the Tailwind part installed |
| `auto_mode` | mode ID | This mode | The mode used when a skill such as Overwatch fires for the player. For example `"Burst"` |

You can look these fields up in code with `fire_mode_fields`, which returns field names with a description.

## Reference: FireContext

The fire function receives a dictionary. Wrap it with `new FireContext(raw)`. It is valid only for this one action. If you keep it and use it later, nothing happens.

### Values you can read

| Name | Type | What it is |
|---|---|---|
| `Shots` | `int` | How many shots this action should fire |
| `Aim` | dictionary | What the player picked: `id` is the number of the person, `x` and `y` the tile. You can pass it to `Shoot` as it is |
| `Line` | dictionary | Only in `ground` modes: the two ends of the line, `from` and `to`. `null` in other modes |
| `Shooter` | dictionary | Who is firing: `id`, `ours` (on the player's side or not), `x`, `y` |
| `Gun` | dictionary | The gun: `id` item ID, `hand` which hand, `mode` which mode, `loaded` rounds in the magazine, `rounds` rounds per shot, `shape` same as `Shape`. From interface version 9 also `no`, the number of this very gun, and `states`, your states on it, see [dictionary of a gun](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Modifiers,_States_and_Moments.md#dictionary-of-a-gun); enemy guns have neither |
| `Shape` | `string` | How the gun fires: `bullets` single bullets, `pellets` pellets, `barrels` a multi-barrel shotgun, `shell` a grenade, `under` an underbarrel grenade |
| `Preview` | `bool` | Whether this is a trial run |

### Pull

Pulls the trigger once and returns how many shots you may fire. Call it before `Shoot`.

```csharp
int Pull(int n, int rounds = 0, bool jam = true, int[] plan = null)
```

| Parameter | What to write |
|---|---|
| `n` | How many shots you want to fire. Reduced automatically when the magazine runs short |
| `rounds` | Rounds spent per shot. 0 uses `rounds` from the definition |
| `jam` | Whether this pull can jam. `false` means it cannot |
| `plan` | Who each shot is meant for, as numbers of people. Use it when you fire at several people; leave it out for one |

- **Returns 0** when there is no ammo, the gun is jammed, the bolt has to be worked first, or `Shape` is not `bullets`.
- **Shots you do not fire**: their rounds go back in the magazine when the function ends or you pull again.
- **Firing nothing at all**: every round goes back and there is no gunshot, but the AP is still spent.
- **Example**: fire 1 shot, then a heavy one that spends 2 rounds: `x.Pull(1)`, `x.Shoot(x.Aim)`, then `x.Pull(1, rounds: 2)`, `x.Shoot(x.Aim, 0, 200)`.

### Shoot

Fires one shot at someone and returns the number of that shot. Pass it to `Read` to see the result.

```csharp
int Shoot(object target, int hitAdd = 0, int dmgPct = 100)
```

| Parameter | What to write |
|---|---|
| `target` | Who to shoot: `x.Aim`, or the number of a person |
| `hitAdd` | Percentage points added to hit chance. Negative numbers lower it |
| `dmgPct` | Damage in percent: 100 is unchanged, 150 is 1.5 times |

- **When it does not fire**: the shots from `Pull` are used up, the target is on the player's side, or the shooter cannot see them. No shot is used up and no round is spent.
- **Shooting someone who is already down**: the bullet still flies and counts as a shot.

### Read

Tells you what a shot did.

```csharp
Result Read(int shot)
```

| Field of the result | Type | What it is |
|---|---|---|
| `Hit` | `bool` | Whether it hit |
| `Down` | `bool` | Whether the target is down |
| `Damage` | `int` | Health the target lost |
| `At` | `int` | Who it was really fired at, or -1 for nobody. Some attachments switch to another target when the first goes down |
| `Fired` | `string` | Whether the shot left the gun, see the next table |

| `Fired` | Meaning |
|---|---|
| `fired` | It was fired |
| `held` | The target was already down and an attachment held the shot back. The round is returned |
| `dud` | Misfire |
| `jammed` | The gun jammed |
| `empty` | No ammo |
| `unreachable` | This person cannot be hit |
| `done` | The shots from `Pull` are used up |

### FireWhole

Fires the gun once the way it normally does and returns the number of the shot. It is the only choice for shotguns, grenade launchers, underbarrel grenades and multi-barrel guns.

```csharp
int FireWhole(object target)
```

No `Pull` is needed. Besides a person, `target` can be a tile (a dictionary with `x` and `y`). Guns that fire single bullets accept only a person.

### FireLine

Fires along a line on the ground and returns the number of the shot. Only modes with `ground` in the definition can use it.

```csharp
int FireLine(object from, object to)
```

The two ends are usually `x.Line["from"]` and `x.Line["to"]`. No `Pull` is needed.

### Roll

Rolls a chance and returns true or false.

```csharp
bool Roll(int chance)
```

`chance` is out of a thousand: 300 is 30%, 1000 always succeeds.

### Status

Applies a state to an enemy you just hit and returns whether it took.

```csharp
bool Status(object target, string what, int turns = 1, Dictionary<string, object> vars = null)
```

| Parameter | What to write |
|---|---|
| `target` | Who gets it |
| `what` | `"stun"`, `"bleed"`, or a state you registered with `register_state` |
| `turns` | How many turns a stun lasts, 1 to 99. Other states ignore it |
| `vars` | Variables to change in your own state. Leave it out if there are none |

It works only on enemies who were hit by this action and are still up. Put it right after `Shoot` so that the hit preview can list it under "On hit".

### SweepTargets

Works out who `n` shots go to, spread the way Sweep does it, and returns the numbers of the people. It only plans and does not fire.

```csharp
int[] SweepTargets(object target, int n)
```

Besides the target, it counts only enemies on the eight tiles around them who are visible and not completely hidden by a crate or wall, 3 people at most in total.

### CanFireOnce

Whether the gun can fire another shot now: not jammed, no bolt to work, enough rounds.

```csharp
bool CanFireOnce(int rounds = 0)
```

### Look

Lists everyone in the room.

```csharp
Dictionary<string, object>[] Look()
```

One dictionary per person:

| Key | Type | What it is |
|---|---|---|
| `id` | `int` | Number of the person |
| `ours` | `bool` | Whether they are on the player's side |
| `x`, `y` | `int` | The tile they are on |
| `down` | `bool` | Whether they are down |
| `hp` | `int` | Health |
| `armor` | `int` | Durability left on their armor, all pieces added up |
| `aiming` | `int` | Number of the person they are aiming at, or 0 for nobody |

**Example**: to find the nearest hostile enemy who is still up, see the `Nearest` function in the sample mod's `SampleGun.cs`.

### Sound

Makes a sound on a tile. The Long Night plays the gunshot itself, so you do not need this for it.

```csharp
void Sound(int x, int y, int noise)
```

`noise` is how loud it is: 0 is silent, 1 carries 3 tiles, 2 and 3 carry 6 tiles, and 4 or more is heard in the whole room. Walls halve the distance.

## Troubleshooting

The Long Night writes the reason to `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\ModData\nightrun\probe_latest.txt`. Open it in Notepad and search for `登记`. The log is in Chinese. In this table `模式` stands for your mode ID and `枪` for the item ID.

| Log line | Why | What to do |
|---|---|---|
| `[登记模式] 模式：没有 name_key，不收` (no name_key, refused) | The mode has no name, so it was not registered | Add `name_key` to the definition |
| `[登记模式] 模式：没有 XX 这一栏，不收` (no such field, refused) | A field name is misspelled | Compare it with the tables above. The other fields still count |
| `[登记模式] 模式：ap：要整数` (needs an integer) | You wrote a decimal or text | Write an integer. Other fields give the same line |
| `[登记枪] 模式：打着仗不能登记，不收` (cannot register during a run) | You registered too late, while the player was in a room | Move it to `ModHook.OnModItemDirectoryInit` |
| `[登记枪] 枪 的 modes：没有登过射击模式 模式，这把枪上没有这一档` (mode not registered, the gun does not have it) | `modes` on the gun does not match the `id` you registered, or registering failed | Make both the same; fix the errors of the mode itself first |
| `[登记枪] 枪 的 modes：模式 每发扣 3 颗，弹匣只有 2，这把枪上没有这一档` (spends 3 rounds per shot, the magazine holds 2) | `rounds` is larger than the magazine | Lower `rounds` or use a larger magazine |
| `[登记] 射击模式 模式：出错，这间房剩下的不叫它：…` (error, not called again in this room) | Your function threw an exception; its name follows | Fix the function. In this room the mode is off and the gun uses Burst. It is back in the next room |
| `[登记模式] 模式：动作调得太多，停火` (too many actions, cease fire) | A loop in your function never ends | Loop over the number `Pull` returned. One action may call at most 100 plus 8 times the magazine size |
| `[登记模式] 模式：真打调的动作和预告时不一样…` (the real shot differs from the trial run) | The same situation led to different actions | Do not use `Random` or decide by numbers you kept |
| `[登记模式] 模式：status 不认识 XX…` (unknown state) | The state name is misspelled or not registered | Use only `stun`, `bleed` and states you registered |
| `[登记模式] 模式：函数返回以后又用它的 ctx，不做` (ctx used after the function returned) | You kept `x` and used it after the action | Use it only inside the fire function |
| `[登记模式] 模式：在只管答话的函数里用外面的 ctx 改局面，不做` (outer ctx used inside an answer-only function) | While firing, you called an action on `x` inside `when`, a modifier or another function that only returns an answer | Move the action back into the fire function |

Nothing in the log, but something is off:

| What you see | Why |
|---|---|
| The name or tooltip is a key such as `yourmod.two_shots` | The key is not in your localization table, or `source` does not match your mod ID |
| The button never reaches this mode | The gun fires fewer shots per action than `min_shots`, or `modes` on the gun does not list it |
| The button shows text, not the icon | The image name in `icon` is wrong, or the image is not in `Textures/Items/` |
| The game freezes | The function has an endless loop that never calls `x`, such as `while (true) { }`. The Long Night cannot stop that one |
