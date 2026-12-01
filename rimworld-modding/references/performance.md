# Performance: how the game ticks and where mod code costs

Checked on game build 1.7.5021. Source ids: `sources.md`. `gero-03` means "read in the 1.7 game code". `bench-01` and `bench-02` mean "measured in a running game", on two small scenarios: a guest mod with 3 colonists and 4 visitors, a settlement mod with 8 settlements on the world map. Nothing else here was profiled: use the numbers to reason, and a measurement to decide. How to measure: `benchmarking.md`.

What the 1.7 runtime changes: the engine and the JIT are new, the game's tick code is the same as in 1.6. Rules about how often your code runs still hold. Rules about how much one LINQ call or one allocation costs come from the Mono era and were not re-measured on CoreCLR by any source. The bench did not settle it either: the two methods it stripped of LINQ and of a delegate sat under its instrument floor. [web-02, social-12, gero-03, bench-01]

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
- A tick is small. In the two bench scenarios the whole game averaged 0.45 ms and 0.23 ms per tick, so a single call of 3 ms is more than a whole tick's budget at x3. [bench-01, bench-02]
- A spike is found tick by tick, not in the mean or the p99: see "Judge a spike on its own ticks" in `benchmarking.md`. [bench-02]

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

The world [gero-03, bench-02]:

- On every tick the game ticks its world pawns, its factions, every world object, the world path grid, then every `WorldComponent`.
- A world object gets `Tick()` on every tick, and `TickInterval(int delta)` every 15 ticks, or every tick while the world view is selected. Both are `protected virtual`; the base versions call `CompTick()` and `CompTickInterval(int delta)` on each `WorldObjectComp`.
- So a `CompTick()` on a world object runs on every tick, for every object that carries the comp, whatever the screen shows. Measured over 125,000 ticks: 8 settlements with 3 comps each made 3,000,000 `CompTick()` calls, against 66,667 `TickInterval` calls for the 8 objects.
- Round ticks are not free on the world side. On the tick where `TicksGame % 60000 == 0` in the bench save, the world tick took 18.2 ms on the first day of the session and 8.1 ms on the second, of which the measured mod took 0.6 ms and 0.02 ms. The rest is the game's own work; the bench did not break it down.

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
| A slow effect on a world object | `TickInterval(int delta)` on the object, or `CompTickInterval(int delta)` on its comp | every 15 ticks |
| A daily or weekly block for one owner (a faction, the world) | a component that runs it as steps, one per tick, off the round ticks | one step per tick |

Changing a Def's `tickerType` changes which methods all of its comps receive: a thing switched from `Rare` to `Normal` no longer gets `CompTickRare()`. Before patching the `tickerType` of a Def you do not own, read what its other comps use. [gero-03]

## Entry points that are not ticks

The game also calls mod classes from its AI and its interface. Before writing the body of such an override, read who calls it and how often: its first lines run for every caller, not only for the pawns your mod cares about. Frequencies were read in the code [gero-03]. Counts come from the guest scenario: 30,000 ticks, 7 humanlike pawns with a mood (3 colonists, 4 visitors), 2 lords [bench-01].

| Override | The game calls it | Measured |
|---|---|---|
| `ThoughtWorker.CurrentStateInternal(Pawn p)` | for every pawn that has a mood, every 150 ticks, once per situational thought Def; again when the pawn's thoughts are marked dirty | 4,200 calls for 3 workers (7 pawns, 200 passes), 3.6 to 4.1 µs each |
| `ThoughtWorker.CurrentSocialStateInternal(Pawn p, Pawn otherPawn)` | per pair of pawns whose opinion is asked, at most once per 100 ticks | not measured |
| `Trigger.ActivateOn(Lord lord, TriggerSignal signal)` | on every tick, for each trigger of each transition that leaves the lord's current toil; again on every other signal | about 60,200 calls per trigger class |
| `ThinkNode.TryIssueJobPackage(Pawn pawn, JobIssueParams jobParams)` | on each job search that reaches the node | 137 to 143 searches by the 4 visitors, 0.27 to 0.42 ms each for the whole subtree |
| `ThinkNode_JobGiver.TryGiveJob(Pawn pawn)` | when a job search reaches the giver | a joy giver node: 7 calls, 2.0 to 4.5 ms each |
| `ThinkNode.GetPriority(Pawn pawn)` | for each child of a priority sorter, on each pass | 137 to 157 calls per node |
| `JoyGiver.GetChance(Pawn pawn)` | for every `JoyGiverDef`, on each joy search | 177 calls for one giver |
| `WorkGiver.ShouldSkip(Pawn pawn, bool forced = false)` | per work giver, on each job search of a pawn assigned to that work | 106 calls per giver |
| `Alert.GetReport()` | each alert once every 24 frames; again when the alert is clicked or its tooltip is drawn | 9 calls at 0.23 ms each: the bench renders few frames |

- Start each of them with the cheapest test that tells the call is not for you (a field, a flag, a faction), before any lookup or scan. A scan placed lower repeats at that rate for every pawn that passes the test.
- Rare does not mean cheap. The visitors searched for a job once every 860 ticks each, and one kind of search cost more than a whole tick's budget at x3. These calls were the mod's first cost, ahead of every tick and every patch.
- This table is not complete: for any other override of a game class, find its callers in the decompiled game before you fill it.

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

**Split a large periodic block into steps.** Staggering by pawn does not help a sequential block that belongs to one owner: a faction's daily accounts, a weekly report. Run it as a sequence instead: one step per tick, in the original order, one list item per tick for its loops. Measured on a settlement mod whose world component did all its daily work when `TicksGame % 60000 == 0`, then in about 16 steps [bench-02]:

| That tick, three launches each | Whole tick | Mod, worst single tick | Mod, 65 ticks around it |
|---|---|---|---|
| Before, first day of the session | 39.3 ± 1.5 ms | 19.6 ± 1.1 ms | 20.2 ± 1.2 ms |
| After, first day of the session | 19.7 ± 0.04 ms | 1.0 ± 0.2 ms | 2.9 ± 0.3 ms |
| Before, second day | 7.9 ± 0.9 ms | 0.30 ± 0.01 ms | 1.0 ± 0.1 ms |
| After, second day | 8.4 ± 0.3 ms | 0.05 ± 0.01 ms | 0.8 ± 0.1 ms |

- The gain is on the first day of a session. On the second day the block was already cheap, so there was nothing left to win.
- The mod's total over the window also fell, from 20.2 to 2.9 ms, which a spread alone cannot explain. The launches were not seeded, one call that creates a random event (10.7 and 11.8 ms in two diagnostic launches) fell on different days in different launches, and a first-call cost of several ms was absent from the patched build without a proven reason. Quote the worst tick, not a total saving.
- What remains on that tick is almost all the game's own world tick: 18.2 of the 19.7 ms. Mean, p99 and maximum of the whole run did not move.

```csharp
// Before: the whole daily block on one round tick
public override void WorldComponentTick()
{ if (Find.TickManager.TicksGame % 60000 == 0) { CheckCaravans(); UpdateStats(); foreach (Settlement s in settlements) Pay(s); } }
// After [any]: same order, one step per tick, one settlement per tick, off the round tick
public override void WorldComponentTick()
{
    int step = (Find.TickManager.TicksGame + 60000 - DailyOffset) % 60000;
    if (step == 0) CheckCaravans();
    else if (step == 1) UpdateStats();
    else if (step - 2 < settlements.Count) Pay(settlements[step - 2]);
}
```

- The offset was not part of the measured fix, which kept its first step on the round tick: it follows from what the game already does there (see "The world" above).
- A list that changes between two steps skips an item or handles it twice that day. Decide which one is acceptable, or freeze the list at the first step and save it.
- Splitting changes when the shared `Rand` stream is read, so random outcomes move even with the order kept. A step that must keep its own stream gets its own `Rand.PushState(seed)` and `Rand.PopState()`. [gero-03]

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

## Hot patch targets and who calls them

Methods that the game calls from many places. A patch on one of them runs for every caller, every pawn and every thing, so its body must begin with a test that most calls fail. The third column counts the lines of game code that call a method of that name, all overloads together [gero-03]. Calls per tick were measured in the guest scenario, on the overload the mod patched: 3 colonists, 4 visitors, 56 pawns on the map [bench-01].

| Method | Who calls it | Lines that call it | Calls per tick, small colony |
|---|---|---|---|
| `ForbidUtility.IsForbidden`, three overloads | every "may this pawn touch this" test: hauling, eating, bills, joy; the pawn overload starts with `CaresAboutForbidden` | 225 | 0.7 |
| `ForbidUtility.CaresAboutForbidden(Pawn pawn, bool cellTarget, bool bypassDraftedCheck = false)` | the forbid tests above | 6 | 2.4 |
| `ForbidUtility.InAllowedArea(this IntVec3 c, Pawn forPawn)` | per candidate cell when a shooter picks a position, per candidate in hauling, inside the cell overload of `IsForbidden` | 12 | 1.5 |
| `ThingFilter.Allows(ThingDef def)` | first step of `Allows(Thing t)`; storage (`StorageSettings.AllowedToAccept`, 23 lines), bills, policies | about 75 | 0.2 |
| `Reachability.CanReach(...)`, also through the pawn extension | job searches, float menus, AI | about 330 | 1.0 |
| `Building_Door.PawnCanOpen(Pawn p)` | path following and path costs, per door | 16 | 0.9 |
| `Pawn_Ownership.OwnedBed` | bed search, room thoughts, interface | 27 | 0.14 |
| `Pawn_HealthTracker.CheckForStateChange(DamageInfo? dinfo, Hediff hediff)` | every hediff added, removed or changed, for every pawn | about 10 | none: no health change in the scenario |
| `Pawn_InteractionsTracker.TryInteractRandomly()`, private | each humanlike pawn on a map: a 60-tick test with a random draw, or every 91 ticks | 2 | 0.02 |

- Lines are not frequency: `CaresAboutForbidden` has 6 calling lines and was the most called of the list, because the forbid tests go through it.
- At this size the patches on the first seven were invisible: 0.14 to 0.5 µs per call, which is the instrument's floor, for about 7 calls per tick in total. What they weigh in a large colony was not measured. Do not quote a cost for them: count their calls on a late-game save. [bench-01]
- The table is a start, not a census: before patching any method, search the decompiled game for its callers and for the interval tests around them (`IsHashIntervalTick`, `TickInterval`, `NeedInterval`).

## Measuring on 1.7

Frame Profiler, built in [web-02]:

1. Dev mode, then Actions/tools, General, Frame Profiler.
2. Open the Assemblies dialog and add your mod's DLL; its Harmony patches can be instrumented one by one.
3. Play a late-game save at x3. Read the flame chart, then the Alloc view. Red marks under a frame are garbage collections: many of them mean too much allocation per frame.
4. Filters use `Assembly!Namespace.Type.Method` with `*` and `?`. The option "Auto-mute trivial scopes" hides methods under one microsecond, because measuring them costs more than they do.
5. In code, wrap a section with `using (FrameProfiler.Scope("MyMod.Update")) { ... }` (namespace `Waylith.Profiling`, assembly `Waylith`). [gero-03]

Dubs Performance Analyzer also runs on 1.7. An `Analyzer.xml` at the mod root adds a permanent profiling tab: remove it before release. A method that throws while profiled reports a wrong time. [social-07]

Compare before and after on the same save, same speed, same zoom. One run is not a measurement: three launches of one build on one save gave tick means about 4 % apart and different numbers of job searches. [bench-01]

Reading any profile, with the measurements behind each point in `benchmarking.md` [bench-01, bench-02]:

- Under one microsecond per call, a profiler measures itself: count the calls instead of ranking the times.
- A patch's time includes the lazy game caches it happens to refresh (wealth, room stats, regions).
- The first run of a periodic job in a session costs far more than the next ones: measure two cycles.
- A spike of one tick does not show in the mean or the p99: read the ticks around it.
- For a before/after number, launch each build at least three times and add a control build.
- Windows, alerts and overlays belong to the Frame Profiler in normal play: a bench that drives ticks renders few frames.

## Threads

`Waylith.Jobs` replaces Unity Jobs and Burst. `WaylithJobRuntime` offers `Run`, `For`, `Schedule`, `ScheduleFor`, `Complete` and `IsCompleted`; scheduled jobs run on worker threads (cores minus one) and return an integer id; `Complete(id)` blocks the caller. [web-02, gero-03]

No source says which game APIs are safe off the main thread. Treat game state as main-thread only, hand plain data to a job, and apply the result on the main thread. Assets must be loaded on the main thread. [gero-03]

Your code is not always on the main thread, even without a job of your own:

- Loading a save and generating a new game run inside an asynchronous long event, on a thread of their own. When a save loads, component constructors, `ExposeData`, `FinalizeInit` and `LoadedGame` run on it; when a new game starts, `FinalizeInit` and `StartedNewGame` do. `UnityData.IsInMainThread` tells where you are; `LongEventHandler.ExecuteWhenFinished` hands work to the main thread. Measured: a thread id taken in `LoadedGame` was never the id of the thread that ticks. [gero-03, bench-01]
- During play, patches and overrides are also called from other threads. In the guest scenario about 128,000 of 546,000 entry-point calls per launch, close to a quarter, came from a thread other than the one that ticks; in the settlement scenario, at most 205. The bench did not record which methods. A patch or an override that writes static state must not assume a single thread: test `UnityData.IsInMainThread` there while developing. [bench-01, bench-02]
