# Resources and datapacks

[Home](Home) | [Rail mechanics](Rail-mechanics) | [JAR breakdown](Internal-JAR-breakdown)

Source: [resources directory](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/resources), [resource conditions](https://github.com/Atlasroar/Modern_Minecarts/blob/v1.3.10-1.20.1/src/main/java/net/lordkipama/modernminecarts/resource/ModResourceConditions.java).

## Data versus client assets

`data/<namespace>/...` supplies recipes, advancements, tags and loot. `assets/modernminecarts/...` supplies models, textures, blockstates and English UI names. ZIP paths and Minecraft resource locations use `/`; Windows filesystem examples below use `\`.

The registered Fabric datagen entrypoint is empty. Existing JSON is maintained directly; running datagen does not rebuild all these definitions.

## Recipe IDs

| Recipe ID | Default result count |
| --- | ---: |
| `modernminecarts:copper_rail` | 6 |
| `modernminecarts:directed_powered_rail_recipe` | 3 |
| `modernminecarts:powered_detector_rail` | 6 |
| `modernminecarts:rail_crossing_recipe` | 2 |
| `modernminecarts:rail_jump` | 1 |
| `modernminecarts:waxed_copper_rail` | 1 |
| `modernminecarts:waxed_exposed_copper_rail` | 1 |
| `modernminecarts:waxed_weathered_copper_rail` | 1 |
| `modernminecarts:waxed_oxidized_copper_rail` | 1 |
| `minecraft:powered_rail` | 12 |

Use [the actual mod recipes](https://github.com/Atlasroar/Modern_Minecarts/tree/v1.3.10-1.20.1/src/main/resources/data/modernminecarts/recipes) when preserving ingredients. These use vanilla shaped/shapeless serializers, not a custom yield-config serializer.

## Working override example

To change fresh Copper Rail output to 12, put this at:

```text
<world>\datapacks\my_rail_recipes\data\modernminecarts\recipes\copper_rail.json
```

```json
{
  "type": "minecraft:crafting_shaped",
  "fabric:load_conditions": [
    {
      "condition": "modernminecarts:feature_enabled",
      "feature": "copper_rails"
    }
  ],
  "category": "misc",
  "pattern": ["X X", "X#X", "XRX"],
  "key": {
    "X": {"item": "minecraft:copper_ingot"},
    "#": {"item": "minecraft:stick"},
    "R": {"item": "minecraft:redstone"}
  },
  "result": {
    "item": "modernminecarts:copper_rail",
    "count": 12
  }
}
```

Add `pack.mcmeta` at the datapack root:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "Modern Minecarts recipe overrides for Minecraft 1.20.1"
  }
}
```

Select/enable the pack and run `/reload`; use `/datapack list` to check loading. Higher-priority packs with the same resource ID win. To override vanilla Powered Rails, the path is `data\minecraft\recipes\powered_rail.json`, not the mod namespace.

## Feature load conditions

Condition ID: `modernminecarts:feature_enabled`. Supported `feature` strings:

| String | Property |
| --- | --- |
| `copper_rails` | `enable_copper_rails` |
| `rail_crossing` | `enable_rail_crossing` |
| `powered_detector_rail` | `enable_powered_detector_rail` |
| `rail_jump` | `enable_rail_jump` |

Unknown feature strings throw `IllegalArgumentException`, not a permissive fallback. Removing the condition from a recipe override can make that recipe load even when the feature is disabled, but placement restrictions still apply.

Registered blocks/items are not removed when features are disabled. This separates persistent registry identity from feature availability.

## Tags, loot and advancements

Both `minecraft:rails` and `modernminecarts:rails` block/item tags are supplied. Integrations should inspect the target tag rather than assume all custom rail states accept `Properties.RAIL_SHAPE`; straight rails and crossings have different shape properties.

Each of the twelve rails has a block loot table. Recipe advancements cover craftable mod rails, while vanilla husbandry wax-on/wax-off advancements include rail interactions. Replacing a recipe does not automatically rewrite its unlock advancement.

## Blockstates and visual methodology

`directed_powered_rail.json` provides **24 explicit variants**: six shapes, two powered states and two reversed states. The underlying waterlogged property does not require separate visual variants.

An illustrative fragment for flat unpowered east/west:

```json
{
  "variants": {
    "powered=false,reversed=false,shape=east_west": {
      "model": "modernminecarts:block/directed_powered_rail",
      "y": 90
    },
    "powered=false,reversed=true,shape=east_west": {
      "model": "modernminecarts:block/directed_powered_rail",
      "y": 270
    }
  }
}
```

This fragment explains the difference, not a complete replacement blockstate file. Maintain all 24 variants when replacing the resource. Powered versions select the `_on` models; slope variants use raised model families.

The directed texture plane needs Fabric's cutout layer to respect transparent pixels. [PR #5](https://github.com/Atlasroar/Modern_Minecarts/pull/5) fixed that render registration; changing the PNG alone would not fix opaque rendering.

[PR #18](https://github.com/Atlasroar/Modern_Minecarts/pull/18) fixed reversed markings, and [#19](https://github.com/Atlasroar/Modern_Minecarts/pull/19) fixed southbound markings. Java direction mapping and JSON arrow orientation require independent verification.

There is no current 3D rail implementation. The chain renderer is an entity-link renderer, not a 3D replacement for rail block geometry.

## Extending a rail resource family

Keep registry ID, item, blockstate, model, texture, loot, recipe, advancement and tags coherent. Add cutout registration where transparency requires it. Adding a model does not register a block; adding a block does not automatically install its speed rule.

Recipe methodology changed in [PR #8](https://github.com/Atlasroar/Modern_Minecarts/pull/8): use Minecraft's established data replacement mechanism rather than introducing another serializer/configuration path.
