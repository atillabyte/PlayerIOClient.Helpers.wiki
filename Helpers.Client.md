> #### Notes

1. You must already have an existing client to override the Token.
*  The ConnectUserId will remain as it was prior — this is currently an issue [#1](../issues/1).

> #### Examples
##### In this example, we are using [Everybody Edits](http://everybodyedits.com), you can change the game-id appropriately.
##### 1. Authenticating clients with alternative PlayerTokens. [#1](#Notes)

```csharp
var joey = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "Joey", "pass");
var john = Authentication.LogOn("everybody-edits-su9rn58o40itdbnw69plyw", "John", "pass");

// Now, we make John to be logged in as Joey.
john.SetToken(joey.GetToken());

```