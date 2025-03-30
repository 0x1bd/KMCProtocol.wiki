To interact with other servers or clients typically requires networking. This page explains how to setup a client and server.

Keep in mind that the client and server **heavily** rely on coroutines and suspending functions.


# Client
To get started, create an instance of `Client` and assign an address:
```kotlin
val client = Client(InetSocketAddress("localhost", 25565))
```

This will automatically make the client connect.

### Sending a packet
To send a packet to the connected server, simply call the `send` method:
```kotlin
client.send(
    ServerboundHandshakePacket(
        protocolVersion = 769,
        serverAddress = "localhost",
        serverPort = 25565,
        nextState = NextState.Status
    )
)
```

### Events
If one wants to listen to, for example, a packet one needs to register an event for that purpose.
```
client.bus.handler<PacketReceived> { event ->
    // Process the event here
}
```
The connection events are located in the [connectionEvents.kt](https://github.com/0x1bd/KMCProtocol/blob/master/protocol/src/main/kotlin/de/kvxd/kmcprotocol/network/connectionEvents.kt) file


### Changing the protocol state
If you want to change the state of the client to allow for different packets to be sent and received, call the `state` method:
```kotlin
client.state(/* State here, example: ProtocolState.STATUS */)
```

### Disconnecting
To disconnect the client from the target server, simply call the `disconnect` method.
```kotlin
client.disconnect()
```