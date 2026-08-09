```kotlin
val data = Protocols.V1_20_4.requireMinecraftData()

Blocks.RedstoneWire.minStateId                  // 2978
BlockStates.repeater(delay = 3, facing = Facing.East)
BlockStates.repeaterFacing(5927)                // Facing.East
Items.Elytra.maxDurability                      // 432
Entities.Allay.height                           // 0.6
```

The same `minecraft-data` pin that produces packets also produces every block, item and entity the
version defines. 

## Enabling

Data generation is on by default. The plugin fetches `blocks.json`, `items.json` and `entities.json` alongside
`protocol.json`, then generates Kotlin into `build/generated/sources/kmcMinecraftData/kotlin`.

```kotlin
kmcProtocol {
    versions("1.20.4")

    generateMinecraftData.set(true)      // the data classes and lookups
    generateNamedAccessors.set(true)     // Blocks / Items / Entities / BlockStates / enums
}
```

| Setting | Default | What |
| --- | --- | --- |
| `generateMinecraftData` | `true` | fetch and generate block, item and entity data |
| `generateNamedAccessors` | `true` | typed constants, state builders and state enums |
| `minecraftDataSets` | `blocks, items, entities` | which `minecraft-data` datasets to fetch |
| `minecraftDataPackage` | `org.kvxd.kmcprotocol.data.generated` | package root, one subpackage per version |
| `minecraftDataChunkSize` | `32` | entries per generated initializer function |
| `minecraftDataOutputDirectory` | `build/generated/sources/kmcMinecraftData/kotlin` | where sources land |

```
./gradlew build -PkmcGenerateMinecraftData=false -PkmcGenerateNamedAccessors=false
```

With data generation off, `Protocols` carries no data source and `requireMinecraftData()` throws.

## Reaching the data

```kotlin
Protocols.V1_20_4.minecraftData          // MinecraftData?, null when generation is off
Protocols.V1_20_4.requireMinecraftData() // throws MinecraftDataException instead
```

```kotlin
data.blocks                              // List<BlockData>, in registry order
data.items
data.entities

data.block(1)                            // by numeric id
data.block("stone")                      // by name, "minecraft:" prefix optional
data.blockByStateId(5927)                // the block owning a block state id
data.item("elytra")
data.entity("allay")

data.requireBlock("repeater")            // same, but throws instead of returning null
```

`blockState` parses the usual textual form:

```kotlin
data.blockState("minecraft:repeater[delay=3,facing=east]")   // 5927
data.blockState("repeater")                                  // the default state
```

## Typed accessors

```kotlin
import org.kvxd.kmcprotocol.data.generated.v1_20_4.*

Blocks.Stone            // BlockData
Items.Elytra            // ItemData
Entities.Creeper        // EntityData
```

Every block with state properties gets a builder plus one reader per property. Builder parameters
default to the block's vanilla default state.

```kotlin
val state = BlockStates.repeater(delay = 3, facing = Facing.East, powered = true)   // 5927

BlockStates.repeaterDelay(state)     // 3
BlockStates.repeaterFacing(state)    // Facing.East
BlockStates.repeaterPowered(state)   // true
```

Property types follow `minecraft-data`: `bool` becomes `Boolean`, `int` becomes `Int` in the
property's own range (repeater delay is `1..4`), and `enum` becomes a generated enum
whose order matches the state order.

Generated bodies are pure arithmetic with no allocation and no lookup tables:

```kotlin
public fun repeater(
  delay: Int = 1, facing: Facing = Facing.North,
  locked: Boolean = false, powered: Boolean = false,
): Int = 5_881 + (delay - 1) * 16 + facing.ordinal * 4 + (if (locked) 0 else 1) * 2 + (if (powered) 0 else 1)
```

### Enum names

Enums are deduplicated per property name and value set. When one property name has several value
sets, the smallest gets the clean name and the rest are numbered by size:

| Enum | Values | Used by |
| --- | --- | --- |
| `Facing` | north, south, west, east | buttons, doors, repeaters |
| `Facing2` | down, north, south, west, east | hoppers |
| `Facing3` | north, east, south, west, up, down | barrels, amethyst clusters |
| `East` | none, low, tall | walls |
| `East2` | up, side, none | redstone wire |

## Block states

Post-flattening versions assign every block a contiguous range of state ids, and each state property
has a stride within that range. `BlockData` exposes the arithmetic if you need it without the
generated helpers:

```kotlin
val block = data.requireBlock("repeater")
val facing = block.requireProperty("facing")

block.minStateId..block.maxStateId       // 5881..5944
block.stateCount                         // 64
block.value(5927, facing)                // "east"
block.withValue(5927, facing, "north")
block.stateOf(mapOf("delay" to "3", "facing" to "east"))
block.propertiesOf(5927)                 // ordered map of every property
block.describe(5927)                     // "repeater[delay=3,facing=east,...]"
```

Versions before 1.13 have no state ids at all:

```kotlin
data.supportsBlockStates                 // false on 1.12.2 and earlier
data.blockStateCount                     // 0
data.blockByStateId(0)                   // null
```

No `BlockStates` object or state enums are generated for those versions, and `states` is empty on
every block.

## What each type carries

Every field `minecraft-data` publishes is kept.

| `BlockData` | |
| --- | --- |
| `id`, `name`, `displayName` | registry identity |
| `minStateId`, `maxStateId`, `defaultState`, `stateCount` | state id range |
| `states` | `List<BlockStateProperty>`: name, type, values, stride |
| `boundingBox` | `BoundingBox.Block` or `.Empty` |
| `transparent`, `emitLight`, `filterLight` | lighting |
| `hardness`, `resistance`, `diggable`, `harvestTools` | mining `harvestTools` is a set of item ids |
| `material`, `materials` | see the caveat below |
| `drops` | `List<BlockDrop>`: item id, and metadata or counts on old versions |
| `stackSize`, `variations` | |

| `ItemData` | |
| --- | --- |
| `id`, `name`, `displayName`, `stackSize` | |
| `maxDurability` | null for items that do not wear |
| `enchantCategories`, `repairWith`, `variations` | |

| `EntityData` | |
| --- | --- |
| `id`, `internalId`, `name`, `displayName` | |
| `type`, `category` | e.g. `mob`, `Passive mobs` |
| `width`, `height` | hitbox, null where the source omits it |
| `metadataKeys` | tracked metadata fields, in index order |

### On `material`

`material` is tool-based in modern versions, so it reads `mineable/pickaxe`, `mineable/axe` or
`default`.

```kotlin
Blocks.Stone.material     // "mineable/pickaxe"
Blocks.Glass.material     // "default"
Blocks.BlackWool.material // "wool"
```

## Version coverage

`minecraft-data` ships `blocks` for all 72 versions it knows, and `items` and `entities` for 71.
