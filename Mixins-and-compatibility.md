# Mixins and compatibility

[Home](Home) | [Change methodology](Change-history-and-methodology) | [Troubleshooting](Testing-and-troubleshooting)

Source: [mixin configuration](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/resources/modernminecarts.mixins.json) and [mixin source](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/mixin).

## Transformation inventory

| Mixin | Target | Important hooks |
| --- | --- | --- |
| `MinecartMixin` | `AbstractMinecartEntity` | Overwrites `moveOnRail`, `snapPositionToRail`, `moveOffRail`, `applySlowdown`; RETURN speed injection; HEAD following and NBT; link interface |
| `FurnaceMinecartMixin` | `FurnaceMinecartEntity` | HEAD/TAIL ticks, interaction replacement, NBT TAIL, slowdown/speed RETURN; inventory and engine capability |
| `HopperMinecartMixin` | `HopperMinecartEntity` | Tick TAIL cargo routing |
| `EntityTrackerEntryMixin` | `EntityTrackerEntry` | Inject before `Entity.onStartedTrackingBy` to initialize link state |
| `PoweredRailBlockMixin` | `PoweredRailBlock` | Cancellable HEAD of neighbor power check |
| `MinecartInvoker` | `AbstractMinecartEntity` | Adjacent shape positions, max speed, slowdown, block-hit helper |
| `PoweredRailBlockInvoker` | `PoweredRailBlock` | Recursive power traversal |
| `MinecartEntityRendererMixin` | `MinecartEntityRenderer` | Client-only render TAIL chain geometry |

Seven entries are common and one is client-only. Required mixins plus `defaultRequire: 1` mean missing expected targets should fail rather than quietly disabling gameplay.

An `@Overwrite` owns the target method body. Addons injecting into it must match the resulting bytecode, not assume the vanilla instruction stream survived unchanged.

## Porting Lib conflict: why priority 900

The previous startup failure named Porting Lib's base minecart injection and `moveOnRail` / intermediary `method_7513`. Porting Lib wanted a hook at the fifth `MathHelper.floor(double)` invocation (ordinal 4), but the target was marked as overwritten by a mixin at the same priority 1000.

For the relevant injection point, Mixin's priority rule requires the target method's merger priority to be lower than the injector's priority. Equal priorities were rejected before the handler could run.

Current source declaration:

```java
@Mixin(value = AbstractMinecartEntity.class, priority = 900)
```

This is an annotation excerpt, not an independent mixin class. Porting Lib's default-priority 1000 injection can then target the lower-priority overwritten method. The movement body retains the floor-call ordering needed by that hook.

### Validation methodology

In [PR #20](https://github.com/Atlasroar/Modern_Minecarts/pull/20), a temporary mixin simulated Porting Lib's `moveOnRail` injection at that exact invocation/ordinal. At 1000, it reproduced the same `InvalidInjectionException`; at 900, the target class loaded successfully in the development server.

Trying Porting Lib as a dev runtime dependency encountered a Loom metadata mismatch: that dependency required newer Loom than the workspace. The reported automated runtime result therefore used the stand-in, **not a full Porting Lib launch**. Temporary simulation code was removed before building the release.

Subsequent user launches ran the actual pack successfully. One launcher banner appeared to classify an absent FREX integration target warning as fatal; that run exited normally, and the later user test reported the banner gone.

### Tradeoff

Priority is class-wide. Lowering it affects all of `MinecartMixin`, not only the rail overwrite. Another mod's higher-priority overwrite can win a conflict and alter this mod's behavior. This is a targeted interoperability fix, not a guarantee that all minecart-transforming mods can compose.

Do not "fix" a conflict by blindly making all injections optional or raising every priority; that can conceal broken gameplay or disable another mod's hooks.

## Kilt is historical, not supported integration

[PRs #12-#15](Change-history-and-methodology) experimented with Kilt rail hooks and separate rail/cart caps. User tests still reported speed clamping. [PR #16](https://github.com/Atlasroar/Modern_Minecarts/pull/16) removed the Kilt-specific source/metadata and restored the pre-Kilt movement overwrite.

The current JAR has no `KiltMinecartSpeedMixin` or `modernminecarts.kilt.mixins.json`. Do not document the earlier experiments as current compatibility, or infer that the Porting Lib priority change restores Kilt support.

## Adapter boundaries and porting

The repository's [PORTING.md](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/PORTING.md) recommends separating gameplay calculations from version adapters. `TrainEngineLogic` and `PoweredDetectorMotion` are pure calculations; world-state helpers and record application still depend on Minecraft types.

For a new version, update the toolchain first, then registries/identifiers, packet transport, NBT signatures, mixin targets, renderer APIs, screen APIs and resource formats. Preserve formulas where intended; do not duplicate them into each platform adapter.

High-risk areas are movement overwrite instruction layout, private-method invokers, entity tracking, furnace subclass overrides and renderer signatures. Production uses remapped names; tests must cover both development transformation and the playable JAR.

## Diagnostic logging

For a targeted test profile, add JVM arguments:

```text
-Dmixin.debug.verbose=true
-Dmixin.dumpTargetOnFailure=true
```

Verbose logging increases detail; dump-on-failure helps inspect transformed targets only when failures occur. Use `-Dmixin.debug.export=true` only when bytecode export is needed; it can write many classes under `.mixin.out`.

These are JVM system properties, not mod config entries. Remove them after diagnosis. `debug.log` is only available if the instance's logging configuration writes it; the Mixin flag alone does not guarantee that file.
