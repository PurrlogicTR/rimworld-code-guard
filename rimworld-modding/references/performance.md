# Performance: how the game ticks and where mod code costs

Checked on game build 1.7.5021. Source ids: `sources.md`. `gero-03` means "read in the 1.7 game code". Nothing here was profiled in a running game: use the numbers to reason, and the Frame Profiler to decide.

What the 1.7 runtime changes: the engine and the JIT are new, the game's tick code is the same as in 1.6. Rules about how often your code runs still hold. Rules about how much one LINQ call or one allocation costs come from the Mono era and were not re-measured on CoreCLR by any source. [web-02, social-12, gero-03]

## The budget

| Speed | Ticks per second | Source |
|---|---|---|
| x1 | 60 | social-07, gero-03 |
| x2 | 180 | social-07, gero-03 |
| x3 | 360 (more when nothing is happening or no map is loaded) | social-07, gero-03 |
| x4 (dev mode) | 900 | social-07, gero-03 |

- For 60 FPS at x3, one tick of the whole game must average under 2.78 ms. [social-07]
- A cost in the tick weighs more than the same cost per frame: at x3 the tick runs six times per frame. [social-07]
- Stable ticks but stuttering frames: look at the maximum (spikes). Low ticks and frames: look at the average. [social-07]

## How things tick

Read in the code [gero-03], consistent with Ludeon's 1.6 primer [web-04]:

| Def `tickerType` | The thing gets | Its comps get | How often |
|---|---|---|---|
| `Never` | nothing | nothing | - |
| `Normal` | `Tick()` | `CompTick()` | every tick |
| `Normal` | `TickInterval(int delta)` | `CompTickInterval(int delta)` | every 1 to 15 ticks, `delta` = ticks since the last call |
| `Rare` | `TickRare()` | `CompTickRare()` | every 250 ticks |
| `Long` | `TickLong()` | `CompTickLong()` | every 2,000 ticks |

- `TickInterval` and `CompTickInterval` exist only for `Normal` things. On a `Rare` or `Long` thing they are never called.
- The interval of a `Normal` thing is `UpdateRateTicks`, kept between `MinTickIntervalRate` (1) and `MaxTickIntervalRate` (15). By default it is 15 for a thing that is not on the displayed map or not in view, and small (zoom level plus one) for a thing on screen. Animals always use 15. All three are overridable.
- `Rare` and `Long` things are already spread over time by the engine: each thing falls on its own tick. There is nothing to stagger yourself.
- Pawns are `Normal`. A pawn also calls its own `TickRare()` every 250 ticks, so comps on pawns do receive `CompTickRare()`.
- A thing held in a container that ticks is ticked by it. A holder can opt out with `IThingHolderTickable.ShouldTickContents`. [web-04, gero-03]
- `Tick()` and `TickInterval(int)` are `protected` on things: `protected override void Tick()`.
- A thing class that does not derive from `ThingWithComps` and whose Def is `Rare` or `Long` must override `TickRare()` or `TickLong()`: the base versions throw.

Hediffs [gero-03]:

- Every pawn ticks every hediff on every tick: `Hediff.Tick()`, then `HediffComp.CompPostTick(ref float severityAdjustment)`.
- At the pawn's interval it calls `Hediff.TickInterval(int delta)`, then `HediffComp.CompPostTickInterval(ref float severityAdjustment, int delta)`.
- After each pass the engine removes every hediff whose `ShouldRemove` is true: severity at zero or below, or a comp whose `CompShouldRemove` returns true.
- The engine iterates over a copy, so a hediff may remove itself during its tick. The designed way is still `CompShouldRemove`.
- A hediff whose tick throws is logged and removed by the engine.

Components [gero-03]:

- `GameComponentTick()`, `MapComponentTick()` and `WorldComponentTick()` run on every tick. Each call is guarded: an exception is logged on every tick it happens.

## Where to put the work

| Need | Put it in | Cost |
|---|---|---|
| A value derived from other state | compute it when read, cache it, invalidate on the event that changes it | none per tick |
| A slow effect on a building or item | `tickerType` `Rare` and `CompTickRare()` | every 250 ticks |
| A very slow effect | `tickerType` `Long` and `CompTickLong()` | every 2,000 ticks |
| A continuous rate on a `Normal` thing (charge, decay) | `CompTickInterval(int delta)`, scaled by `delta` | 4 to 60 times per second at x1 |
| Something that must not miss a tick | `CompTick()` | 60 times per second at x1, 360 at x3 |
| A hediff effect | `CompPostTickInterval(ref float, int delta)` | the pawn's interval |
| Bookkeeping over all pawns | `GameComponentTick()` with staggering | every tick: keep the idle path trivial |

Changing a Def's `tickerType` changes which methods all of its comps receive: a thing switched from `Rare` to `Normal` no longer gets `CompTickRare()`. Before patching the `tickerType` of a Def you do not own, read what its other comps use. [gero-03]

## Rules with examples

**Scale by `delta`, and use the delta-aware interval test.** `IsHashIntervalTick(interval, delta)` is true when the window was crossed during the last `delta` ticks; the one-argument form is only exact when called every tick. The game's own hediff code uses the two-argument form. [web-04, audit, gero-03]

```csharp
// Before: fixed step, wrong overload inside an interval method
public override void CompTickInterval(int delta)
{ if (parent.IsHashIntervalTick(250)) charge += 0.01f; }
// After [1.6+]
public override void CompTickInterval(int delta)
{ charge += 0.01f / 250f * delta; if (parent.IsHashIntervalTick(250, delta)) Refresh(); }
```

**Stagger periodic work in components.** `TicksGame % 2500 == 0` is the game hour: many mods pick it, and all of them land on the same tick. Per pawn, `pawn.IsHashIntervalTick(n)` gives each pawn its own tick. For one global job, add an offset of your own or process one slice of the list per pass. [social-12, audit]

```csharp
// Before: every pawn, every mod, on the same tick, and a new list each time
if (Find.TickManager.TicksGame % 2500 != 0) return;
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned.ToList()) UpdatePawn(p);
// After [any]: each pawn on its own tick (UpdatePawn must not ask PawnsFinder again)
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned)
    if (p.IsHashIntervalTick(2500)) UpdatePawn(p);
```

The `PawnsFinder` lists are shared: several getters refill and return one static list. Do not keep the list, do not modify it, and do not call the getter again while you iterate it. [gero-03]

**Look things up once.** [web-04, social-08, social-09, audit, gero-03]

- `GetComp<T>()` in 1.7: no comps, immediate; fewer than three comps, a direct test; otherwise a table by exact type. A comp found by its exact type is fast. An absent comp is fast only when `T` is `sealed`; otherwise the whole list is scanned. A comp requested by a base type is scanned for too. So: declare comp classes `sealed`, request the exact type, and keep the result in a field.
- `map.GetComponent<T>()`, `Current.Game.GetComponent<T>()` and `Find.World.GetComponent<T>()` scan the component list on every call.
- `TryGetComp<T>()` on a hediff scans the hediff's comps without a table.
- `DefDatabase<T>.GetNamed("x")` is a lookup by string on every call: use a `[DefOf]` class.

```csharp
// Before: lookup on every tick
public override void CompTick() { if (parent.GetComp<CompPowerTrader>().PowerOn) Work(); }
// After [1.6+]: fetched once, null-checked
private CompPowerTrader power;
public override void PostSpawnSetup(bool respawningAfterLoad) { power = parent.GetComp<CompPowerTrader>(); }
public override void CompTick() { if (power != null && power.PowerOn) Work(); }
```

```csharp
// [any] map component reached from a hot patch: remember the last map instead of scanning each time
private static Map lastMap;
private static MapComponent_Beds lastComp;

public static MapComponent_Beds Get(Map map)
{
    if (map == null) return null;
    if (lastMap != map) { lastMap = map; lastComp = map.GetComponent<MapComponent_Beds>(); }
    return lastComp;
}

public override void MapRemoved() { if (lastMap == map) { lastMap = null; lastComp = null; } }
```

A game component can keep itself in a static field assigned in its constructor: a new instance is created for each game, so the field is never stale. [audit, gero-03]

**No LINQ and no per-item allocation in a tick or a hot patch.** Update in place, remove backwards. Mono-era rule; on 1.7 the profiler's allocation view and GC marks tell you whether it matters for your case. [web-02, social-12, audit]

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

**End a hediff by its own signal.** [audit, gero-03]

```csharp
// [1.6+] the engine removes the hediff after the pass
public override bool CompShouldRemove => remainingDays <= 0f;

public override void CompPostTickInterval(ref float severityAdjustment, int delta)
{
    remainingDays -= delta / 60000f;
    if (Pawn.IsHashIntervalTick(250, delta)) severityAdjustment -= 0.01f;
}
```

**Build UI data when it changes.** On 1.7 the window code still runs at least twice per frame (a layout pass and a draw pass) and again for each input event. LINQ, sorting and `Translate()` inside `DoWindowContents` repeat at that rate while the window is open; an always-visible overlay pays it all the time. [social-12, audit, gero-03]

```csharp
// [any] rebuild on open or on change, draw from the cached fields
public override void PreOpen() { base.PreOpen(); Rebuild(); }

void Rebuild()
{
    title = "MyMod_Title".Translate();
    rows = new List<string>();
    foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned) rows.Add(p.LabelShortCap);
}
```

## Errors are a performance problem

Read in the code [gero-03], matching three independent reports [social-11, social-12]:

- Each thing's tick is guarded. Outside dev mode a failing thing is reported once and then keeps failing silently every tick; in dev mode it is reported every time.
- A component tick that throws is logged on every tick.
- The in-game log stops recording after 10,000 messages. Everything after that is invisible, including the error you are looking for.
- The cost of a repeating error is the exception and the log write, not your logic.

So: validate loaded data once (`PostLoadInit`, spawn), remove or disable the faulty entry after the first failure, and use `Log.ErrorOnce(text, key)` with a fixed key. Expensive work that failed (a quest generation, a map search) must back off instead of retrying on every interval. [social-11, social-12]

## Caches

- Every cache needs a key, an event that invalidates it, and a cleanup when the map or the game goes away. [social-08, audit]
- Static state survives when the player loads another save in the same session: reset it in `StartedNewGame` and `LoadedGame`, or re-create it in the component constructor. [social-05, audit]
- A cached pawn stat must be invalidated when gear or hediffs change. [social-09]
- Never draw random numbers in code that runs outside the tick (stat parts, drawing): results become unstable and multiplayer desyncs. [audit]

## Hot spots other authors found

Methods that performance mods chose to patch on 1.6, as hints of where vanilla is already expensive. None is a measurement, and none was re-checked on 1.7. [social-07, social-08, social-09]

- Work scanning: a `WorkGiver_Scanner` should return a narrow `PotentialWorkThingRequest`, or its own maintained list from `PotentialWorkThingsGlobal`. Scanning every building of the map is the classic mistake.
- `GetComp`, stats (`GetStatValue`), `DefDatabase.GetNamed`, reflection at run time, hauling and bill work givers, closest-thing searches, listers.
- Ticking hediffs and genes in bulk: one custom xenotype with many ticking genes cost a visible share of the tick. [social-12]
- Pathfinding: submit a `PathRequest` and read the result later; avoid synchronous path queries in hot code. [web-04]

## Measuring on 1.7

Frame Profiler, built in [web-02]:

1. Dev mode, then Actions/tools, General, Frame Profiler.
2. Open the Assemblies dialog and add your mod's DLL; its Harmony patches can be instrumented one by one.
3. Play a late-game save at x3. Read the flame chart, then the Alloc view. Red marks under a frame are garbage collections: many of them mean too much allocation per frame.
4. Filters use `Assembly!Namespace.Type.Method` with `*` and `?`. The option "Auto-mute trivial scopes" hides methods under one microsecond, because measuring them costs more than they do.
5. In code, wrap a section with `using (FrameProfiler.Scope("MyMod.Update")) { ... }` (namespace `Waylith.Profiling`, assembly `Waylith`). [gero-03]

Dubs Performance Analyzer also runs on 1.7. An `Analyzer.xml` at the mod root adds a permanent profiling tab: remove it before release. A method that throws while profiled reports a wrong time. [social-07]

Compare before and after on the same save, same speed, same zoom. One run is not a measurement.

## Threads

`Waylith.Jobs` replaces Unity Jobs and Burst. `WaylithJobRuntime` offers `Run`, `For`, `Schedule`, `ScheduleFor`, `Complete` and `IsCompleted`; scheduled jobs run on worker threads (cores minus one) and return an integer id; `Complete(id)` blocks the caller. [web-02, gero-03]

No source says which game APIs are safe off the main thread. Treat game state as main-thread only, hand plain data to a job, and apply the result on the main thread. Assets must be loaded on the main thread. [gero-03]
