> #### Notes
1. Authentication currently supports Simple, Public, Facebook, ArmorGames, and Kongregate.

> #### Examples
##### In this example, we are using [Everybody Edits](http://everybodyedits.com), you can change the game-id appropriately.
```csharp
var client = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "guest", "guest");
```