# Your First Gun

By the end of this page you will have a rifle of your own in your store, fire it on a Night Run, and raise its damage. It takes about ten minutes.

You start from the sample mod, not from an empty project.

## Before you start

- The game, with The Long Night 0.3.7 or later.
- The [.NET SDK](https://dotnet.microsoft.com/download) 8.0 or later.
- A save you use for testing.

## Step 1: Download the sample and build it

1. Open the [public repository](https://github.com/Eric-szh/nightrun), click Code, then Download ZIP, and extract it.
2. Open a command line in the `sample_mod` folder and run:

```text
dotnet build -c Release
```

If the game is not in the default install folder, add its location:

```text
dotnet build -c Release -p:Game="D:\SteamLibrary\steamapps\common\Probably Stolen"
```

If it ends with "0 Error(s)" and `sample_mod` now has a `build` folder, this step worked.

## Step 2: Install it

1. In the game folder, under `Mods`, create a folder named `YourMod`.
2. Copy everything from `build` into it. `YourMod` should now look like this:

```text
Mods\YourMod\
    YourMod.dll
    manifest.xml
    Localization\zh.csv, en.csv
    Textures\Items\tap.png, depot_card.png
```

3. Start the game and click "Mods" in the main menu. Select The Long Night Sample Mod in the list on the left and click "Activate". The Long Night must be activated too.
4. Restart the game.

If you load a save now, the gun is not in your store yet. It is registered, but nothing sells or drops it. The next step gives you one.

## Step 3: Put one in your store

`Examples\TestGun.cs` in the sample has a function that puts a gun in your inventory after a save loads:

```csharp
internal static void PutInStore()
{
    ModHook.OnGameLoadedLate += () =>
    {
        GameItem gun = ModHelper.SpawnItem("yourmod.rifle");
        if (gun != null) ModHelper.MoveItemToInventory(gun);
    };
}
```

Open `SampleMod.cs`, find this line in `Init`, and delete the `//` at the start to switch it on:

```csharp
// TestGun.PutInStore();    // For testing: puts one in your store after loading
```

Build again, copy the contents of `build` again, restart the game and load your test save. You do not need to activate the mod again. The gun needs a free 2×3 space in your inventory; without one, nothing appears. Your inventory now has a "Sample Rifle". It looks like a book because the sample borrows a vanilla sprite.

Point at it. The tooltip has a "[Night Run]" line that says "87%  Shots 3  Damage 55": hit chance, rounds per attack and damage per round. That line means The Long Night recognizes the gun.

Every load adds one more rifle. Put the `//` back when you are done testing.

## Step 4: Take it on a Night Run

1. After closing the store, start a Night Run, put the Sample Rifle in a hand slot, choose a site and set out.
2. In a room with enemies, click the mode button beside the gun on the right. It cycles through Single, Double tap (the icon with two bullets) and Burst.
3. Point at an enemy to see the hit preview, then click again to fire.

## Step 5: Change a number

Open `SampleGun.cs` and find where the gun is registered:

```csharp
gun(Rifle, new Row
{
    { "source", "yourmod" },
    { "gun_class", "rifle" },
    { "one_hand", false },
    { "damage_pct", 110 },
```

`damage_pct` multiplies the damage by that percentage. A 7.62 round does 50, and 110% of that is the 55 you saw in step 3. Change it to 150, then build, copy and restart. The tooltip now shows 75.

## Step 6: Make it yours

- Replace `yourmod` with your mod ID in every file: the code, `manifest.xml` and both localization tables. Use only lowercase letters, digits and underscores.
- `YourMod` is the assembly name. If you change it, change it in `SampleMod.csproj`, `manifest.xml` and every `.cs` file together.
- `Create` decides what the gun is: sprite, name, caliber, stats, attachment slots and price, the same way vanilla guns are made.
- Delete the examples you do not need. The site is in `GuideSite.cs`, and the `Examples` folder is only for reference. Keep `FireContext.cs`, because fire modes use it.

## If it did not work

| What you see | What to do |
|---|---|
| The build cannot find `Assembly-CSharp` | The game location is wrong. Add `-p:Game=` as in step 1 |
| The sample is not listed under "Mods" | `manifest.xml` must sit directly in `Mods\YourMod\`, not one folder deeper |
| No gun in the inventory | The mod is not activated, the game was not restarted after a change, or the inventory is full |
| The gun is there, but the tooltip has no "[Night Run]" part | The Long Night is not activated, or is older than 0.3.7 |
| A changed number has no effect | `Mods\YourMod\YourMod.dll` is still the old one. Copy it again and restart |

If none of these help, see [Log Messages](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Log_Messages.md).

## Next

- [Guns and Ammo](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Guns_and_Ammo.md): the other numbers, and how to let enemies carry your gun.
- [Fire Modes](https://nightrun-wiki.pages.dev/en/Add-on_Guide/Fire_Modes.md): how "Double tap" is written.
