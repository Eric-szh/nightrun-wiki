# Figures and Motions

This page explains how to make your enemies, allies and station people move limb by limb, and how to write motions of your own. Interface version 16 and up. **Trial**: field and action names may still change; check the [version table](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Versions_and_Requests.md#interface-version) before publishing your mod.

What you do: draw your figure as four base pictures and register it once. To change how it walks, swings or falls, or to play a motion from a button, register motions too. If an enemy only needs its own picture and does not have to move, `picture` is enough, see [Enemies](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Enemies.md#pictures).

**What it looks like when done**: your zombie lifts its legs to walk, turns around, rocks when hit and falls to the floor when it dies, and The Long Night draws the weapon in its hand. It walks with the shamble you wrote. The hero's bar gets a "Wave" button, and pressing it makes the hero wave.

The code below is in the sample mod's [GuideFigure.cs](https://raw.githubusercontent.com/Eric-szh/nightrun/main/sample_mod/GuideFigure.cs). The four base pictures are `zombie_side.png`, `zombie_front_back.png`, `zombie_step_front.png` and `zombie_step_back.png` in `Textures/Items`.

## Step 1: draw four base pictures

| Field | Size | What to draw |
|---|---|---|
| `side` | 64×64 | Side view facing right, both arms straight out to the right, legs apart, empty hands |
| `front_back` | 128×64 | Front on the left half, back on the right half, arms straight out to both sides |
| `step_front` | 64×64 | Front view taking a step |
| `step_back` | 64×64 | Back view taking a step |

Put the pictures in your mod's `Textures/Items` and write them in code as "mod ID:picture name". Save them at original size or scaled up by a whole number (the height is a multiple of 64).

The Long Night cuts the pictures into pieces along cut lines and turns the pieces at the joints. These are the cut lines and joints of the built-in figure `nightrun:man`. Place your figure the same way, with head, body, arms and legs in the same spots, and you do not have to change any cuts.

![Cut lines and joints of nightrun:man](https://nightrun-wiki.pages.dev/en/Add-on_Guide/img/figure_cuts.png)

The head of the front view is cut from `step_front`, and legs and boots are cut from the two step pictures: `leg` is the leg, `bootg` the planted boot, `bootl` the lifted boot. Only one side is drawn and The Long Night flips it for the other. Whatever the hand holds in a step picture is not cut out.

## Step 2: register the figure

```csharp
static Row ZombieBody()
{
    return new Row
    {
        { "like", "nightrun:man" },                                 // cut lines, joints and motions follow the built-in man
        { "side", "yourmod:zombie_side" },                          // Textures/Items/zombie_side.png
        { "front_back", "yourmod:zombie_front_back" },              // twice as wide
        { "step_front", "yourmod:zombie_step_front" },              // one view each
        { "step_back", "yourmod:zombie_step_back" },                // one view each
        { "motions", new Row { { "walk_melee", "yourmod:lurch" } } },  // replaces the unarmed walk
    };
}
```

`like` names the registered figure to copy; every field you leave out follows it. The built-in ones are `nightrun:man`, `nightrun:rat` and `nightrun:dog`. Your figure's ID is "mod ID:name", here `yourmod:zombie`.

Then give it to an enemy by adding one field to the enemy's entry:

```csharp
{ "body", "yourmod:zombie" },         // an animated figure (interface 16); older versions draw the picture above
```

`register_ally` and `register_person` have `body` too, written the same way. With `body`, `picture` is not drawn and The Long Night draws the weapon in hand. Older versions of The Long Night do not know `body` and draw `picture`, so keep `picture`.

## Step 3: write your own walk

A motion is a list of key frames, 40 ms per frame, and the frames between are filled in evenly. A key frame is `[frame, pose]`, and only what the pose names moves. Coordinates are measured from the hips, x to the right, y down, one unit per pixel of the base picture.

```csharp
// a key frame: the frame number and the pose on it
static object[] Key(int frame, Row pose) { return new object[] { frame, pose }; }

// a foot or a hand: [x, y] or [x, y, third number]
static double[] P(params double[] v) { return v; }

static Row Lurch()
{
    return new Row
    {
        { "frames", 16 },                  // 40 ms per frame
        { "loop", true },                  // a walk repeats
        { "side", new[]
        {
            Key(0, new Row { { "lean", 4 }, { "head", P(1, 2) }, { "hand", P(14, 2) }, { "off", P(12, 4) }, { "feet", new Row { { "near", P(7, 0, 0) }, { "far", P(-6, 0, 0) } } } }),
            Key(8, new Row { { "lean", 6 }, { "head", P(2, 3) }, { "hand", P(14, 0) }, { "off", P(12, 2) }, { "feet", new Row { { "near", P(-4, 0, 0) }, { "far", P(4, -2, 10) } } } }),
            Key(15, new Row { { "lean", 4 }, { "head", P(1, 2) }, { "hand", P(14, 2) }, { "off", P(12, 4) }, { "feet", new Row { { "near", P(6, 0, 0) }, { "far", P(-5, 0, 0) } } } }),
        } },
        { "front", Shamble() },
        { "back", Shamble() },
    };
}

// front and back: a foot is [x, y, lifted]
static object[] Shamble()
{
    return new[]
    {
        Key(0, new Row { { "lean", -2 }, { "hand", P(-2, 6) }, { "off", P(2, 6) }, { "feet", new Row { { "left", P(-5, 0, 0) }, { "right", P(5, -2, 1) } } } }),
        Key(8, new Row { { "lean", 2 }, { "hand", P(-2, 7) }, { "off", P(2, 7) }, { "feet", new Row { { "left", P(-5, -2, 1) }, { "right", P(5, 0, 0) } } } }),
        Key(15, new Row { { "lean", -2 }, { "hand", P(-2, 6) }, { "off", P(2, 6) }, { "feet", new Row { { "left", P(-5, 0, 0) }, { "right", P(5, -2, 1) } } } }),
    };
}
```

`hand` is the hand holding the weapon and `off` the other one, both measured from the shoulder. The names under `feet` are the skeleton's limb names: `near` (the closer leg) and `far` in side view, `left` and `right` in front and back views.

## Step 4: make a motion and put it on a button

```csharp
static Row Wave()
{
    return new Row
    {
        { "frames", 30 },
        { "side", new[]
        {
            Key(0, new Row { { "hand", P(6, 8) }, { "off", P(3, 9) }, { "empty", true } }),   // nothing drawn in hand
            Key(6, new Row { { "hand", P(17, -6) } }),
            Key(12, new Row { { "hand", P(19, 2) } }),
            Key(18, new Row { { "hand", P(17, -6) } }),
            Key(24, new Row { { "hand", P(19, 2) } }),
            Key(29, new Row { { "hand", P(6, 8) } }),
        } },
        { "front", new[]
        {
            Key(0, new Row { { "hand", P(2, 10) }, { "off", P(-2, 10) }, { "empty", true } }),
            Key(6, new Row { { "hand", P(5, -11) } }),
            Key(12, new Row { { "hand", P(10, -8) } }),
            Key(18, new Row { { "hand", P(5, -11) } }),
            Key(24, new Row { { "hand", P(10, -8) } }),
            Key(29, new Row { { "hand", P(2, 10) } }),
        } },
    };
}
```

Register the button with `register_action` (see [Buttons](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Allies.md#buttons)) and play the motion from its function with `play` and `motion`:

```csharp
static Row WaveButton()
{
    return new Row
    {
        { "name", "yourmod:wave" },
        { "desc", "yourmod:wave_desc" },
        { "who", "hero" },
        { "ap", 0 },
    };
}

static void DoWave(Row ctx)
{
    // without by it is whoever pressed; "by" with an id makes someone else do it, enemies too
    ((Func<Row, Row>)ctx["play"])(new Row { { "motion", "yourmod:wave" } });
}
```

## Step 5: register and check

```csharp
public static void Register(Func<string, object> lookup)
{
    var body = lookup("register_body") as Action<string, string, Row>;
    var motion = lookup("register_motion") as Action<string, string, Row>;
    var action = lookup("register_action") as Action<string, string, Row, Action<Row>>;
    // The Long Night is missing, or its interface version is below 16
    if (body == null || motion == null || action == null) return;
    motion("yourmod", "lurch", Lurch());
    motion("yourmod", "wave", Wave());
    body("yourmod", "zombie", ZombieBody());
    action("yourmod", "wave", WaveButton(), DoWave);
}
```

`lookup` is `name => ModHelper.Lookup<Delegate>("nightrun", name)`; call these from `ModHook.OnModItemDirectoryInit`. Your localization table needs the button's `wave` and `wave_desc` keys.

Open a room with the zombie in it: it is drawn limb by limb and shambles when it moves, and the bar has "Wave". If nothing changed, see [When something is wrong](#when-something-is-wrong).

## Common tasks

### Replace the walk, the swing or the fall

`motions` in `register_body` maps a slot to a motion name; write only what you replace. Hit and fall motions are replaced the same way. Slots you leave out follow the `like` figure.

| Slot | Long gun | Handgun | Melee, unarmed |
|---|---|---|---|
| Standing | `idle_long` | `idle_hand` | `idle_melee` |
| Walking | `walk_long` | `walk_hand` | `walk_melee` |
| Attacking | `fire_auto` for automatic fire, `fire_heavy` for single shots | `fire_hand` | `swing` to slash, `stab` to thrust; misses are `swing_miss`, `stab_miss` |
| Reloading | `reload_long` | `reload_hand` | none |

`throw` (throwing), `search` (searching) and `hit` (being hit) are shared by all three. Falling is `fall`, plus `fall_blast` (killed by a blast), `fall_slash` (killed by a blade) and `fall_flip` (flipped over); the ones you leave out use `fall`.

A slot with nothing registered uses a close one: `fire_heavy` and `fire_hand` use `fire_auto`, `stab` uses `swing`, `swing_miss` uses `swing`, `reload_hand` uses `reload_long`, and standing and walking with guns use the melee ones.

Light attacks with short blades and bare hands have a shorter, faster set of their own: `swing_light`, `stab_light`, `swing_miss_light`, `stab_miss_light`, `hit_light` for being hit by a light attack, and `punch_light`, `punch_miss_light` when unarmed. A light slot only counts when written alongside its heavy one (the heavy slots for `punch_light` and `punch_miss_light` are `swing` and `swing_miss`, and for `hit_light` it is `hit`): replace `swing` without `swing_light` and light attacks play your `swing` too; replace neither and you get those of the `like` figure. If that figure registered a light slot itself and you replace only the heavy one, light attacks still play its light one.

The high-power shock uses `shock` (the attacker: jab, hold while the current runs, pull back; the current starts on frame 8) and `shocked` (the one being shocked). When not registered, `shock` falls back to `stab` and `shocked` to `hit`. A shock that misses plays `stab_miss`.

### Switch figures by what is in hand

`body` may be a function that returns the figure's name. The Long Night passes it `gun` (holds a gun), `weapon` (its kind) and `plate` (wears a plate), plus `who` and `hero` for allies. It is asked when the person is placed and when what is in hand or worn changes.

### Arm angles in a motion

Instead of hand positions, the weapon arm can use `arm`: `[upper arm, elbow bend, weapon past the forearm]`. The angles themselves are filled in evenly, which suits slashes and thrusts. With `arm` you cannot write `hand` or `wang`. A side-only motion with `arm` is turned into front and back views. A side-only motion without `arm` is drawn from the side whichever way the person faces.

### Add to the standing pose instead of replacing it

With `add` set to `true`, the numbers in the motion are added to the standing pose. The rocking when hit is written this way. A motion with `add` cannot be used as a standing pose.

## How it works

- The Long Night puts your figures, motions and skeletons together when the room changes, filling in whatever you left out from the `like` figure.
- Motions are for the screen only. They change no rules and cost no action points; the battle waits until the motion is done. `play` is shown to the player and skipped in previews.
- `by` may name an enemy, who has to have `body`.
- A motion belongs to a skeleton: one written for `nightrun:man` cannot play on a rat.
- If a picture is missing or a piece cuts to nothing, the figure is drawn like the `like` one; if that cannot be drawn either, the old single picture is used. The person never disappears.

## Reference: register_body

`register_body(mod ID, name, table)`. `body_fields` returns the fields below.

**Fields of a body**

| Field | What to write |
|---|---|
| `like` | (required) Which registered body to copy; every field left out follows it. The built-in ones are nightrun:man, nightrun:rat and nightrun:dog. Naming itself starts a new body that follows nobody, and then skeleton must be written too |
| `side` | Side view: 64x64, both arms straight out to the right, legs apart, empty hands; same format as picture in register_enemy; original size or scaled up 3 times |
| `front_back` | Front and back: 128x64, front on the left, back on the right, arms straight out; same format as picture in register_enemy; original size or scaled up 3 times |
| `step_front` | Front view taking a step: 64x64; same format as picture in register_enemy; original size or scaled up 3 times |
| `step_back` | Back view taking a step: 64x64; same format as picture in register_enemy; original size or scaled up 3 times |
| `kneel_front` | Legs kneeling, front view: 64x64, only below the hips is used, outlined in #292234 (that color is skipped). If left out, the copied body's in this body's colors; same format as picture in register_enemy; original size or scaled up 3 times |
| `kneel_back` | Legs kneeling, back view, as above; same format as picture in register_enemy; original size or scaled up 3 times |
| `shoulder` | Close-up of the upper body seen over the shoulder, 128x128, no arms, same key colors as the other pictures; not copied from like. The small back view is enlarged if left out |
| `shoulder_arms` | Arms for the close-up, three picture names: long gun, handgun, one in each hand; same size as shoulder |
| `parts` | How each piece is cut: a table each for side, front and back, piece name to src, poly, a, b, at, fill, dark, soft, mirror; only what differs. Piece names are in limbs and fixed of the skeleton |
| `bones` | Limb name to [upper length, lower length] |
| `colors` | Colors for gaps: sleeve, pants, shin, skin (hands), vest, as #RRGGBB; also writing skirt draws the lower part of a long coat. Taken from the pictures if left out |
| `scale` | Size in percent, 60 to 200 |
| `carry` | Something held while not hostile, a picture name; drawn at its own size and replaced by the weapon once hostile |
| `carry_grip` | The point [x, y] of the carry picture held in one hand; if left out it is held in both arms (set motions idle_long and walk_long to nightrun:carry_idle and nightrun:carry_walk) |
| `skeleton` | Which skeleton to use; follows like if left out |
| `motions` | Motions to replace, slot to motion name: idle_long, idle_hand, idle_melee, walk_long, walk_hand, walk_melee, fire_auto, fire_heavy, fire_hand, swing, stab, swing_miss, stab_miss, throw, search, hit, fall, fall_blast, fall_slash, fall_flip, reload_long, reload_hand, swing_light, stab_light, swing_miss_light, stab_miss_light, hit_light, punch_light, punch_miss_light, shock, shocked |

**One piece in `parts`**

| Field | What to write |
|---|---|
| `src` | Which picture to cut from: side, front_back, step_front, step_back, kneel_front, kneel_back |
| `poly` | Outline to cut along, points on the picture: [x, y, x, y...], at least three |
| `a` | Joint nearer the body, on the picture, [x, y]; the only one for a piece that is just stuck on |
| `b` | The other joint |
| `at` | Where a goes on the body, [x, y] from the hips; from the skeleton if left out |
| `fill` | Color added after cutting, a list of [x0, y0, x1, y1, color]; the lower right corner is excluded, color is #RRGGBB or a name from colors |
| `dark` | Keep dark lines inside the piece; removed by default |
| `soft` | Turn dark lines inside the piece into a darker shade of this color, a name from colors |
| `mirror` | Use it flipped around the middle of the picture, for legs drawn on one side only |

`parts` is split by facing: `{ "side", { piece name, {…} } }`, `front`, `back`. Write only the pieces you change; you may also add a swaying one.

## Reference: register_motion

`register_motion(mod ID, name, table)`. `motion_fields` returns the fields below.

**Fields of a motion**

| Field | What to write |
|---|---|
| `frames` | (required) How many frames, 40 ms each, 1 to 250 |
| `side` | (required) Key frames in side view: a list of [frame, pose]; see pose. |
| `front` | Key frames in front view. If left out, a side view with arm is turned; without arm the whole motion is played in side view |
| `back` | Key frames in back view, as above |
| `skeleton` | Which skeleton it is for; defaults to nightrun:man |
| `loop` | true: starts over at the end, as a walk does. How many cells one round covers depends on `frames` and the skeleton's `cell`: a person takes 0.13 seconds per cell, so a 16-frame round covers about 5 cells |
| `add` | true: numbers are added to the standing pose instead of replacing it |
| `flash` | Frames with a muzzle flash, a list of frame numbers |

**What goes in a pose**

| Field | What to write |
|---|---|
| `bob` | hips down |
| `lean` | upper body forward; sideways in front and back views |
| `head` | head offset [x, y] |
| `hand` | weapon hand from its shoulder [x, y]; front and back may add the elbow [x, y, elbow x, elbow y] |
| `off` | the other hand, like hand |
| `wang` | weapon angle, 0 forward, 90 down |
| `arm` | three angles of the weapon arm: [upper arm, elbow bend, weapon past the forearm]; replaces hand and wang |
| `out` | how far those three open outward, used when turned to front or back |
| `turn` | how much the upper arm and the weapon follow the aim angle; defaults to [1, 0] |
| `chest` | in front view, share of the held-across-the-chest pose, 0 to 1 |
| `kick` | recoil |
| `jerk` | muzzle climb in degrees, negative is up |
| `low` | gun lowered |
| `reach` | how far a pistol is held out in side view |
| `point` | front and back: how far a pistol is pointed at the target, 0 to 1 |
| `carry` | carried, not aimed: the muzzle angle in side view, 1 in front and back |
| `swing` | arm swing while walking, front and back |
| `coat` | swing of the loose piece in degrees |
| `rot` | whole body rotation around the feet, negative falls backward |
| `move` | whole body offset [x, y] |
| `drop` | where the dropped weapon lies [x, y, angle]; not drawn in hand then |
| `empty` | true: nothing in hand |
| `mag` | true: the other hand holds a magazine |
| `kneel` | true: kneeling legs in front and back views |
| `feet` | limb name to foot position [x, y, toe angle]; in front and back views [x, y, lifted] |
| `parts` | piece or limb name to [x, y, extra angle, swap] to move it alone; the last two are optional; limbs move at the root and do not turn; swap 1 uses the piece named by alt in the skeleton |

## Reference: register_skeleton

Anything other than two or four legs (insects, machines) needs a skeleton first, named in the `skeleton` field of `register_body`. `register_skeleton(mod ID, name, table)`; `skeleton_fields` returns the fields below. For four legs, check first whether `like` set to `nightrun:rat` or `nightrun:dog` is enough.

**Fields of a skeleton**

| Field | What to write |
|---|---|
| `limbs` | (required) Limbs: a table each for side, front and back, limb name to from (Where it grows from [x, y]), parts (Pieces for the two halves, the one nearer the body first; a single piece never bends), bones (Length of the two halves; required with two pieces), joints (Radius of the discs at the root and the joint), colors (Colors of the joints and middle discs, names from colors; required with them), rest (Point the foot position is measured from [x, y]; leave out for hands, which use the shoulder), rest_up (The same for a lifted foot), end (Piece at the end; two are planted and lifted), pad (Piece over the joint), bend (Which way the joint bends: 1 or -1), upper (true: moves with the upper body; all arms do), root_on_top (true: the half nearer the body is drawn over the other), middle (Radius of the disc between the legs), like (Front and back: which side-view limb this is, used when a side motion is turned). With side only, side view is drawn whichever way it faces |
| `fixed` | Pieces stuck on the body, again three tables, name to at (Where it goes [x, y]), part (Which piece; the one with the same name if left out), alt (Piece used when parts in the pose asks to swap, such as an open mouth), upper (false: does not lean with the upper body), head (true: this is the head and follows head in the pose), swing (Share of coat in the pose it swings by) |
| `order` | (required) What each view draws, back to front: limb or piece names; several separated by spaces share one outline; several joined with a vertical bar are drawn farthest first; [name, percent] darkens. hands is both hands with the weapon, hands_behind the part hidden by the body, skirt the lower part of a coat |
| `hold` | Which hands hold the weapon, again three tables: main (Limb that holds the weapon), off (The other hand), butt (Where the butt of a long gun rests [x, y]: from the shoulder in side view, from the hips otherwise), shift (Front and back: how far the butt moves per aim step); no weapon is drawn if left out |
| `colors` | Which piece each gap color is taken from, again three tables: name to piece, or [piece, outline] |
| `skirt` | Lower part of a coat, again three tables: [waist left, waist right, waist y, hem left, hem right, hem y, gap] |
| `cell` | Seconds to walk one cell, 0.05 to 2; defaults to 0.13 |
| `motions` | (required) Which motion each slot uses, idle_melee at least: idle_long, idle_hand, idle_melee, walk_long, walk_hand, walk_melee, fire_auto, fire_heavy, fire_hand, swing, stab, swing_miss, stab_miss, throw, search, hit, fall, fall_blast, fall_slash, fall_flip, reload_long, reload_hand, swing_light, stab_light, swing_miss_light, stab_miss_light, hit_light, punch_light, punch_miss_light, shock, shocked |

**One limb in `limbs`**

| Field | What to write |
|---|---|
| `from` | (required) Where it grows from [x, y] |
| `parts` | (required) Pieces for the two halves, the one nearer the body first; a single piece never bends |
| `bones` | Length of the two halves; required with two pieces |
| `joints` | Radius of the discs at the root and the joint |
| `colors` | Colors of the joints and middle discs, names from colors; required with them |
| `rest` | Point the foot position is measured from [x, y]; leave out for hands, which use the shoulder |
| `rest_up` | The same for a lifted foot |
| `end` | Piece at the end; two are planted and lifted |
| `pad` | Piece over the joint |
| `bend` | Which way the joint bends: 1 or -1 |
| `upper` | true: moves with the upper body; all arms do |
| `root_on_top` | true: the half nearer the body is drawn over the other |
| `middle` | Radius of the disc between the legs |
| `like` | Front and back: which side-view limb this is, used when a side motion is turned |

**One piece in `fixed`**

| Field | What to write |
|---|---|
| `at` | Where it goes [x, y] |
| `part` | Which piece; the one with the same name if left out |
| `alt` | Piece used when parts in the pose asks to swap, such as an open mouth |
| `upper` | false: does not lean with the upper body |
| `head` | true: this is the head and follows head in the pose |
| `swing` | Share of coat in the pose it swings by |

**What goes in `hold`**

| Field | What to write |
|---|---|
| `main` | (required) Limb that holds the weapon |
| `off` | (required) The other hand |
| `butt` | Where the butt of a long gun rests [x, y]: from the shoulder in side view, from the hips otherwise |
| `shift` | Front and back: how far the butt moves per aim step |

## When something is wrong

Mistakes are in the log; search for `[登记]`, see [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md). The log is in Chinese.

| Log line | Why | Fix |
|---|---|---|
| `yourmod 的人 zombie：没有 sied 这一栏，不看它` (no such field, ignored) | A field name is misspelled | Use the names in the tables above |
| `yourmod 的动作 wave：没有 side[1].hnad 这一项，不看它` (no item side[1].hnad, ignored) | A name inside a key frame is misspelled | Fix it as in the motion table below |
| `yourmod:zombie：没有 yourmod:zombie_side 这张图，照 nightrun:man 画` (no such picture, drawn like nightrun:man) | The picture name does not match a file, or the file is not in `Textures/Items` | Fix the name or add the file |
| `yourmod:zombi：没有登记过这个人` (this figure was never registered) | The name in `body` differs from the one in `register_body` | Make them the same |
| `yourmod:wav：没有登记过这个动作` (this motion was never registered) | The name in `motion` or `motions` differs from the one in `register_motion` | Make them the same |
| `yourmod:wave：是给骨架 nightrun:man 的，nightrun:rat 用的是 nightrun:rat，不放` (made for another skeleton, not played) | The motion and the figure use different skeletons | Write a separate motion with that skeleton in `skeleton` |
