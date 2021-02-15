A new version of CitiesHarmony.API (2.0.0) and a new version of the Harmony mod (2.0.4-2) have been released in February 2021.

The new mod release ships with a fork of Harmony that has a different assembly name (CitiesHarmony.Harmony.dll) to work around the bad assembly resolution of the game. This should solve the loading order issues many users are having (TypeLoadException) and make the whole experience much more pleasing.

This improvement only comes into effect when all mods that are using CitiesHarmony are updated to the latest version of the CitiesHarmony.API nuget package, **so please update your mods** :)

Update steps:
1) Uninstall the Lib.Harmony Nuget package (`Uninstall-Package Lib.Harmony`) if it is installed.
1) Use the NuGet user interface or command line (`Update-Package CitiesHarmony.API`) to update the CitiesHarmony.API package in your project to version 2.0.0
2) Double-check that your project does **NOT** reference the  `Lib.Harmony` NuGet package or local  `0Harmony.dll`s
3) Check that your post build/deploy script does **NOT** copy  `CitiesHarmony.Harmony.dll` to the output directory. Do **NOT** publish it in the workshop (just like `0Harmony.dll` in the old version should not be published)
4) Recompile your mod and publish it on the workshop. Bundle the `CitiesHarmony.API.dll` with your mod as usual.
5) Let me know that you have updated your mods(s).

For further guidance, check out the example projects:
* old csproj (standard in Visual Studio for .NET 3.5): https://github.com/boformer/CitiesHarmony/tree/master/ExampleMod.OldStyle
* new csproj (MSBuild): https://github.com/boformer/CitiesHarmony/tree/master/ExampleMod