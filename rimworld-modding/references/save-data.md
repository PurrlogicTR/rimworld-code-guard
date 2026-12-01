# Save data: ExposeData and Scribe

Checked on game build 1.7.5021. Source ids: `sources.md`. `gero-03` means "read in the 1.7 game code". The save API is identical in 1.6.4850 and 1.7.5021: 17 save-related types compared, 99 methods and 56 fields with the same signatures, nothing added or removed. [gero-03]

## How it works

One method, `ExposeData()`, both writes and reads. The game calls it several times; `Scribe.mode` tells which pass is running. [web-12, gero-03]

| `Scribe.mode` | What happens | What you can rely on |
|---|---|---|
| `Saving` | values are written | everything is live |
| `LoadingVars` | values and owned objects are read | references are still `null`; other objects may not be loaded yet |
| `ResolvingCrossRefs` | references are resolved | references now point to their objects, or stay `null` |
| `PostLoadInit` | last pass | repair `null` collections, drop dead entries, rebuild caches |

Where the method lives:

| Your class | Method | Source |
|---|---|---|
| `ThingComp` | `PostExposeData()` | web-12, gero-03 |
| `HediffComp` | `CompExposeData()` | gero-03 |
| `Thing`, `Hediff` subclass | `ExposeData()`, call `base.ExposeData()` first | web-12 |
| `GameComponent`, `MapComponent`, `WorldComponent` | `ExposeData()` | web-12, gero-03 |
| Mod settings (`ModSettings`) | `ExposeData()`, read through `GetSettings<T>()` | gero-03 |
| Your own data class | implement `IExposable`, give it a parameterless constructor | social-11, gero-03 |

## Which Scribe

| Call | For | Behaviour read in the code | Source |
|---|---|---|---|
| `Scribe_Values.Look(ref x, "label", defaultValue)` | numbers, bools, strings, enums, small structs | A value equal to the default is not written. A missing node loads the default you pass. Used on a thing, a Def or an `IExposable`, it logs an error. | web-12, gero-03 |
| `Scribe_Defs.Look(ref def, "label")` | a Def | Writes the `defName`. Missing node: `null`, no message. Unknown `defName`: `null` and an error. | web-12, social-11, gero-03 |
| `Scribe_Deep.Look(ref obj, "label", ctorArgs)` | an object you own and that is saved nowhere else | The object must be `IExposable`. On load it is created through a constructor matching `ctorArgs` (none: the parameterless one, public or not). An exception while loading it is logged and the field becomes `null`. | web-12, social-11, gero-03 |
| `Scribe_References.Look(ref obj, "label")` | an object saved elsewhere (pawn, spawned thing, faction) | The object must be `ILoadReferenceable`. Only its id is written. A destroyed thing is written as `null` unless `saveDestroyedThings` is true. | web-12, social-11, gero-03 |
| `Scribe_Collections.Look(ref list, "label", LookMode.X)` | lists, hash sets, dictionaries, stacks, queues | Pass the mode of the elements. A missing node gives a `null` collection. | web-12, social-11, gero-03 |
| `Scribe_TargetInfo.Look(...)` | `LocalTargetInfo`, `TargetInfo`, `GlobalTargetInfo` | - | web-12 |

`LookMode` values: `Value`, `Deep`, `Reference`, `Def`, `LocalTargetInfo`, `TargetInfo`, `GlobalTargetInfo`, `BodyPart`, and `Undefined` (the game guesses, and logs an error when it cannot). Name the mode yourself. [gero-03]

## Rules

**One call per persistent field, unique label, real default.** A field you forget is lost on reload. Two calls with the same label in one `ExposeData` do not load back correctly. The default you pass must be the field's initial value: the game skips writing a value equal to it and returns it when the node is missing, so a wrong default changes the value on reload. [web-12, social-11, gero-03]

**Own it or reference it, never both.** Deep-saving something that is saved elsewhere duplicates it; referencing something saved nowhere loads as `null` with an unresolved-reference error. A pawn on a map or in the world is saved by the game: reference it. [web-12, social-11]

```csharp
// Before: a list of own objects saved as references loads as nulls or throws
Scribe_Collections.Look(ref rules, "rules", LookMode.Reference);
// After [any]
public class Rule : IExposable { public Rule() { } public void ExposeData() { /* fields */ } }
Scribe_Collections.Look(ref rules, "rules", LookMode.Deep);
if (Scribe.mode == LoadSaveMode.PostLoadInit) rules ??= new List<Rule>();
```

**Expect `null` and repair it in `PostLoadInit`.** A save made before the field existed has no node for it: collections come back `null`, Defs come back `null` without a message. A referenced pawn may have been discarded since: it comes back `null`, and stays in the collection as `null`. [social-11, audit, gero-03]

```csharp
// [any] references to pawns can die: prune after load
Scribe_Collections.Look(ref guests, "guests", LookMode.Reference);
if (Scribe.mode == LoadSaveMode.PostLoadInit)
{
    guests ??= new HashSet<Pawn>();
    guests.RemoveWhere(p => p == null);
}
```

**Validate loaded Defs once, not on every tick.** A `null` Def that a tick dereferences throws forever, once per interval. Drop the entry in `PostLoadInit` with one warning. [social-11, social-12]

```csharp
// [any] after Scribe_Collections.Look(ref rules, "rules", LookMode.Deep)
if (Scribe.mode == LoadSaveMode.PostLoadInit)
{
    rules ??= new List<Rule>();
    rules.RemoveAll(r => r == null || r.def == null);
}
```

**Dictionary with a `Reference` side: use the overload with working lists, and keep the lists as fields.** The plain four-argument overload logs an error when exactly one side is `Reference`. The two lists must survive between the loading passes: locals lose one side. A key that comes back `null` is skipped with an error. [web-12, audit, gero-03]

```csharp
// [any] keysWork and valuesWork are private fields of the class
Scribe_Collections.Look(ref byPawn, "byPawn", LookMode.Reference, LookMode.Deep, ref keysWork, ref valuesWork);
```

**Read references late.** Inside `ExposeData`, use a referenced object only in `PostLoadInit`. Remap anything that depends on other loaded objects (story, genes, other comps) there too, not in `LoadingVars`. [audit, gero-03]

**Save names, not numbers that depend on the mod list.** A Def's index and short hash change with the list and order of mods. Save the Def through `Scribe_Defs`, or its `defName`. [audit, gero-03]

**Do not rename or move a class that ends up in saves.** The save stores the class name of deep-saved objects. On load, an unknown class is an error, and the game falls back to the Def's class or the declared type: custom data is lost. This covers things, hediffs, comps and your own `IExposable` classes. Keep the old name, or keep a stub that converts. [gero-03]

**Never let `ExposeData` throw.** An exception while loading an owned object is logged and the object is dropped. [gero-03]

**Prune before saving what can grow.** Histories, logs and per-pawn records need a cap or a decay; a cap must not be silent. [audit]

## Components

Read in the code [gero-03], correcting an older wiki statement [web-12]:

- The game creates one instance of every non-abstract subclass of `GameComponent`, `MapComponent` and `WorldComponent` by itself. No XML registration.
- The constructor must take the owner: `(Game game)`, `(Map map)` or `(World world)`. `MapComponent` and `WorldComponent` pass it to `base(...)`. `GameComponent` has no such base constructor: declare `public MyComponent(Game game) { }`.
- On 1.7 the creation is guarded: a missing or throwing constructor is logged and the component is simply absent, so `GetComponent<T>()` returns `null` later. Keep constructors trivial.
- `FinalizeInit()` runs after loading or generation: put setup that needs other objects there. `WorldComponent.FinalizeInit(bool fromLoad)` takes a flag.
- `GameComponent.StartedNewGame()` and `LoadedGame()`, `MapComponent.MapGenerated()` and `MapRemoved()` are the other lifecycle hooks.
- Loading a save and generating a new game run inside an asynchronous long event, on a thread of their own. When a save loads, component constructors, `ExposeData`, `FinalizeInit` and `LoadedGame` run on that thread, not on the main one; when a new game starts, `FinalizeInit` and `StartedNewGame` do. Anything that needs the main thread (assets, the identity of the thread that ticks, interface objects) waits: `LongEventHandler.ExecuteWhenFinished(...)` queues it and the game runs it on the main thread when the event ends, or do it in the first `GameComponentUpdate`. Measured: a thread id recorded in `LoadedGame` was never the id of the thread that runs the ticks. [gero-03, bench-01]
- Components are saved with the game or map. A component class added in a mod update is missing from older saves: the game creates it fresh after loading, without calling its `ExposeData` for that load. Initialise fields where they are declared.
- A component whose saved data fails to load is dropped and created fresh the same way: its state is lost, with an error in the log.

```csharp
// [any]
public class GameComponent_Rules : GameComponent
{
    private List<Rule> rules = new List<Rule>();

    public GameComponent_Rules(Game game) { }

    public override void ExposeData()
    {
        Scribe_Collections.Look(ref rules, "rules", LookMode.Deep);
        if (Scribe.mode == LoadSaveMode.PostLoadInit) rules ??= new List<Rule>();
    }
}
```

```csharp
// Before: LoadedGame runs on the loading thread: wrong thread id, and ContentFinder logs an error and returns null there
public override void LoadedGame() { tickThreadId = Environment.CurrentManagedThreadId; icon = ContentFinder<Texture2D>.Get("MyMod/Icon"); }
// After [1.7]: queued; the game runs it on the main thread when loading ends (read in the code, not run)
public override void LoadedGame() { LongEventHandler.ExecuteWhenFinished(InitOnMainThread); }
void InitOnMainThread() { tickThreadId = Environment.CurrentManagedThreadId; icon = ContentFinder<Texture2D>.Get("MyMod/Icon"); }
```

## World pawns

`Find.WorldPawns.PassToWorld(pawn, PawnDiscardDecideMode.KeepForever)` keeps a pawn that left the map so that a reference to it survives. The modes are `Decide`, `KeepForever` and `Discard`. [audit, gero-03]

Read in the code [gero-03]:

- `PassToWorld` refuses a pawn that is spawned, and refuses a pawn that is already a world pawn: it logs an error and changes nothing. Calling it a second time with `Decide` does not release a pawn that is still in the world.
- A kept pawn is listed in `Find.WorldPawns.ForcefullyKeptPawns`. Removing it from that set hands it back to the normal cleanup.
- When the pawn leaves the world (back on a map), the game removes it from that set itself. Passing it to the world again later with `Decide` is then correct.

Rule: every `KeepForever` has a written exit for death, return and cancellation. A pawn kept forever and forgotten stays in the save for good. [audit]

```csharp
// [any]
Find.WorldPawns.PassToWorld(pawn, PawnDiscardDecideMode.KeepForever);   // keep
Find.WorldPawns.ForcefullyKeptPawns.Remove(pawn);                        // release while still in the world
```

## Static state

Statics are not part of a save and are not reset when the player loads another one in the same session. Reset them in `GameComponent.StartedNewGame()` and `LoadedGame()`, or rebuild them in the component constructor. A multiplayer port had to restore game static defaults explicitly on reload for the same reason. [social-05, audit]

## Testing saves

1. Save, quit to menu, load: compare the values.
2. Load a save made with the previous version of your mod.
3. Load with another mod list (Defs missing, different order).
4. Load save A, then save B without restarting.
5. Search the log for unresolved references and for errors that repeat. [social-11]
