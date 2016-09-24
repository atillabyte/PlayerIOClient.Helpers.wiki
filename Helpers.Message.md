> #### Examples

### Message serialization and deserialization.
```csharp
var message = Message.Create("fox", "grey", 100, 5.0, new byte[] { 25, 50, 75, 100 });

var serialized = message.Serialize();
var deserialized = MessageConverter.Deserialize(serialized);
```

> #### Returns
```json
{
  "type": "fox",
  "properties": [
    "grey",
    100,
    5,
    [ "GTJLZA==" ]
  ]
}
```

### Enumerating properties of a dictionary from a Message
```csharp
var dictionary = Message.Create("fox", "grey", 100, 5.0, new byte[] { 25, 50, 75, 100 }).ToDictionary();

var type = dictionary["type"];
var properties = dictionary["properties"];
```