# Getting Started

## Add the plugin and the runtime

```kotlin
plugins {
    kotlin("jvm")
    kotlin("plugin.serialization")
    id("org.kvxd.kmcprotocol") version "0.1.0"
}

dependencies {
    implementation("org.kvxd:kmcprotocol:0.1.0")
}

kmcProtocol {
    versions("1.8", "1.12.2", "1.20.4", "1.21.4")
}
```

The plugin resolves each version through `minecraft-data`'s `dataPaths.json`, downloads
`protocol.json` into `build/`, generates Kotlin sources, and wires them into your source set. No
generated code is checked in.

Generating many versions produces a lot of Kotlin. Raise the Kotlin daemon heap if you list more
than a handful:

```properties
kotlin.daemon.jvmargs=-Xmx4g
```

All versions require around 9-10 GB of memory at build time. 

## Use the generated catalog

Every version lands in its own package:

```
org.kvxd.kmcprotocol.packets.generated.v1_8.play.clientbound.ClientboundChatPacket
org.kvxd.kmcprotocol.packets.generated.v1_21_4.play.clientbound.ClientboundChatPacket
```

They are also collected into a `Protocols` catalog:

```kotlin
Protocols.V1_21_4                      // a specific version
Protocols.latest                       // highest protocol number generated
Protocols.versions                     // every generated version
Protocols.byProtocolVersion(47)        // 1.8, or null
Protocols.requireMinecraftVersion("1.12.2")
```

## Connect

`ProtocolData` is per-connection state: which version, which protocol state, whether compression and
encryption are on. Build one from a `ProtocolVersion`.

```kotlin
val client = Client.connect("127.0.0.1", 25565, Protocols.V1_21_4.protocolData())
```

Connecting suspends. `Client` and `Server` share one `SelectorManager`
by default. Pass your own to `Client.connect`/`Server.bind` if you need isolation.

## Send and receive

Connections are pull-based.

```kotlin
client.send(ServerboundSetProtocolPacket(769, "localhost", 25565, 1))

val packet = client.receive()          // throws when the peer disconnects
val orNull = client.receiveOrNull()    // returns null instead of throwing
client.incoming.collect { ... }        // Flow, completes on clean disconnect
```

A server binds up front and hands out sessions the same way:

```kotlin
val server = Server.bind(InetSocketAddress("0.0.0.0", 25565)) { Protocols.V1_21_4.protocolData() }

server.sessions.collect { session ->
    launch { session.incoming.collect { packet -> handle(session, packet) } }
}
```

Each session gets its own `ProtocolData` from the factory. **Never share one instance across
connections, since it carries per-connection compression and encryption state.**

## Generated packet shape

Plain `@Serializable` data classes. Wire details live on the types, not your call sites:

```kotlin
@PacketMetadata(0x3c, Direction.Serverbound)
@Serializable
data class ServerboundBlockPlacePacket(
    @ProtocolNumber(NumberEncoding.VarInt) val hand: Int,
    val location: Position,
)
```
