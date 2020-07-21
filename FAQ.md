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


