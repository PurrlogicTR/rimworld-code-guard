# XML Defs, inheritance and PatchOperations

Checked on game build 1.7.5021. Source ids: `sources.md`. `gero-03` means "read in the 1.7 game code"; the wiki pages describe 1.5 and 1.6 and say the same.

## Load order

What the game does at startup, in order [gero-03]:

1. Reads each active mod's folders and loads its assemblies and content.
2. Creates every subclass of `Verse.Mod` (constructor with a `ModContentPack`). No Def exists yet.
3. Loads all Def XML of all mods and merges it into one document.
4. Applies every mod's patches, in mod load order.
5. Resolves inheritance (`ParentName`), then builds the Def objects.
6. Resolves cross-references, binds `[DefOf]` fields, runs `ResolveReferences`.
7. Runs the static constructors of classes marked `[StaticConstructorOnStartup]`, on the main thread.

Consequences:

- A patch sees the XML as written: inherited tags are not there yet. [web-06, web-07, gero-03]
- A patch on a parent changes every child that inherits from it. [web-07]
- Code in a `Mod` constructor cannot look up Defs. Code in a `[StaticConstructorOnStartup]` class can. [gero-03]
- One unclosed tag makes the merged document unreadable: fix the first XML error in the log, restart, then look at the next. [web-06]

## Inheritance

| Rule | Source |
|---|---|
| `ParentName="X"` copies the node that has `Name="X"`. It never refers to a `defName`. | web-06, social-10, gero-03 |
| `Name` is one namespace for all Def types. Two nodes with the same `Name` in one mod: error, the second is not registered. | gero-03 |
| The same `Name` in several mods is allowed. A child takes the definition from the latest mod loaded at or before its own mod. | gero-03 |
| A parent defined only in a mod loaded after the child is not found. | gero-03 |
| Unknown parent: an error in the log, and the Def is built from its own tags only. It usually ends up incomplete. | gero-03, social-10 |
| Simple fields of the child replace the parent's. List items are added to the parent's list. | web-06 |
| `Inherit="False"` on a child tag drops the parent's content for that tag. | web-06, gero-03 |
| `Abstract="True"`: the node is only a template and creates no Def. Keywords are case-sensitive. | web-06 |
| `MayRequire` on a node also keeps it out of inheritance when the listed mods are not active. | gero-03 |

Design rules:

- Inherit from vanilla abstracts freely; never redefine one. Every mod loaded after yours would inherit your version. [web-06, web-11, gero-03]
- Prefix your own `Name` values and `defName`s with your mod's prefix. [web-06, social-03]
- To make a variant of a vanilla thing, copy its whole Def from the installed `Data` folder and change values. A Def written from memory misses graphics, comps and costs. [social-10]

## defName collisions

Read in the code [gero-03]:

- Two Defs of the same type with the same `defName` in one mod: error, the second is skipped.
- The same `defName` in two mods: the later mod's Def replaces the earlier one. No message.
- A Def of a derived class also enters the database of its base class. A custom Def class can therefore replace a vanilla Def that has the same `defName`. One such case was reported on 1.7. [social-03]
- The numeric index of a Def is its position in the list: it changes with the mod list. Never save or hard-code it.

## PatchOperations

Files go in `Patches/`, root `<Patch>`, one `<Operation Class="...">` per operation. XPath runs on the merged document: `Defs/ThingDef[defName="Wall"]/statBases`. Target an abstract with `Defs/ThingDef[@Name="BuildingBase"]`. [web-07]

| Class | Fields | Behaviour | Source |
|---|---|---|---|
| `PatchOperationAdd` | `xpath`, `value`, `order` | Adds `value` as children of every matched node; at the end by default, `Prepend` for the start. | web-07, gero-03 |
| `PatchOperationInsert` | `xpath`, `value`, `order` | Adds `value` as siblings of every matched node; before it by default, `Append` for after. | web-07, gero-03 |
| `PatchOperationReplace` | `xpath`, `value` | Replaces every matched node. Target `/text()` to keep attributes. | web-07, gero-03 |
| `PatchOperationRemove` | `xpath` | Removes every matched node. | web-07, gero-03 |
| `PatchOperationAttributeAdd` | `xpath`, `attribute`, `value` | Adds the attribute where it is missing; fails if it added none. | web-07, gero-03 |
| `PatchOperationAttributeSet` | `xpath`, `attribute`, `value` | Sets the attribute, existing or not. | web-07, gero-03 |
| `PatchOperationAttributeRemove` | `xpath`, `attribute` | Removes the attribute. | web-07, gero-03 |
| `PatchOperationAddModExtension` | `xpath`, `value` | Adds to `modExtensions`, creating the list if needed. | web-07, gero-03 |
| `PatchOperationSetName` | `xpath`, `name` | Renames the matched nodes. | web-07, gero-03 |
| `PatchOperationConditional` | `xpath`, `match`, `nomatch` | Runs `match` if the xpath finds a node, else `nomatch`. | web-07, gero-03 |
| `PatchOperationFindMod` | `mods`, `match`, `nomatch` | Tests whether a mod with that exact name is active. It compares names, not package ids. | web-07, gero-03 |
| `PatchOperationSequence` | `operations` | Runs its operations in order and stops at the first failure. | web-07, gero-03 |
| `PatchOperationTest` | `xpath` | Succeeds if the xpath matches. Considered obsolete. | web-07 |

Rules read in the code [gero-03]:

- An operation with an xpath acts on every node the xpath matches, and fails when it matches none.
- An operation that never succeeded is reported as an error at the end of loading, with the patch file's name.
- Each operation is applied inside a guard: one exception does not stop the other patches.
- `success` on an operation (`Normal`, `Invert`, `Always`, `Never`) rewrites its result. `Always` hides real failures.
- `MayRequire` is not read on `<Operation>`. It is read on list items, so it works on the `<li>` of a sequence. [web-07]

Rules of use:

- Copy `defName`s; XPath and XML are case-sensitive. [web-07]
- Adding a second non-list node of the same name breaks the Def. Use the conditional pattern to create a container only when it is missing. [web-07, web-11]
- One operation with an `or` predicate beats several identical operations: `[defName="A" or defName="B"]`. [web-07]
- To override one inherited value on one Def, add the tag with `Inherit="False"`. [web-07]
- A sequence is not needed to run operations in order: the operations of a file already run in order. [web-07]
- For content that depends on another mod, prefer a folder with `IfModActive` in `LoadFolders.xml`, or `MayRequire` on the Def. Keep `PatchOperationFindMod` for cases where only the name is known. [web-07, web-08]
- No source measures the load-time cost of patches. Do not claim one. [web-07]

Create the container only when it is missing:

```xml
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

## MayRequire

| Where | Effect | Source |
|---|---|---|
| On a Def node | The Def is loaded only if all listed package ids are active. `MayRequireAnyOf`: at least one. | web-07, gero-03 |
| On a list item `<li>` | The item is kept only if the mods are active. | web-07 |
| On a field that names a Def | Only silences the missing-reference error. If the Def exists it is used. | web-07 |
| On `<Operation>` or another top-level non-Def node | Ignored. | web-07, gero-03 |
| `[MayRequire("package.id")]` on a `[DefOf]` field | The field stays `null` without an error when that mod is not active. `[MayRequireAnyOf(...)]` exists too. | gero-03 |

Official content ids: `Ludeon.RimWorld.Royalty`, `.Ideology`, `.Biotech`, `.Anomaly`, `.Odyssey`. [web-07]

The same test from C# has a trap, read in the code [gero-03]: when a mod is installed twice, once in the local `Mods` folder and once from the Workshop, the Workshop copy's id gets the suffix `_steam`. `ModsConfig.IsActive("package.id")` compares the exact id and misses that copy. The XML `MayRequire` test ignores the suffix; in C#, do the same:

```csharp
// [1.7] true for the local copy and for the Workshop copy
bool otherModActive = ModLister.GetActiveModWithIdentifier("other.author.mod", ignorePostfix: true) != null;
```

## DefOf classes

Read in the code [gero-03]:

- A `[DefOf]` class has public static fields; each field name is the `defName` to bind (`[DefAlias]` gives another name).
- Fields are bound after all Defs are loaded. Before that they are `null`. A missing Def is an error unless a `MayRequire` attribute covers it.
- Call `DefOfHelper.EnsureInitializedInCtor(typeof(MyDefOf))` in the static constructor: it warns when the class is used too early.
- Do not use a DefOf field as the default value of a Def field or of any static field initialised at load. Resolve it in `ResolveReferences` or later.

```csharp
[DefOf]
public static class MyDefOf
{
    public static ThingDef MyMod_Bench;
    [MayRequire("Ludeon.RimWorld.Royalty")] public static ThingDef MyMod_Throne;

    static MyDefOf() { DefOfHelper.EnsureInitializedInCtor(typeof(MyDefOf)); }
}
```

## Costs and materials

- A fixed material goes in `costList`. `stuffCategories` with `costStuffCount` means the player chooses the material. Both can be combined (fixed parts plus a chosen material). [social-10, gero-03]
- Do not add a `fixedIngredientFilter` to force the material of a stuffable thing: no vanilla ThingDef in Core does that, and the result contradicts itself. [social-10, gero-03]

## Tags renamed in 1.6

See the table in `version-changes.md`. The usual offenders: `placingDraggableDimensions`, `causesNeed`, `holdSnow`, `canTargetMutants`, `wildness` as a race field.
