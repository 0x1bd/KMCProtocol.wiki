A Kotlin library for the Minecraft Java protocol. Packet classes are generated at build time from
PrismarineJS `minecraft-data`, so any version it ships can be spoken from one JVM.

```kotlin
val client = Client.connect("127.0.0.1", 25565, Protocols.V1_21_4.protocolData())
client.send(ServerboundSetProtocolPacket(769, "localhost", 25565, 1))
val response = client.receive()
```

## Artifacts

| Coordinates | What |
| --- | --- |
| `org.kvxd:kmcprotocol` | runtime library |
| `org.kvxd:kmcprotocol-gradle-plugin` | codegen plugin, id `org.kvxd.kmcprotocol` |
| `org.kvxd:kmcprotocol-extensions` | optional decoders for opaque payloads |

## Pages

- **[Getting Started](Getting-Started)**: apply the plugin, generate packets, open a connection
- **[Data Flow](Data-Flow)**: protocol states, the connection lifecycle, automatic flow control
- **[Compression](Compression)**: thresholds, enabling and disabling
- **[Encryption](Encryption)**: the login handshake and AES/CFB8 setup
- **[Extensions](Extensions)**: chunk sections, plugin messages, chat session keys
- **[Middlewares](Middlewares)**: middleware management
- **[Data](Data)**: minecraft version data generation
- **[Examples](Examples)**: status ping, a play-state server, a packet proxy

## How it fits together

The Gradle plugin downloads `protocol.json` for each version you list and emits `@Serializable`
Kotlin data classes plus a `Protocols` catalog. At runtime a `ProtocolData` binds one version's
codec and packet registry to one connection, and `Client`/`Server` move packets over Ktor sockets.

## Correctness

The packet ID tables have also been diffed against Minecraft's own `GameProtocols` source — all 256
packets across every state and direction line up exactly.
