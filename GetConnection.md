# Usage
## Get Twitch Connection
```csharp
SevenTV.Types.Connection conn = await sevenTv.GetConnection(SevenTV.Types.ConnectionType.TWITCH, "twitchId");
```

## Get Youtube Connection
```csharp
SevenTV.Types.Connection conn = await sevenTv.GetConnection(SevenTV.Types.ConnectionType.YOUTUBE, "youtubeId");
```

## Get Discord Connection
```csharp
SevenTV.Types.Connection conn = await sevenTv.GetConnection(SevenTV.Types.ConnectionType.DISCORD, "discordId");
```