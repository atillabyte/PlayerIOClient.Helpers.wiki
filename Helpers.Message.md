### How to use Message extensions.

#### Serializing and deserializing messages.
```csharp
var message = Message.Create("test", true, 1, 1u, 1L, 1UL, 1f, 1D, "ABC", new byte[2] { 32, 64 });
        
var serialized = message.Serialize();
var deserialized = Message.Deserialize(serialized);
```

##### Returns
```json
{
  "type": "test",
  "properties": {
    "0": {
      "System.Boolean": true
    },
    "1": {
      "System.Int32": 1
    },
    "2": {
      "System.Int32": 2
    },
    "3": {
      "System.UInt32": 1
    },
    "4": {
      "System.Int64": 1
    },
    "5": {
      "System.UInt64": 1
    },
    "6": {
      "System.Single": 1.0
    },
    "7": {
      "System.Double": 1.0
    },
    "8": {
      "System.String": "ABC"
    },
    "9": {
      "System.Byte[]": "IEA="
    }
  }
}
```
#### Converting a Message into a Dictionary
```csharp
var dictionary = Message.Create("test", true, 1, 1u, 1L, 1UL, 1f, 1D, "ABC", new byte[2] { 32, 64 }).ToDictionary();

var type = dictionary["type"];
var properties = dictionary["properties"];
```