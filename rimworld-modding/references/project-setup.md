# Project setup for 1.7

Checked on game build 1.7.5021 and Harmony mod 3.0.4.0. Source ids: `sources.md`. Replace `MyMod`, `author.mymod` and paths with your own.

## Folder layout

A mod that supports 1.6 and 1.7 keeps one build per version. `About/About.xml` is the only required file. [gero-01, web-08]

```text
MyMod/
  About/About.xml
  LoadFolders.xml
  Common/            Defs, Patches, Textures, Languages shared by all versions
  1.6/Assemblies/    net472 build, Harmony 2
  1.7/Assemblies/    net10.0 build, Harmony 3
  1.7/Shaders/       GLSL shaders, 1.7 only
  Source/            C# projects, not loaded by the game
```

- Textures and sounds are identified by path: the same path as another mod means the last one loaded wins. Keep them under a folder named after your mod. [web-08]
- Folder names are case-sensitive outside Windows. [web-08]
- `Assemblies` must hold your DLL only: no `0Harmony.dll`, no copy of another mod's library, no `.deps.json`. [web-03, web-11, social-05, social-07]

## Project file

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <AssemblyName>MyMod</AssemblyName>
    <OutputPath>..\1.7\Assemblies\</OutputPath>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <GenerateDependencyFile>false</GenerateDependencyFile>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Krafs.Rimworld.Ref" Version="1.7.5021-unstable" />
    <PackageReference Include="Lib.Harmony" Version="3.0.0-rc.7" ExcludeAssets="runtime" />
  </ItemGroup>
</Project>
```

- `net10.0`, with the `.0`. An SDK-style project is required; convert an old one before anything else. [web-02, web-03]
- This project file needs the .NET 10 SDK and an IDE that supports it (Visual Studio 2026, Rider 2026). Without that SDK, see "Without the .NET 10 SDK" below. [web-03]
- Pick the `Krafs.Rimworld.Ref` version of your installed game build, and the `Lib.Harmony` version that the Harmony mod ships. Mismatched versions compile against an API the player does not have. [social-02, web-10]
- Without the NuGet package, reference the game's own `Assembly-CSharp.dll`, `UnityStubs.dll` and `Waylith.dll` from the game root, each with `<Private>false</Private>` so that they are not copied to the output. Add `RimWorld.dll` only if you call the host. [web-02, web-03]
- Remove every reference to a Unity DLL. `using UnityEngine;` stays valid: the types now come from `UnityStubs`. [web-03]
- A library your mod depends on must itself be rebuilt for 1.7 before your mod compiles. [web-02]
- A `net472` project fails against the 1.7 assemblies with CS1705. A DLL already built for 1.6 still loads on 1.7, which is why most old mods run unchanged. [social-02, web-02, gero-02]

### Without the .NET 10 SDK

The game folder holds its own .NET 10 class library (`System.*.dll`, `netstandard.dll`, `mscorlib.dll`). The Roslyn compiler inside an older .NET SDK builds against it, with no .NET 10 SDK installed. Done with the compiler of SDK 8.0.204: a bench harness and two recompiled mods (189 and about 740 source files) were built this way, loaded in game and ran [bench-01, bench-02]; this skill's own examples are compiled the same way [gero-03].

```text
dotnet "<sdk>/Roslyn/bincore/csc.dll" -nologo -nostdlib -target:library -optimize+
  -langversion:latest -nullable:disable @refs.rsp
  -out:"1.7/Assemblies/MyMod.dll" -recurse:"Source/*.cs"
```

- `refs.rsp` holds one `-r:"<path>"` line per reference: the managed DLLs of the game's .NET library (`System*.dll`, `netstandard.dll`, `mscorlib.dll`, `Microsoft.CSharp.dll`, `Microsoft.Win32.*.dll`), then `Assembly-CSharp.dll`, `UnityStubs.dll` and `Waylith.dll`, then `0Harmony.dll` from the Harmony mod's `1.7/Assemblies` folder. That is about 180 files, too many for a Windows command line: hence the response file.
- Keep `-nostdlib`: the references are the game's own library, not the one of the SDK that hosts the compiler.
- Skip the native DLLs of the game folder: keep only the files that load as managed assemblies.
- Pass sources with `-recurse:`, for the same command-line limit: a list of about 740 files did not fit.
- Use `-optimize+` for anything you measure or ship.
- The language stops at what that compiler knows: C# 12 with SDK 8.
- The output is one DLL: no `.deps.json`, no copied reference.

## About.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<ModMetaData>
  <packageId>author.mymod</packageId>
  <name>My Mod</name>
  <author>Author</author>
  <description>What the mod does.</description>
  <supportedVersions>
    <li>1.6</li>
    <li>1.7</li>
  </supportedVersions>
  <modDependencies>
    <li>
      <packageId>brrainz.harmony</packageId>
      <displayName>Harmony</displayName>
      <steamWorkshopUrl>steam://url/CommunityFilePage/2009463077</steamWorkshopUrl>
      <downloadUrl>https://github.com/pardeike/HarmonyRimWorld/releases/latest</downloadUrl>
    </li>
  </modDependencies>
  <loadAfter>
    <li>brrainz.harmony</li>
  </loadAfter>
</ModMetaData>
```

Rules read in the 1.7 code [gero-03], consistent with the game's own readme and the wiki [gero-01, web-08]:

- `packageId`: 1 to 60 characters, letters, digits and dots, at least one dot, no leading or doubled dot, ends with a letter or digit. The word "ludeon" is reserved for official content (warning). It is compared without case.
- `supportedVersions`: missing gives a warning, empty gives an error. A version is compatible when major and minor match. List only versions you tested: 1.7 shows a yellow "potentially unsupported" label otherwise, and that label is the only effect. [web-01]
- A dependency needs `packageId`, `displayName` and at least one of `steamWorkshopUrl` or `downloadUrl`. The game only warns; fill "Required Items" on the Workshop too. [web-08]
- `loadBefore`, `loadAfter`, `incompatibleWith` take package ids. `forceLoadBefore` and `forceLoadAfter` are blocking.
- Per-version variants replace the base field for the running version: `descriptionsByVersion`, `modDependenciesByVersion`, `loadBeforeByVersion`, `loadAfterByVersion`, `incompatibleWithByVersion`, each with children such as `<v1.7>`.
- `targetVersion` is obsolete and logs a warning.
- A field that older game versions do not know (`modVersion`, `modIconPath`) takes `IgnoreIfNoMatchingField="True"` when you still support them. [web-08]
- Do not rename the mod without need: `PatchOperationFindMod` in other mods matches your `name`. [web-07, gero-03]

## LoadFolders.xml

```xml
<loadFolders>
  <v1.6>
    <li>Common</li>
    <li>1.6</li>
  </v1.6>
  <v1.7>
    <li>Common</li>
    <li>1.7</li>
    <li IfModActive="other.author.mod">Compat/OtherMod</li>
  </v1.7>
</loadFolders>
```

- The file replaces the default rules: list `/` (the mod root) and `Common` yourself if you want them. [web-08]
- Resolution when the running version has no entry: the game takes the highest declared version at or below its own, then `default`. A mod with only `<v1.6>` therefore loads its 1.6 folders on 1.7. Add an explicit `<v1.7>` entry. [gero-03]
- Without `LoadFolders.xml`: the folder named after the running version, else the highest version folder at or below it (if all are newer, the lowest one), then `Common`, then the root. [gero-03, web-08]
- Conditions on a `<li>`: `IfModActive` (any of the listed ids), `IfModActiveAll` (all of them), `IfModNotActive` (none). Several attributes on one `<li>` must all pass. [web-08, gero-03]
- Defs load in the listed order; patches, textures and sounds in the reverse order. Files with the same relative path: the more specific folder wins. [web-08]
- The Mods page flags a version declared here but missing from `supportedVersions`, and a version with an empty folder list. [gero-03]
- Check what was really loaded: in dev mode, on the main menu, the debug action `Loaded Files For Mod`. [web-08, gero-03]

## Launch arguments for testing

| Argument | Effect | Source |
|---|---|---|
| `-quicktest` | starts a small test map at once | gero-01, gero-03 |
| `-mod=author.mymod;brrainz.harmony` | runs with Core, the installed expansions and only the listed mods; does not use the saved mod list | web-02, gero-03 |
| `-savedatafolder=<path>` | separate folder for config and saves, a clean test profile; the log stays in the default data folder | gero-03, bench-01 |
| `-ColdBoot` | ignores the texture caches, like a first install | web-02 |
| `-Headless`, `-NoWindow` | runs without a window | web-02 |
| `-WatchShaders` | recompiles shaders when their files change | web-02 |
| `-console`, `-Verbose` | more log output | web-02 |
| `-BakeModAssetPacks=<path>` | builds one `Assets.zip` per load folder | web-02 |
| `-harmony-detours` | Harmony falls back to classic detours, to isolate a patching problem | web-10, gero-03 |

`-mod=` details read in the code [gero-03]:

- Separators `;` or `,`. Each entry is a `packageId` or a mod folder name.
- Only mods from the local `Mods` folder are accepted. A Workshop mod is ignored with a warning.
- Dependencies are not added. If your mod needs Harmony, a local copy of Harmony must be listed.
- The list is still sorted by the usual load-order rules.

`-savedatafolder=` details, read in the code and used for every bench launch [gero-03, bench-01, bench-02]:

- The folder gets its own `Config/ModsConfig.xml`, `Config/Prefs.xml` and saves. Write the two files before the launch and the run uses exactly that mod list and those settings, without reading or changing the player's. Unlike `-mod=`, a mod list written this way may name Workshop mods.
- `Logs/Player.log` is still written in the default data folder, so each launch replaces the player's last log: back it up before a test session if it matters.
- Do not end the path with a slash or a backslash. The game means to trim them but drops the result of the trim. Read in build 1.7.5021; not tried with a trailing separator.
- The value of any `-key=value` argument cannot contain `=`: the game splits the argument on it and ignores the argument when that gives more than two parts. A mod reads its own arguments with `GenCommandLine.TryGetCommandLineArg("key", out string value)`; the key matches with or without the leading dash.
- A scripted test run built on this argument (prepared save, driven ticks, cleanup): `benchmarking.md`.

## Logs, crashes, debugging

| What | Where | Source |
|---|---|---|
| Data folder (Windows) | `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios` | web-03, gero-03 |
| Data folder (Linux) | `$XDG_CONFIG_HOME` or `~/.config`, then `unity3d/Ludeon Studios/RimWorld by Ludeon Studios` | gero-03 |
| Game log | `Logs/Player.log` in the data folder; previous run in `Logs/Player-prev.log` | web-03, gero-03 |
| Harmony log | `Logs/harmony.log.txt`, written when Harmony has something to log; `HARMONY_LOG_FILE` moves it, `HARMONY_NO_LOG` disables it | web-10, gero-03 |
| Crash dumps (Windows) | `Crashes/Dumps` in the data folder, with `crash-handler.log` | gero-03 |

- The game closes with nothing in `Player.log`: read `Crashes/Dumps`, then the Windows Event Viewer (.NET Runtime entries). [social-03, gero-03]
- Debugger: attach the IDE to the running game. If Visual Studio refuses, set the environment variable `VSDebugger_ValidateDotnetDebugLibSignatures=0`. [web-03]
- Read the first error first: one XML or patch error early in loading causes many later ones. [web-06, social-03]
