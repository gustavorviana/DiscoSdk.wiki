# Guild Emojis

Per-guild emoji surface. Covers `/guilds/:id/emojis*` plus the cached snapshot fed by gateway events.

Access via `IGuild.Emojis` (`IGuildEmojis`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `Create(name, image)` | `ICreateEmojiAction` | Deferred fluent action that creates a custom emoji. |
| `GetCached()` | `IReadOnlyList<IEmoji>` | **Sync.** Cached snapshot fed by gateway events. |
| `GetCachedCount()` | `int` | **Sync.** Current cache size. |

## Usage

```csharp
// Create a custom emoji.
await guild.Emojis.Create("party", DiscordImageBuffer.LoadFile("party.png"))
    .SetRoles(boosterRoleId)
    .ExecuteAsync();

// Sync access to the cache.
foreach (var emoji in guild.Emojis.GetCached())
    Console.WriteLine($"{emoji.Name} ({emoji.Id})");

int total = guild.Emojis.GetCachedCount();
```

## Notes

- The cached snapshot is fed by `GUILD_CREATE` and refreshed wholesale on every `GUILD_EMOJIS_UPDATE`. Requires `DiscordIntent.Guilds`; live updates additionally need `GuildExpressions`.
- Discord does not expose `GET /guilds/{id}/emojis` as a separate REST round-trip in the SDK — read from the cache.
- Per-emoji `Edit` / `Delete` live on the [`IEmoji`](Stateful-Fluent-Builders) wrapper (audit-log reason via `WithReason`).

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageGuildExpressions` for `Create` and per-emoji mutations.
