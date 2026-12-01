# RimWorld Modding Skill (1.7, Waylith)

An Agent Skill that makes an AI coding assistant write RimWorld mods the way an experienced modder would: for the right game version, without invented APIs, and without the usual performance and save-data mistakes.

It targets RimWorld 1.7 (the Waylith engine, .NET 10, Harmony 3) and the move from 1.6 to 1.7.

## Who it is for

- Modders who write or maintain RimWorld mods with an AI assistant.
- Modders porting a 1.6 mod to 1.7.
- Anyone reviewing a mod that was generated or heavily edited by an AI.

It is not a modding tutorial. It is a set of short, checkable rules for the assistant, each with its reason, a way to verify it and its sources.

## Install

The skill is the folder `rimworld-modding/`, the one that contains `SKILL.md`.

1. Copy the whole `rimworld-modding` folder into your assistant's skills directory. With Claude Code that is `~/.claude/skills/` for all your projects, or `.claude/skills/` inside one project. Other assistants that support the Agent Skills format have their own location: see their documentation.
2. Keep the `references/` folder next to `SKILL.md`: the skill links to it.
3. Ask for RimWorld modding work as usual. The assistant loads the skill when the task matches.

## What it covers

- Pinning the game version before any code is written.
- What changed by version, from 1.5 to 1.7, with the names that were renamed or removed.
- Project setup for 1.7: `net10.0`, references, Harmony 3, `About.xml`, `LoadFolders.xml`, launch arguments, log locations.
- XML Defs and PatchOperations: inheritance, load order, conditional patches, `MayRequire`.
- Harmony: choosing a patch type, Harmony 3 rules, isolating failures, transpilers.
- Performance: how the game ticks, which hook to use, world objects, entry points outside ticks, lookups, UI, repeating errors, measuring with the Frame Profiler.
- A bench method for before/after claims: prepared save, driven ticks, numbers per tick and per method, a control build, and how to read the results.
- Save data: `ExposeData` and Scribe, references, old saves, components, world pawns.
- AI failure modes, and how to verify an API yourself with ILSpy or ilspycmd.
- A release checklist, and a list of claims that remain unverified.

## What it does not cover

- Art, sound, shaders and custom rendering beyond naming what changed in 1.7.
- Game design and balance.
- The content of the official expansions.
- Multiplayer compatibility.
- Versions before 1.5, except a few outdated habits that still show up in generated code.
- Publishing on the Steam Workshop.

## Version and verification

- Game version targeted: RimWorld 1.7, checked on build 1.7.5021 (Steam `unstable` branch) with Harmony mod 3.0.4.0.
- Research date: 2026-11-30. Code check and bench: 2026-12-01.
- Every rule cites its sources. API names, signatures and engine behaviour were checked against the shipped 1.7 assemblies, and the C# examples were compiled against them.
- The figures tagged `bench-01` and `bench-02` were measured in a running game, on two small scenarios (a guest mod, a settlement mod), with no late-game save and no fight. Nothing else was run or profiled in a live game.
- RimWorld 1.7 is a beta and Harmony 3 a release candidate at the time of writing. Things can change: when your build differs, re-check.
- Claims that could not be confirmed are listed apart, in the "Unverified" section of `SKILL.md`.

## Sources

Ids in brackets are the ones used in the skill (`rimworld-modding/references/sources.md`).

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

Some rules also rest on a direct inspection of the game's shipped assemblies, on a private review of real mods and on a private bench ([bench-01], [bench-02]: harness and raw data in a private repository, https://github.com/PurrlogicTR/rimworld-perfbench). None of them is published here.

## Disclaimer

This is an unofficial, community project. It is not affiliated with, endorsed by or supported by Ludeon Studios. RimWorld is a trademark of Ludeon Studios. This repository contains no game files, no game code and no game assets: it names classes, methods and Defs only.

Harmony is a library by Andreas Pardeike, under the MIT license. It is not part of this repository.

## License

License: TBD
