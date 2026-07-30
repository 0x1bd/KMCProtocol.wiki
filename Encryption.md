# Encryption

Minecraft encrypts the whole stream with AES/CFB8 and a 16-byte shared secret, using the secret as
both key and IV. It is negotiated during Login, and only on servers with online mode enabled.

## The exchange

```
client                                    server
  │  ServerboundLoginStart                  │
  ├─────────────────────────────────────────►
  │                    ClientboundEncryptionBegin
  │        (serverId, server RSA public key, verifyToken)
  ◄─────────────────────────────────────────┤
  │
  │  generate a random 16-byte secret
  │  RSA-encrypt secret and verifyToken with the server key
  │
  │  ServerboundEncryptionBegin              │
  ├─────────────────────────────────────────►
  │                                          │
  │  both sides enable AES/CFB8 with the secret
  │  every following byte is encrypted
```

## Enabling it

```kotlin
val secret = ByteArray(16).also { SecureRandom().nextBytes(it) }

client.send(ServerboundEncryptionBeginPacket(encryptedSecret, encryptedToken))
client.data.enableEncryption(secret)
```

Enable it **after** sending the response packet. That packet itself is still plaintext. The server
does the same in mirror: read the response, decrypt the secret with its private key, then enable.

```kotlin
data.enableEncryption(secret)
data.disableEncryption()
data.isEncryptionEnabled
```

The cipher pair is published safely across threads, so enabling it on one coroutine is visible to a
reader on another.

## Online mode

Between the two encryption packets, a vanilla client contacts Mojang's session server to prove
ownership, and the server verifies with `hasJoined`. That is an HTTP concern, not a protocol one, so
KMCProtocol does not do it for you. If you are writing a client for an online-mode server you need
that step; against an offline-mode server you can skip encryption entirely. You can use [RaphiMC's MinecraftAuth](https://github.com/RaphiMC/MinecraftAuth) library for this.

The server hash is the SHA-1 of `serverId + sharedSecret + serverPublicKey`, rendered as Minecraft's
signed hex.

## Chat session keys

Signed chat is separate from stream encryption. Players carry an RSA keypair whose public half is
sent in `chat_session_update`, signed by Mojang. `minecraft-data` models that key as an opaque byte
array. The extensions module parses it:

```kotlin
val key = ProfilePublicKeys.decode(packet.publicKey)
val ok = ProfilePublicKeys.verify(playerId, expiresAt, packet.publicKey, packet.signature, mojangKey)
```

See [Extensions](Extensions).

## What to watch for

Once encryption is on, the frame length VarInt is encrypted too, so it is decrypted a byte at a time
before the payload length is known. That is handled internally, but it means you cannot peek at a
raw frame boundary without the cipher.

Because CFB8 is one continuous stream, two concurrent `send` calls would corrupt it. `Connection`
serialises sends with a mutex, so this is safe, but if you build directly on `MinecraftPacketFormat`
you inherit that requirement.
