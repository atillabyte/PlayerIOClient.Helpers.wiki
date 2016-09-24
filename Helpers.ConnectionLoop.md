
> #### Examples
#### Using multiple connections consecutively.
##### In this example, we are using [Everybody Edits](http://everybodyedits.com), you can change the game-id appropriately.

```csharp
var joey = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "Joey", "pass").Multiplayer.CreateJoinRoom("PW01", "EverybodyEdits" + client.BigDB.Load("config", "config")["version"], true, null, null);
var john = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "John", "pass").Multiplayer.CreateJoinRoom("PW01", "EverybodyEdits" + client.BigDB.Load("config", "config")["version"], true, null, null);

ConnectionLoop.Setup(joey, john);

// For every sent message, it moves to the next connection, skipping back to the first after the last connection.
// (i.e. the first Send() is Joey, the next Send() is John, then back to Joey.
ConnectionLoop.Send("type", "args");
```
