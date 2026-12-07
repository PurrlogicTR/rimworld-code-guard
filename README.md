# RimWorld Code Guard (RCG)

![RimWorld Code Guard](docs/banner.png)

**An Agent Skill that keeps your AI assistant honest when it writes RimWorld mods: the right game version, real API names, and code that stays fast in a long game.**

Built for RimWorld 1.7 (the Waylith engine, .NET 10, Harmony 3) and for porting 1.6 mods to it. Every rule was checked against the shipped 1.7 assemblies, and every C# example compiles against them.

![How the skill works: pin the version, apply the rules, use real names, check before shipping](docs/how-it-works.svg)

## Why

AI assistants write RimWorld code that looks right and fails in game. They invent methods, mix 1.5, 1.6 and 1.7 APIs in one build, patch hot methods on every tick, and save data in ways that break old saves. RCG gives the assistant short, checkable rules so it catches those mistakes before you do.

It is not a modding tutorial. Each rule is one sentence, with its reason, a way to verify it, a version tag and its sources.

## Example

Ask for a periodic update on every colonist. Without RCG, a typical answer runs everything on the same tick and copies the list each time:

```csharp
// Before: every pawn, every mod, on the same tick, and a new list each time
if (Find.TickManager.TicksGame % 2500 != 0) return;
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned.ToList()) UpdatePawn(p);
```

With RCG, the work is spread over time and nothing is allocated:

```csharp
// After [any]: each pawn on its own tick (UpdatePawn must not ask PawnsFinder again)
foreach (Pawn p in PawnsFinder.AllMaps_FreeColonistsSpawned)
    if (p.IsHashIntervalTick(2500)) UpdatePawn(p);
```

RCG also makes the assistant say which game version it targets before it writes any code, and flag any name it has not verified.

## Install

RCG is the `rimworld-modding/` folder, the one that contains `SKILL.md`.

1. Copy the whole `rimworld-modding` folder into your assistant's skills directory. With Claude Code, that is `~/.claude/skills/` for all your projects, or `.claude/skills/` inside one project. Other assistants that support the Agent Skills format have their own location: see their documentation.
2. Keep the `references/` folder next to `SKILL.md`: the skill links to it.
3. Ask for RimWorld modding work as usual. The assistant loads the skill when the task matches.

With Claude Code, from a clone of this repository:

```sh
cp -r rimworld-modding ~/.claude/skills/
```

## What it covers

| Area | What the assistant gets |
|---|---|
| Versions | What changed from 1.5 to 1.7, with renamed and removed names |
| Project setup | `net10.0`, references, Harmony 3, `About.xml`, `LoadFolders.xml`, building without the .NET 10 SDK |
| XML | Defs, inheritance, PatchOperations, conditional patches, `MayRequire` |
| Harmony | Choosing a patch type, Harmony 3 rules, isolating failures, transpilers |
| Performance | How the game ticks, which hook to use, hot patch targets, UI, measuring with the Frame Profiler |
| Benchmarks | A method for before/after claims: prepared save, driven ticks, a control build |
| Save data | `ExposeData` and Scribe, references, old saves, world pawns |
| AI failure modes | Invented APIs, mixed versions, and how to verify a name with ILSpy |
| Release | A checklist, and a list of claims that remain unverified |

Out of scope: art, sound and custom rendering, game design and balance, the content of the expansions, multiplayer, versions before 1.5, and publishing on the Steam Workshop.

## Version and verification

- Game version targeted: RimWorld 1.7, checked on build 1.7.5021 (Steam `unstable` branch) with Harmony mod 3.0.4.0.
- Research date: 2026-11-30. Code check and bench: 2026-12-01.
- API names, signatures and engine behaviour were checked against the shipped 1.7 assemblies, and the C# examples were compiled against them.
- The figures tagged `bench-01` and `bench-02` were measured in a running game, on two small scenarios (a guest mod, a settlement mod), with no late-game save and no fight. Nothing else was run or profiled in a live game.
- RimWorld 1.7 is a beta and Harmony 3 a release candidate at the time of writing. When your build differs, re-check.
- Claims that could not be confirmed are listed apart, in the "Unverified" section of `SKILL.md`.

## Sources

Ids in brackets are the ones used in the skill (`rimworld-modding/references/sources.md`).

<details>
<summary>Full list of sources</summary>

### Official (Ludeon)

- [web-01] Announcing the Waylith Engine and Update 1.7 (2026-10-12): https://ludeon.com/blog/2026/10/announcing-the-waylith-engine-and-update-1-7/
- [web-02] Modder Primer for 1.7: https://docs.google.com/document/d/e/2PACX-1vSykw5_DYaaw42nEznI9zmBZVT_Vgg2bxYq_v2XWvAsHC3QSKFuDK2OyiQ5WC9jvVRUcrjpFt7xLLF5/pub
- [web-04] Modder Primer for 1.6: https://docs.google.com/document/d/e/2PACX-1vRKE9u5ZW_zG45pxzwNvy4sxvozDeqtxlxpac5jwenOeW6liQCPgmPl9bIbtcMuqL1NPIDHOLFg64M_/pub

### Wiki and documentation

- [web-03] RimWorld Wiki, RimWorld 1.7 Mod Updates: https://rimworldwiki.com/wiki/Modding_Tutorials/RimWorld_1.7_Mod_Updates
- [web-05] RimWorld Wiki, RimWorld 1.6 Mod Updates: https://rimworldwiki.com/wiki/Modding_Tutorials/RimWorld_1.6_Mod_Updates
- [web-06] RimWorld Wiki, XML file structure, XML Defs, Compatibility: https://rimworldwiki.com/wiki/Modding_Tutorials/XML_file_structure ; https://rimworldwiki.com/wiki/Modding_Tutorials/XML_Defs ; https://rimworldwiki.com/wiki/Modding_Tutorials/Compatibility
- [web-07] RimWorld Wiki, PatchOperations and MayRequire: https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations ; https://rimworldwiki.com/wiki/Modding_Tutorials/MayRequire
- [web-08] RimWorld Wiki, About.xml and Mod Folder Structure: https://rimworldwiki.com/wiki/Modding_Tutorials/About.xml ; https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_Folder_Structure
- [web-09] Harmony 3 documentation: https://harmony.pardeike.net/v3/articles/ (source: https://github.com/pardeike/Harmony/tree/v3/Documentation/articles)
- [web-10] Harmony releases and the Harmony mod for RimWorld: https://github.com/pardeike/Harmony/releases ; https://github.com/pardeike/HarmonyRimWorld ; https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077
- [web-11] RimWorld Wiki, Harmony: https://rimworldwiki.com/wiki/Modding_Tutorials/Harmony
- [web-12] RimWorld Wiki, ThingComp, GameComponent, ExposeData, and the saving guide it links to: https://rimworldwiki.com/wiki/Modding_Tutorials/ThingComp ; https://rimworldwiki.com/wiki/Modding_Tutorials/GameComponent ; https://rimworldwiki.com/wiki/Modding_Tutorials/ExposeData ; https://spdskatr.github.io/RWModdingResources/saving-guide
- [web-13] RimWorld Modding Wiki (wiki.gg): https://rimworldmodding.wiki.gg/
- [social-07] Dubs Performance Analyzer, README: https://github.com/Dubwise56/Dubs-Performance-Analyzer

### Community

- [social-01] r/RimWorld threads on 1.7: https://old.reddit.com/r/RimWorld/comments/1x47v0u/ ; https://old.reddit.com/r/RimWorld/comments/1x4dhsh/ ; https://old.reddit.com/r/RimWorld/comments/1x8san6/ ; https://old.reddit.com/r/RimWorld/comments/1xtkejb/ ; https://old.reddit.com/r/RimWorld/comments/1y90r17/
- [social-02] A mod's porting report for 1.7 and .NET 10: https://github.com/davidarcher/rimgovernor/issues/3023
- [social-03] 1.7 bug reports on four mods: https://github.com/zymex22/Project-RimFactory-Revived/issues/951 ; https://github.com/tk421storm/Rimworld-Psychology-Resurrected/issues/2 ; https://github.com/SmashPhil/Vehicle-Framework/issues/391 ; https://github.com/chezhou9413/RimUnity/issues/19
- [social-04] Harmony issues on CoreCLR: https://github.com/pardeike/Harmony/issues/782 ; https://github.com/pardeike/Harmony/issues/783
- [social-05] HSK Fixes 1.7 and the Multiplayer 1.7 runtime fixes: https://github.com/linyaDev/HSKFixes-1.7 ; https://github.com/rwmt/Multiplayer/pull/1000
- [social-06] State of major mods on 1.7, from their repositories: https://github.com/UnlimitedHugs/RimworldHugsLib ; https://github.com/fuzser/HugsLib-1.7-Fix ; https://github.com/Vanilla-Expanded/VanillaExpandedFramework ; https://github.com/CombatExtended-Continued/CombatExtended ; https://github.com/Zetrith/Prepatcher ; https://old.reddit.com/r/RimWorld/comments/1x8w4gd/
- [social-08] Performance Optimizer: https://github.com/Taranchuk/PerformanceOptimizer
- [social-09] Performance Fish and RocketMan: https://github.com/bbradson/Performance-Fish ; https://github.com/kbatbouta/RimWorld-RocketMan
- [social-10] Threads on AI-made mods: https://old.reddit.com/r/rimworldmodding/comments/1xzn080/ ; https://old.reddit.com/r/rimworldmodding/comments/1x7w3cs/ ; https://old.reddit.com/r/rimworldmodding/comments/1ws7y07/ ; https://old.reddit.com/r/RimWorld/comments/1xyzpvy/ ; https://old.reddit.com/r/RimWorld/comments/1y1qhv4/ ; https://old.reddit.com/r/RimWorld/comments/1vma6z4/ ; https://old.reddit.com/r/RimWorld/comments/1xv82kg/ ; https://old.reddit.com/r/RimWorld/comments/1tzumb3/
- [social-11] Save data errors: https://old.reddit.com/r/rimworldmodding/comments/1amgg7u/ ; https://github.com/Vanilla-Expanded/VanillaExpandedFramework/issues/210 ; https://github.com/Vanilla-Expanded/VanillaRacesExpanded-Highmate/issues/6
- [social-12] Design mistakes that cost ticks: https://old.reddit.com/r/rimworldmodding/comments/1sqjzxv/ ; https://old.reddit.com/r/rimworldmodding/comments/1qa6oie/ ; https://old.reddit.com/r/RimWorld/comments/1xnob33/ ; https://old.reddit.com/r/RimWorld/comments/1y0dgfh/

</details>

Some rules also rest on a direct inspection of the game's shipped assemblies, on a private review of real mods and on a private bench ([bench-01], [bench-02]). None of them is published here.

## Disclaimer

This is an unofficial, community project. It is not affiliated with, endorsed by or supported by Ludeon Studios. RimWorld is a trademark of Ludeon Studios. This repository contains no game files, no game code and no game assets: it names classes, methods and Defs only.

Harmony is a library by Andreas Pardeike, under the MIT license. It is not part of this repository.

## License

MIT, see [LICENSE](LICENSE).
