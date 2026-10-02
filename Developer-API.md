# Developer API

[Home](Home) | [Build setup](Build-and-development) | [Networking](Networking-and-persistence)

These are **existing internal integration surfaces**, not a promise of semantic-versioned API stability. All examples target 1.3.10, Fabric/Yarn 1.20.1. Compile against the mod through Loom and declare an appropriate runtime dependency.

## Runtime chain capability

Source: [ChainMinecartInterface](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/interfaces/ChainMinecartInterface.java).

| Method | Contract / caution |
| --- | --- |
| `getLinkedParent()`, `getLinkedChild()` | Nullable `AbstractMinecartEntity`; unresolved server UUID or missing client entity can return null |
| `setLinkedParent(parent)`, `setLinkedChild(child)` | Set one end; low-level operations, not validated interaction transactions |
| `setLinkedParentClient(id)`, `setLinkedChildClient(id)` | Client visualization cache; not server persistence |
| `asAbstractMinecartEntity()` | Assumes implementation is an actual cart |
| `setParentChild(parent, child)` | Updates reciprocal link; clears parent's old child; does not perform all cycle/reparent checks |
| `unsetParentChild(parent, child)` | Nullable endpoints; clears supplied parent child and supplied child parent |

Use a capability guard instead of constructing/casting a mixin object:

```java
import net.lordkipama.modernminecarts.interfaces.ChainMinecartInterface;
import net.minecraft.entity.vehicle.AbstractMinecartEntity;
import java.util.Optional;

public static Optional<AbstractMinecartEntity> linkedChild(AbstractMinecartEntity cart) {
    if (cart instanceof ChainMinecartInterface links) {
        return Optional.ofNullable(links.getLinkedChild());
    }
    return Optional.empty();
}
```

This fallback is appropriate for a read-only optional-capability query. If an operation requires the capability, fail explicitly instead of silently reporting that a link was created.

### Creating or removing links

Only mutate on the logical server thread. Before calling a helper, validate same world, live entities, no self-link, no cycle, feature policy and correct existing reciprocal links. Resolve/detach a child's old parent and a parent's old child deliberately. The low-level helper is not a substitute for the player callback's validation or chain-item accounting.

Illustrative call **after** those validations:

```java
import net.lordkipama.modernminecarts.interfaces.ChainMinecartInterface;

public static void connectValidatedEndpoints(
        ChainMinecartInterface parent,
        ChainMinecartInterface child
) {
    ChainMinecartInterface.setParentChild(parent, child);
}
```

The wrapper intentionally demonstrates only the helper invocation; it does not claim to be a safe standalone command implementation. For removal, pass the actual reciprocal pair to `unsetParentChild`, not two unrelated carts. The server parent setter triggers link synchronization for tracking players; the child setter alone does not.

The chain source retains Cammie's attribution and custom license notice; see [Credits](Credits-and-licensing) before copying implementation code.

## Engine/container capability

Source: [ContainerMinecartInteface](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/interfaces/ContainerMinecartInteface.java). Preserve the exact spelling.

| Method | Return / effect |
| --- | --- |
| `setNumberOfChildren(int)` | Set load count; furnace implementation clamps negative input |
| `getChainInventories()` | `List<Inventory>`; furnace implementation collects child storage including hoppers |
| `calculateActualSpeedForDisplay()` | Integer display units, not raw blocks/tick |
| `burnFuelTrain()` | Mutates fuel/inventory and returns participating burn count; not a read-only predicate |
| `limitTrainSpeed(double railSpeed)` | Returns load-limited speed; furnace implementation also updates display-limit state |

The default methods are no-ops/empty/zero/pass-through. Merely implementing this interface without real behavior does not create a functioning engine. Vanilla furnace carts gain it via `FurnaceMinecartMixin`; chest carts are not given it merely because they store items.

## Linked inventory discovery

Source: [TrainInventoryUtil](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/util/TrainInventoryUtil.java).

```java
import net.lordkipama.modernminecarts.util.TrainInventoryUtil;
import net.minecraft.entity.vehicle.AbstractMinecartEntity;
import net.minecraft.inventory.Inventory;
import java.util.List;

public static List<Inventory> connectedCargo(AbstractMinecartEntity cart) {
    return TrainInventoryUtil.collectStorageInventories(cart, true, true, true);
}
```

Arguments are `origin`, `includeParents`, `includeChildren`, `includeHoppers`. The origin is excluded; furnaces are excluded; returned inventories are live references. Traversal reverses each directional list before adding it; do not assume nearest-first ordering. This helper assumes Modern Minecarts' chain mixin is active.

Inventory writers must honor `isValid`, slot/item capacity and any integration-specific insertion rules; call `markDirty()` after mutation. The result does not supply sided hopper insertion semantics or an atomic multi-inventory transaction.

## Tuning and pure logic

Source: [logic package](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/logic).

| Surface | Usage |
| --- | --- |
| `MinecartTuning.copperRailSpeed()` and oxidation getters | Live stage-specific properties |
| `poweredRailSpeed()`, `ascendingCopperRailSpeed()`, `furnaceMinecartSpeed()` | Live configured caps |
| `normalRailSpeed()` | Current ordinary rail cap, delegated to copper |
| `directedPoweredRailSpeed()` / `(ascending)` / `(ascending, powered)` | Directed selection with slope and power handling |
| `TrainEngineLogic.calculateSpeedLimit(cap, children, burning)` | Pure load formula |
| `speedToDisplayUnits(speed)` | Scale raw speed by 80 and round, nonnegative result |
| `calculateSpeedometerValue(actual, limit)` | Limit-aware display calculation |
| `PoweredDetectorMotion.adjust(x, z, northSouth, inverted, powered)` | Pure horizontal motion result record |
| `PoweredRailConnectivity.isPoweredByOtherRails(...)` | World-dependent recursion helper; assumes powered-rail state and mixin invoker |

Read these helpers on the game thread after common initialization. Do not cache a live getter into a permanent constant if users should be able to change settings in Mod Menu.

## Block and screen surfaces

`ModBlocks` exposes `Block` fields for all twelve rail IDs. A field's declared type is `Block`; use the correct block/property guard when reading custom states. `DirectedPoweredRailBlock.getTravelVector(state)` is public; its direction helpers are private.

`ModScreenHandlers.FURNACE_MINECART` is the registered screen type. `FurnaceMinecartScreenHandler` accepts a one-slot `Inventory` and a three-value `PropertyDelegate`, or constructs client placeholder state with `(syncId, playerInventory)`. Its `isBurning()`, `getBurnProgress()` and `getSpeedProgress()` expose GUI values.

Do not call common registration methods again from an addon; duplicate registration is not an API extension mechanism.

## Configuration and identifier use

`ModernMinecarts.id(String)` returns an `Identifier` in the mod namespace. `ModernMinecartsConfig` has public getters, `load(Logger)`, `save(Logger)` and `apply(...)`. The [Configuration reference](Configuration-reference) documents the complete argument order.

There is no setter for one speed. To change one value programmatically while preserving the rest, supply all existing getter values except the intended replacement to `apply`. Check its boolean result and report failed saves. An addon should not call `load()` every tick: it reads disk and writes the normalized configuration.

## Not provided

No public train event bus, virtual shared-inventory GUI, custom entity factory, chain-strength setting, configuration sync protocol, stable Maven SDK or universal arbitrary-rail speed registration API exists in this snapshot. Subclassing `PoweredRailBlock` helps mixed redstone propagation, but does not automatically add a new oxidation stage or bespoke cart-speed rule.
