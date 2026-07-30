# Data Flow

## Protocol states

A connection moves through states, and the packet ID space is different in each one. The same byte
`0x00` means different things in Login and in Play, which is why `ProtocolData` tracks state rather
than leaving it to you.

```
Handshake ──► Status ──► (closed)
          └─► Login ──► Configuration ⇄ Play
```

`ProtocolState` is `Handshake`, `Status`, `Login`, `Configuration`, `Play`. Versions before 1.20.2
have no Configuration state and go straight from Login to Play.

## The path through a frame

```
send(packet)                          receive()
   │                                      ▲
   ▼                                      │
registry: class ─► id             registry: id ─► serializer
   │                                      ▲
   ▼                                      │
MinecraftEncoder ─► PacketWriter   MinecraftDecoder ◄─ PacketReader
   │                                      ▲
   ▼                                      │
compress (if over threshold)       decompress (if enabled)
   │                                      ▲
   ▼                                      │
encrypt (if enabled)               decrypt (if enabled)
   │                                      ▲
   ▼                                      │
[VarInt length][payload] ──────────► socket
```

Length framing is outermost, then encryption, then compression, then the packet body. That ordering
matters: the frame length is itself encrypted once encryption is on, so it has to be decrypted byte
by byte before you know how much to read.

## Automatic flow control

By default `Connection` updates protocol state for you as flow-control packets pass through, in
either direction. It recognises them by interface, not by name:

| Interface | Effect |
| --- | --- |
| `HandshakeIntentPacket` | switches to Status or Login based on `nextProtocolStateId` |
| `StateTransitionPacket` | switches to `targetProtocolState` |
| `CompressionSetupPacket` | applies `compressionThreshold` |

Generated packets implement these where appropriate, so login acknowledgement, finish
configuration, and compression setup all work without you wiring anything.

Turn it off when you want to drive state yourself:

```kotlin
val data = Protocols.V1_21_4.protocolData(automaticProtocolFlow = false)
data.switchTo(ProtocolState.Play)
```

State changes apply on the connection that saw the packet. In a proxy you hold two `ProtocolData`
instances and each tracks its own side.

## Ordering

`send` is serialised by a mutex, so concurrent senders cannot interleave frames, which matters once
encryption is on, because the AES/CFB8 cipher is a single stateful stream. `receive` is serialised
the same way. Both are safe to call from multiple coroutines. Packets come out whole and in order.

## Closing

`close()`
`flushAndClose()` suspends to flush pending writes first. Register cleanup with `invokeOnClose`:

```kotlin
session.invokeOnClose { println("$session went away") }
```

`receiveOrNull()` returns `null` on a clean disconnect and `incoming` completes. `receive()` throws
`KmcConnectionException`. Anything else throws
`KmcPacketDecodeException` with the state, direction, packet id, and frame length attached.
