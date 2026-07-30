# Compression

Compression is negotiated during Login. The server sends a packet carrying a threshold. From the
next frame on, both sides use the compressed frame format.

## Frame formats

Uncompressed:

```
[VarInt frameLength][packetId][body]
```

Compressed:

```
[VarInt frameLength][VarInt uncompressedLength][zlib(packetId + body)]
```

`uncompressedLength` is `0` when the packet was **below** the threshold and therefore sent as-is.
Anything at or above the threshold is deflated and carries its real uncompressed size.

## Turning it on

With automatic protocol flow (the default), you have nothing to do. A generated `CompressionSetupPacket`
passing in either direction applies the threshold on that connection. To drive it yourself:

```kotlin
data.setCompression(256)   // packets >= 256 bytes get deflated
data.disableCompression()
data.isCompressionEnabled  // false
```

A **negative** threshold means *disable*. `setCompression(-1)` and
`disableCompression()` are the same thing.

## Server side

Send the threshold, then every subsequent frame is compressed:

```kotlin
session.send(ClientboundCompressPacket(threshold = 256))
// automatic flow already applied it to this connection
```

Send it during Login, before login success. Both sides must switch on the same frame boundary.

## Strictness

Vanilla's server rejects a compressed packet whose declared uncompressed length is below the
negotiated threshold. The vanilla client does not check. KMCProtocol matches the client by default. Opt into the server behaviour:

```kotlin
Protocols.V1_21_4.protocolData(
    limits = ProtocolLimits(validateDecompressedSize = true),
)
```

Declared uncompressed length is always bounded regardless: see [Limits](Limits).

## Interaction with encryption

Compression sits inside encryption. On send: encode, compress, frame, encrypt. On receive: decrypt,
unframe, decompress, decode. Enabling one does not disturb the other, and the order is fixed.
