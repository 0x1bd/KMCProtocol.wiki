# Middlewares

`ProtocolMiddleware` intercepts raw packets between KMCP's packet codec and the connection transport. A `RawProtocolPacket` contains the packet ID and payload. Framing, compression and encryption stay handled by KMCP.

## Setup

```kotlin
val middleware = ProtocolMiddleware {
    object : ProtocolMiddlewareSession {
        override suspend fun inbound(packet: RawProtocolPacket) =
            listOf(packet)

        override suspend fun outbound(packet: RawProtocolPacket) =
            listOf(packet)
    }
}

val server = Server.bind(
    address = InetSocketAddress("0.0.0.0", 25565),
    middlewares = listOf(middleware),
) {
    protocolData()
}
```

Sessions are per-connection, so they can hold connection-specific state.

Multiple middlewares can be installed. Registration order is application -> wire: outbound packets use that order, inbound packets use the reverse.

## Transforming

A callback returns a list of packets:

```kotlin
listOf(packet)                    // pass
listOf(packet.withBytes(bytes))   // replace
emptyList()                       // cancel
listOf(first, second)             // expand
```

`state` and `direction` are managed by KMCP and cannot be changed by a transform.

## Emitting

The session context also contains a duplex emitter:

```kotlin
context.emitter.emitInbound(packet)
context.emitter.emitOutbound(packet)

context.emitter.scheduleInbound(packet)
context.emitter.scheduleOutbound(packet)
```

Inbound means toward the application. Outbound means toward the network.

Emitted packets resume after the middleware that emitted them rather than restarting the stack. This lets protocol translators generate packets in either direction without processing their own output again.

Sessions are closed automatically when their connection closes.
