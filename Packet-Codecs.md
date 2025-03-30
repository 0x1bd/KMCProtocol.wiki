### Creating a packet
To create a packet, create a class (optionally data) and make it extend Minecraft packet:
```kotlin
data class ServerboundTestPacket() : MinecraftPacket
```

### Metadata
Then, to associate some metadata (id, direction, state) annotate the packet with `@PacketMetadata`:
```kotlin
@PacketMetadata(
    id = 0x00,
    direction = Direction.SERVERBOUND,
    state = ProtocolState.HANDSHAKE,
)
data class ServerboundTestPacket() : MinecraftPacket
```

### Codec
Every packet requires to declare a corresponding codec. Technically, codecs can be defined anywhere however it is recommended to create a companion object for the packet.
```kotlin
...
data class ServerboundTestPacket() : MinecraftPacket {

    companion object {
        val CODEC = PacketCodec<ServerboundTestPacket> {

        }
    }

}
```

### Packet data
Since a packet probably needs to carry data, we need to add a field to the constructor and codec:
```kotlin
...
data class ServerboundTestPacket(
    val testField: Int // VarInt
) : MinecraftPacket {

    companion object {
        val CODEC = PacketCodec<ServerboundTestPacket> {
            element(ServerboundTestPacket::testField, VarIntCodec)
        }
    }

}
```

All element codecs can be found [here](https://github.com/0x1bd/KMCProtocol/tree/master/protocol/src/main/kotlin/de/kvxd/kmcprotocol/codec/codecs)