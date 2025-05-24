# Usage
## Get Twitch Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.Rest.ConnectionType.TWITCH, "twitchId");
```

## Get Youtube Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.Rest.ConnectionType.YOUTUBE, "youtubeId");
```

## Get Discord Connection
```csharp
var conn = await sevenTv.rest.GetConnection(SevenTV.Types.Rest.ConnectionType.DISCORD, "discordId");
```