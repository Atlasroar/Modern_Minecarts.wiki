# Networking and persistence

[Home](Home) | [Developer API](Developer-API) | [Architecture](Architecture-and-source-map)

Source: [network package](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/network), [link packet](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/SyncChainedMinecartPacket.java), [screen handler](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/screen/FurnaceMinecartScreenHandler.java).

These channels are implementation protocols. There is no negotiated public protocol version; coordinate changes across client and server.

## Chain synchronization

Channel: **`modernminecarts:sync_chained_minecart`**, server -> client.

| Wire field, in order | Encoding |
| --- | --- |
| Parent present | Boolean |
| Parent entity ID | Signed int, only when present |
| Child present | Boolean |
| Child entity ID | Signed int, only when present |

These are entity IDs, **not UUIDs**. `ChainLinkSync.MISSING_ENTITY` is -1. `ChainLinkSync.of(parent, child)` handles nullable entities. The client handler reads the buffer then submits application to the client thread.

Applying a pair updates the loaded parent's child ID and loaded child's parent ID. If an entity is not yet available, that endpoint is not updated; there is no general pending-link retry queue in this helper.

`setLinkedParent()` on the server sends to tracking players. `setLinkedChild()` alone only updates local fields; it does not send a packet by itself. Reciprocal operations normally include the parent setter on the child. `EntityTrackerEntryMixin` sends both surrounding link pairs when a cart starts being tracked.

Do not register a second global receiver for this channel in an addon. Use interface methods and let the mod own its receiver.

## Rider intent

Channel: **`modernminecarts:minecart_rider_input`**, client -> server.

| Wire field, in order | Encoding |
| --- | --- |
| Sideways axis | Float, clamped to -1..1 |
| Forward axis | Float, clamped to -1..1 |

Yaw is not transmitted; the server uses the player's yaw. Nonfinite axes become zero. The receiver reads axes, schedules work with `server.execute`, confirms that the player is riding a cart and stores axes/world/tick keyed by player UUID.

Input older than five ticks, from a different world, or missing falls back to player velocity. Disconnect removes server input. The client sends each riding tick if `ClientPlayNetworking.canSend()` permits it, and clears input after dismounting.

Example helper call for world-space intent:

```java
import net.lordkipama.modernminecarts.network.MinecartRiderInput;
import net.minecraft.util.math.Vec3d;

public static Vec3d forwardIntentAtYaw(float yawDegrees) {
    return MinecartRiderInput.toWorldVector(0.0F, 1.0F, yawDegrees);
}
```

At yaw zero, forward is +Z; at yaw 90, forward is -X. Diagonal axes are normalized to avoid a larger-than-unit intent vector. Callers of this public conversion helper should supply finite inputs; the packet path does the explicit axis validation.

[PR #7](https://github.com/Atlasroar/Modern_Minecarts/pull/7) used a packet because the newer `getLastClientMoveIntent()` API is unavailable in Minecraft 1.20.1. The movement code projects the intent along the current track rather than accepting arbitrary world displacement.

## Persistent train state

| Location | Key / representation | Meaning |
| --- | --- | --- |
| Cart NBT | `ParentUuid` | Persistent linked-parent UUID, when set |
| Cart NBT | `ChildUuid` | Persistent linked-child UUID, when set |
| Chain item NBT | `ParentEntity` | Temporary selection for two-click player linking |
| Client cache | Parent/child integer entity IDs | Rendering/current tracking only |
| Furnace NBT | `Items` via `Inventories.writeNbt` | One-slot fuel inventory |
| Furnace NBT | `ModernMinecartsFuelBurnTime` | Total burn duration for GUI progress |
| Vanilla furnace NBT | Vanilla fuel/push fields | Managed by Minecraft's furnace entity |

A UUID cannot resolve an entity that is not loaded in the world. Null from `getLinkedParent()` is therefore not proof that no persisted UUID exists. Addons should not treat transient unloaded state as permission to rewrite train topology.

NBT hooks run at HEAD for chain fields and TAIL for additional furnace inventory fields. Do not change keys without explicit migration and save/reload tests.

## Furnace screen synchronization

Screen type: **`modernminecarts:furnace_minecart`**. It uses normal Minecraft screen-handler slot/property synchronization, not a custom furnace packet.

| Property index | Server value |
| --- | --- |
| 0 | Remaining fuel |
| 1 | Total fuel burn time |
| 2 | Speedometer display units |

Slot 0 is engine fuel; slots 1-27 are player main storage, and slots 28-36 are the hotbar. Fuel shift-click uses Minecraft's furnace fuel predicate. The entity permits use when alive/not removed and the player is within squared distance 64.

The client screen constructor creates a `SimpleInventory(1)` and `ArrayPropertyDelegate(3)` until normal synchronization fills them.

## Thread and side requirements

Do buffer reads during the networking callback, but perform entity/world mutation on the scheduled game thread. Do not retain and reread callback buffers after their lifecycle. Do not load `ClientWorld` or GUI classes from dedicated-server addon initialization.

There is no config-sync or remote administrator settings channel. A packet notifying clients of a chain does not transfer ownership of server links to clients.
