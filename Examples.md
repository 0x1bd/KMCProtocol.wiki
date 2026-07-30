# Examples

Runnable versions of the first two live in the `example` module:

```bash
./gradlew :example:run --args="127.0.0.1 25565"
```

## Status ping

Ask a server for its MOTD and player counts.

```kotlin
suspend fun ping(host: String, port: Int) {
    val client = Client.connect(host, port, Protocols.V1_21_4.protocolData())

    client.use {
        client.send(ServerboundSetProtocolPacket(769, host, port, 1))
        client.send(ServerboundPingStartPacket)

        val info = client.receive() as ClientboundServerInfoPacket
        println(info.response)

        client.send(ServerboundPingPacket(System.currentTimeMillis()))
        val pong = client.receive() as ClientboundPingPacket
        println("latency ${System.currentTimeMillis() - pong.time}ms")
    }
}
```

The `1` in `ServerboundSetProtocolPacket` is the next-state intent. `1` for Status, `2` for Login.
Automatic flow reads it and moves the connection to Status for you.

## Login to an offline-mode server

```kotlin
val client = Client.connect(host, port, Protocols.V1_21_4.protocolData())

client.send(ServerboundSetProtocolPacket(769, host, port, 2))
client.send(ServerboundLoginStartPacket("Player", UUID.randomUUID()))

while (true) {
    when (val packet = client.receive()) {
        is ClientboundCompressPacket -> Unit          // flow applied it already
        is ClientboundSuccessPacket -> break
        is ClientboundDisconnectPacket -> error(packet.reason)
    }
}

client.send(ServerboundLoginAcknowledgedPacket)       // now in Configuration
```

Against an online-mode server you would get `ClientboundEncryptionBeginPacket` here instead. See
[Encryption](Encryption).

## A server

```kotlin
fun main() = runBlocking {
    val server = Server.bind(InetSocketAddress("0.0.0.0", 25565)) {
        Protocols.V1_21_4.protocolData()
    }

    server.sessions.collect { session ->
        launch {
            session.invokeOnClose { println("${session.remoteAddress} disconnected") }
            runCatching {
                session.incoming.collect { packet -> handle(session, packet) }
            }.onFailure { println("${session.remoteAddress}: ${it.message}") }
        }
    }
}
```

The lambda passed to `bind` runs once per accepted connection. Give each session its own
`ProtocolData`! Tt holds that connection's state, compression, and cipher.

## Reading chunks

```kotlin
val format = ChunkFormat.v1_18(sectionCount = 24)

session.incoming.collect { packet ->
    if (packet is ClientboundMapChunkPacket) {
        val sections = ChunkSections.decode(packet.chunkData, format)
        val nonEmpty = sections.count { it.blockCount > 0 }
        println("chunk ${packet.x},${packet.z}: $nonEmpty non-empty sections")
    }
}
```

Needs `kmcprotocol-extensions`. See [Extensions](Extensions).

## A version-translating proxy

Two `ProtocolData` instances, one per side, each tracking its own state:

```kotlin
val server = Server.bind(InetSocketAddress("0.0.0.0", 25565)) {
    Protocols.V1_20_4.protocolData()
}

server.sessions.collect { downstream ->
    launch {
        val upstream = Client.connect("backend", 25565, Protocols.V1_21_4.protocolData())

        downstream.invokeOnClose { upstream.close() }
        upstream.invokeOnClose { downstream.close() }

        launch { downstream.incoming.collect { upstream.send(translate(it)) } }
        upstream.incoming.collect { downstream.send(translate(it)) }
    }
}
```

## Driving state yourself

Replaying a capture, or speaking a state machine that isn't vanilla's:

```kotlin
val data = Protocols.V1_21_4.protocolData(automaticProtocolFlow = false)
data.switchTo(ProtocolState.Play)
data.setCompression(256)
```
