# Configuration reference

[Home](Home) | [Engine mechanics](Furnace-engines-and-trains) | [Developer API](Developer-API)

Source: [ModernMinecartsConfig](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/ModernMinecartsConfig.java) and [config screen](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/client/ModernMinecartsConfigScreen.java).

The file is **`config\modernminecarts.properties`**, relative to the Minecraft instance. It is not inside the JAR. A dedicated server uses its own instance configuration.

## Complete properties

| Property | Default | Meaning |
| --- | --- | --- |
| `config_version` | 1 | Internal migration marker; do not edit to change game version |
| `copper_speed` | 0.8 | Fresh copper, ordinary rail speed and powered directed base speed |
| `exposed_copper_speed` | 0.6 | Exposed copper and its waxed counterpart |
| `weathered_copper_speed` | 0.3 | Weathered copper and its waxed counterpart |
| `oxidized_copper_speed` | 0.2 | Oxidized copper and its waxed counterpart |
| `powered_rail_speed` | 1.0 | Vanilla Powered Rail cap |
| `max_ascending_speed` | 0.5 | Ascending cap used by relevant rail/engine paths |
| `furnace_minecart_speed` | 0.4 | Furnace engine cap, including linked furnace carts |
| `enable_furnace_minecart_chunkloading` | true | Allow burning-engine chunk tickets |
| `enable_minecart_chaining` | true | Gate player chain-link interaction |
| `enable_copper_rails` | true | Copper-family feature visibility/placement/condition |
| `enable_rail_crossing` | true | Crossing feature visibility/placement/condition |
| `enable_powered_detector_rail` | true | Powered detector feature visibility/placement/condition |
| `enable_rail_jump` | true | Jump feature visibility/placement/stick callback/condition |

All seven speed settings use the range **0.01-1.6 blocks/tick**. Supply finite decimal values. Boolean parsing accepts case-insensitive `true`/`false`. Unparseable numbers or booleans emit warnings and use defaults; numeric clamping is not a promise of validation for every special Java floating-point token.

Example complete configuration:

```properties
config_version=1
copper_speed=0.8
exposed_copper_speed=0.6
weathered_copper_speed=0.3
oxidized_copper_speed=0.2
powered_rail_speed=1.0
max_ascending_speed=0.5
furnace_minecart_speed=0.2
enable_furnace_minecart_chunkloading=true
enable_minecart_chaining=true
enable_copper_rails=true
enable_rail_crossing=true
enable_powered_detector_rail=true
enable_rail_jump=true
```

Here the engine cap is 4 blocks/second at normal tick rate. Train/rail limits can reduce it further. Zero is not a supported engine-disable setting.

## Load, save and migration

`load(Logger)` reads the properties at startup, applies defaults/clamping, performs migration and writes a normalized file through `save(Logger)`. Unknown keys and user comments are not preserved by that writer.

If a config predates version 1 and contains the old default `powered_rail_speed=0.4`, it upgrades that value to 1.0. Other saved powered speeds are retained. A version-1 configuration deliberately set to 0.4 is not treated as legacy.

Missing `furnace_minecart_speed` gets 0.4; adding this setting did not require another config-version migration.

`save()` returns false on an I/O failure and logs an error. `apply()` changes in-memory values before calling `save()`; a failed save does not roll back memory. The UI keeps the screen open and displays a failure message.

## In-game changes and multiplayer

The optional Mod Menu entry exposes seven speed sliders and six feature toggles. It uses Minecraft's native screen widgets, not an additional configuration-library dependency.

Speed getters are live, so a successfully applied slider value affects calculations immediately in the current process. Manual disk edits are read at next startup, not continuously watched.

Restart after feature-toggle changes: creative lists and resource conditions have initialization/reload lifecycles, even though some placement and interaction checks read getters live. Blocks remain registered when disabled to preserve existing world IDs. Disabling chaining does not retroactively erase existing links or disable all follower physics.

On a dedicated server, the server's properties govern authoritative movement and links. Client Mod Menu is **not a remote server configuration editor**; no configuration synchronization packet exists.

## Programmatic change example

Complete argument order for changing only the furnace cap while retaining other settings:

```java
import net.lordkipama.modernminecarts.ModernMinecarts;
import net.lordkipama.modernminecarts.ModernMinecartsConfig;

public static boolean saveFurnaceCap(double requestedSpeed) {
    if (!Double.isFinite(requestedSpeed)) {
        throw new IllegalArgumentException("Furnace speed must be finite");
    }
    return ModernMinecartsConfig.apply(
            ModernMinecartsConfig.copperSpeed(),
            ModernMinecartsConfig.exposedCopperSpeed(),
            ModernMinecartsConfig.weatheredCopperSpeed(),
            ModernMinecartsConfig.oxidizedCopperSpeed(),
            ModernMinecartsConfig.poweredRailSpeed(),
            ModernMinecartsConfig.maxAscendingSpeed(),
            requestedSpeed,
            ModernMinecartsConfig.enableFurnaceMinecartChunkloading(),
            ModernMinecartsConfig.enableMinecartChaining(),
            ModernMinecartsConfig.enableCopperRails(),
            ModernMinecartsConfig.enableRailCrossing(),
            ModernMinecartsConfig.enablePoweredDetectorRail(),
            ModernMinecartsConfig.enableRailJump(),
            ModernMinecarts.LOGGER
    );
}
```

Call on the appropriate game thread and handle false explicitly in the caller. Keep addon policy separate from configuration clamping.

## Settings that do not exist

There is no current recipe-yield property, directed-rail feature toggle, independent normal-rail speed setting, furnace acceleration slider or chain-strength setting. Recipe counts are datapack data.

Methodology: [PR #8](https://github.com/Atlasroar/Modern_Minecarts/pull/8) moved recipe control to vanilla JSON; [#9](https://github.com/Atlasroar/Modern_Minecarts/pull/9) added Mod Menu; [#11](https://github.com/Atlasroar/Modern_Minecarts/pull/11) added the powered-speed migration; [#21](https://github.com/Atlasroar/Modern_Minecarts/pull/21) wired the live furnace cap.
