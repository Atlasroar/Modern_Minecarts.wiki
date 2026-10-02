# Furnace engines and trains

[Home](Home) | [Developer API](Developer-API) | [Configuration](Configuration-reference)

Source: [FurnaceMinecartMixin](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/mixin/FurnaceMinecartMixin.java), [TrainEngineLogic](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/logic/TrainEngineLogic.java), [HopperMinecartMixin](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/mixin/HopperMinecartMixin.java).

## Engine capabilities

The vanilla furnace entity gains `Inventory`, `NamedScreenHandlerFactory` and `ContainerMinecartInteface` through a mixin. It has one fuel slot, uses Minecraft's furnace fuel-time map, and opens `FurnaceMinecartScreenHandler` when interacted with.

At server tick HEAD, the engine counts children, considers whether it is the root, checks rail permission, prepares fuel and establishes push direction from the child position or existing velocity. A root may start fuel when it has a child or is already moving. A lone stationary cart without an established direction is not guaranteed to start itself merely because fuel is present.

At tick TAIL, burning engines may request chunk tickets, disallowed rail motion is stopped, velocity is capped and the lit flag is updated. `applySlowdown` also has a cap injection. These checks supplement vanilla furnace motion; they are not a replacement entity implementation.

## Speed cap and load behavior

`furnace_minecart_speed` defaults to **0.4 blocks/tick (8 blocks/second)**. It is read live through `MinecartTuning.furnaceMinecartSpeed()`, not baked into a final constant. It limits leading and linked furnace carts. A linked furnace's max-speed path caps its selected rail speed directly; a root also calculates load reduction.

Illustrative consumer of the actual helpers:

```java
import net.lordkipama.modernminecarts.logic.MinecartTuning;
import net.lordkipama.modernminecarts.logic.TrainEngineLogic;

public static double loadedEngineCap(double railCap, int children, int burningEngines) {
    double engineCap = Math.min(railCap, MinecartTuning.furnaceMinecartSpeed());
    return TrainEngineLogic.calculateSpeedLimit(engineCap, children, burningEngines);
}
```

The load helper computes `burning = max(1, burningFurnaces)` and `nonBurningCarts = max(0, children - burning + 1)`. Up to two non-burning carts per burning engine receive the input cap. Beyond that, each additional cart removes `cap / (10 * burning)`, with a floor of `min(cap, 0.2)`.

| Input cap | Children | Burning engines | Result |
| --- | ---: | ---: | ---: |
| 0.4 | 2 | 1 | 0.4 |
| 0.4 | 3 | 1 | 0.36 |
| 0.4 | 128 | 1 | 0.2 |
| 0.1 | 128 | 1 | 0.1 |

The last row is important: the older 0.2 floor would have exceeded a user-specified 0.1 cap. [PR #21](https://github.com/Atlasroar/Modern_Minecarts/pull/21) changed the floor and added regression coverage.

The speedometer uses `SPEEDOMETER_SCALE = 80`, which is a display scale, not a direct blocks-per-second conversion. Its GUI progress clamps to 32. The underlying engine limit and displayed needle height are different concepts.

## Fuel and linked storage

The fuel map is constructed from `AbstractFurnaceBlockEntity.createFuelTimeMap()`. `burnFuelTrain()` consumes from the engine slot, records remaining/total burn time and may recurse into an **immediate furnace child**. It does not skip arbitrary intervening non-furnace carts to discover every possible engine.

Storage refill traverses children, including hopper carts, and searches for the same fuel item just consumed. Fuel recipe remainders, including buckets, have specific handling. This is not a general "pick any best fuel from anywhere" policy.

The engine avoids starting a new fuel burn on an actively powered rail; `burnFuelTrain()` can delegate to an immediate furnace child instead. This does **not** establish that all already-burning engines freeze their remaining fuel on powered rails: the vanilla tick still participates. Avoid assuming universal fuel conservation from a feature-list shorthand.

Unpowered powered rails and inactive powered detectors disallow engine movement. Ordinary rails allow furnace propulsion when the cart is recognized as on rail.

## Chunk loading

When fuel is positive and the feature is enabled, the server adds a `ChunkTicketType.PORTAL` ticket at the current chunk with argument 3. This is a burning-engine ticket, not unconditional world loading. Existing vanilla ticket lifetime and server chunk behavior still apply.

Disable `enable_furnace_minecart_chunkloading` if a pack's chunk policy disallows locomotive tickets. Do not infer that an unloaded or unresolved linked cart can always be found through a UUID.

## Chaining and breakaway

Server links persist as UUIDs and client links use entity IDs. Each cart has at most one parent and one child. `MinecartMixin.tick()` at HEAD pulls a child toward its parent using their distance and parent velocity.

The current following policy uses center distance minus 1:

| Adjusted distance | Response |
| --- | --- |
| Greater than 4 (center distance greater than 5) | Unlink and drop a chain |
| Greater than 1 | Pull toward parent; if moving, scale by parent's velocity magnitude and separation |
| Less than 0.8 | Small separating velocity |
| Between 0.8 and 1 | Zero following velocity |

This is a simple tick-based follower, not a rigid coupler or synchronized train physics solver. Rail limits, curves, slopes, collisions, entity tick order and unloaded entities can still affect separation. Lowering furnace speed reduces engine pace but does not change the break threshold.

The maintainer reported normal operation after testing 1.3.10. Treat that result separately from proving no train can ever break on any layout.

## Cargo routing, not a virtual merged inventory

`TrainInventoryUtil.collectStorageInventories()` returns actual linked inventories. It excludes the origin and furnace carts, optionally excludes hoppers, protects against repeated UUIDs and bounds each traversal direction to 128 steps.

`HopperMinecartMixin` performs server-side full-stack transfers when alive and enabled. At comparator output at least 3, it can move a full stack from hopper slots 0-3 to a valid empty storage slot. Below that threshold it can refill empty slot 4 from a full storage stack. It handles one successful transfer per helper call.

This implements train cargo sharing through movement between real inventories. It does **not** register a combined chest GUI, flatten all train slots into one `Inventory`, or provide arbitrary partial-stack balancing.
