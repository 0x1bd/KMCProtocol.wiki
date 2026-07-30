# Extensions

```kotlin
dependencies {
    implementation("org.kvxd:kmcprotocol-extensions:0.1.0")
}
```

`minecraft-data` describes the whole protocol except for five payloads it leaves as raw bytes. Four
of those are genuinely opaque on the wire; the fifth — chunk data has real structure that just
isn't in the schema. This module decodes all of them. It is optional.

| Payload | Why it is opaque | Extension |
| --- | --- | --- |
| `map_chunk.chunkData` | palette-encoded block and biome storage | `ChunkSections` |
| `chunk_biomes.data` | biome containers only | `ChunkSections.decodeBiomes` |
| `custom_payload.data` | plugin channels, opaque by design | `PluginMessageRegistry` |
| `chat_session_update.publicKey` | X.509 RSA key | `ProfilePublicKeys` |
| `chat_session_update.signature` | Mojang's signature over the key | `ProfilePublicKeys.verify` |

## Chunk sections

A chunk's `chunkData` is a run of sections, each holding a block-state container over 4096 entries
and a biome container over 64. Each container is a bit-packed array plus a palette.

```kotlin
val format = ChunkFormat.v1_18(sectionCount = 24)
val sections = ChunkSections.decode(packet.chunkData, format)

val section = sections[4]
println(section.blockCount)
println(section.blockStateAt(x = 3, y = 7, z = 11))
println(section.biomeAt(x = 0, y = 1, z = 2))
```

Values are registry ID's. Resolving them needs the registry data the server sent during
configuration, which is your side of the job.

Decoding preserves the palette exactly as it arrived:

```kotlin
val bytes = ChunkSections.encode(sections, format)   // == packet.chunkData
```

### Section count

`sectionCount` is the world height in sections and comes from the dimension, not the packet.
Overworld is 24 (`-64..320`), Nether and End are 16.

### Format generations

Two fields have changed across versions, so `ChunkFormat` makes them explicit:

| Preset | `longArrayLengthPrefixed` | `hasFluidCount` |
| --- | --- | --- |
| `ChunkFormat.v1_18()` | yes | no |
| `ChunkFormat.v1_21_5()` | no | no |
| `ChunkFormat.v26_1()` | no | yes |

`longArrayLengthPrefixed`: older versions write a VarInt count before the packed longs. Newer ones
derive it from the bit width. `hasFluidCount`: 26.1 added a second `short` after `blockCount`.

The 26.1 shape is verified directly against Minecraft 26.1.2's `LevelChunkSection` and
`PalettedContainer`. The version boundaries for the other two presets are from the protocol history
rather than from source, so if you hit a version near a boundary, build a `ChunkFormat` explicitly:

```kotlin
ChunkFormat(sectionCount = 24, hasFluidCount = false, longArrayLengthPrefixed = true)
```

A wrong flag fails immediately. The container declares a long count that will not match the bit
width, or the section run leaves trailing bytes.

### Palettes

```kotlin
when (val palette = section.blockStates.palette) {
    is Palette.Single -> palette.value          // whole section is one block
    is Palette.Indirect -> palette.values       // ids indexed by the packed array
    Palette.Direct -> Unit                      // packed values are ids already
}

section.blockStates.toIntArray()                // all 4096, resolved
```

## Plugin messages

`custom_payload` carries whatever the channel says. The two vanilla channels are built in:

```kotlin
PluginMessages.decodeBrand(packet.data)                    // "vanilla"
PluginMessages.encodeBrand("kmcprotocol")

PluginMessages.decodeChannels(packet.data)                 // register / unregister
PluginMessages.encodeChannels(listOf("minecraft:brand"))
```

For your own channels, register a serializer and reuse the packet codec, so payloads get the same
wire types as packets:

```kotlin
@Serializable
data class Hello(val name: String, val level: Int)

val registry = PluginMessageRegistry().register("kmc:hello", serializer<Hello>())

val bytes = registry.encode("kmc:hello", Hello("kvxd", 42))
val value = registry.decodeAs<Hello>("kmc:hello", bytes)
```

Unregistered channels and payloads with trailing bytes both raise `KmcProtocolException`.

## Chat session keys

`chat_session_update` carries the player's RSA public key plus Mojang's signature over it.

```kotlin
val key = ProfilePublicKeys.decode(packet.publicKey)

val trusted = ProfilePublicKeys.verify(
    profileId,              // the player's UUID from login, NOT packet.sessionUUID
    packet.expireTime,
    packet.publicKey,
    packet.signature,
    mojangPublicKey,
)
```

The signed payload is `profileId ‖ expiresAt ‖ key` in big-endian. `signableBytes` produces exactly
those bytes if you want to verify with your own `Signature`. Note the two algorithms are different,
and both are exposed as constants:

- `AuthoritySignatureAlgorithm` (`SHA1withRSA`): Mojang's signature over the profile key, i.e. what
  `verify` above checks
- `MessageSignatureAlgorithm` (`SHA256withRSA`): the player's own signatures over chat messages,
  made with the key this packet delivers

Fetching Mojang's authority key is out of scope.
