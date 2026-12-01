# Bench method: a reproducible before/after on 1.7

Checked on game build 1.7.5021 rev1365. Source ids: `sources.md`. `bench-01` (a guest mod, 3 colonists and 4 visitors) and `bench-02` (a settlement mod, 8 settlements) are the two scenarios measured with this method on 2026-12-01; `gero-03` means "read in the 1.7 game code". The harness, its launch script and the raw CSV files are in a private repository: https://github.com/PurrlogicTR/rimworld-perfbench

The Frame Profiler answers "where does the time go while I play". A bench answers "did my change make it faster": the same ticks, replayed several times for each build, with one number per tick and one per method. Every figure below comes from small scenarios without a late-game save or a fight: use them to learn the method, not as costs to expect.

## Before you build one

**Check the mod's share first.** When the mod weighs less than the spread between two launches, no fix can show in the tick mean. Measured: a guest mod took 2.0 % of a 0.45 ms tick, launches of one build differed by about 4 %, and three micro-fixes left the tick where it was: 0.451 ± 0.017 ms before, 0.461 ± 0.012 ms after, 0.472 ms for the control. Then read the per-method table, or build a heavier scenario. [bench-01]

**Pick the fix from the method table, not from reading the code.** A fix written from a code review stopped a thought cache from recomputing on every call: the worker stayed at 3.6 to 4.1 µs per call before and 3.7 to 4.4 µs after, because the time was in the state it computes, not in the cache. The same review ranked first two patches on the game's most-called predicates: they measured under 0.3 µs per call at that colony size, and the real first item was a job search at 0.27 to 0.42 ms per call. [bench-01]

**Cover both kinds of cost.** Some costs grow with the colony (things, pawns, buildings); others are paid per event whatever its size. A small scenario only shows the second kind. [bench-01, bench-02]

## The method

**1. Prepare the scenario once, save it, measure from the save.**

- Launch with `-quicktest`, build the scenario in code, run a few thousand ticks so that it settles, save with `GameDataSaveLoader.SaveGame`, quit with `Root.Shutdown()`. Every measured launch loads that save, so every build starts from the same state.
- Reach the mod under test by Def name and type name (`DefDatabase<T>.GetNamedSilentFail`, `AccessTools.TypeByName`), never through a compile-time reference: one harness then serves the original, the control and the patched copy.
- Look for the mod's own test helpers before writing a generator: debug actions (`[DebugAction]` methods) and test utility classes often found a faction or place a building in one call. The settlement scenario (a faction and 8 settlements) was built by calling the mod's own test utility through reflection. No figure: the time saved was not measured. [bench-02]
- Switch the storyteller off with a prefix that skips `Storyteller.StorytellerTick()`, and force the incidents the scenario needs through `IncidentWorker.TryExecute` with `forced` parms. Otherwise every launch gets its own raids and visitors.

**2. Isolate the launch from the player's profile.** Pass `-savedatafolder=<bench folder>` and let the script write `Config/ModsConfig.xml` and `Config/Prefs.xml` there before each launch: Harmony, Core, the build under test, the harness, nothing else. The player's mod list, settings and saves are never read or written. In the Prefs: a window, no sound, `runInBackground`, `pauseOnLoad` off, an autosave interval longer than the run. Details of the argument: `project-setup.md`. [gero-03, bench-01]

```xml
<!-- <bench folder>/Config/ModsConfig.xml; package ids in lower case -->
<ModsConfigData>
  <version>1.7.5021 rev1365</version>
  <activeMods>
    <li>brrainz.harmony</li>
    <li>ludeon.rimworld</li>
    <li>author.targetmod</li>
    <li>author.bench</li>
  </activeMods>
  <knownExpansions />
</ModsConfigData>
```

**3. Drive the ticks yourself.** Keep the game paused and call `TickManager.DoSingleTick()` in a loop from `GameComponentUpdate`, for a fixed slice of real time per frame so that the window keeps responding. Run warm-up ticks first, then the measured ones. Frame pacing and game speed are out of the measurement; never move the camera, since zoom and view still set the tick interval of things. A launch is cheap: 30,000 ticks took 12 to 15 s, 125,000 ticks 26 to 32 s. [gero-03, bench-01, bench-02]

```csharp
// [1.7] the game stays paused; the component runs the ticks and times each one
public override void GameComponentUpdate()
{
    if (remaining == 0) return;
    if (mainThreadId == 0) mainThreadId = Environment.CurrentManagedThreadId;
    Find.TickManager.CurTimeSpeed = TimeSpeed.Paused;
    long frameEnd = Stopwatch.GetTimestamp() + Stopwatch.Frequency / 4;   // 250 ms of ticks per frame
    while (remaining > 0 && Stopwatch.GetTimestamp() < frameEnd)
    {
        long start = Stopwatch.GetTimestamp();
        Find.TickManager.DoSingleTick();
        tickTimes[done++] = Stopwatch.GetTimestamp() - start;
        remaining--;
    }
}
```

**4. Seed inside the frame, or not at all.**

- `Rand.Seed = x` on its own logs "Modifying the initial rand seed. Call PushState() first". [gero-03, bench-01]
- `Rand.PushState(seed)` without `PopState()` does not last: once per frame the game empties the random state stack, restores the previous state and logs "Random state stack is not empty. There were more calls to PushState than PopState. Fixing." [gero-03]
- Measured: the bench pushed a seed when the save was loaded and again when measuring started, and never popped it. That warning is in every launch log that was kept, twice per measured launch (15 logs of the settlement scenario; the guest scenario ran the same code, and its logs were overwritten). The measured ticks of both scenarios therefore ran unseeded. [bench-01, bench-02]
- What the code leaves alone is a pair inside one frame, around each driven tick. Compiled, never run: no launch was made with it, and whether such launches are identical is unknown.

```csharp
// [1.7] compiled, not run: pushed and popped around each tick, so the game finds an empty stack at the next frame
Rand.PushState(Gen.HashCombineInt(BenchSeed, Find.TickManager.TicksGame));
try { Find.TickManager.DoSingleTick(); }
finally { Rand.PopState(); }
```

**5. Write one row per tick, one row per method, one line per launch.**

- Per tick: total time, time inside the mod (outermost calls only), and the world tick apart when the mod lives on the world map. This file is the one that finds spikes.
- Per method: calls, total time and longest single call, for calls made inside ticks and outside them.
- Per launch: mean, median, p95, p99, maximum, the mod's share, allocated bytes and collections (`GC.GetTotalAllocatedBytes`, `GC.CollectionCount`), and a signature of the end state such as pawn counts, which shows when two launches took different courses.
- Instrument the places where the game calls into the mod: its Harmony patch methods (found through `Harmony.GetAllPatchedMethods()` and `Harmony.GetPatchInfo`), its overrides of game methods, its interface implementations, the generated bodies of its iterators and toil delegates. 411 and 952 entry points were instrumented this way; none failed. [bench-01, bench-02]

```csharp
// [1.7] timing wrapper put on each entry point: a prefix at Priority.First, a finalizer at Priority.Last
static void Enter(out long __state)
{
    if (Environment.CurrentManagedThreadId != mainThreadId) { Interlocked.Increment(ref offThreadCalls); __state = 0; return; }
    depth++;
    __state = Stopwatch.GetTimestamp();
}

static void Leave(MethodBase __originalMethod, long __state)
{
    if (__state == 0) return;
    long elapsed = Stopwatch.GetTimestamp() - __state;
    if (--depth == 0) modTimeThisTick += elapsed;
    Record(__originalMethod, elapsed);
}
```

**6. Take the main thread's identity in an update, never while loading.**

- `LoadedGame` runs on the loading thread (`save-data.md`). A profiler that recorded "the main thread" there labelled every call as off-thread: three launches reported 0.0000 ms for the mod and 530,000 to 553,000 off-thread calls. Their tick times were still valid; their per-method data was lost. [bench-01]
- Take it in `GameComponentUpdate`, as above, or ask the game: `UnityData.IsInMainThread`. [gero-03]
- Keep counting off-thread calls apart, without touching the counters. After the fix, about 128,000 of 546,000 calls per launch still came from other threads in the guest scenario, and at most 205 in the settlement scenario. [bench-01, bench-02]
- A column of zeros is a broken instrument, not a fast mod: read the summary after the first launch, before running the series.

**7. Compare three builds, the copies under their own package id.**

- Original: the mod as installed. Control: the mod rebuilt from the sources of the patched copy, without the fix. Patched: the control plus the fix.
- The control is needed as soon as the patched copy is not built exactly like the original: a decompiled mod, another compiler, other options. Measured: recompiling alone moved the mod's own time from 0.0091 ± 0.0004 to 0.0115 ms per tick, more than the fixes did (0.0107 ± 0.0007). Against the original the fixes look 18 % slower; against the control they are inside the noise. [bench-01]
- Give the copies their own `packageId` and name in `About.xml`, and change nothing else. The mod list then names exactly which build runs, and a copy can never load in place of the original. Control and patched copy may share one id: they are never installed together.
- Launch every build at least three times, the control included. Both controls here had one launch: enough to see that recompiling does not explain a gain, not enough to put a number on it. [bench-01, bench-02]

**8. Clean up after every launch, also when it fails.**

- A mod that is not on the Workshop must sit in the game's `Mods` folder: the script copies the harness and the copy there, refuses to overwrite a folder that already exists, moves them back out in a `finally` block, then checks that nothing of its own is left.
- Never delete in place: move the copies to a bench folder outside the game. A move tool that follows junctions must be told not to (`robocopy /MOVE /XJ`): modders often link their working folders into `Mods`.
- Kill the game after a timeout.
- `Logs/Player.log` stays in the default data folder even with `-savedatafolder`, so each launch overwrites the player's log. Back it up before the session, copy each launch's log next to its CSV files, restore the backup at the end. [gero-03, bench-01]
- Keep the bench's data folder, logs and removed copies out of version control.

## Reading the numbers

**Spread first.** Report mean ± standard deviation over the launches of each build; a difference inside the spread is noise. Three launches of one build on one save: tick mean 0.451 ± 0.017 ms, the mod's own time 0.0091 ± 0.0004 ms. [bench-01]

**Launches take different courses.** Same save, same build, three launches: 137, 143 and 138 job searches by the visitors, 56 or 57 pawns at the end. The control made 75 joy searches where every other launch made 7 or 8. The tick median went from 0.339 to 0.259 ms between two groups of launches: another course of events, not a gain. Compare call counts before times: a method that was called more is not slower. These launches were unseeded (step 4). [bench-01]

**Under one microsecond per call you measure the instrument.** A prefix, a finalizer and two timestamps cost about as much as a small method. Measured: one method read 0.21, 0.22 and 0.41 µs per call in three launches of the same build; between the original and its control, entries at that level moved by up to 30 % in either direction; a method whose delegate allocation had been removed read 0.36 to 0.46 µs after, against 0.21 to 0.41 µs before. In both scenarios 83 % to 100 % of the instrumented calls were under 1 µs, and they made 42 % to 100 % of the mod's summed time: the measured share of a mod is an upper bound. For such methods, count the calls and measure the caller. The wrapper was not calibrated on an empty method; the cheapest entry read 0.14 µs. [bench-01, bench-02]

**A patch's time includes what it triggers.** Inclusive time is the patch plus everything it calls, and that includes the game's lazy caches, refreshed by whoever reads them first. Measured: a postfix that only reads a few values came third in the mod's table, 36 ms over 4,650 calls. Read in the code: the wealth of a map is recounted when it is read more than 5,000 ticks after the last count; room stats and regions are rebuilt on demand in the same way. Without the mod, the next vanilla reader pays instead: nothing to fix in the patch. Before blaming a patch, compare with the same counter without the mod. Not measured: the split between the patch's own code and the recount, because those launches did not record the longest call. [bench-01, gero-03]

**Measure two cycles of anything periodic.** The first run of a code path in a session pays one-time costs. Measured on a daily block: 19.6 ± 1.1 ms on the first day change after loading, 0.30 ± 0.01 ms on the second, same build. The game's own world tick on those ticks: 18 ms, then 8 ms. With every method of two types instrumented, the first call of the daily production cost 7.0 ms and the second 0.6 ms. The 2,000 warm-up ticks did not help: they held no day change. So report the first cycle apart from the later ones, and size the run to hold two. The cause was not isolated: compiling code that runs for the first time and lazy initialisation are candidates, and in the patched build the cold cost was absent without a proven reason, while the control still paid it. [bench-02]

**Judge a spike on its own ticks.** One tick per game day is 1 tick in 60,000: the mean cannot see it, the p99 cannot either, and the maximum of the run usually belongs to another spike. [bench-02]

| 125,000 ticks, three launches each | Before | After |
|---|---|---|
| Tick mean | 0.232 ± 0.019 ms | 0.224 ± 0.003 ms |
| p99 | 1.16 ± 0.16 ms | 1.14 ± 0.05 ms |
| Maximum of the run | 49.0 ± 9.4 ms | 45.8 ± 3.9 ms |
| Day-change tick, first day | 39.3 ± 1.5 ms | 19.7 ± 0.04 ms |

- The period falls on the same tick index in every launch of one save with one warm-up length. Find that index once, where `TicksGame % period == 0`, then read each launch from 5 ticks before it to 60 ticks after.
- Report three numbers for the window: the worst tick, the mod's worst tick, the mod's total. The total tells a spread (same total, lower maximum) from a saving (lower total).
- List the other spikes of the per-tick file as well. After that fix the mod still had 24 to 28 ticks above 3 ms per launch, the worst at 11 to 13 ms, and 11 or 12 ticks above 15 ms belonged to the game alone.

**What a tick-driven bench does not see.**

- Interface and per-frame code: few frames are rendered while ticks are driven. An alert was evaluated 9 times in 30,000 ticks. Windows, alerts and overlays are for the Frame Profiler in normal play. [bench-01]
- Costs that grow with the colony, and fights: neither scenario had them.

## Recompiling a mod you do not have the sources of

Only for the control and the patched copy of someone else's mod, and for private use: keep the decompiled sources out of version control, never redistribute the copy, and read the mod's licence before keeping even a diff. For your own mod, build the three variants from your sources and skip this section.

1. Decompile with `ilspycmd -p -o <folder> -r "<game folder>" <mod>.dll`. Version 8.2 crashes on .NET 10 assemblies; 9.1.0.7988 works and runs on the .NET 8 runtime. Without `-r` the decompiler cannot resolve game types: 1,661 "Unknown result type" markers in 119 of 191 files and more than 500 compile errors; with it, no marker. [bench-01]
2. Find out how the mod was built. If the decompiled project contains an `IgnoresAccessChecksToAttribute` class and `[assembly: IgnoresAccessChecksTo("Assembly-CSharp")]`, the mod was compiled against a publicized game assembly: it reads private members and writes `public override` where the game says `protected`. Then compile against a publicized copy of `Assembly-CSharp.dll` (every type, method and field made public; a compile-time reference only, never loaded by the game) and keep the attribute: the recompiled copy ran with it, and running without it was not tried. If the attribute is absent, compile against the game's own assembly. Check each mod: of the two measured here, one was publicized and one was not. [bench-01, bench-02]
3. Compile with the recipe of `project-setup.md` ("Without the .NET 10 SDK"), plus `-unsafe` when the decompiled project asks for unsafe blocks, plus a reference to the DLL of every other mod it uses.
4. Repair by hand what the decompiler leaves, without changing behaviour. Seen with ILSpy 9.1 on these two mods: compiler-generated helpers written out as if they were source (an inline array behind a `params` call, a read-only array wrapper without its field), a cast to an anonymous type, a local variable that hides another one, a call to the base constructor inside a constructor body, and `Color` and `Rect`, which exist in both `UnityEngine` and `Waylith.Math`. How many of each was not recorded. [bench-01, bench-02]
5. Pass the sources with `-recurse:` and the references through a response file: about 740 file names did not fit on a Windows command line. [bench-02]
6. Commit the sources as soon as they compile, in a local repository that stays private, before any fix. The control is that commit, and the fix is a readable diff.
7. Check the control against the original in the per-method table: same entry points, call counts of the same order. Its timings will differ (step 7 of the method).

Both recompiles (189 and about 740 source files) ended with no compile error, loaded and ran. [bench-01, bench-02]
