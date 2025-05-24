# Usage
```csharp
SevenTV.Types.Rest.TwitchUser[] ttvuser = await sevenTv.rest.GetTwitchUser("Xslash58");
```

# Example
```csharp
//Get 7TV twitch connection by twitch name
SevenTV.Types.Rest.TwitchUser[] ttvuser = await sevenTv.rest.GetTwitchUser("Xslash58");
if(ttvuser == null || ttvuser.Length == 0)
    return;

SevenTV.Types.Rest.User user = await sevenTv.rest.GetConnection(SevenTV.Types.Rest.ConnectionType.TWITCH, ttvuser[0].Id);
```