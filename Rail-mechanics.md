# Rail mechanics

[Home](Home) | [Configuration](Configuration-reference) | [Mixins](Mixins-and-compatibility)

Source: [rail classes](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/block/Custom), [MinecartMixin](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/mixin/MinecartMixin.java), and [tuning helpers](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/logic).

## Registry and state reference

Each listed block has an item with the same `modernminecarts:` ID.

| IDs | Class / base class | Important state |
| --- | --- | --- |
| `copper_rail`, `exposed_copper_rail`, `weathered_copper_rail`, `oxidized_copper_rail` | `CopperRailBlock` / `PoweredRailBlock` | `shape`, `powered`, `waterlogged`; oxidation stage is the block identity |
| `waxed_copper_rail`, `waxed_exposed_copper_rail`, `waxed_weathered_copper_rail`, `waxed_oxidized_copper_rail` | `WaxedCopperRailBlock` / `PoweredRailBlock` | Same rail states; wax is the block identity |
| `directed_powered_rail` | `DirectedPoweredRailBlock` / `PoweredRailBlock` | `shape`, `powered`, `waterlogged`, `reversed` |
| `powered_detector_rail` | `PoweredDetectorRailBlock` / `DetectorRailBlock` | Straight `shape`, `powered`, `waterlogged`, `weight_inverted`, `inverted` |
| `rail_crossing` | `RailCrossingBlock` / `AbstractRailBlock` | Flat `shape`, `waterlogged` |
| `rail_jump` | `SlopedRailBlock` / `AbstractRailBlock` | `shape`, fixed ascending `const_shape`, `waterlogged` |

## Speed selection

Speeds are blocks per tick. At 20 ticks per second, multiply by 20 for nominal blocks per second. They are caps, not guaranteed achieved speeds.

| Surface | Default cap | Selection |
| --- | ---: | --- |
| Vanilla Powered Rail | 1.0 | `MinecartTuning.poweredRailSpeed()` |
| Fresh copper / fresh waxed copper | 0.8 | `copperRailSpeed()` |
| Exposed / waxed exposed | 0.6 | `exposedCopperRailSpeed()` |
| Weathered / waxed weathered | 0.3 | `weatheredCopperRailSpeed()` |
| Oxidized / waxed oxidized | 0.2 | `oxidizedCopperRailSpeed()` |
| Ordinary rails, except crossing | 0.8 | `normalRailSpeed()` delegates to copper speed |
| Powered Directed Rail | 0.8 flat | Copper cap; ascending uses the smaller of copper and ascending cap |
| Unpowered Directed Rail | 1.0 cap, with braking | Powered-rail cap; cap does not imply propulsion |
| Ascending non-powered-rail surfaces | Up to 0.5 | Usually the smaller of selected rail speed and ascending cap |
| Crossing | Vanilla fallback (0.4 for ordinary carts) | Excluded from broad Copper-Rails speed replacement |

Furnace carts additionally apply engine and train limits. Furnace-specific rail look-ahead, water and slope handling is not byte-for-byte identical to ordinary-cart handling. Vanilla Powered Rails are selected separately in the ordinary-cart speed path; do not assume every rail uses one universal ascending formula.

The defaults descend with oxidation. Properties are independently configurable: the loader **does not reorder or enforce monotonic copper values** if a pack author supplies a different ordering.

## Copper lifecycle

`CopperRailBlock.randomTick()` delegates to degradation. `CustomOxidizable` maps fresh -> exposed -> weathered -> oxidized; the terminal stage has no next-stage random ticking. Waxed blocks do not implement that degradation path.

Honeycomb selects the waxed counterpart at the same stage. Axe use removes wax from waxed rails; subsequent scraping on unwaxed rails moves down a stage. State transfer uses `getStateWithProperties()` so compatible shape/power/water properties survive replacement.

Example integration utility, called with a copper rail state:

```java
import net.lordkipama.modernminecarts.block.Custom.CustomOxidizable;
import net.minecraft.block.BlockState;
import java.util.Optional;

public static Optional<BlockState> nextOxidation(BlockState current) {
    return CustomOxidizable.getIncreasedOxidationBlock(current.getBlock())
            .map(next -> next.getStateWithProperties(current));
}
```

Prefer the block-returning helpers for custom rails. The legacy `getDecreasedOxidationState()` and `getUnaffectedOxidationState()` helpers delegate to Minecraft's `Oxidizable` map, which is not the custom rail graph. Do not assume all similarly named helpers are interchangeable.

Related methodology: [PR #1](https://github.com/Atlasroar/Modern_Minecarts/pull/1) adopted Copper-Rails speed behavior while preserving crossings; [PR #11](https://github.com/Atlasroar/Modern_Minecarts/pull/11) made vanilla Powered Rails fastest by default.

## Directed rail placement, movement and visuals

Placement selects an axis from player facing, retaining an existing slope only when its axis agrees. Positive direction is east for X-axis shapes and south for Z-axis shapes:

| Facing | Flat shape | `reversed` | Travel vector |
| --- | --- | --- | --- |
| East | `east_west` | false | `(1, 0, 0)` |
| West | `east_west` | true | `(-1, 0, 0)` |
| South | `north_south` | false | `(0, 0, 1)` |
| North | `north_south` | true | `(0, 0, -1)` |

Empty-hand use cycles `REVERSED`. Rotation/mirroring transform both track shape and travel direction. Powered directed movement projects velocity onto the travel vector, adds propulsion, and caps the result through `getMaxSpeed()`; stationary carts receive an initial push. Unpowered rails retain braking behavior.

Read the direction with a guard; generic rail states do not contain `REVERSED`:

```java
import net.lordkipama.modernminecarts.block.Custom.DirectedPoweredRailBlock;
import net.lordkipama.modernminecarts.block.ModBlocks;
import net.minecraft.block.BlockState;
import net.minecraft.util.math.Vec3d;

public static Vec3d directedVector(BlockState state) {
    if (!state.isOf(ModBlocks.DIRECTED_POWERED_RAIL)) {
        throw new IllegalArgumentException("Expected a Directed Powered Rail");
    }
    return DirectedPoweredRailBlock.getTravelVector(state);
}
```

Logical direction and arrow rendering are separate contracts. Flat east/west models use Y rotations 90/270. Flat southbound forward uses 180; northbound reversed is unrotated. Reversed slopes use opposite raised models with compensating rotations to preserve the physical slope.

See [PR #3](https://github.com/Atlasroar/Modern_Minecarts/pull/3), [#17](https://github.com/Atlasroar/Modern_Minecarts/pull/17), [#18](https://github.com/Atlasroar/Modern_Minecarts/pull/18), and [#19](https://github.com/Atlasroar/Modern_Minecarts/pull/19). Those changes progressed from motion, to all four placements, to reversed visuals, to the southbound marking.

## Powered Detector Rail

`weight_inverted` changes the load/occupancy predicate; ordinary use toggles it. `inverted` changes the motion direction; sneak-use toggles it. Minecart items, hoppers, chests and barrels pass through the interaction handler instead.

For an inventory cart, activation requires comparator output 15 normally or 0 when weight-inverted. Otherwise, activation uses passenger occupancy or its inverse. Detection is local to the rail's cart box, **not an aggregate full-train fullness query**. It rechecks on collision and schedules checks every 20 ticks.

The pure `PoweredDetectorMotion.adjust(x, z, northSouth, inverted, powered)` returns a `Motion` record. With zero velocity and power, non-inverted north/south begins at Z = -0.02, while non-inverted east/west begins at X = +0.02. Inversion flips these launch directions. Faster opposing motion is reduced before the normal powered/braking branches.

Comparator output reports inventory fullness or command-cart success count. Redstone output is 15 when powered, with strong output upward.

## Crossings and jumps

A crossing allows only flat states. The movement overwrite selects north/south versus east/west from the dominant horizontal velocity, rather than forcing all incoming carts onto the stored state axis.

A jump stores fixed `CONST_SHAPE` so neighbor changes do not flatten the ramp. Placement follows facing; the stick callback can convert compatible ordinary rails. The off-rail overwrite preserves jump momentum and applies reduced air drag (`0.975`).

Jump and crossing are explicitly excluded from parts of ordinary rail-speed replacement. Test these boundaries when refactoring; a global speed substitution would violate the original crossing exception.

## Shared redstone propagation

`PoweredRailConnectivity` accepts neighboring `PoweredRailBlock` instances rather than only identical block types. It retains axis compatibility, powered-state checks, direct redstone checks and the traversal cutoff at distance 8. Vanilla, copper, waxed copper and directed rails participate; Powered Detector Rail has a different base class and is not automatically included in this helper.

[PR #6](https://github.com/Atlasroar/Modern_Minecarts/pull/6) replaced duplicated identity-based checks with this shared helper and an invoker for vanilla recursion.
