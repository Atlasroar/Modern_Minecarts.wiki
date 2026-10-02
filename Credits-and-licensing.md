# Credits and licensing

[Home](Home) | [Change history](Change-history-and-methodology)

## Original author

**Modern Minecarts was originally created by [Kipama](https://github.com/Kipama/Modern_Minecarts)**. The package name `net.lordkipama.modernminecarts` and Fabric metadata author `LordKipama` retain that provenance. [Atlasroar/Modern_Minecarts](https://github.com/Atlasroar/Modern_Minecarts) is the maintained fork documented here, not a claim that the original mod was newly authored by the fork.

The [original CurseForge description](https://www.curseforge.com/minecraft/mc-mods/modernminecarts) is useful historical context. Current behavior and API details should be checked against the documented release source.

## Copper-Rails

Copper Rail speed behavior was adapted from [FXCourel/Copper-Rails, branch 1.20.1](https://github.com/FXCourel/Copper-Rails/tree/1.20.1), credited as CC0-1.0 in this repository. [PR #1](https://github.com/Atlasroar/Modern_Minecarts/pull/1) is the integration record.

The crossing exception and existing furnace/train systems were retained; this wiki does not claim every internal class was copied from Copper-Rails.

## Cammie's embedded notices

The repository contains **Copyright (C) 2022 Cammie** notices in chain-related source, including:

- [ChainMinecartInterface](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/interfaces/ChainMinecartInterface.java)
- [SyncChainedMinecartPacket](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/SyncChainedMinecartPacket.java)
- [ModernMinecarts interaction code](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/ModernMinecarts.java)

Those notices include attribution and redistribution restrictions. Do **not** infer that the top-level Fabric `license: CC0-1.0` metadata overrides every embedded notice. Read the exact source notice and resolve permissions before redistributing substantial chain implementation. This wiki uses small original API-call examples rather than reproducing that implementation.

The inspected checkout has no root `LICENSE` file, and the inspected release JAR contains no packaged license text despite the build's `from("LICENSE")` declaration. That is a documentation observation, not a legal conclusion or a license repair.

## Dependency and tooling credit

Fabric Loader/API and Minecraft supply the runtime and game types. [TerraformersMC/ModMenu](https://github.com/TerraformersMC/ModMenu) supplies the optional configuration entrypoint API; its implementation is not bundled. Porting Lib source informed the injection-conflict diagnosis. Kilt source informed historical experiments that are no longer supported integration.

## AI assistance disclosure

AI assistance was used to research and write this wiki and to help develop changes documented in the PR history. Snippets are version-specific examples or explicitly labeled source/policy excerpts. Source and PR links are provided so readers can verify methodology instead of relying on an unqualified summary.

Documentation does not change original authorship, third-party notices or runtime dependency licenses.
