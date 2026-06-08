# Guild Channels

Per-guild channel surface. Covers `/guilds/:id/channels*` plus the cached snapshot fed by gateway events.

Access via `IGuild.Channels` (`IGuildChannels`). Reads come straight from the in-memory channel cache held by the guild wrapper; mutations build deferred REST actions.

## Surface

| Member | Returns | Notes |
|---|---|---|
| `AfkId` | `Snowflake?` | ID of the AFK voice channel, or `null` when none configured. |
| `AfkTimeout` | `int?` | AFK timeout in seconds. |
| `SystemId` | `Snowflake?` | ID of the system text channel. |
| `SystemFlags` | `SystemChannelFlags?` | Bit flags controlling which system messages are sent. |
| `RulesId` | `Snowflake?` | ID of the rules text channel. |
| `PublicUpdatesId` | `Snowflake?` | ID of the public-updates text channel. |
| `Create(name, type)` | `ICreateChannelAction` | Deferred REST action that creates a new channel. |
| `Get(channelId)` | `IGuildChannelUnion?` | Sync lookup from the in-memory cache. |
| `GetAll()` | `IReadOnlyList<IGuildChannelUnion>` | Every channel currently in the cache. |
| `GetText()` | `IReadOnlyList<IGuildTextChannel>` | Cached text-style channels. |
| `GetVoice()` | `IReadOnlyList<IGuildVoiceChannel>` | Cached voice channels. |
| `GetAfk()` | `IGuildVoiceChannel?` | Resolves `AfkId` against the cache. |
| `GetSystem()` | `IGuildTextChannel?` | Resolves `SystemId`. |
| `GetRules()` | `IGuildTextChannel?` | Resolves `RulesId`. |
| `GetPublicUpdates()` | `IGuildTextChannel?` | Resolves `PublicUpdatesId`. |
| `ModifyPositions(positions)` | `IReasonedRestAction` | Deferred REST that reorders channels. Audit-log reason via `WithReason`. |
| `ListActiveThreads()` | `IRestAction<IReadOnlyList<IGuildThreadChannel>>` | Deferred REST listing every non-archived thread the bot can see. |

## Usage

```csharp
// Create a text channel.
await guild.Channels.Create("general", ChannelType.GuildText)
    .ExecuteAsync();

// Lookup from cache (no I/O).
var system = guild.Channels.GetSystem();

// Enumerate every voice channel.
foreach (var voice in guild.Channels.GetVoice())
    Console.WriteLine($"{voice.Name} ({voice.Bitrate})");

// Reorder channels.
await guild.Channels.ModifyPositions(new[]
{
    new ChannelPosition(generalId, position: 0),
    new ChannelPosition(announcementsId, position: 1),
})
.WithReason("Quarterly category cleanup")
.ExecuteAsync();

// Active threads across every parent channel.
var threads = await guild.Channels.ListActiveThreads().ExecuteAsync();
```

## Notes

- The cache that backs sync reads is fed by `GUILD_CREATE`, `CHANNEL_CREATE`, `CHANNEL_UPDATE`, and `CHANNEL_DELETE`. Requires `DiscordIntent.Guilds`.
- `GetAll()` / `GetText()` / `GetVoice()` snapshot the cache under a lock; safe to enumerate without external synchronization.
- `ListActiveThreads()` is the only REST read on this surface — the rest are pure cache reads.

## See also

- [Guild](Guild) — index of every guild surface.
- [Permissions](Permissions) — `ManageChannels` is the matching Discord permission for mutations.
