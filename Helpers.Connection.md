> #### Examples
### Retrieving the current bandwidth usage
```csharp
var sentBytes = connection.GetBandwidth().SentBytes
var receivedBytes = connection.GetBandwidth().ReceivedBytes
var windowStarted = connection.GetBandwidth().WindowStart
```