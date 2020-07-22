# "Access to the path is denied" error

You may receive this message if the server-side MetaPubSub runs in a Windows process with elevated permissions but the client process is not. In this case, you need to define your own delegate method to create NamedPipeServerStream.

**Note**: your server project must be created for .Net Framework, not .Net Core. See TestServer example application for complete source codes.  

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
* RemoteClientConnectedEvent - publishes on the server hub when a client connects
* RemoteClientDisconnectedEvent - publishes on the server hub when a client disconnects
* ConnectedToServerEvent - publishes on the client hub when it connects to the server
* DisconnectedFromServerEvent - publishes on the client hub when it disconnects from the server

You can subscribe RemoteClientConnectedEvent and RemoteClientDisconnectedEvent on the server hub. These events have following properties:
* DateTime Timestamp - date and time when connection/disconnection event has happened (local server time)
* int TotalClientsCount - total count of the clients after the event

You can subscribe ConnectedToServerEvent on the client hub. It has the following properties:
* DateTime Timestamp - date and time when connection/disconnection event has happened (local client time)

You can subscribe DisconnectedFromServerEvent on the client hub. It has the following properties:
* DateTime Timestamp - date and time when connection/disconnection event has happened (local client time)
* bool LostConnection - if true than connection was lost for some reason, otherwise it has been closed using DisconnectFromServer method 

Example:

```c#
// server ------------------------
var serverHub = CreateServerHub();

serverHub.Subscribe<RemoteClientConnectedEvent>(ConnectedHandler);
serverHub.Subscribe<RemoteClientDisconnectedEvent>(DisconnectedHandler);

// local hub creation
var hub = new MetaPubSub();

hub.Subscribe<ConnectedToServerEvent>(ConnectedToServerHandler);
hub.Subscribe<DisconnectedFromServerEvent>(DisconnectedFromServerHandler);

await hub.ConnectToServer(serverHub.PipeName);
await hub.DisconnectFromServer();
```
