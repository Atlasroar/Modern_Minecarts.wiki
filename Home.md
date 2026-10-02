# Modern Minecarts developer library

> **AI assistance disclosure:** This developer wiki was researched and written with AI assistance against repository source, JAR contents, and merged pull requests.
>
> **Original author:** [Kipama / Modern_Minecarts](https://github.com/Kipama/Modern_Minecarts). This fork builds on the original author's work. Additional provenance is documented in [Credits and licensing](Credits-and-licensing).

Technical reference for **Modern Minecarts 1.3.10-1.20.1**, targeting **Fabric, Minecraft 1.20.1, Java 17, and Yarn 1.20.1+build.10**.

This is a mod with reusable internal helpers and mixin-added interfaces, **not a separately published, stable library SDK**. Examples use Yarn names. Do not copy development names into raw production bytecode patches.

## Documentation map

| Page | Contents |
| --- | --- |
| [Build and development](Build-and-development) | Toolchain, local dependency setup, development/sources/release artifacts |
| [Architecture and source map](Architecture-and-source-map) | Every source class, initialization, server/client boundaries |
| [Internal JAR breakdown](Internal-JAR-breakdown) | Actual archive contents, entrypoints, mixins, assets, data, generated classes |
| [Rail mechanics](Rail-mechanics) | Copper oxidation, directed placement, powered detectors, crossing and jump behavior |
| [Furnace engines and trains](Furnace-engines-and-trains) | Fuel, speed limiting, load calculation, chunk tickets, inventory routing |
| [Developer API](Developer-API) | Runtime interfaces, helper calls, integration examples and safety requirements |
| [Configuration reference](Configuration-reference) | Every property, defaults, migration, Mod Menu and server ownership |
| [Networking and persistence](Networking-and-persistence) | Packet layouts, threading, link NBT, rider input and screen properties |
| [Resources and datapacks](Resources-and-datapacks) | Recipes, tags, load conditions, models, textures and override examples |
| [Mixins and compatibility](Mixins-and-compatibility) | Targets, overwritten methods, Porting Lib priority methodology, Kilt removal |
| [Change history and methodology](Change-history-and-methodology) | All merged PRs through #21, motivation, approach, evidence and reversions |
| [Testing and troubleshooting](Testing-and-troubleshooting) | Automated coverage, in-game matrix, diagnostics, known limitations |
| [Credits and licensing](Credits-and-licensing) | Original author, Copper-Rails source, embedded third-party notices |

## Versioned evidence

- [Source snapshot](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1)
- [Release and playable JAR](https://github.com/Atlasroar/Modern_Minecarts/releases/tag/v1.3.10-1.20.1)
- [Merged release commit](https://github.com/Atlasroar/Modern_Minecarts/commit/8659ed2135036320adaa0ca7a9efd8c75b50dd48)
- [Current maintenance branch](https://github.com/Atlasroar/Modern_Minecarts/tree/fabric/1.20.1)

Unless explicitly marked historical or illustrative, behavior here describes that snapshot. PR descriptions record what was tested at the time, not guarantees for every modpack.

## Current status

Powered Rails default to 1.0 blocks/tick; fresh copper and waxed fresh copper default to 0.8. Furnace engines have their own configurable 0.4 blocks/tick cap. Directed rails support all four horizontal travel directions with matching visual markings. The Porting Lib startup conflict was addressed by lowering the core minecart mixin priority.

After the 1.3.10 update, the maintainer reported that the launcher warning was gone and gameplay worked as expected in their modpack. This is a useful manual result, not exhaustive compatibility certification. Kilt-specific support was intentionally removed.
