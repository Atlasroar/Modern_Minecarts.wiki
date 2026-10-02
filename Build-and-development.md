# Build and development

[Home](Home) | [JAR breakdown](Internal-JAR-breakdown) | [Testing](Testing-and-troubleshooting)

## Toolchain

The [build file](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/build.gradle) and [Gradle properties](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/gradle.properties) are authoritative.

| Component | Configuration at this snapshot |
| --- | --- |
| Minecraft | 1.20.1 |
| Java compilation | Java 17 / `options.release = 17` |
| Yarn mappings | `1.20.1+build.10`, v2 |
| Fabric Loom | `1.5-SNAPSHOT`; validated builds resolved 1.5.8 |
| Fabric Loader development dependency | 0.15.7 |
| Fabric API development dependency | `0.92.0+1.20.1` |
| Mod Menu | 7.2.2, `modCompileOnly`, optional at runtime |
| Archive base name | `modernminecarts` |
| Group | `net.lordkipama.modernminecarts` |

The Loader runtime minimum is `>=0.15.7`; Minecraft metadata specifies `~1.20.1`. A passing build on a newer Loader does not certify every newer modpack.

## Building

Run from the repository root in PowerShell:

```powershell
.\gradlew.bat clean build --console=plain
.\gradlew.bat testTrainEngineLogic --console=plain
.\gradlew.bat runClient
```

For a dedicated development server, accept Minecraft's EULA yourself in `run\eula.txt` before running:

```powershell
.\gradlew.bat runServer --args=nogui
```

`build` includes `check`, which includes `testTrainEngineLogic`. There is no current standalone `testmod` project; historical PR commands containing `:testmod:` do not apply to the current checkout.

## Artifact roles

| Artifact | Purpose | Install in a player's `mods` folder? |
| --- | --- | --- |
| `build\libs\modernminecarts-1.3.10-1.20.1.jar` | Loom-remapped production mod | Yes |
| `build\libs\modernminecarts-1.3.10-1.20.1-sources.jar` | Source attachment for IDEs and investigation | No |
| Development JAR / named output used by Loom | Compile and run in a mapped development workspace; intermediate location is Loom-dependent | No |
| Wiki repository | Markdown documentation in a separate Git repository | No |

The release attaches the playable JAR, not the sources JAR. `withSourcesJar()` generates sources locally. No independent API artifact or supported Maven publication endpoint is currently documented; the `publishing` block has no configured destination repository.

## Consuming this mod in another Fabric development project

An illustrative Gradle setup for a **matching Minecraft/Yarn/Loom workspace**:

```groovy
dependencies {
    modImplementation files("libs/modernminecarts-1.3.10-1.20.1.jar")
}
```

Place the downloaded production JAR in that project's `libs` directory. Loom remaps mod dependencies into the development namespace. Do not use ordinary `implementation` for a remapped Minecraft mod dependency, and do not invent Maven coordinates based only on the Java package name.

Declare the runtime dependency in your own `fabric.mod.json` if your classes directly reference this mod:

```json
{
  "depends": {
    "modernminecarts": "1.3.10-1.20.1"
  }
}
```

This is a fragment to merge into an existing mod descriptor, not a complete descriptor. If integration is optional, isolate references in a conditionally loaded integration class; checking Loader presence after eagerly resolving unavailable types is too late.

## Developer rules

Use server-thread mutations for links, inventories and world state. Keep client GUI/render references in client-only initialization. Never instantiate mixin classes as normal objects. Read the [Developer API](Developer-API) for invariants that the low-level helpers do not enforce.

Prefer shared helpers over additional rail-speed formulas. Adding a setting requires updating load/save/apply/getter, tuning, every consumer, Mod Menu, localization and documentation; [PR #21](https://github.com/Atlasroar/Modern_Minecarts/pull/21) demonstrates that wiring.
