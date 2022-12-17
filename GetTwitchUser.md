# Usage
```csharp
SevenTV.Types.TwitchUser[] ttvuser = await sevenTv.GetTwitchUser("Xslash58");
```

# Example
```csharp
//Get 7TV twitch connection by twitch name
SevenTV.Types.TwitchUser[] ttvuser = await sevenTv.GetTwitchUser("Xslash58");
if(ttvuser == null || ttvuser.Length == 0)
    return;

SevenTV.Types.User user = await sevenTv.GetConnection(SevenTV.Types.ConnectionType.TWITCH, ttvuser[0].Id);
```