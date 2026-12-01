# What changed by version

Checked on game build 1.7.5021 (Steam `unstable` branch) against the 1.6.4850 reference assembly, on 2026-12-01. Source ids are listed in `sources.md`. `gero-03` means the fact was read in the shipped assemblies. Only the lines tagged `bench-01` or `bench-02` come from a running game.

Use this file to answer two questions: "is this name still valid on my target version?" and "what do I have to change to move from 1.6 to 1.7?".

## 1.6 to 1.7: the engine changed, the game code did not

| Area | 1.6 | 1.7 | Source |
|---|---|---|---|
| Engine | Unity | Waylith, Ludeon's own engine | web-01, web-02 |
| Runtime | Mono | CoreCLR, .NET 10 | web-02, gero-02 |
| Project target | `net472` (or `net481`) | `net10.0`, SDK-style project | web-02, web-03 |
| References | `Assembly-CSharp` plus Unity DLLs | `Assembly-CSharp`, `UnityStubs`, `Waylith`; `RimWorld` (the host) only if needed | web-02, web-03 |
| Where the DLLs are | `RimWorldWin64_Data/Managed` | the game's root folder | social-02, gero-02 |
| Unity API | real Unity | re-implemented in `UnityStubs.dll`, forwarding to Waylith | web-02, gero-03 |
| Harmony | Harmony 2.4.3 | Harmony 3 (the mod ships 3.0.0-rc.7 in its 1.7 folder) | web-10, gero-03 |
| Log file | `Player.log` in the data folder | `Logs/Player.log`, previous run in `Logs/Player-prev.log` | web-03, gero-03 |
| `-logFile` argument | honoured | ignored | social-02 |
| Shaders | Unity asset bundles | GLSL files in `Shaders/` plus `ShaderDef` and `MaterialDef`; an old bundle loads only if it has a Linux (Vulkan) variant | web-02, web-03 |
| Asset bundles | Unity bundles, one per platform | still read, no longer needed: assets are cached on first load | web-03, web-04 |
| Multithreading | Unity Jobs and Burst | `Waylith.Jobs` (`WaylithJobRuntime`); Burst is gone | web-02, gero-03 |
| Profiling | community tools | built-in Frame Profiler, `FrameProfiler.Scope` in code | web-02, gero-03 |
| Debugging | needs Doorstop | attach the IDE to the process | web-03 |
| Test launch | edit the mod list | `-mod=` argument, see `project-setup.md` | web-02, gero-03 |
| Crash reports (Windows) | - | `Crashes/Dumps` in the data folder, written by a separate crash handler | gero-03 |
| Saves | - | 1.6 saves load in 1.7 and 1.7 saves load in 1.6 | web-01 |

### What the comparison of the two assemblies shows

- 122 types used by mods were compared member by member (ticking, comps, hediffs, components, save system, mod loading, XML patches, jobs, pawn lists and others): 2,865 methods have the exact same signature, none was removed, 12 methods and 6 fields were added. [gero-03]
- The added members are internal: the `GetComp` lookup table of `ThingWithComps`, off-thread message handling in `Log`, `ModContentPack.AllLoadFolders` and `VersionsInRange`, the two `ModsConfig` methods behind `-mod=`, `Rand.InsideUnitSphere`, `ListerThings.RemoveSwap`. [gero-03]
- New types in the game assembly: `Verse.MaterialDef` with its property classes, `Verse.ShaderDef`, `Verse.ShaderDefRegistry`, `Verse.ShaderWarmup`, `LudeonTK.GenTexture`, and the `Verse.ProfilerUI` namespace (the Frame Profiler window). [gero-03]
- Removed types: Burst-generated stubs, the runtime audio clip loader, a few Unity-generated types. [gero-03]
- Limit: the 1.6 reference assembly has no method bodies. A behaviour change behind an unchanged signature cannot be seen this way. Behaviour described in this skill was read on 1.7 only.

Practical meaning: a 1.6 mod that only calls game code usually ports by recompiling for `net10.0` with Harmony 3. The work is in the project file, in Harmony patches, and in anything that touched Unity directly.

### What breaks on 1.7

| What | Why | Source |
|---|---|---|
| Mods built on Prepatcher | no early hook and no restart in the new engine; named as unsupported | web-02, web-03, social-01, social-06 |
| Mods that change asset loading | the asset pipeline was rewritten | web-02 |
| Custom rendering: own shaders, particle systems, post-processing | the Unity pipeline is gone; first breakage area reported by players | social-01, gero-02 |
| Code that reads Unity platform values | they are stubs; `SystemInfo.graphicsDeviceType` is a constant | social-02, gero-03 |
| A bundled old `0Harmony.dll` or MonoMod | refuses the new runtime and takes many classes down with it | social-05 |
| Harmony patches with a wrong `__instance` or `__result` type, or an extra `ref` | Harmony 3 checks injection types when the patch is installed | web-09, social-03, social-05 |
| `PatchAll()` without an assembly | obsolete in Harmony 3: the caller's assembly can be guessed wrong | web-03, web-09, gero-03 |
| Transpilers with an unbalanced stack, fixed offsets or a copy of old IL | rejected or silently wrong after the IL changed | social-03, social-05 |
| Patches on methods of generic classes | reported lost after a few seconds; see Unverified | social-04, web-10 |
| A mod that depends on a library not yet rebuilt for 1.7 | compile error about a type defined in an unreferenced assembly | web-02 |
| Tools that read the old log path | the log moved | social-06, web-03 |
| Direct use of `Waylith.Rendering` | changed between two beta builds | social-03 |
| Performance mods (RocketMan, Performance Fish, Performance Optimizer) | not updated; players report they do nothing or make it worse | social-01, social-06 |

Everything else that fails is, according to Ludeon, a bug on their side to report. [web-02]

## 1.5 to 1.6: names that AI assistants still get wrong

Every name in the right column was found in the 1.7 game code or Core Defs. Every name in the left column is absent from the place given, with the exceptions noted. [web-05, gero-03]

| 1.5 and earlier | 1.6 and 1.7 |
|---|---|
| `<placingDraggableDimensions>` | `<drawStyleCategory>` (a `DrawStyleCategoryDef`) |
| `<soundAmbient>` on a building | comp `CompProperties_AmbientSound` (`soundAmbient` still exists on projectiles) |
| `<wildness>` in the race properties | StatDef `<Wildness>` in `<statBases>` |
| `<causesNeed>` | `<chemicalNeed>` on the HediffDef, or `<enablesNeeds>` in a hediff stage |
| `<holdSnow>`, `<hideAtSnowDepth>` | `<holdSnowOrSand>`, `<hideAtSnowOrSandDepth>` |
| `<canTargetMutants>` | `<canTargetSubhumans>` |
| `InteractionUtility` (social checks) | `SocialInteractionUtility` (an `InteractionUtility` class still exists for other things) |
| `ActiveDropPodInfo` | `ActiveTransporterInfo` |
| `PawnsFinder` lists named `...TransportPods...` | `...TravellingTransporters...` (two l's) |
| `Projectile.weaponDamageMultiplier` | removed |
| ScenarioDef without a parent | inherit from `ScenarioBase` |
| giant methods of `FloatMenuMakerMap` | one `FloatMenuOptionProvider` per option |
| integer world tile ids | `PlanetTile`, with `PlanetLayer` and `PlanetLayerDef` |
| `IsMutant` tests | mostly `IsSubhuman`; mutant features are opt-in in `MutantDef` |

New in 1.6 and kept in 1.7 [web-04, gero-03]:

- Variable tick rate: `TickInterval(int delta)` on things, `CompTickInterval(int delta)` on comps, `TickInterval(int delta)` and `CompPostTickInterval(ref float severityAdjustment, int delta)` on hediffs. Details in `performance.md`.
- `GetComp<T>()` fast path for present comps and for absent `sealed` comp types.
- Pathfinding by `PathRequest`; path cost of a thing through `IPathFindCostProvider`.
- A thing holder that ticks also ticks its contents; opt out with `IThingHolderTickable.ShouldTickContents`.
- Weapon range capped by weather: `VerbProperties.AdjustedRange`, `WeatherManager.CurWeatherMaxRangeCap`.
- `forceGender` on race properties, `ignoreShields` on `DamageDef`.

## Older changes that still show up in generated code

| Outdated | Use | Since | Source |
|---|---|---|---|
| `new Job(...)` | `JobMaker.MakeJob(...)` | 1.1 | gero-01, gero-03 |
| `CellRect.GetIterator()` | `foreach` over the `CellRect` | 1.1 | gero-01, gero-03 |
| `HarmonyInstance.Create(...)`, `HarmonyInstance.DEBUG` | `new Harmony(id)`, `Harmony.DEBUG` | Harmony 2 | web-11, gero-03 |
| `<targetVersion>` in `About.xml` | `<supportedVersions>` | 1.1 | gero-01, gero-03 |
| `public override void Tick()` on a thing | `protected override void Tick()` | 1.6 at the latest | gero-03 |
| `GameComponent` constructor calling `base(game)` | constructor `(Game game)` with no `base(...)` call | - | gero-03 |

## Unverified

Do not turn these into rules. Each line says what is known and what would settle it.

| Claim | State | Source |
|---|---|---|
| Patches on methods of generic classes are lost after re-JIT on 1.7 | Reported on Harmony 3.0.0-rc.2; a maintainer answered "Generics have never been actually supported". The Harmony mod says that since 3.0.2.0 its patches on generic methods take effect. No confirmation after that. Settle with a test on the current build. | social-04, web-10 |
| A caller that already inlined a method is recompiled when the method gets patched | Not documented. The game's runtime configuration lists `Assembly-CSharp` as an assembly kept patchable by the JIT; nothing is said for other assemblies. Until tested, assume a patch on a tiny method may miss some callers. | web-09, web-10, gero-02 |
| LINQ and small allocations cost about the same on CoreCLR as on Mono | Nobody measured it in the sources. The bench could not either: the two methods it stripped of LINQ and of a delegate measured under one microsecond per call, below what its instrument can tell apart. Keep the rule, do not quote a gain. | social-12, bench-01 |
| A failed `Debug.Assert` kills the game without a log line | One report. `UnityEngine.Debug.Assert` in the stubs only logs; the report fits `System.Diagnostics.Debug.Assert`, which is only compiled into Debug builds. Not tested. | social-03, gero-03 |
| Texture paths became case-sensitive on 1.7 | One case in one mod. | social-02, web-08 |
| Prepatcher-based mods can work through a compatibility layer | A layer that defines the Prepatcher attributes ships with build 1.7.5021 and the host installs it at start. Ludeon's primer still lists Prepatcher as the exception. Nothing was tested. | gero-03, web-02 |
| `Application.isBatchMode` is always false | Reported once; in the stubs it is not a constant. | social-02, gero-03 |
| "2-4x faster", "10x faster GetComp", "20-35% gain" | The authors' own numbers, no independent measurement. | web-01, social-08, social-09 |
| Caching reflection lookups is worth it in a tick | A performance-mod author's practice, not measured. Cheap to do anyway. | social-09 |
| Two launches of the same save diverge even with a fixed seed | Measured without a seed: three launches of one build made 137, 143 and 138 job searches and ended with 56 or 57 pawns. Not settled with one: the bench's seed was discarded by the game after one frame, and no launch was made with a seed that holds. Until then, compare the original and the patched call on the same input, or several launches per build. | social-10, bench-01, gero-03 |
| The first run of a periodic job is slow because of JIT compilation | Measured: a daily block took 19.6 ms on the first day of a session and 0.30 ms on the second. The cause was not isolated (JIT, lazy initialisation, cold caches), and the cold cost was absent from the patched build without a proven reason. | bench-02 |
| Patches on the game's most-called predicates weigh a lot in a large colony | Not measured: with 3 colonists they ran a few times per tick at under 0.5 µs each. Settle it with call counts on a late-game save. | bench-01 |
| A full replacement prefix costs more than the vanilla method | The replacement was measured (23 to 52 µs per call); vanilla on the same calls was not. | bench-01 |
| What the game's own 18 ms on the round day tick is made of | Not broken down. Read in the code: world path costs are recomputed for each planet layer when the day changes, and world pawn housekeeping runs every 15,000 ticks. | bench-02, gero-03 |
| A mod built against a publicized game assembly needs its `IgnoresAccessChecksTo` attribute to run | The recompiled copy ran with it; running without it was not tried. | bench-01 |
| Final 1.7 behaviour | 1.7 is a beta and Harmony 3 a release candidate: both can still change. | social-01, web-10 |
