# Verified API names and signatures

Every name below was found in the shipped assemblies of game build 1.7.5021 (`Assembly-CSharp.dll`, `Waylith.dll`) or in the Harmony library 3.0.0-rc.7 that the Harmony mod 3.0.4.0 ships for 1.7. The C# examples of this skill were compiled against those assemblies. Nothing was run in game. [gero-03]

"Same in 1.6" means the signature is identical in the 1.6.4850 reference assembly. Anything not listed here is not verified: check it yourself (SKILL.md, section 8) before you use it.

This list gives names and signatures only. It is not a copy of game code.

## Ticking

| Member | Notes | Same in 1.6 |
|---|---|---|
| `enum Verse.TickerType { Never, Normal, Rare, Long }` | set by `<tickerType>` on the Def | yes |
| `protected virtual void Entity.Tick()` | `protected`: an override must be `protected` too | yes |
| `protected virtual void Entity.TickInterval(int delta)` | `Normal` things only | yes |
| `public virtual void Entity.TickRare()`, `TickLong()` | the base versions throw; `ThingWithComps` overrides them | yes |
| `public void Thing.DoTick()` | the engine's entry point; do not call it | yes |
| `protected virtual int Thing.MinTickIntervalRate`, `MaxTickIntervalRate` | 1 and 15 by default | yes |
| `public virtual int Thing.UpdateRateTicks` | interval of `TickInterval`; always 15 for animals | yes |
| `Gen.IsHashIntervalTick(this Thing t, int interval)` | exact only when called every tick | yes |
| `Gen.IsHashIntervalTick(this Thing t, int interval, int delta)` | use inside `...Interval(int delta)` methods | yes |
| `Gen.IsHashIntervalTick(this Map m, int interval, int offset)` | on a map the third argument is an offset, not a delta | yes |
| `Gen.HashOffset(this Thing t)` | per-thing offset for your own staggering | yes |
| `GenTicks.TicksGame`, `Find.TickManager.TicksGame` | current game tick | yes |
| `GenTicks.IsTickInterval(int period)`, `IsTickIntervalDelta(int period, int delta)` | global interval tests | yes |
| `GenTicks.TickRareInterval` (250), `TickLongInterval` (2000), `MaxTickInterval` (15), `TicksPerRealSecond` (60) | constants | yes |
| `IThingHolderTickable.ShouldTickContents` | opt out of ticking held things | yes |
| `Thing.MapHeld` | map of a thing even when it is held or carried; may be `null` | yes |

## Comps

| Member | Notes | Same in 1.6 |
|---|---|---|
| `ThingWithComps.GetComp<T>()` | fast for a present exact type and for an absent `sealed` type | yes |
| `ThingCompUtility.TryGetComp<T>(this Thing thing)` and `TryGetComp<T>(this Thing thing, out T comp)` | `null` or `false` for a thing without comps | - |
| `ThingCompUtility.HasComp<T>(this Thing thing)` | - | - |
| `ThingComp.parent`, `ThingComp.props` | fields | yes |
| `ThingComp.Initialize(CompProperties props)` | after creation | yes |
| `ThingComp.PostSpawnSetup(bool respawningAfterLoad)` | map-dependent setup | yes |
| `ThingComp.PostDeSpawn(Map map, DestroyMode mode = DestroyMode.Vanish)` | despawn is not destruction | yes |
| `ThingComp.PostDestroy(DestroyMode mode, Map previousMap)` | final cleanup | yes |
| `ThingComp.PostExposeData()` | save and load | yes |
| `ThingComp.CompTick()`, `CompTickInterval(int delta)`, `CompTickRare()`, `CompTickLong()` | which one runs depends on the parent's `tickerType` | yes |
| `ThingComp.CompGetGizmosExtra()`, `CompInspectStringExtra()`, `CompFloatMenuOptions(Pawn selPawn)` | UI hooks | yes |
| `ThingComp.PostDraw()` | drawing only, every frame | yes |

A comp class needs a public parameterless constructor: the game creates it by type. [gero-03]

## Hediffs

| Member | Notes | Same in 1.6 |
|---|---|---|
| `Hediff.Tick()`, `Hediff.PostTick()` | every tick | yes |
| `Hediff.TickInterval(int delta)`, `Hediff.PostTickInterval(int delta)` | at the pawn's interval | yes |
| `Hediff.ShouldRemove` | virtual; true when severity is zero or below | yes |
| `Hediff.Severity` | virtual property | yes |
| `HediffComp.parent`, `HediffComp.Pawn`, `HediffComp.props` | - | yes |
| `HediffComp.CompPostTick(ref float severityAdjustment)` | every tick | yes |
| `HediffComp.CompPostTickInterval(ref float severityAdjustment, int delta)` | at the pawn's interval | yes |
| `HediffComp.CompShouldRemove` | virtual property, `false` by default | yes |
| `HediffComp.CompExposeData()` | save and load | yes |
| `HediffComp.CompPostPostAdd(DamageInfo? dinfo)`, `CompPostPostRemoved()` | lifecycle | yes |
| `Pawn_HealthTracker.AddHediff(HediffDef def, BodyPartRecord part = null, DamageInfo? dinfo = null, DamageWorker.DamageResult result = null)` | returns the `Hediff` | yes |
| `Pawn_HealthTracker.RemoveHediff(Hediff hediff)` | - | yes |
| `HediffUtility.TryGetComp<T>(this Hediff hd)` | scans the comps | - |

## Components

| Member | Notes | Same in 1.6 |
|---|---|---|
| `GameComponent` | only a protected parameterless base constructor; your class still needs `(Game game)` | yes |
| `GameComponentTick()`, `GameComponentUpdate()`, `GameComponentOnGUI()` | tick, frame, UI | yes |
| `GameComponent.FinalizeInit()`, `StartedNewGame()`, `LoadedGame()`, `ExposeData()` | lifecycle | yes |
| `MapComponent(Map map)`, field `map` | - | yes |
| `MapComponentTick()`, `MapComponentUpdate()`, `MapComponentOnGUI()`, `MapComponentDraw()` | - | yes |
| `MapComponent.FinalizeInit()`, `MapGenerated()`, `MapRemoved()`, `ExposeData()` | lifecycle | yes |
| `WorldComponent(World world)`, field `world` | - | yes |
| `WorldComponentTick()`, `WorldComponentUpdate()`, `WorldComponentOnGUI()` | - | yes |
| `WorldComponent.FinalizeInit(bool fromLoad)`, `ExposeData()` | note the parameter | yes |
| `Current.Game.GetComponent<T>()`, `map.GetComponent<T>()`, `Find.World.GetComponent<T>()` | scan a list on each call | yes |

## Save system

All 17 save-related types compared are identical in 1.6.4850 and 1.7.5021.

| Member |
|---|
| `Scribe.mode`, `enum LoadSaveMode { Inactive, Saving, LoadingVars, ResolvingCrossRefs, PostLoadInit }` |
| `enum LookMode { Undefined, Value, Deep, Reference, Def, LocalTargetInfo, TargetInfo, GlobalTargetInfo, BodyPart }` |
| `Scribe_Values.Look<T>(ref T value, string label, T defaultValue = default, bool forceSave = false)` |
| `Scribe_Defs.Look<T>(ref T value, string label)` |
| `Scribe_Deep.Look<T>(ref T target, string label, params object[] ctorArgs)` |
| `Scribe_Deep.Look<T>(ref T target, bool saveDestroyedThings, string label, params object[] ctorArgs)` |
| `Scribe_References.Look<T>(ref T refee, string label, bool saveDestroyedThings = false)` with `T : ILoadReferenceable` |
| `Scribe_Collections.Look<T>(ref List<T> list, string label, LookMode lookMode = LookMode.Undefined, params object[] ctorArgs)` |
| `Scribe_Collections.Look<T>(ref HashSet<T> valueHashSet, string label, LookMode lookMode = LookMode.Undefined)` |
| `Scribe_Collections.Look<K, V>(ref Dictionary<K, V> dict, string label, LookMode keyLookMode = LookMode.Undefined, LookMode valueLookMode = LookMode.Undefined)` |
| `Scribe_Collections.Look<K, V>(ref Dictionary<K, V> dict, string label, LookMode keyLookMode, LookMode valueLookMode, ref List<K> keysWorkingList, ref List<V> valuesWorkingList, bool logNullErrors = true, bool saveDestroyedKeys = false, bool saveDestroyedValues = false)` |
| `IExposable.ExposeData()`, `ILoadReferenceable.GetUniqueLoadID()` |
| `WorldPawns.PassToWorld(Pawn pawn, PawnDiscardDecideMode discardMode = PawnDiscardDecideMode.Decide)` |
| `enum PawnDiscardDecideMode { Decide, KeepForever, Discard }` |
| `WorldPawns.ForcefullyKeptPawns` (a `HashSet<Pawn>`), `WorldPawns.Contains(Pawn p)`, `WorldPawns.RemovePawn(Pawn p)`, `WorldPawns.RemoveAndDiscardPawnViaGC(Pawn p)` |

## Mod class, loading, Defs, log

| Member | Notes |
|---|---|
| `Verse.Mod(ModContentPack content)` | created before any Def is loaded |
| `Mod.GetSettings<T>()` with `T : ModSettings, new()`, `Mod.WriteSettings()` | settings |
| `Mod.SettingsCategory()`, `Mod.DoSettingsWindowContents(Rect inRect)` | settings window |
| `[StaticConstructorOnStartup]` | static constructor runs after Defs are loaded, on the main thread; required for static texture and material fields |
| `LongEventHandler.ExecuteWhenFinished(Action action)` | run after the current loading step |
| `DefDatabase<T>.GetNamed(string defName, bool errorOnFail = true)`, `GetNamedSilentFail(string defName)` | lookup by name |
| `DefDatabase<T>.AllDefsListForReading`, `AllDefs` | - |
| `[DefOf]`, `DefOfHelper.EnsureInitializedInCtor(Type defOf)` | - |
| `[MayRequire(string modId)]`, `[MayRequireAnyOf(string modId)]`, `[DefAlias(string defName)]` | on `[DefOf]` fields |
| `ModsConfig.IsActive(string id)` | by exact package id; misses a Workshop copy whose id carries the `_steam` suffix |
| `ModLister.GetActiveModWithIdentifier(string identifier, bool ignorePostfix = false)` | pass `ignorePostfix: true` to match that copy too |
| `ModLister.HasActiveModWithName(string name)` | by mod name |
| `Log.Message(string)`, `Log.Warning(string)`, `Log.Error(string)` | the log stops after 10,000 messages |
| `Log.ErrorOnce(string text, int key)`, `Log.WarningOnce(string text, int key)` | once per key |
| `ContentFinder<T>.Get(string itemPath, bool reportFailure = true)` | main thread only |
| `GenCommandLine.CommandLineArgPassed(string key)`, `TryGetCommandLineArg(string key, out string value)` | launch arguments |

New in 1.7 in these classes: `ModContentPack.AllLoadFolders`, `ModContentPack.VersionsInRange`, and the `-mod=` handling in `ModsConfig`. New Def types: `Verse.ShaderDef`, `Verse.MaterialDef`.

## Jobs, work, pawns, UI

| Member | Notes |
|---|---|
| `JobMaker.MakeJob(JobDef def, ...)` | never `new Job(...)` |
| `WorkGiver_Scanner.PotentialWorkThingRequest` | virtual property; narrow it |
| `WorkGiver_Scanner.PotentialWorkThingsGlobal(Pawn pawn)` | your own candidate list |
| `WorkGiver_Scanner.HasJobOnThing(Pawn pawn, Thing t, bool forced = false)`, `JobOnThing(Pawn pawn, Thing t, bool forced = false)` | - |
| `PawnsFinder.AllMaps_FreeColonistsSpawned` | returns a shared `List<Pawn>` |
| `PawnsFinder.AllMapsCaravansAndTravellingTransporters_Alive_Colonists` | two l's in "Travelling" |
| `RestUtility.IsValidBedFor(Thing bedThing, Pawn sleeper, Pawn traveler, bool checkSocialProperness, bool allowMedBedEvenIfSetToNoCare = false, bool ignoreOtherReservations = false, GuestStatus? guestStatus = null)` | called very often |
| `ThoughtHandler.MoodOffsetOfGroup(Thought group)`, `ThoughtHandler.TotalMoodOffset()` | return `float` |
| `Thing.GetGizmos()` | returns `IEnumerable<Gizmo>`; overridden by `ThingWithComps`, `Building`, `Pawn` |
| `Window.DoWindowContents(Rect inRect)` | abstract; runs several times per frame |
| `PregnancyUtility.ApplyBirthOutcome(...)` | returns `Thing` in 1.7.5021 and already in 1.6.4850 |
| `SocialInteractionUtility`, `ActiveTransporterInfo`, `FloatMenuOptionProvider`, `PlanetTile`, `PlanetLayer`, `PlanetLayerDef`, `GameSetupStepDef`, `MutantDef`, `DrawStyleCategoryDef`, `CompProperties_AmbientSound`, `PathRequest`, `IPathFindCostProvider`, `FastTileFinder` | types present in 1.7 |

## Harmony 3 (library 3.0.0-rc.7)

| Member | Notes |
|---|---|
| `new Harmony(string id)` | - |
| `Harmony.PatchAll(Assembly assembly)` | stops at the first patch class that fails |
| `Harmony.PatchAllUncategorized(Assembly assembly)`, `Harmony.PatchCategory(Assembly assembly, string category)` | with `[HarmonyPatchCategory("name")]` on classes |
| `Harmony.CreateClassProcessor(Type type)`, then `PatchClassProcessor.Patch()` | one class at a time |
| `Harmony.Patch(MethodBase original, HarmonyMethod prefix = null, HarmonyMethod postfix = null, HarmonyMethod transpiler = null, HarmonyMethod finalizer = null)` | manual patch |
| `GeneralExtensions.HasHarmonyAttribute(this Type type)` | the test `PatchAll` itself uses |
| `Harmony.DEBUG`, `Harmony.GetPatchInfo(MethodBase method)`, `Harmony.VersionInfo(out Version currentVersion)` | diagnostics |
| `Harmony.PatchAll()`, `PatchAllUncategorized()`, `PatchCategory(string)`, `UnpatchCategory(string)` | marked `[Obsolete]`: compiler warning CS0618 |
| `AccessTools.Method(Type type, string name, Type[] parameters = null, Type[] generics = null)` | returns `null` when not found |
| `AccessTools.PropertyGetter(Type type, string name)`, `AccessTools.Field(Type type, string name)` | - |
| `AccessTools.FieldRefAccess<T, F>(string fieldName)` | fast access to a private field, resolved once |
| `AccessTools.GetTypesFromAssembly(Assembly assembly)` | - |
| `CodeMatcher`: `MatchStartForward`, `MatchEndForward`, `ThrowIfInvalid`, `ThrowIfNotMatchForward`, `Advance`, `InsertAndAdvance`, `SetInstruction`, `RemoveInstruction`, `Repeat`, `InstructionEnumeration` | transpiler cursor |
| `CodeInstructionExtensions.Calls(this CodeInstruction code, MethodInfo method)` | matches `call` and `callvirt` |
| `[HarmonyPatch]`, `[HarmonyPatchCategory]`, `[HarmonyPriority]`, `[HarmonyBefore]`, `[HarmonyAfter]`, `[HarmonyDebug]`, `[HarmonyPrepare]`, `[HarmonyCleanup]`, `[HarmonyTargetMethod]`, `[HarmonyTargetMethods]`, `[HarmonyReversePatch]`, `[HarmonyUncheckedReferenceBinding]` | attributes |
| `Priority.Last` (0), `VeryLow` (100), `Low` (200), `LowerThanNormal` (300), `Normal` (400), `HigherThanNormal` (500), `High` (600), `VeryHigh` (700), `First` (800) | constants |

## Engine (`Waylith.dll`)

| Member | Notes |
|---|---|
| `Waylith.Profiling.FrameProfiler.Scope(string)` | use in a `using` statement |
| `Waylith.Profiling.FrameProfiler.Enabled` | - |
| `Waylith.Jobs.WaylithJobRuntime.Run<T>(T)`, `For(...)` | block the caller until done |
| `WaylithJobRuntime.Schedule<T>(T, int)`, `ScheduleFor(...)` | return a job id |
| `WaylithJobRuntime.Complete(int)`, `IsCompleted(int)`, `CombineDependencies(...)`, `WorkerCount` | - |
| `Waylith.Jobs.IWaylithJob`, `IWaylithParallelForJob` | job interfaces |

`UnityStubs.dll` defines the `UnityEngine` types used by the game (`Debug`, `Application`, `SystemInfo`, `Texture2D`, `Material`, `Shader`, `GameObject`, `MonoBehaviour` and others). `Waylith.Rendering` changed between beta builds: do not treat it as stable. [gero-03, social-03]

## Names that do not exist on 1.7

Each line was confirmed by a compile error against the 1.7 assemblies. [gero-03]

| Wrong | Error | Right |
|---|---|---|
| `public override void Tick()` on a thing | CS0507 | `protected override void Tick()` |
| `PawnsFinder.AllMapsCaravansAndTravelingTransporters_Alive_Colonists` | CS0117 | `...TravellingTransporters...` |
| `ActiveDropPodInfo` | CS0246 | `ActiveTransporterInfo` |
| `class X : GameComponent { X(Game g) : base(g) }` | CS1729 | no `base(...)` call |
| `new Harmony(id).PatchAll()` | CS0618 (obsolete) | `PatchAll(typeof(MyMod).Assembly)` |
| `HarmonyInstance.Create(id)` | CS0103 | `new Harmony(id)` |
| `Projectile.weaponDamageMultiplier` | CS1061 | removed |
| `ThingDef.placingDraggableDimensions` | CS1061 | `drawStyleCategory` |
| `HediffDef.causesNeed` | CS1061 | `chemicalNeed`, or `enablesNeeds` on a stage |
| `RaceProperties.wildness` | CS1061 | the `Wildness` stat |
| `InteractionUtility.CanInitiateRandomInteraction` | CS0117 | `SocialInteractionUtility` |
| `HediffComp.CompPostTick(float)` | CS0115 | `CompPostTick(ref float severityAdjustment)` |
| `ThingComp.CompTickInterval()` | CS0115 | `CompTickInterval(int delta)` |
| `WorldComponent.FinalizeInit()` | CS0115 | `FinalizeInit(bool fromLoad)` |
