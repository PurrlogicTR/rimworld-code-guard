# Harmony on RimWorld 1.7

Checked on Harmony mod 3.0.4.0 (library 3.0.0-rc.7) and game build 1.7.5021. Source ids: `sources.md`. `gero-03` means "read in the shipped Harmony and game assemblies". Harmony is MIT-licensed; its documentation is the reference for anything not covered here. [web-09]

## Which Harmony

- The game ships no Harmony. It comes from the mod `brrainz.harmony`, which must be active and loaded first. [gero-03, web-10]
- The mod carries one library per game version: Harmony 2.4.3 (`net472`) in its 1.6 folder, Harmony 3 (`net10.0`) in its 1.7 folder. [web-10, gero-03]
- Compile against the same `Lib.Harmony` version the mod ships, with `ExcludeAssets="runtime"`. Never put `0Harmony.dll` in your `Assemblies`: when an older copy loads before the Harmony mod, the whole game runs on that older copy and the mod reports a loading problem. [web-10, web-11, social-05, gero-03]
- To read the versions in game: hover the Harmony label in the corner of the screen; it shows the mod version and the library version. In code, `Harmony.VersionInfo(out Version current)`. [web-10, gero-03]
- Harmony 3 is still a release candidate. Re-check after each Harmony mod update. [web-10]

## Before you patch

Ask in this order [web-11, social-06]:

1. Can a subclass, a `ThingComp`, a `HediffComp`, a `MapComponent`, a `GameComponent` or a Def field do it? Then no patch.
2. Can a postfix do it? It runs after the original and coexists with other mods.
3. Do you need to stop the original? A prefix, and only for your own case.
4. Only if nothing else works: a transpiler.

## Bootstrap

- In the constructor of your `Mod` subclass: runs early, before any Def exists. Use it when you patch code that runs during loading.
- In the static constructor of a `[StaticConstructorOnStartup]` class: runs after Defs are loaded, on the main thread. Use it when the patch setup needs Defs or textures. [web-11, gero-03]
- Always name the assembly. The overloads that guess it (`PatchAll()`, `PatchAllUncategorized()`, `PatchCategory(string)`, `UnpatchCategory(string)`) are marked obsolete in Harmony 3; the library's own message: "Automatic assembly detection can fail after inlining or tail calls. Use PatchAll(Assembly) with an explicit assembly." [web-03, web-09, gero-03]
- Prefer `typeof(MyMod).Assembly` to `Assembly.GetExecutingAssembly()`: a Harmony mod release fixed a case where the latter returned Harmony's assembly inside a patched constructor. [web-10]

```csharp
// [1.7] simplest correct form
new Harmony("author.mymod").PatchAll(typeof(MyMod).Assembly);
```

## One failing patch must not take the others down

Read in the Harmony 3 library [gero-03]: `PatchAll(Assembly)` processes patch classes one after the other without a guard. A class that fails throws, and the classes after it are never applied. Reports from 1.7 show whole mods lost that way. [social-01, social-05]

Three ways to isolate:

```csharp
// 1. [1.7] one class at a time
var harmony = new Harmony("author.mymod");
foreach (Type type in AccessTools.GetTypesFromAssembly(typeof(MyMod).Assembly))
{
    if (!type.HasHarmonyAttribute()) continue;
    try { harmony.CreateClassProcessor(type).Patch(); }
    catch (Exception e) { Log.Error($"[MyMod] patch {type.Name} failed: {e}"); }
}
```

```csharp
// 2. [1.7] by category: [HarmonyPatchCategory("core")] on each patch class
Assembly assembly = typeof(MyMod).Assembly;
foreach (string category in new[] { "core", "ui" })
{
    try { harmony.PatchCategory(assembly, category); }
    catch (Exception e) { Log.Error($"[MyMod] patches '{category}' failed: {e}"); }
}
try { harmony.PatchAllUncategorized(assembly); }
catch (Exception e) { Log.Error($"[MyMod] uncategorized patches failed: {e}"); }
```

```csharp
// 3. [1.7] inside the patch class: a Cleanup method that returns Exception decides what happens to the failure
static Exception Cleanup(Exception ex)
{
    if (ex != null) Log.Error($"[MyMod] {nameof(Patch_WithCleanup)} failed: {ex}");
    return null;   // null swallows it, so the next classes are still applied
}
```

Also:

- Keep static constructors trivial. A static constructor that throws leaves its class unusable for the session, and each later use throws again. [social-03, social-05]
- A feature whose patch failed must switch itself off: check a flag, do not assume the patch is there. [social-03]

## What each patch type costs other mods

| Type | Runs | Use it for | Watch out | Source |
|---|---|---|---|---|
| Postfix | after the original, also when a prefix skipped it; not when an exception escapes | reading or adjusting `__result`, reacting to an event | forgetting `ref` on `__result` changes nothing | web-09, web-11 |
| Prefix | before the original | changing arguments, skipping the original for your own case | `return false` also skips other mods' prefixes, see below | web-09 |
| Finalizer | around everything, even on exceptions | cleanup that must always run, observing or replacing an exception | adds a try/catch to the patched method | web-09 |
| Transpiler | once, when the patched method is built | a change no other type can express | breaks when the game's IL changes; hard to debug | web-09, web-11 |

### What `return false` really skips

Read in the Harmony 3 library [gero-03], matching its documentation [web-09]: once a prefix has returned `false`, Harmony skips the original and every later prefix that it considers able to affect the original. A prefix is in that group when it returns `bool`, or when any injected parameter other than `__instance`, `__state` and `__originalMethod` is `ref`, `out` or of a reference type. It is a check of the signature, not of what the code does.

- A `void` prefix that takes a `Pawn` argument is skipped when another mod's prefix returned `false`.
- A `void` prefix with only value-type arguments, or none, always runs.
- Postfixes and finalizers still run.

So: return `false` only when you replace the behaviour, and only after testing that the case is yours.

```csharp
// [1.7] target: bool RestUtility.IsValidBedFor(Thing bedThing, Pawn sleeper, ...)
static bool Prefix(Thing bedThing, Pawn sleeper, ref bool __result)
{
    if (!(bedThing is Building_Bed bed) || !IsMine(bed)) return true;   // not my case: vanilla and other mods decide
    __result = sleeper != null && sleeper.IsColonist;
    return false;
}
```

### A full replacement is the most expensive patch

A prefix that returns `false` on every path replaces the vanilla method for every pawn and every thing, whether or not the mod has anything to do with them. Seen on a guest mod that replaced two vanilla methods this way [bench-01, gero-03]:

- The copy runs for the whole map. The replacement of the random-interaction method ran 538 to 741 times per 30,000 ticks at 23 to 52 µs per call, for 7 humanlike pawns of which 4 were visitors; the other replacement cost 1.6 to 3.9 ms per call. No vanilla baseline was measured on the same calls, so the extra cost over vanilla is not known.
- The copy freezes vanilla at the version it was written for. That replacement has no trace of the branch the game runs inside the method when Anomaly is active: with the mod loaded, that branch never runs, for any pawn. Read in both codes, not measured.
- Every later prefix that Harmony considers able to affect the original is skipped as well (see above).

Rule: keep vanilla and add your case in a postfix. When the vanilla result has to be replaced, gate the prefix on your own case with the cheapest test, and let every other call return `true`. After each game update, read the vanilla method again: a replacement does not inherit what the game adds.

```csharp
// Target [1.7]: private bool Pawn_InteractionsTracker.TryInteractRandomly()
// Before: the copy runs for every pawn, and vanilla's own branches never run again
static bool Prefix(Pawn ___pawn, ref bool __result) { __result = MyCopyOfVanilla(___pawn); return false; }
// After [any]: vanilla first, with all its branches; the patch only adds its own case
static void Postfix(Pawn ___pawn, ref bool __result)
{
    if (__result || !HasGuests(___pawn.MapHeld)) return;
    __result = TryInteractWithGuest(___pawn);
}
```

## Injected parameters

- `__instance`, `__result`, `__state`, `__args`, `___privateField` (three underscores), arguments by their original name or `__0`, `__1`. [web-09]
- Harmony 3 checks the types when the patch is installed and rejects a mismatch: `__instance` declared as an unrelated class, `__result` of another type, `ref` added to a parameter that is not `ref` in the original. The patch is refused; patches already on the method stay. [web-09, social-03, social-05]
- `__instance` must be the type that declares the method, or one of its base types. Re-check it after every copy and paste. [social-05]
- `[HarmonyUncheckedReferenceBinding]` turns the check off for one patch. Installing then proves nothing about safety. Do not use it to silence an error. [web-09]
- `__args` costs more than typed arguments. Type checks and transpilers cost nothing per call. The documentation gives no per-call figure for a prefix or postfix: measure. [web-09]
- `__state` shared by a prefix and a postfix: both must be in the same class. [web-09]

```csharp
// Target [1.7]: float ThoughtHandler.MoodOffsetOfGroup(Thought group)
// Before: __instance type copied from another patch and an extra ref; Harmony 3 rejects the patch
static void Postfix(Pawn_NeedsTracker __instance, ref Thought group, ref float __result) { }
// After: declaring type for __instance, parameters exactly as in the original
static void Postfix(ThoughtHandler __instance, Thought group, ref float __result) { }
```

## Targets

- Public method: `[HarmonyPatch(typeof(ThoughtHandler), nameof(ThoughtHandler.MoodOffsetOfGroup))]`. The compiler then catches a rename. [audit]
- Non-public method or overloads: `AccessTools.Method(type, "Name", new[] { typeof(...) })`, test the result for `null`, log a clear message, and skip the patch. [web-11, audit]
- A method that returns `IEnumerable<T>` and uses `yield`: patch the public method with a pass-through postfix, never the compiler-generated `MoveNext`. Generated names and their IL change between builds. [social-03, web-09]
- A method of a generic class: avoid it on 1.7, see Unverified in `version-changes.md`. Patch a non-generic caller or base method. [social-04]
- A very small method may be inlined into its callers; a patch then has no effect there. Patch a caller that is not inlined. Whether 1.7 recompiles such callers is not documented. [web-09, web-11]
- Static constructors cannot be patched usefully. `base.Method()` inside a patch calls the base of the patch class, not of the patched class: use a reverse patch. [web-09]
- A method that runs during loading may already have run when you patch it: move the bootstrap earlier. [web-11]

```csharp
// [1.7] non-public target: explicit argument types, null check, clear message
MethodInfo target = AccessTools.Method(typeof(Pawn_HealthTracker), "MakeDowned",
    new[] { typeof(DamageInfo?), typeof(Hediff) });
if (target == null) { Log.Error("[MyMod] Pawn_HealthTracker.MakeDowned not found, patch skipped"); return; }
harmony.Patch(target, postfix: new HarmonyMethod(typeof(Bootstrap), nameof(AfterDowned)));
```

```csharp
// [any] pass-through postfix: the vanilla enumeration runs once, lazily
static IEnumerable<Gizmo> Postfix(IEnumerable<Gizmo> gizmos, Building __instance)
{
    foreach (Gizmo g in gizmos) yield return g;
    if (__instance.Faction == Faction.OfPlayer) yield return MyGizmoFor(__instance);
}
```

## Order between mods

- Load order is not execution order. Use `[HarmonyPriority(Priority.Low)]`, `[HarmonyBefore("other.id")]`, `[HarmonyAfter("other.id")]` with the other mod's Harmony id. Default priority is `Priority.Normal` (400); values run from `Priority.Last` (0) to `Priority.First` (800). [web-09, gero-03]
- Never rely on the order of methods or attributes in your file. [web-09]

## Transpilers

- Change as little as possible. Find the place by a distinctive instruction, never by a fixed offset or a local variable number. [web-09, social-05]
- Fail loudly when the pattern is not found, instead of patching the wrong place. [web-09]
- Keep the stack balanced. Replacing a conditional branch by an unconditional one leaves two values on the stack: pop them. 1.7 rejects what 1.6 tolerated. [social-05]
- A jump to a label that was never placed is rejected and the error names your transpiler. [web-09, web-10]
- Never compare a method's IL with a copy taken from another game version. [social-05]
- Re-read the target's return type and parameters on the version you ship for: a transpiler written for another signature leaves a value on the stack. [social-05]
- The example in Harmony's own documentation uses IL from an old RimWorld version: do not copy it. [web-09]

```csharp
// [1.7] wrap one call: find it by what it calls, throw if it is gone
static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
{
    MethodInfo ticksGame = AccessTools.PropertyGetter(typeof(TickManager), nameof(TickManager.TicksGame));
    return new CodeMatcher(instructions)
        .MatchStartForward(new CodeMatch(ci => ci.Calls(ticksGame)))
        .ThrowIfInvalid("[MyMod] TicksGame call not found in the target")
        .Advance(1)
        .InsertAndAdvance(CodeInstruction.Call(typeof(Patch_Transpiler), nameof(Adjust)))
        .InstructionEnumeration();
}

static int Adjust(int ticks) => ticks;
```

## How patches are installed on 1.7

- Since Harmony mod 3.0.2.0, patches are installed by replacing the method body through the game's runtime, with a classic detour as fallback. The mod logs which provider is active. [web-10, gero-03]
- `-harmony-detours` on the command line, or `HARMONY_DETOURS=1`, forces classic detours. Use it to tell a Harmony problem from a problem in your patch. [web-10, gero-03]
- Patch installation has a cost at load: a regression in rc.2 made 4,863 patched methods take 55 s, fixed in rc.3 (4.9 s). Few targeted patches load faster than mass transpilers. [social-04]

## Diagnostics

| Tool | What it gives | Source |
|---|---|---|
| `Logs/harmony.log.txt` in the data folder | Harmony's own log, when it has something to write | web-10, gero-03 |
| `Harmony.DEBUG = true`, `[HarmonyDebug]` on a patch class, or `HARMONY_DEBUG=1` | detailed log of what is patched and the generated IL | web-11, gero-03 |
| `HARMONY_LOG_FILE`, `HARMONY_NO_LOG` | move or disable that log | web-10, gero-03 |
| Stack traces in `Player.log` | name the owner of the Harmony patches involved | web-10 |
| Frame Profiler, "Assemblies" dialog | instruments each Harmony patch of your mod separately | web-02 |
| `Harmony.GetPatchInfo(method)` | lists who patches a method | gero-03 |
| `Harmony.GetAllPatchedMethods()`, then `GetPatchInfo` on each | every patch with its owner and its patch method: how a bench finds the patch methods of one mod | gero-03, bench-01 |

A patch that seems to do nothing: check the log for a rejected patch, then inlining, then whether the method already ran before the patch was installed. [web-11]

Timing a patch: its measured time is its own code plus whatever it triggers, and under one microsecond per call the instrument dominates. A timing prefix that is `void` and takes no reference-type argument keeps running when another mod's prefix returns `false`. Method and figures: `benchmarking.md`. [bench-01, gero-03]

## From Harmony 2 to Harmony 3: checklist

1. `PatchAll()` becomes `PatchAll(typeof(MyMod).Assembly)`; same for the category overloads. [web-09, gero-03]
2. Every `__instance`, `__result` and `ref` checked against the real signature. [web-09, social-03, social-05]
3. Every transpiler re-tested: stack balance, labels, pattern still found. [social-05, web-09]
4. A `ref object` bound to a value-type argument now writes the argument back and needs the exact type. `__args` is refreshed for each patch. [web-09, web-10]
5. No bundled `0Harmony.dll` or MonoMod. [social-05, web-11]
6. Postfixes are skipped when an exception escapes: move must-run code to a finalizer. [web-09]
7. Patches wrapped so that one failure does not stop the rest. [social-05, gero-03]
