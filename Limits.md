# Limits

Anything you decode came from the other end of a socket. Every allocation the decoder makes on
behalf of a peer is bounded, so a hostile server cannot make your process allocate a gigabyte by
lying about a length.

## Defaults

`ProtocolLimits` rides on every `ProtocolData`. The defaults match vanilla exactly:

| Limit | Default | Vanilla source |
| --- | --- | --- |
| `maxFrameLength` | `0x1FFFFF` (2097151) | `Varint21FrameDecoder`, a 21-bit length |
| `maxUncompressedLength` | `8388608` | `CompressionDecoder.MAXIMUM_UNCOMPRESSED_LENGTH` |
| `maxNbtDepth` | `512` | `NbtAccounter` |
| `maxCompressedNbtLength` | `8388608` | - |
| `validateDecompressedSize` | `false` | vanilla client is lenient, server is strict |

```kotlin
Protocols.V1_21_4.protocolData(
    limits = ProtocolLimits(maxFrameLength = 1 shl 20, maxNbtDepth = 64),
)
```

## What is checked

- **Frame length**: validated before the buffer is allocated.
- **Declared uncompressed length**: checked before inflating
- **NBT depth**: a deeply nested compound raises a `KmcProtocolException` rather than a
  `StackOverflowError`.
- **Compressed NBT**: gzip is inflated with a ceiling.
- **Array and list lengths**: bounded against the bytes *actually remaining* in the frame, not
  against a constant.
- **Trailing bytes**: a packet that decodes but leaves bytes unread is an error.
- **VarInt canonicality**: overlong encodings and encodings that overflow 32 or 64 bits are
  rejected.

## Errors

Everything above throws `KmcPacketDecodeException` (a `KmcProtocolException`) carrying the state,
direction, packet id, and frame length. Decode failures never escape as `Error`. The read path
catches `Throwable`, so an `OutOfMemoryError` or `StackOverflowError` surfaces to your `receive()`
call.

## Writing

Encoding is bounded too. A frame larger than `maxFrameLength` fails with
`KmcPacketEncodeException` instead of emitting something no peer can read, and NBT strings over
65535 bytes fail loudly.

## Tuning

Raise `maxFrameLength` only if you are talking to a server that does not use vanilla framing. Values above `0x1FFFFF` (21 bits).

Lower the limits when you are the server and want tighter bounds on untrusted clients, and set
`validateDecompressedSize = true` to match vanilla's server-side strictness.
