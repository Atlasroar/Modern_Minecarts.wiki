# Architecture and source map

[Home](Home) | [Developer API](Developer-API) | [JAR breakdown](Internal-JAR-breakdown)

All Java code lives under `net.lordkipama.modernminecarts`. The table covers all **39 Java source files** in the snapshot. Paths below are relative to [the package source directory](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts).

## Initialization and runtime flow

`ModernMinecarts.onInitialize()` loads properties, registers resource conditions, initializes block registration and screen handlers, installs the rider-input receiver, populates creative entries and installs stick/chain interaction callbacks. `ModBlocks` performs block/item registration through static field initialization.

`ModernMinecartsClient.onInitializeClient()` installs the furnace screen, chain receiver, rider-input client tick and cutout rendering for rails. `ModernMinecartsModMenu` supplies the optional configuration screen. The data-generation entrypoint exists but currently registers no providers.

Movement is primarily implemented by transforming vanilla entities, not by registering custom minecart entity types:

```text
Fabric common entrypoint
  -> properties / block-item registry / callbacks / server packet receiver
Vanilla AbstractMinecartEntity + MinecartMixin
  -> rail movement / rail limits / chaining / persistence
Vanilla FurnaceMinecartEntity + FurnaceMinecartMixin
  -> one-slot fuel inventory / screen / train load / engine cap
Vanilla HopperMinecartEntity + HopperMinecartMixin
  -> storage-routing tick
Fabric client entrypoint
  -> chain visualization / screen / input sender / rail cutout rendering
```

## Source directory inventory

| Source | Responsibility |
| --- | --- |
| `ModernMinecarts.java` | Common entrypoint, stick conversion, chain interactions, identifier helper |
| `ModernMinecartsClient.java` | Client entrypoint, screens, receivers, input tick, render layers |
| `ModernMinecartsConfig.java` | Properties load/save, validation, migration, live getters |
| `ModernMinecartsDataGenerator.java` | Empty datagen entrypoint |
| `SyncChainedMinecartPacket.java` | Server-to-client link packet and client handler |
| `block/ModBlocks.java` | Twelve rail blocks and corresponding items |
| `block/Custom/CopperRailBlock.java` | Oxidizing powered rail, honeycomb/axe interaction |
| `block/Custom/WaxedCopperRailBlock.java` | Non-oxidizing counterpart and wax removal |
| `block/Custom/CustomOxidizable.java` | Degradation graph and helpers |
| `block/Custom/DirectedPoweredRailBlock.java` | Direction property, placement, rotation, mirror, reversal |
| `block/Custom/PoweredDetectorRailBlock.java` | Occupancy/fullness activation, inversion, comparator |
| `block/Custom/RailCrossingBlock.java` | Flat-only crossing state |
| `block/Custom/SlopedRailBlock.java` | Fixed ramp orientation and support behavior |
| `client/FurnaceMinecartScreen.java` | Fuel/flame/speedometer rendering |
| `client/ModernMinecartsConfigScreen.java` | Seven speed sliders, six feature buttons, save feedback |
| `client/ModernMinecartsModMenu.java` | Optional Mod Menu factory |
| `interfaces/ChainMinecartInterface.java` | Parent/child link access, setters and helper operations |
| `interfaces/ContainerMinecartInteface.java` | Engine/train inventory, load and display hooks |
| `item/FeatureToggleBlockItem.java` | Prevent placement when a feature is disabled |
| `logic/MinecartTuning.java` | Shared speed getters and constants |
| `logic/PoweredDetectorMotion.java` | Pure horizontal detector velocity calculation |
| `logic/PoweredRailConnectivity.java` | Mixed-type powered rail recursion |
| `logic/TrainEngineLogic.java` | Pure train-load speed and speedometer conversion |
| `mixin/MinecartMixin.java` | Core motion overwrites, speed selection, links and NBT |
| `mixin/FurnaceMinecartMixin.java` | Engine inventory, fuel, GUI, speed caps and chunk tickets |
| `mixin/HopperMinecartMixin.java` | Full-stack cargo transfers between linked storage |
| `mixin/MinecartEntityRendererMixin.java` | Render chain geometry between linked carts |
| `mixin/EntityTrackerEntryMixin.java` | Send initial chain state to new trackers |
| `mixin/MinecartInvoker.java` | Access vanilla protected/private motion helpers |
| `mixin/PoweredRailBlockInvoker.java` | Access powered-rail recursive traversal |
| `mixin/PoweredRailBlockMixin.java` | Substitute common mixed-rail connectivity check |
| `network/ChainLinkSync.java` | Parent/child entity-ID value object and client application |
| `network/MinecartRiderInput.java` | Server receiver, input expiry, vector conversion, packet construction |
| `network/MinecartRiderInputClient.java` | Send riding input each client tick |
| `resource/ModResourceConditions.java` | `modernminecarts:feature_enabled` loader condition |
| `screen/FurnaceMinecartFuelSlot.java` | Furnace-compatible fuel validation |
| `screen/FurnaceMinecartScreenHandler.java` | Fuel/player slots, shift-click, property synchronization |
| `screen/ModScreenHandlers.java` | Register `modernminecarts:furnace_minecart` screen type |
| `util/TrainInventoryUtil.java` | Bounded, cycle-aware linked storage traversal |

## Side ownership

The server owns persistent links, fuel consumption, inventory mutation, movement and chunk tickets. The client sends rider intent and renders the server's link state; a client link setter does not persist a train.

Properties are process-local static state. Single-player shares a process with its integrated server; multiplayer does not automatically share client configuration with a dedicated server. There is no config synchronization channel.

## Extension boundaries

Prefer `MinecartTuning`, `TrainEngineLogic`, `TrainInventoryUtil` and runtime interface checks. Accessors under `mixin` are implementation details tied to vanilla signatures. `block.Custom` uses a capitalized package segment: imports must preserve it.

`ContainerMinecartInteface` is spelled that way in the source, including the missing "r". It is not `ContainerMinecartInterface`; changing the spelling would be a source/binary compatibility change.
