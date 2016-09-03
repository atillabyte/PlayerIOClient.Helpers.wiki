### Retrieving the current bandwidth usages
```csharp
(Int32) connection.GetBandwidth().SentBytes
(Int32) connection.GetBandwidth().ReceivedBytes
(DateTime) connection.GetBandwidth().WindowStart // useful for bandwidth usage metrics.
```