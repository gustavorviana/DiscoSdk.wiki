# Presence Cache

> The SDK keeps the latest `PRESENCE_UPDATE` it has seen for each member in process memory.
> What is reported on `IMember.OnlineStatus`, `IMember.GetOnlineStatus(ClientType)`,
> `IMember.ActiveClients`, and `IMember.Activities` is read straight out of that cache. Without
> a populated cache those properties fall back to "offline" / `null` / empty.

The presence cache is governed by two independent layers:

1. **Gateway delivery** — controlled by the `DiscordIntent.GuildPresences` privileged intent.
2. **In-process storage** — controlled by the `PresenceCacheFlag` bitfield (this page).

If presence properties on `IMember` look empty after the bot connects, the most common cause is
not having `DiscordIntent.GuildPresences` enabled (and approved on the Discord developer
portal). If the intent is enabled but you still want to discard some fields to save RAM, use
`PresenceCacheFlag` — discussed below.

## Quick start

```csharp
var client = DiscordClientBuilder.Create("token")
    .WithIntents(DiscordIntent.Guilds | DiscordIntent.GuildMembers | DiscordIntent.GuildPresences)
    .WithPresenceCache(PresenceCacheFlag.All)
    .Build();

// IMember now reflects real presence:
var status = member.OnlineStatus;                       // OnlineStatus.Online / Idle / DoNotDisturb / Offline / Invisible
var desktop = member.GetOnlineStatus(ClientType.Desktop); // OnlineStatus? — null if not signed in on desktop
var clients = member.ActiveClients;                     // ImmutableHashSet<ClientType>
var activities = member.Activities;                     // IActivity[]
```

The default for `WithPresenceCache` is `PresenceCacheFlag.ClientStatus` — the SDK caches
status data but discards activities (which churn the most). Pass `PresenceCacheFlag.All` to
opt into activity caching, or any subset to fit your bot's needs.

## `PresenceCacheFlag` — what gets cached

`PRESENCE_UPDATE` is a single payload with several fields. The flag set decides which fields
are persisted in the cache after the payload is parsed. The payload itself still arrives over
the gateway and is dispatched through `IPresenceUpdateHandler` regardless of the cache flags —
only the persistent cache is filtered.

| Flag | Persists |
|---|---|
| `PresenceCacheFlag.None` | Nothing. Every presence read returns the default value. |
| `PresenceCacheFlag.ClientStatus` *(default)* | Aggregate `status` and the per-device `client_status` object. Drives `IMember.OnlineStatus`, `GetOnlineStatus`, `ActiveClients`. |
| `PresenceCacheFlag.Activities` | The `activities[]` array and the legacy `game` field. Drives `IMember.Activities` and `IPresence.Game`. |
| `PresenceCacheFlag.All` | Both flags combined. |

The flag is configured on the client builder and applies to every guild — there is no
per-guild override.

```csharp
// Only care about presence status, never activities:
.WithPresenceCache(PresenceCacheFlag.ClientStatus)

// Care about activities (game, Spotify, custom status) but not whether they're online:
.WithPresenceCache(PresenceCacheFlag.Activities)

// Discard presence entirely (the gateway still delivers PRESENCE_UPDATE if the intent is
// enabled — the SDK just refuses to cache it):
.WithPresenceCache(PresenceCacheFlag.None)
```

## What runs on every `PRESENCE_UPDATE`

1. The payload is deserialized into the internal POCO.
2. If `status == "offline"`, the SDK treats the event as a tombstone and **removes** the cache
   entry — Discord uses the offline status to signal that the device is no longer connected.
3. Otherwise the SDK builds a filtered copy of the payload that retains only the fields
   selected by `PresenceCacheFlag`, then upserts it into the per-guild cache.
4. The dispatched `IPresenceUpdateContext` always carries the **full** payload — flag filtering
   is a cache concern, not an event-delivery concern.

When the bot leaves a guild (`GUILD_DELETE`) the entire per-guild partition is dropped. When
the bot processes `GUILD_CREATE` it seeds the cache from the snapshot's `presences` array.

## Activity read surface — `IActivity`

`IMember.Activities` and `IPresence.Activities` return `IActivity[]` — read-only views over
the gateway POCO. Activities are the source of "Playing X", custom statuses, Spotify, and
Discord embedded activities.

```csharp
foreach (var activity in member.Activities)
{
    Console.WriteLine($"{activity.Type}: {activity.Name}");

    if (activity.Type == ActivityType.Custom)
        Console.WriteLine(activity.State ?? "(no state)");

    if (activity.Flags.HasFlag(ActivityFlag.Join))
        Console.WriteLine($"Player {activity.Name} accepts join requests.");

    if (activity.Timestamps?.Start is { } start)
        Console.WriteLine($"Started at {start:HH:mm}.");
}
```

### `IActivity` reference

| Property | Type | Notes |
|---|---|---|
| `Name` | `string` | Required by Discord. |
| `Type` | `ActivityType` | Playing / Streaming / Listening / Watching / Custom / Competing. |
| `Url` | `string?` | Stream URL, only set when `Type == Streaming`. |
| `CreatedAt` | `DateTimeOffset?` | Wire format is Unix epoch ms; the SDK normalizes. |
| `Timestamps` | `IActivityTimestamps?` | `Start` / `End` exposed as `DateTimeOffset?`. |
| `ApplicationId` | `Snowflake?` | The application emitting the activity. |
| `Details` | `string?` | First detail line. |
| `State` | `string?` | Second detail line (custom-status text for `ActivityType.Custom`). |
| `Emoji` | `IActivityEmoji?` | Custom-status emoji. `Animated` defaults to `false`. |
| `Party` | `IActivityParty?` | Wire format is `[current, max]`; exposed as `CurrentSize` / `MaxSize` scalars. |
| `Assets` | `IActivityAssets?` | Rich-Presence imagery (large/small image + hover text). |
| `Secrets` | `IActivitySecrets?` | Join / Spectate / Match handshake tokens (opaque). |
| `Instance` | `bool` | Defaults to `false` when Discord omits the field. |
| `Flags` | `ActivityFlag` | Strongly-typed bitfield (see below). |
| `Buttons` | `string[]` | Maximum two labels; defaults to `[]` when absent. |

### `ActivityFlag`

`ActivityFlag` is a `[Flags]` enum that exposes the Discord Rich Presence flag bits:

| Flag | Meaning |
|---|---|
| `Instance` | The activity represents an instanced game session. |
| `Join` | Other users can request to join. |
| `Spectate` | Other users can spectate. |
| `JoinRequest` | A user has asked to join the party. |
| `Sync` | Synced with an external service (e.g. Spotify). |
| `Play` | The activity can be played inside Discord. |
| `PartyPrivacyFriends` | Party visible only to friends. |
| `PartyPrivacyVoiceChannel` | Party visible only to members of the voice channel. |
| `Embedded` | The activity is an embedded Discord application (Watch Together, Poker Night, …). |

```csharp
if (activity.Flags.HasFlag(ActivityFlag.Sync))
{
    // Spotify-style activities — `Url`, `Assets`, and `Party` describe the track.
}
```

### Sub-types

All activity sub-types follow the SDK's read-side wrapper convention — interfaces in
`DiscoSdk.Models.Activities`, internal wrappers in `DiscoSdk.Hosting.Wrappers.Activities`:

| Interface | Highlights |
|---|---|
| `IActivityTimestamps` | `Start` / `End` as `DateTimeOffset?` (Discord wire format is Unix epoch ms). |
| `IActivityEmoji` | `Name` / `Id` / `Animated bool` (defaults to `false`). |
| `IActivityParty` | `Id` plus `CurrentSize` / `MaxSize` split from the original `int[2]` tuple. |
| `IActivityAssets` | `LargeImage` / `LargeText` / `SmallImage` / `SmallText`. |
| `IActivitySecrets` | `Join` / `Spectate` / `Match` — opaque tokens for the Discord Rich Presence handshake. |

### Read vs write

`IActivity` is **read-side only**. To update the bot's own presence, build an
`IActivityBuilder` and pass it to `IUpdatePresenceAction.AddActivity`:

```csharp
await client.UpdatePresence()
    .WithStatus(OnlineStatus.Online)
    .AddActivity(new PlayingActivity("with a new SDK"))
    .ExecuteAsync();
```

The names mirror each other (`IActivity` for reads, `IActivityBuilder` for writes) so the two
surfaces never get crossed.

## Intent matrix

| Surface | Required intent |
|---|---|
| `PRESENCE_UPDATE` events | `DiscordIntent.GuildPresences` (privileged) |
| `IMember.OnlineStatus` / `GetOnlineStatus` / `ActiveClients` | `GuildPresences` + `PresenceCacheFlag.ClientStatus` |
| `IMember.Activities` / `IPresence.Activities` | `GuildPresences` + `PresenceCacheFlag.Activities` |

See [Gateway Intents](Gateway-Intents) for the full intent reference.

## Defaults summary

| Knob | Default | Override |
|---|---|---|
| Presence cache fields | `PresenceCacheFlag.ClientStatus` | `WithPresenceCache(PresenceCacheFlag flags)` |
| Activity wire types | Normalized to ergonomic .NET types (Unix-ms → `DateTimeOffset?`, `int[]` party tuple → named scalars, nullable arrays → empty arrays) | Not configurable — the wrapper layer always applies. |

## See also

- [Member Cache](Member-Cache) — controls which members the SDK keeps; presence and member caches are independent.
- [Gateway Intents](Gateway-Intents) — what each intent enables and how the SDK enforces it.
- [Activities](Activities) — embedded Discord activities (the EMBEDDED application kind), unrelated to `IActivity` rich-presence entries described above.
