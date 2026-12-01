---
name: rimworld-modding
description: Write, review, port and debug RimWorld mods for 1.7 (Waylith engine, .NET 10, Harmony 3) without invented APIs or slow code. Use it for any RimWorld modding work, including C# code (ThingComp, HediffComp, GameComponent, MapComponent, Tick and TickInterval), Harmony patches, XML Defs, PatchOperations, About.xml, LoadFolders.xml, save data (ExposeData, Scribe), performance, profiling and before/after benchmarks, updating a 1.6 mod to 1.7, and checking AI-generated mod code. Rules are sourced and checked against the 1.7 game assemblies; unconfirmed claims are kept apart.
---

# RimWorld modding for 1.7 (Waylith)

Two priorities: code that stays fast in a long game, and no design mistake that breaks saves or other mods. That includes the mistakes AI assistants make: invented APIs, mixed game versions, outdated XML.

Facts were checked on game build 1.7.5021 (Steam `unstable` branch) and Harmony mod 3.0.4.0, on 2026-12-01. The C# examples were compiled against those assemblies. Only the figures tagged `bench-01` and `bench-02` were measured in a running game, on two small scenarios; everything else was read in the code, not run. 1.7 is a beta: when your build differs, re-check before trusting a rule.

Rule format: one imperative sentence, `Why`, `Check`, then a version tag (`[any]`, `[1.6+]`, `[1.7]`) and source ids. Ids are listed in `references/sources.md`. `gero-03` means "read in the shipped 1.7 assemblies", `audit` means "seen in real mods", `bench-01` and `bench-02` mean "measured in a running game". Details live in `references/`: `version-changes.md`, `project-setup.md`, `xml.md`, `harmony.md`, `performance.md`, `benchmarking.md`, `save-data.md`, `verified-api.md`.

## 1. First, pin the version

Run this before writing any code:

1. Read `Version.txt` in the game folder and say the version in your answer.
2. Read the mod's `About/About.xml` (`supportedVersions`), `LoadFolders.xml` and `.csproj` (`TargetFramework`, game reference version).
3. If they disagree with the game version, say so and ask which version to build for.
4. Name the target version on every snippet you write.

- **Refuse to mix APIs or XML tags from two game versions in one build.**
  Why: a name that compiles for 1.5 or 1.6 can be gone, renamed or behave differently in 1.7.
  Check: each version has its own folder and its own build; every name was found in that version's assembly or Defs. [any] [web-08, web-13, audit]
- **Treat every API "known from 1.6" or from memory as unverified.**
  Why: a name found in the DLL proves it exists, not that the signature is the one you remember.
  Check: verify it (section 8), then compile against the target version. [any] [gero-02, social-10, audit]

## 2. What changed by version

| Version | Change | Consequence | Source |
|---|---|---|---|
| 1.1 | `JobMaker.MakeJob`, `supportedVersions` | `new Job()` and `targetVersion` are outdated | gero-01, gero-03 |
| 1.6 | Variable tick rate: `TickInterval(int delta)` on things, comps, hediffs | Scale rates by `delta` (1 to 15, always 15 for animals) | web-04, gero-03 |
| 1.6 | `GetComp<T>` has a fast path | Declare comp classes `sealed` | web-04, gero-03 |
| 1.6 | Renamed tags and classes (`drawStyleCategory`, `ActiveTransporterInfo`, `FloatMenuOptionProvider`...) | 1.5-era code and XML fail to load | web-04, web-05, gero-03 |
| 1.7 | Waylith engine replaces Unity; .NET 10 CoreCLR; Vulkan | Unity calls go through `UnityStubs.dll`; custom rendering is the risk area | web-01, web-02, social-01 |
| 1.7 | Target `net10.0`; `net472` projects no longer compile against the game | SDK-style csproj; an already built 1.6 DLL still loads | web-02, web-03, social-02 |
| 1.7 | Reference `Assembly-CSharp`, `UnityStubs`, `Waylith` (`RimWorld` if needed) | Drop every Unity DLL reference | web-02, web-03 |
| 1.7 | Harmony 3 required (the game ships no Harmony) | `PatchAll()` obsolete, injection types checked at install | web-03, web-09, web-10, gero-03 |
| 1.7 | Prepatcher and asset-loading mods are the named exceptions | Do not build on them | web-02, web-03 |
| 1.7 | Shaders are GLSL files in `Shaders/` with `ShaderDef` and `MaterialDef` | Windows-only Unity shader bundles do not load | web-02, web-03, gero-03 |
| 1.7 | Log moved to `Logs/Player.log`; `-logFile` ignored | Tools that read the old path fail | web-03, social-02, gero-03 |
| 1.7 | New: Frame Profiler, `-mod=`, `Waylith.Jobs` (Burst is gone) | Use them to test and measure | web-02, gero-03 |
| 1.7 | Game code nearly unchanged: 2,865 method signatures compared in 122 types, none removed | Code that only calls game API usually ports by recompiling | web-02, gero-03 |

Full tables, renamed names and what breaks: `references/version-changes.md`.

## 3. Project setup for 1.7

- **Build a `net10.0` SDK-style project that outputs to `1.7/Assemblies`.**
  Why: the game runs on .NET 10; a `net472` project fails with CS1705 against the 1.7 assemblies.
  Check: the build passes and the output folder holds your DLL, with no `net10.0` subfolder, no `.deps.json` and no copied reference. [1.7] [web-02, web-03, social-02]
- **Without the .NET 10 SDK, compile with the Roslyn compiler of an older SDK against the .NET library shipped in the game folder.**
  Why: the game carries its own .NET 10 library, so `csc -nostdlib` with those DLLs as references produces a 1.7 assembly; the project above needs an SDK that may not be installed.
  Check: no build error and the DLL loads in game; C# stops at that compiler's version (12 with SDK 8). Recipe in `references/project-setup.md`. [1.7] [gero-03, bench-01, bench-02]
- **Compile against `Lib.Harmony` 3 with `ExcludeAssets="runtime"` and depend on the `brrainz.harmony` mod.**
  Why: an older `0Harmony.dll` that loads first downgrades Harmony for the whole game; a pre-1.7 one takes hundreds of classes down on .NET 10.
  Check: no `0Harmony.dll` in your `Assemblies`; `About.xml` lists the dependency. [1.7] [web-10, web-11, social-05, social-06, gero-03]
- **Declare `<li>1.7</li>` in `supportedVersions` only after a test run, and give `LoadFolders.xml` an explicit `<v1.7>` entry.**
  Why: without one, the game falls back to the highest entry at or below its version, so your 1.6 files load on 1.7.
  Check: the dev-mode debug action `Loaded Files For Mod` (main menu) lists the 1.7 folders. [1.7] [web-01, web-08, gero-03]
- **Keep the old build in its own folder when you still support 1.6.**
  Why: 1.6 needs Harmony 2 and `net472`; 1.7 needs Harmony 3 and `net10.0`.
  Check: `1.6/Assemblies` and `1.7/Assemblies` each hold one build. [1.6+] [web-03, web-08, web-10]

```xml
<!-- Before (1.6): <TargetFramework>net472</TargetFramework>, Krafs.Rimworld.Ref 1.6.* -->
<!-- After [1.7] -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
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

Use the package versions that match the installed game build and Harmony mod. `About.xml`, `LoadFolders.xml`, launch arguments and log locations: `references/project-setup.md`.

## 4. XML Defs and PatchOperations

- **Copy the vanilla Def and change values; check every `ParentName` against a `Name` attribute in the game's Defs.**
  Why: `ParentName` points to a `Name`, never to a `defName`; an unknown parent is a load error and the Def loses every inherited tag.
  Check: search `Name="X"` in the installed `Data/*/Defs`. [any] [social-10, web-06, gero-03]
- **Prefix every `defName` and every abstract `Name` with your mod's prefix.**
  Why: `Name` is one namespace across all Def types, and a later Def with the same `defName` replaces the earlier one without any message.
  Check: no name of yours appears in the game's Defs. [any] [social-03, web-06, gero-03]
- **Never redefine a vanilla abstract or a whole vanilla Def; patch the values you need.**
  Why: every mod loaded after yours inherits your version.
  Check: your `Defs/` contain no vanilla `Name` or `defName`. [any] [web-06, web-11, gero-03]
- **Aim the xpath at the node where the tag is written.**
  Why: patches run before inheritance, so inherited tags are not there yet; patching a parent changes all its children.
  Check: the xpath matches in the unresolved XML; no failed patch in the log. [any] [web-06, web-07, gero-03]
- **Keep each xpath exact and narrow.**
  Why: an operation edits every node it matches, and one that matches nothing is logged as a failed patch.
  Check: copy `defName`s instead of typing them; count the expected matches. [any] [web-07, gero-03]
- **Create a missing container with `PatchOperationConditional` before adding to it.**
  Why: adding a second `<comps>` breaks the Def; adding to a missing one fails.
  Check: test on a Def with the container and on one without. [any] [web-07, web-11, audit]
- **Gate optional content with `MayRequire` on Defs and list items, and with `LoadFolders.xml` conditions for patches.**
  Why: `MayRequire` is ignored on `<Operation>`, and `PatchOperationFindMod` matches the mod's name, not its `packageId`.
  Check: load with and without the other mod or DLC. [any] [web-07, web-08, gero-03]
- **Do not hide failures with `PatchOperationSequence` or `<success>Always</success>`.**
  Why: a sequence stops at its first failing operation and can mask the error.
  Check: every operation succeeds alone. [any] [web-07, gero-03]
- **To force one material, list it in `costList`; never pair `stuffCategories` and `costStuffCount` with a `fixedIngredientFilter`.**
  Why: stuff means the player chooses; no vanilla `ThingDef` combines the two, and this mix is a known AI output.
  Check: build the thing in game and read its cost. [any] [social-10, gero-03]

```xml
<!-- Before: WallLamp is a defName, not an inheritable Name -->
<ThingDef ParentName="WallLamp"><defName>BrightLamp</defName></ThingDef>
<!-- After [any]: real abstract parent, prefixed defName -->
<ThingDef ParentName="LampBase"><defName>MyMod_BrightLamp</defName></ThingDef>
```

```xml
<!-- [any] add a comp whether or not the Def already has <comps> -->
<Operation Class="PatchOperationConditional">
  <xpath>Defs/ThingDef[defName="Wall"]/comps</xpath>
  <nomatch Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="Wall"]</xpath>
    <value><comps><li Class="MyMod.CompProperties_Mark"/></comps></value>
  </nomatch>
  <match Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="Wall"]/comps</xpath>
    <value><li Class="MyMod.CompProperties_Mark"/></value>
  </match>
</Operation>
```

Load order, inheritance rules, every PatchOperation and `[DefOf]`: `references/xml.md`.

## 5. Harmony

- **Try a subclass, a `ThingComp` or a component before a patch; when you patch, prefer a postfix.**
  Why: a postfix coexists with other mods; a prefix that returns `false` skips the original and every later prefix that returns `bool` or takes a `ref` or reference-type argument.
  Check: each prefix that can return `false` first tests that the case is yours. [any] [web-09, web-11, social-06, audit, gero-03]
- **Never replace a vanilla method for every pawn: add your case in a postfix, or gate the replacement on your own case.**
  Why: a prefix that always returns `false` runs your copy for the whole map (23 to 52 µs per call measured for one) and drops whatever the game adds later; one such copy lost the Anomaly branch of the method for every pawn.
  Check: most calls take a `return true` path; read the vanilla method again after each game update. [any] [bench-01, gero-03]
- **Pass your assembly: `harmony.PatchAll(typeof(MyMod).Assembly)`.**
  Why: in Harmony 3 the overloads that guess the caller (`PatchAll()`, `PatchCategory(string)`, `PatchAllUncategorized()`) are obsolete; under .NET 10 the guess can pick the wrong assembly and patch nothing.
  Check: no CS0618 warning at build; `harmony.GetPatchedMethods()` lists your targets. [1.7] [web-03, web-09, gero-03]
- **Isolate failures: patch class by class inside try/catch, or by category.**
  Why: one patch class that throws aborts every remaining class of `PatchAll(Assembly)`.
  Check: break one patch on purpose; the others still apply and the log names the broken one. [1.7] [social-01, social-05, gero-03]
- **Copy the target's signature exactly.**
  Why: Harmony 3 rejects a patch whose `__instance` or `__result` type does not fit, or that adds `ref` to a plain parameter; 1.6 let those pass.
  Check: compare with the decompiled method; `__instance` is the declaring type or a base. [1.7] [web-09, social-03, social-05]
- **Name targets with `nameof`, or `AccessTools.Method` with argument types and a null check.**
  Why: a string target is not checked at build time, and overloads make it ambiguous.
  Check: the lookup result is tested and logged before patching. [any] [web-11, audit]
- **Keep transpilers as a last resort: match by pattern, fail loudly, keep the stack balanced.**
  Why: offsets, local indexes and compiler-generated bodies change between builds; 1.7 rejects IL that 1.6 tolerated.
  Check: `CodeMatcher` with `ThrowIfInvalid`; never compare against IL from another version. [any] [web-09, social-03, social-05]
- **Avoid targets inside generic classes and compiler-generated bodies (`d__NN`, `<>c`); patch the public non-generic method instead.**
  Why: generated names and IL change with every build, and patches on generic classes were reported lost on 1.7.
  Check: the target's declaring type has no type parameter and no generated name. [1.7] [web-09, social-03, social-04]
- **In a postfix on a method that returns `IEnumerable`, pass the result through; never enumerate it to test it.**
  Why: `.Any()` or `.Select()` runs the whole vanilla enumeration, and each new enumerator runs it again.
  Check: the postfix returns its own `IEnumerable` and uses `yield`. [any] [social-07, web-09, audit]
- **Put no throwing logic in a static constructor.**
  Why: a failed type initializer makes the class unusable for the whole session and floods the log.
  Check: static constructors only assign; patching and lookups sit in try/catch. [any] [social-03, social-05]
- **Start an expensive patch body with the cheapest exit.**
  Why: a patch on a hot method runs as often as the method; typed arguments cost less than `__args`.
  Check: instrument the mod's patches in the Frame Profiler. [any] [web-02, web-09, audit]
- **Bootstrap where your needs are met: a `Mod` subclass runs before Defs exist, `[StaticConstructorOnStartup]` after.**
  Why: Def lookups in a `Mod` constructor return nothing; static texture fields need the attribute.
  Check: no `DefDatabase` or `DefOf` use in the `Mod` constructor. [any] [web-11, gero-03]

```csharp
// Before (1.6 habit): Harmony guesses the assembly, and one bad class stops the rest
new Harmony("author.mymod").PatchAll();
// After [1.7]
var harmony = new Harmony("author.mymod");
foreach (Type type in AccessTools.GetTypesFromAssembly(typeof(MyMod).Assembly))
{
    if (!type.HasHarmonyAttribute()) continue;
    try { harmony.CreateClassProcessor(type).Patch(); }
    catch (Exception e) { Log.Error($"[MyMod] patch {type.Name} failed: {e}"); }
}
```

```csharp
// Target [1.7]: float ThoughtHandler.MoodOffsetOfGroup(Thought group)
// Before: __instance type copied from another patch and an extra ref; Harmony 3 rejects the patch
static void Postfix(Pawn_NeedsTracker __instance, ref Thought group, ref float __result) { }
// After: declaring type for __instance, parameters exactly as in the original
static void Postfix(ThoughtHandler __instance, Thought group, ref float __result) { }
```

```csharp
// Before: forces the whole vanilla enumeration, on every call
static void Postfix(IEnumerable<Gizmo> __result) { if (__result.Any(g => g is Command_Toggle)) Mark(); }
// After [any]: pass-through postfix on Building.GetGizmos()
static IEnumerable<Gizmo> Postfix(IEnumerable<Gizmo> gizmos, Building __instance)
{
    foreach (Gizmo g in gizmos) yield return g;
    if (__instance.Faction == Faction.OfPlayer) yield return MyGizmoFor(__instance);
}
```

Prefix skip rules, categories, transpiler skeleton and diagnostics: `references/harmony.md`.

## 6. Performance

Each rule ends with what the inputs say for the 1.7 runtime. Budget: 60 ticks per second at x1, 180 at x2, 360 at x3. For 60 FPS at x3, a tick must average under 2.78 ms for the whole game. [social-07, gero-03]

- **Measure before and after with the Frame Profiler, or Dubs Performance Analyzer.**
  Why: a guess about cost is wrong more often than not; GC marks show per-frame allocation.
  Check: instrument your assembly and its Harmony patches, play at x3, compare. 1.7: official tool. [1.7] [web-02, social-07]
- **For a before/after claim, run a bench: one save, at least three launches per build, a control build, numbers per tick and per method.**
  Why: launches of one save differ by themselves (tick mean about 4 % apart), and three fixes aimed at guessed hot spots changed nothing measurable: 0.451 ± 0.017 ms per tick before, 0.461 ± 0.012 ms after.
  Check: the gain is larger than the spread between launches; method in `references/benchmarking.md`. 1.7: measured. [1.7] [bench-01]
- **Measure periodic work over at least two cycles, and report the first one apart.**
  Why: the first run of a code path in a session pays one-time costs: one daily block took 19.6 ms on the first game day and 0.30 ms on the second.
  Check: the measured window holds two occurrences of each periodic job. 1.7: measured; the cause (JIT, lazy initialisation) was not isolated. [1.7] [bench-02]
- **Judge a spike fix on the ticks around the spike, not on the mean, the p99 or the run maximum.**
  Why: one tick in 60,000 is invisible in the mean and the p99, and the maximum belongs to other spikes: a fix that halved the worst daily tick (39.3 to 19.7 ms) left all three unchanged.
  Check: align the launches on the tick where the period falls and compare the window around it. 1.7: measured. [1.7] [bench-02]
- **Do not rank methods on per-call times under one microsecond, and read a patch's time as its own code plus what it triggered.**
  Why: at that level a Harmony-based profiler measures its own wrapper (one method read 0.21 and 0.41 µs in two launches of the same build), and a patch that reads a lazily refreshed game value is billed for the refresh.
  Check: count calls for tiny methods; compare with the same counter without the mod before blaming a patch. 1.7: measured. [1.7] [bench-01, bench-02]
- **Use the cheapest tick that works: none, then `Long`, `Rare`, `TickInterval`, and `Tick` last.**
  Why: `Tick` runs 60 to 360 times per second per object; a value can often be computed when it is read or on an event.
  Check: the Def's `tickerType` is not `Normal` unless needed. 1.7: tick code unchanged, still applies. [1.6+] [web-04, social-08, audit, gero-03]
- **Match the method to the Def's `tickerType`.**
  Why: `CompTickInterval` only runs on a `Normal` parent; `Rare` and `Long` parents only get `CompTickRare` or `CompTickLong`, already spread over time by the engine.
  Check: read the parent Def; log once to prove the method runs. 1.7: read in the code. [1.6+] [web-12, gero-03]
- **List every way the game calls into your classes, not only ticks and patches.**
  Why: thought workers run for every pawn with a mood every 150 ticks, lord triggers on every tick, think nodes on every job search, alerts every 24 frames; in the guest scenario the mod's first cost was job searches at 0.27 to 0.42 ms each.
  Check: each override of a game class starts with its cheapest exit; callers and rates in `references/performance.md`. 1.7: read in the code, counts measured. [1.7] [gero-03, bench-01]
- **Scale by `delta` in every `...Interval(int delta)` method, and use `IsHashIntervalTick(interval, delta)` there.**
  Why: `delta` is 1 to 15; the one-argument overload misses most windows when the method is not called every tick.
  Check: zoom out or leave the map; the effect keeps the same speed. 1.7: read in the code. [1.6+] [web-04, audit, gero-03]
- **Spread periodic work in game and map components.**
  Why: `TicksGame % 2500 == 0` puts every mod's hourly work, for every pawn, on the same tick.
  Check: per pawn `pawn.IsHashIntervalTick(n)`; per component an offset or one slice of the list per pass. 1.7: still applies. [any] [social-12, audit]
- **Split a large periodic block into steps: one per tick, in the same order.**
  Why: a daily block run when `TicksGame % 60000 == 0` cost 19.6 ms of mod time in one tick on the first day of a session; split, its worst tick was 1.0 ms.
  Check: the per-tick data shows no tick of yours above budget around the period; expect random outcomes to move, since the split changes when `Rand` is read. 1.7: measured. [any] [bench-02]
- **Keep world objects and their comps trivial per tick, and keep periodic work off round ticks.**
  Why: `WorldObject.Tick()` and every `WorldObjectComp.CompTick()` run on every tick for every world object, and the game's own world tick already took 18 ms, then 8 ms, on the round daily tick.
  Check: slow world work sits in `TickInterval(int delta)` or behind an offset. 1.7: read in the code, measured. [1.7] [gero-03, bench-02]
- **Fetch comps, components and Defs once; declare comp classes `sealed`.**
  Why: `GetComp<T>` for an absent non-sealed type and `map.GetComponent<T>()` scan a list on every call; `DefDatabase.GetNamed` is a lookup by string.
  Check: no such call inside a tick, a hot patch or `OnGUI`; use a field, a per-map cache or `[DefOf]`. 1.7: read in the code. [1.6+] [web-04, social-08, social-09, audit, gero-03]
- **Keep LINQ and per-item allocation out of ticks and hot patches.**
  Why: each call builds new lists and objects for the garbage collector.
  Check: the profiler's Alloc view and GC marks. 1.7: Mono-era rule, not re-measured on CoreCLR; do not quote a gain. [any] [web-02, social-12, audit]
- **Build UI data when it changes, not when it is drawn.**
  Why: window code runs at least twice per frame, and more with each input event.
  Check: no LINQ, `Translate()` or list building inside `DoWindowContents` or `OnGUI`. 1.7: read in the code. [any] [social-12, audit, gero-03]
- **Never let a tick throw twice.**
  Why: the cost is the exception and the log write, repeated forever; the log stops at 10,000 messages and hides later errors.
  Check: validate data on load, remove or disable the faulty entry, use `Log.ErrorOnce`. 1.7: read in the code. [any] [social-11, social-12, gero-03]
- **End a hediff through `ShouldRemove`: return `true` from `CompShouldRemove`, or bring severity to zero.**
  Why: the engine removes such hediffs after each pass; an exception in a hediff tick also removes the hediff, with an error.
  Check: no exception path is used to end an effect. 1.7: read in the code. [1.6+] [audit, gero-03]
- **Give every cache a key, an invalidation event and a cleanup on game or map change.**
  Why: a static cache without an exit leaks per pawn and serves stale values after a reload.
  Check: load a second save in the same session and look for old entries. 1.7: still applies. [any] [social-05, social-08, audit]
- **Stop retrying expensive work that keeps failing.**
  Why: a quest generation or map search retried on every interval costs up to seconds per attempt.
  Check: after a failure, back off or disable until the cause changes. 1.7: both cases were seen on 1.7. [any] [social-11, social-12]
- **Give `WorkGiver`s a `PotentialWorkThingRequest` or your own list; never scan the map.**
  Why: work scanning runs for every pawn looking for a job.
  Check: Dubs Performance Analyzer, WorkGivers category. 1.7: Mono-era advice, not re-measured. [any] [social-07, social-09, gero-03]
- **Do not add performance mods, Prepatcher tricks or a copy of what the engine already does.**
  Why: on 1.7 players remove them, and the engine already varies tick rate and caches assets.
  Check: search the Workshop and section 2 before writing an "optimisation". 1.7: specific to the new engine. [1.7] [social-01, social-06, social-10, web-02]

```csharp
// Before: every pawn, every mod, on the same tick, and a new list each time
if (Find.TickManager.TicksGame % 2500 != 0) return;
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned.ToList()) UpdatePawn(p);
// After [any]: each pawn on its own tick (UpdatePawn must not ask PawnsFinder again)
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned)
    if (p.IsHashIntervalTick(2500)) UpdatePawn(p);
```

```csharp
// Before: fixed step, wrong overload inside an interval method
public override void CompTickInterval(int delta)
{ if (parent.IsHashIntervalTick(250)) charge += 0.01f; }
// After [1.6+]
public override void CompTickInterval(int delta)
{ charge += 0.01f / 250f * delta; if (parent.IsHashIntervalTick(250, delta)) Refresh(); }
```

```csharp
// Before: lookup on every tick
public override void CompTick() { if (parent.GetComp<CompPowerTrader>().PowerOn) Work(); }
// After [1.6+]: fetched once, null-checked
private CompPowerTrader power;
public override void PostSpawnSetup(bool respawningAfterLoad) { power = parent.GetComp<CompPowerTrader>(); }
public override void CompTick() { if (power != null && power.PowerOn) Work(); }
```

```csharp
// Before: a new list and new objects per call
entries = entries.Select(e => e.Decayed(delta)).Where(e => e.Alive).ToList();
// After [any]: in place, backwards
for (int i = entries.Count - 1; i >= 0; i--)
{
    entries[i].Decay(delta);
    if (!entries[i].Alive) entries.RemoveAt(i);
}
```

How the engine ticks, where each hook runs, the profiler steps: `references/performance.md`. The bench method and how to read its numbers: `references/benchmarking.md`.

## 7. Save data (ExposeData / Scribe)

- **Give every persistent field one `Scribe_*` call with a unique label and the field's real default.**
  Why: a value equal to the default is not written, and a missing node loads the default you passed.
  Check: save, reload, compare; load a save made before the field existed. [any] [web-12, social-11, gero-03]
- **Save comp state in the comp's own hook: `PostExposeData` for a `ThingComp`, `CompExposeData` for a `HediffComp`.**
  Why: the parent calls these hooks while it saves and loads itself.
  Check: the value survives a save and reload. [any] [web-12, gero-03]
- **Pick the Scribe by ownership: `Scribe_Values` for simple values, `Scribe_Defs` for Defs, `Scribe_Deep` for objects you own, `Scribe_References` for objects saved elsewhere.**
  Why: a Deep copy of something saved elsewhere duplicates it; a Reference to something saved nowhere loads as `null`.
  Check: an owned class implements `IExposable` and has a parameterless constructor. [any] [web-12, social-11, gero-03]
- **Expect `null` after loading and repair it in `PostLoadInit`.**
  Why: a collection whose node is missing loads as `null`; a Def node that is missing loads as `null` without a message; references stay `null` until cross-references are resolved.
  Check: `if (Scribe.mode == LoadSaveMode.PostLoadInit)` recreates collections, drops `null` entries and validates Defs. [any] [social-11, audit, gero-03]
- **For a dictionary with a Reference side, pass two working lists kept as fields.**
  Why: the lists must survive between loading passes; locals lose one side.
  Check: the overload with `ref keysWorkingList, ref valuesWorkingList`; reload and count entries. [any] [web-12, audit, gero-03]
- **Save `defName`s (through `Scribe_Defs`), never a Def index or hash.**
  Why: the index depends on which mods are loaded and in what order.
  Check: load the save with another mod list. [any] [audit, gero-03]
- **Do not rename or move a class that ends up in saves.**
  Why: the save stores the class name; an unknown class is an error on load and its custom data is lost.
  Check: load a save from the previous mod version after every refactor. [1.7] [gero-03]
- **Give every `KeepForever` world pawn a written exit.**
  Why: a pawn kept forever stays in the save for life; `PassToWorld` refuses a pawn that is already in the world, so calling it again does not release it.
  Check: on death, return or cancel, remove the pawn from `Find.WorldPawns.ForcefullyKeptPawns`, or pass it back with `Decide` once it has left the world. [any] [audit, gero-03]
- **Keep component constructors trivial and do risky setup in `FinalizeInit`.**
  Why: the game creates every `GameComponent`, `MapComponent` and `WorldComponent` subclass through a constructor taking `Game`, `Map` or `World`; one that throws leaves the component missing.
  Check: `GetComponent<T>()` is non-null after load and after a new game. [any] [web-12, gero-03]
- **Treat `ExposeData`, `FinalizeInit`, `LoadedGame`, `StartedNewGame` and component constructors as running off the main thread.**
  Why: the game loads a save, and generates a new game, in an asynchronous long event on a thread of its own; a thread id recorded in `LoadedGame` labelled every later call as off-thread.
  Check: main-thread work (assets, thread identity, interface) goes through `LongEventHandler.ExecuteWhenFinished` or the first `GameComponentUpdate`; `UnityData.IsInMainThread` is true there. [1.7] [gero-03, bench-01]
- **Reset your static state when a game starts or loads.**
  Why: statics survive between two loads in the same session.
  Check: load save A, then save B, and compare with a fresh start. [any] [social-05, audit]

```csharp
// Before: a list of own objects saved as references loads as nulls or throws
Scribe_Collections.Look(ref rules, "rules", LookMode.Reference);
// After [any]
public class Rule : IExposable { public Rule() { } public void ExposeData() { /* fields */ } }
Scribe_Collections.Look(ref rules, "rules", LookMode.Deep);
if (Scribe.mode == LoadSaveMode.PostLoadInit) rules ??= new List<Rule>();
```

```csharp
// [any] references to pawns can die: prune after load
Scribe_Collections.Look(ref guests, "guests", LookMode.Reference);
if (Scribe.mode == LoadSaveMode.PostLoadInit)
{
    guests ??= new HashSet<Pawn>();
    guests.RemoveWhere(p => p == null);
}
```

Loading passes, every Scribe call, components and world pawns: `references/save-data.md`.

## 8. AI failure modes and how to prevent them

| Failure | Prevention (do this, every time) | Source |
|---|---|---|
| Invented class, method or field | Search the name in the target version's assembly, then read its signature (below) | web-13, social-10, gero-02 |
| Invented `ParentName` or `defName` | Search `Name="X"` or the `defName` in the installed `Data/*/Defs` | social-10, gero-03 |
| Code from an older version (`new Job()`, `targetVersion`, 1.5 tag names, `HarmonyInstance`, `PatchAll()`) | Compare with `references/version-changes.md`; compile against the target | gero-01, web-05, web-11, gero-03 |
| Near-miss spelling (`...TravellingTransporters...` has two l's) | Copy names from the decompiler, never retype them | web-05, gero-03 |
| Wrong override or patch signature (`Tick()` is `protected`, `GameComponent` has no `base(game)`) | Let the compiler and Harmony's install check judge; fix, do not cast around it | social-03, gero-03 |
| Copied patch with the previous target's `__instance` | Re-read each injected parameter after every copy | web-09, social-05 |
| Assumes a map exists (`thing.Map`, `Find.CurrentMap`) | Use `MapHeld` for held things and null-check; the displayed map is rarely the one you want | web-11, web-12 |
| Comment that states an unverified effect | Write only what you tested; delete the rest | social-10 |
| "It worked on 1.6" | Re-test every patch on 1.7: the runtime and Harmony changed | web-09, social-04, social-05 |
| Rebuilding an existing mod or engine feature | Search the Workshop and section 2 first | social-10, web-04 |
| "Proof" by comparing two game runs | Two launches of one save differ by themselves: compare the original and the patched call on the same input, or bench three launches per build with a control (`references/benchmarking.md`) | social-10, bench-01 |
| Optimising a hot spot found by reading | Rank by a per-method measurement first: a cache fix chosen by reading left its method at 4 µs per call, because the time was behind the cache | bench-01 |
| A random seed that is set once and trusted | `Rand.Seed = x` alone logs an error, and a `Rand.PushState(seed)` left open is undone by the game on the next frame: push and pop inside one frame | gero-03, bench-01, bench-02 |

### Verify an API yourself with ILSpy or ilspycmd

The game's own readme says you can decompile it with ILSpy or dotPeek. [gero-01]

1. Open the game's `Assembly-CSharp.dll` (game root on 1.7) in ILSpy, or run `ilspycmd -t Verse.ThingComp "<game>/Assembly-CSharp.dll"` for one type, or `ilspycmd -p -o <folder> <dll>` for the whole assembly. For a mod's DLL, add `-r "<game>"` so that game types resolve.
2. Find the member. Read the declaring type, access (`protected` or `public`), `virtual` or not, parameter types and return type. Then read the body: who calls it, how often, what it guards.
3. For a patch target, also check overloads and whether the body is a compiler-generated iterator or lambda.
4. For Harmony, read the product version of `0Harmony.dll` in the Harmony mod's `1.7/Assemblies` folder.

- **Verify on the version you ship for, and keep decompiled code out of your repository and your posts.**
  Why: a check on 1.6 says nothing about 1.7, and the game's code is not yours to publish. Cite names, not bodies.
  Check: your repository ignores the decompile folder. [any] [gero-01, gero-03, audit]

`ilspycmd` 8.2 crashes on .NET 10 assemblies; 9.1.0.7988 works and runs on the .NET 8 runtime. Decompiling a mod without `-r "<game>"` left 1,661 "Unknown result type" markers in 119 of 191 files; with it, none. [bench-01] Names and signatures already verified: `references/verified-api.md`.

## 9. Before you ship

1. Build in Release against the target version; fix every obsolete-API warning.
2. Launch with a minimal list: `-mod=author.mymod;brrainz.harmony` and `-quicktest`. `-mod=` only accepts mods from the local `Mods` folder and adds no dependency, so list a local copy of Harmony. A `-savedatafolder` with its own `ModsConfig.xml` also takes Workshop mods and leaves the player's profile alone. [web-02, gero-01, gero-03, bench-01]
3. Read `Logs/Player.log`, and `Logs/harmony.log.txt` if it exists: no red error, no error that repeats per tick. [web-03, web-10]
4. If the game closes with nothing in the log, look in the `Crashes` folder next to `Logs`, then in the Windows Event Viewer (.NET Runtime). [social-03, gero-03]
5. Profile: Frame Profiler with your assembly and patches instrumented, x3 speed, a late-game save. For a before/after number, the bench method of `references/benchmarking.md`. [web-02, social-07, bench-01]
6. Save, reload, load a save from the previous mod version, start a new game. [social-11]
7. Test with and without each optional mod or DLC. [web-07]
8. `About.xml`: tested versions only, dependencies declared, every `LoadFolders.xml` version also in `supportedVersions`. [web-08, gero-03]
9. Remove debug leftovers: `Analyzer.xml`, `Debug.Assert`, test logs. [social-03, social-07]

## 10. Unverified

Never promote these to rules. Details and sources: `references/version-changes.md`.

- Outside the figures tagged `bench-01` and `bench-02` (two small scenarios, no late-game save, no fight), nothing in this skill was run or profiled in a live game: behaviour was read in the code, examples were compiled.
- Patches on generic classes on 1.7: reported lost after re-JIT; the Harmony mod says its new patching fixes them. Not settled. [social-04, web-10]
- Whether a caller that inlined a method is recompiled when the method is patched. Assume a patch on a tiny method may not apply everywhere. [web-09, web-10, gero-02]
- LINQ and allocation cost under CoreCLR: nobody measured it in the inputs, and the bench could not: its two LINQ removals sat under one microsecond per call. [social-12, bench-01]
- `System.Diagnostics.Debug.Assert` killing the game with no log: one report. The Unity `Debug.Assert` stub only logs. [social-03, gero-03]
- Texture path and folder case sensitivity on 1.7: one case. [social-02, web-08]
- A Prepatcher compatibility layer ships with build 1.7.5021, but Ludeon's primer still lists Prepatcher as unsupported. [gero-03, web-02]
- "2-4x faster" and "10x faster GetComp" are the authors' own numbers. [web-01, social-09]
- Reflection by name inside a tick is worth caching (`AccessTools.FieldRefAccess`, a stored `MethodInfo`): one performance-mod author's practice, not measured. [social-09]
- Whether launches of one save still diverge with a seed that holds: the bench's launches diverged, but the game had discarded their seed after one frame. [bench-01, gero-03]
- What the first-run cost of a periodic job is made of (JIT, lazy initialisation), and why it was absent from the patched build. [bench-02]
- What patches on the game's most-called predicates weigh in a large colony: the bench had 3 colonists. [bench-01]
- What the game's own 18 ms on the round daily tick is made of. [bench-02]
- Harmony 3 is still a release candidate and 1.7 a beta: versions and behaviour can move. [web-10, social-01]
