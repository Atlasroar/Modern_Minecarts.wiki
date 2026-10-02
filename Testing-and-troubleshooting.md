# Testing and troubleshooting

[Home](Home) | [Build](Build-and-development) | [Compatibility](Mixins-and-compatibility)

## Current automated coverage

[TrainEngineLogicTest](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/test/java/net/lordkipama/modernminecarts/logic/TrainEngineLogicTest.java) is a plain Java assertion runner invoked by the Gradle `testTrainEngineLogic` JavaExec task, attached to `check`. It is not a JUnit suite.

It checks positive results no greater than the incoming cap for:

| Dimension | Values |
| --- | --- |
| Cap | 0.01, 0.1, 0.2, 0.4, 0.8, 1.6 |
| Children | Every integer 0-128 |
| Burning engines | Every integer 1-4 |

That is **3,096 cap-bound checks**, plus four explicit expected-value checks for lightly loaded, slowed, heavy and low-cap trains.

Example expectation:

```java
import net.lordkipama.modernminecarts.logic.TrainEngineLogic;

public static void verifyLowEngineCap() {
    double result = TrainEngineLogic.calculateSpeedLimit(0.1D, 128, 1);
    if (Math.abs(result - 0.1D) > 1.0E-9D) {
        throw new AssertionError("Load floor exceeded the configured engine cap");
    }
}
```

The suite tests the pure calculation, not entity movement, file persistence, GUI operation or packet delivery. `gradlew.bat build` also compiles/remaps/packages the mod. Those steps do not by themselves prove in-game behavior.

## Historical coverage

Early PRs used a standalone Fabric GameTest mod for rail speeds and directed motion. [PR #5](https://github.com/Atlasroar/Modern_Minecarts/pull/5) removed that project. Later temporary mixed-power and Porting Lib stand-in tests were also removed before shipping.

Do not report those historical tests as currently runnable or bundled in the release. Their commands and results remain in the [PR history](Change-history-and-methodology).

## Manual regression matrix

Use a backup/test world, not the only copy of a valued playthrough.

| Surface | Required observations |
| --- | --- |
| Speed configuration | Change via Mod Menu, save, observe cap, restart and confirm persisted value |
| Manual properties | Edit while stopped, launch and confirm server-side value |
| Copper stages | Fresh > exposed > weathered > oxidized under defaults; waxed matches same stage |
| Powered rails | Default faster than copper; mixed redstone propagation works without unlimited range |
| Directed rails | Stationary launch east/west/north/south, matching arrow, reverse use, rotation/mirror |
| Slopes | Ascending caps, approaching slopes, powered/unpowered states |
| Crossing | Preserve straight passage from all sides; exclude copper replacement behavior |
| Jump | Stick conversion, placement, gap launch, reduced drag and landing |
| Engine train | Leading and linked furnaces, loaded/unloaded cargo, multiple engines, engine cap |
| Fuel | All intended furnace fuels, refilling matching fuel, remainders, inactive rail stopping |
| Cargo | Hopper full-stack output/refill, no duplication, no unintended origin inclusion |
| Persistence | Save/reload train UUID links and fuel inventory |
| Multiplayer | New tracker gets chains, rider input accepted only while riding, dedicated server settings |
| Features | Disable, restart, verify recipes/creative visibility/placement while preserving existing registry IDs |

For measurable speeds, distinguish horizontal velocity from actual displacement and account for curves, collision and tick rate. A 0.2 blocks/tick cap corresponds to 4 blocks/second only at 20 TPS.

## Startup and launcher warnings

The log is primary evidence. Look for `InvalidInjectionException`, `MixinApplyError`, `Mixin apply ... failed`, a crash report and abnormal exit, not just the launcher's automated banner.

The reported Porting Lib FREX warning named an absent renderer integration class:

```text
@Mixin target io.vram.frex.base.renderer.context.render.EntityBlockRenderContext was not found
porting_lib_base.mixins.json:client.frex.EntityBlockRenderContextMixin
```

In the supplied run it was `WARN`, gameplay continued and exit code was 0. That does not establish a fatal failure or justify removing a dependency other mods require. A later launch no longer showed the banner.

Different errors in the same pack included recipe/loot parsing and other integration messages. Do not attribute every error to Modern Minecarts just because its release preceded the run.

## Debug collection

Use:

```text
-Dmixin.debug.verbose=true
-Dmixin.dumpTargetOnFailure=true
```

Capture `logs\latest.log`, launcher output, `logs\debug.log` if produced, and any crash report. Include mod versions, config values, reproduction track layout and whether the failure occurs on client or dedicated server. Sanitize tokens/private chat/IPs before public issue uploads.

Do not add a performance profiler merely to diagnose an injection-order crash; a profiler measures runtime cost, not whether Mixin accepted a target.

## Chain separation

If a furnace pulls away, try `furnace_minecart_speed=0.2` first. Note track shape, rail transitions, payload, engine order and actual distance when the chain drops. The follower deliberately unlinks above center distance 5; there is no configurable chain-strength value.

A successful lower-speed test is evidence for that layout, not proof of a global physics fix. If separation remains, investigate speed limits and tick-level following together rather than suppressing unlinking or increasing the threshold without testing.

## Publication checklist

Before a gameplay release, run the smallest relevant tests, build the remapped JAR, inspect metadata/assets, verify the PR is merged, and attach the playable artifact to the matching tag. Confirm the released version is the one installed in the test profile.

Wiki-only changes publish through the separate `.wiki.git` repository. They do not require rebuilding the mod or assigning another gameplay version.
