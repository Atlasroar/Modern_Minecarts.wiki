# Internal JAR breakdown

[Home](Home) | [Architecture](Architecture-and-source-map) | [Build](Build-and-development)

## What was inspected

The locally built **`modernminecarts-1.3.10-1.20.1.jar`**, attached to the release, has **225 ZIP entries**, including **44 directory entries**, and **181 files**. Counts describe this version, not every future build.

There are **no nested `.jar` files**, no `META-INF/jars` libraries, and no `jars` array in its Fabric descriptor. Fabric API, Loader, Minecraft and optional Mod Menu are **external dependencies**, not internal sub-JARs.

## Archive anatomy

Archive paths use ZIP-standard `/` separators, regardless of the host OS.

```text
modernminecarts-1.3.10-1.20.1.jar
|-- META-INF/MANIFEST.MF
|-- fabric.mod.json
|-- modernminecarts.mixins.json
|-- modernminecarts-refmap.json
|-- net/lordkipama/modernminecarts/...  (48 class files)
|-- assets/modernminecarts/...         (92 files)
`-- data/...                         (37 files)
```

| Component | File count | Meaning |
| --- | ---: | --- |
| `META-INF` | 1 | JAR manifest |
| Root descriptors/refmap | 3 | Fabric loader metadata, mixin list, remapped references |
| `net/...` | 48 | 39 top-level classes/interfaces plus nine generated/nested classes |
| `assets/...` | 92 | 12 blockstates, 12 item models, 46 block models, 21 PNGs, one language file |
| `data/...` | 37 | 10 recipes, 11 advancements, 12 loot tables, four tags |

The descriptor points at `assets/modernminecarts/icon.png`, but the inspected archive does not contain that file. Its contact URLs still point to Fabric/example-mod pages. These are existing metadata discrepancies; use the wiki's repository/release links as the project reference. This documentation task does not silently change the playable JAR.

## Loader descriptors

`fabric.mod.json` provides:

| Key | Value/purpose |
| --- | --- |
| `id` | `modernminecarts` |
| `version` | Expanded from Gradle to `1.3.10-1.20.1` |
| `environment` | `*`; client entrypoints still run client-side only |
| `main` | `ModernMinecarts` |
| `client` | `ModernMinecartsClient` |
| `modmenu` | `client.ModernMinecartsModMenu` |
| `fabric-datagen` | `ModernMinecartsDataGenerator` |
| `mixins` | `modernminecarts.mixins.json` |
| Required dependencies | Loader `>=0.15.7`, Minecraft `~1.20.1`, Java `>=17`, Fabric API |
| Suggested dependency | Mod Menu |

`modernminecarts.mixins.json` requires Java 17 compatibility and default injection requirement 1. Seven mixins are common; `MinecartEntityRendererMixin` is client-only. The generated refmap connects named source references to the production environment; do not hand-edit it.

## Class families inside the JAR

The complete top-level class inventory is on [Architecture and source map](Architecture-and-source-map). Extra class files are:

| Nested/generated class | Purpose |
| --- | --- |
| `CustomOxidizable$OxidationLevel` | Nested legacy enum; degradation uses Minecraft's `Oxidizable.OxidationLevel` |
| `DirectedPoweredRailBlock$1` | Compiler-generated enum-switch support |
| `SlopedRailBlock$1` | Compiler-generated enum-switch support |
| `ModernMinecartsConfigScreen$SpeedSlider` | Config slider widget |
| `PoweredDetectorMotion$Motion` | Immutable velocity result record |
| `FurnaceMinecartMixin$1` | Anonymous property delegate |
| `FurnaceMinecartMixin$2` | Compiler-generated switch support |
| `MinecartMixin$1` | Compiler-generated switch support |
| `MinecartRiderInput$ServerInput` | Stored rider axes, world and receive tick |

Dollar-suffixed generated classes are not independently published modules. Their numbering may change on recompilation.

## Resources and data

Client assets supply thin rail models, direction markings, the chain texture and furnace GUI. Waxed rails reuse oxidation-stage model families rather than maintaining separate texture families. Historical crossing-alternative PNGs remain packaged; presence alone does not establish that a texture is active.

Data overrides include `minecraft:powered_rail`, vanilla rail tags, and wax-on/wax-off advancements. Mod data supplies rail recipes, recipe advancements and drops. Inspect the [Resources](Resources-and-datapacks) page before overriding IDs.

## Reproduce the inventory

Use Java's `jar` tool from a JDK:

```powershell
jar tf build\libs\modernminecarts-1.3.10-1.20.1.jar
jar tf build\libs\modernminecarts-1.3.10-1.20.1.jar |
    Select-String 'fabric.mod|mixins|refmap|\.class$|\.jar$'
```

The sources JAR is a different archive containing source material, not loadable bytecode for players. Test classes are not bundled into the playable JAR. The current release does not bundle the old standalone GameTest mod, Kilt mixin configuration, Mod Menu API classes, or a 3D rail renderer.
