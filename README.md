# Turn-Based Combat

A tiny turn-based battle game in a C# console window. You have 50 HP, the enemy has 20 HP, and each turn you press `A` to attack for 5 damage or `H` to heal 5 HP. After your move the enemy randomly attacks for 8 damage or heals, and the battle ends when one side reaches 0 HP.

This is a small learning project: one fixed battle, no levels, no items, and no saving. Healing cannot take either side above its starting HP, and pressing any other key just asks again without giving the enemy a turn.

## Build and run

This is a .NET Framework 4.8 project, so it builds and runs on Windows.

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/) with the
   ".NET desktop development" workload.
2. Open `Turn_Based_Combat\Turn_Based_Combat.sln`.
3. Press F5 to build and run.

From a Developer PowerShell for Visual Studio, the equivalent commands are:

```powershell
msbuild Turn_Based_Combat\Turn_Based_Combat.sln /p:Configuration=Release
.\Turn_Based_Combat\bin\Release\Turn_Based_Combat.exe
```

## Project layout

- `Turn_Based_Combat/Program.cs` - the whole game: the battle loop, the player choices, and the enemy behaviour.
