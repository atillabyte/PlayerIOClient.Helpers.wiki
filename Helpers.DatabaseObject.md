### How to convert a DatabaseObject to a Dictionary.

##### In this example, we are using [Everybody Edits](http://everybodyedits.com), you can change the game-id appropriately.
```csharp
var client = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "guest", "guest");
var dictionary = client.BigDB.Load("config", "config").ToDictionary();
```
##### Using Newtonsoft.Json
```csharp
var output = JsonConvert.SerializeObject(dictionary, Formatting.Indented);
```
###### Returns
```json
{
  "version": 214,
  "betaversion": 214,
  "nextversion": 214,
  "scheduled": "2016-08-03T20:18:00"
}
```

### Versioning
#### The Version property correlates to the amount of times a DatabaseObject has been saved.
```csharp
var client = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "guest", "guest");
var version = client.BigDB.Load("config", "config").Version();
```
###### Returns
```console
366
```