# Table Of Contents


[[Logging|FAQ#logging]]

[["Access to the path is denied" error|FAQ#access-to-the-path-is-denied-error]]

[[Detecting Connected and Disconnected events|FAQ#detecting-connected-and-disconnected-events]]

[[ConnectToServer vs TryConnectToServer and SubscribeOnServer vs TrySubscribeOnServer|FAQ#connecttoserver-vs-tryconnecttoserver-and-subscribeonserver-vs-trysubscribeonserver]]

***

# Logging
`MetaPubSub` logs it's messaging to Console and Trace outputs by default. But you can assign any logger on your choice. The `TestServer` demo application contains an example of how to use `MetaPubSub` with NLog.
***

# "Access to the path is denied" error

You may receive this message if the server-side `MetaPubSub` runs in a Windows process with elevated permissions but the client process is not. In this case, you need to define your own delegate method to create `NamedPipeServerStream`.

**Note**: your server project must be created for .Net Framework, not .Net Core. See `TestServer` example application for complete source codes.  

```c#
hub.StartServer("Meta", () =>
{
    var pipeSecurity = new PipeSecurity();
    pipeSecurity.AddAccessRule(new PipeAccessRule(
        new SecurityIdentifier(WellKnownSidType.BuiltinUsersSid, null),
        PipeAccessRights.FullControl,
        AccessControlType.Allow));

    var pipe = new NamedPipeServerStream("Meta", PipeDirection.InOut, 32,
        PipeTransmissionMode.Message, PipeOptions.Asynchronous, 4096, 4096, pipeSecurity);

    return pipe;
});
```


***

# Detecting Connected and Disconnected events

There are four built-in message you can subscribe for:
* `RemoteClientConnectedEvent` - publishes on the server hub when a client connects
* `RemoteClientDisconnectedEvent` - publishes on the server hub when a client disconnects
* `ConnectedToServerEvent` - publishes on the client hub when it connects to the server
* `DisconnectedFromServerEvent` - publishes on the client hub when it disconnects from the server

You can subscribe `RemoteClientConnectedEvent` and `RemoteClientDisconnectedEvent` on the server hub. These events have following properties:
* `DateTime Timestamp` - date and time when connection/disconnection event has happened (local server time)
* `int TotalClientsCount` - total count of the clients after the event

You can subscribe `ConnectedToServerEvent` on the client hub. It has the following properties:
* `DateTime Timestamp` - date and time when connection/disconnection event has happened (local client time)

You can subscribe `DisconnectedFromServerEvent` on the client hub. It has the following properties:
* `DateTime Timestamp` - date and time when connection/disconnection event has happened (local client time)
* `bool LostConnection` - if true than connection was lost for some reason, otherwise it has been closed using `DisconnectFromServer` method 

Example:

```c#
// server hub
var serverHub = new MetaPubSub();
serverHub.StartServer("Meta");

serverHub.Subscribe<RemoteClientConnectedEvent>(ConnectedHandler);
serverHub.Subscribe<RemoteClientDisconnectedEvent>(DisconnectedHandler);

// client hub
var hub = new MetaPubSub();

hub.Subscribe<ConnectedToServerEvent>(ConnectedToServerHandler);
hub.Subscribe<DisconnectedFromServerEvent>(DisconnectedFromServerHandler);

await hub.ConnectToServer("Meta");
await hub.DisconnectFromServer();
```

***

# ConnectToServer vs TryConnectToServer and SubscribeOnServer vs TrySubscribeOnServer
The client re-establishes a lost connection with the server automatically. But what if the connection to the server is not yet established when the client starts? The client will get an exception when trying to call the `SubscribeOnServer` method. Next, we can implement the logic of waiting for a connection and subscribe for all the necessary events. But this must be done for each class that subscribes to events on the server, which leads to source code growth and duplication. In this case, the `TryConnect` and `TrySubscribeOnServer` methods come to the rescue.
* `TryConnect` - connection to the server will be established as soon as it is available. Returns true if the connection has been established during the call otherwise returns false.
* `TrySubscribeOnServer` - subscribes to a message locally and then trying to subscribe on the server. If the server is not connected returns false. Subscription will be made automatically after the server connection.

Using these methods, you no longer need to worry about whether there is a connection to the server at the time of the method call.
