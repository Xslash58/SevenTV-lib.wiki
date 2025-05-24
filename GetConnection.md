# Usage
## Get Twitch Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.ConnectionType.TWITCH, "twitchId");
```

## Get Youtube Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.ConnectionType.YOUTUBE, "youtubeId");
```

## Get Discord Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.ConnectionType.DISCORD, "discordId");
```