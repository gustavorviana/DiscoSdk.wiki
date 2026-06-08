# Sticker Cache

> The SDK can keep an in-memory copy of every guild's uploaded stickers, refreshed automatically
> as the gateway ships `GUILD_STICKERS_UPDATE` events. Sticker caching is **opt-in** — bots that
> don't read stickers carry zero cost.

Sticker reads live behind a single surface:

- `IDiscordClient.Stickers` — cross-guild manager (`IStickerManager`). `IRestAction`-based, used when only the ids are available.
- `IGuild.Stickers` — pre-bound surface for the current guild (`IGuildStickers`). Every method that can touch the network returns an `IRestAction<T>` (or specialized builder) so it composes with the rest of `IGuild`; cache reads stay synchronous.

Both route through the same backing cache and the same REST fallback.

## Quick start

```csharp
var client = DiscordClientBuilder.Create("token")
    .WithIntents(DiscordIntent.Guilds | DiscordIntent.GuildExpressions)
    .WithStickerCache(StickerCacheFlag.Guild)
    .Build();

// Cache + REST fallback (default mode), deferred via IRestAction:
var sticker = await guild.Stickers.Get(stickerId).ExecuteAsync();

// Cache-only access — never calls REST:
var cached = await guild.Stickers.Get(stickerId, StickerFetchMode.CacheOnly).ExecuteAsync();

// Sync snapshot of the cached list — no I/O:
foreach (var s in guild.Stickers.GetCached())
    Console.WriteLine(s.Name);

int count = guild.Stickers.GetCachedCount();

// Upload a new sticker (deferred):
await guild.Stickers.Create("fancy", "fancy mood", stickerFile).ExecuteAsync();

// Cross-guild lookup — IStickerManager exposes the same IRestAction shape:
var fromAnyGuild = await client.Stickers.Get(guildId, stickerId).ExecuteAsync();
```

Defaults:
- Cache: `StickerCacheFlag.None`. Until the host calls `WithStickerCache`, every read goes
  straight to REST and the cached list is always empty.
- Fetch mode: `StickerFetchMode.CacheThenRest` — cache first, REST only when the cache misses.
- Cache writeback: when the flag is `Guild`, REST results are written into the cache so the next
  hit short-circuits the call.

## `StickerCacheFlag` — what gets cached

The flag is a binary toggle. Stickers are guild-owned data; standard Nitro pack stickers stay
REST-only regardless of the flag.

| Flag | Behavior |
|---|---|
| `StickerCacheFlag.None` *(default)* | Nothing is cached. `IGuildStickers.GetCached` always returns an empty list. REST is still reachable through `Get` / `GetAll`. |
| `StickerCacheFlag.Guild` | Each guild's uploaded stickers are cached. The cache is seeded from `GUILD_CREATE` and refreshed wholesale on every `GUILD_STICKERS_UPDATE`. |

```csharp
.WithStickerCache(StickerCacheFlag.Guild)   // opt in
.WithStickerCache(StickerCacheFlag.None)    // explicit off — same as the default
```

## How the cache moves

1. `GUILD_CREATE` arrives. The dispatcher hands `guild.Stickers` (the JSON array on the payload)
   to the manager and the manager builds the partition. The SDK then clears the array on the
   cached `Guild` POCO so the cache partition stays the **single source of truth** — no stale
   duplicate hangs off the Guild instance.
2. `GUILD_STICKERS_UPDATE` arrives. Discord ships the **entire** current sticker list on every
   change (creates, deletes, and renames all use the same event), so the manager replaces the
   partition wholesale. Stickers no longer present in the payload fall out automatically.
3. `GUILD_DELETE` arrives. The partition is dropped — leaving a guild releases its sticker memory
   immediately.

There are no separate "added" / "removed" / "renamed" events on the Discord gateway. If you need
fine-grained notifications, diff the snapshot inside an `IGuildStickersUpdateHandler` against
the previous one yourself.

## Reading stickers — `IStickerManager` & `IGuildStickers`

Two entry points:

- `IDiscordClient.Stickers` (`IStickerManager`) — cross-guild engine. `Get(guildId, stickerId, mode)` returning `IRestAction<ISticker?>`, plus `OfGuild(guildId)` for the per-guild surface. Use when only the ids are available.
- `IGuild.Stickers` (`IGuildStickers`) — per-guild surface pre-bound to the wrapper. Network methods return `IRestAction<T>` / specialized builders; cache reads are sync.

### `IGuildStickers` surface

| Method | Returns | Notes |
|---|---|---|
| `Get(stickerId, mode = CacheThenRest)` | `IRestAction<ISticker?>` | Single resolve. `StickerFetchMode` controls cache / REST traversal. |
| `GetAll(mode = CacheThenRest)` | `IRestAction<IReadOnlyList<ISticker>>` | Whole list. Prefer cache; falls back to REST when empty. |
| `Create(name, tags, file)` | `ICreateGuildStickerAction` | Deferred upload builder. Chain `SetDescription(...)`. |
| `GetCached()` | `IReadOnlyList<ISticker>` | **Sync.** Snapshot of the in-memory partition. |
| `GetCachedCount()` | `int` | **Sync.** Current partition size. |
| `GuildId` | `Snowflake` | The pre-bound guild id. |

### `StickerFetchMode`

| Mode | Behavior |
|---|---|
| `CacheOnly` | Return the cached value or `null` / an empty list. Never calls REST. |
| `CacheThenRest` *(default)* | Cache hit returns immediately. Miss falls back to REST and writes the result back when the flag is `Guild`. |
| `RestOnly` | Skip the cache entirely. REST result is still cached when the flag is `Guild`. |

```csharp
// Single sticker by id (defaults to CacheThenRest):
var sticker = await guild.Stickers.Get(stickerId).ExecuteAsync();

// Full list (defaults to CacheThenRest):
var all = await guild.Stickers.GetAll().ExecuteAsync();

// Force REST refresh — useful when you suspect the cache is stale:
var fresh = await guild.Stickers.GetAll(StickerFetchMode.RestOnly).ExecuteAsync();

// Synchronous cache snapshot — never touches REST:
IReadOnlyList<ISticker> snapshot = guild.Stickers.GetCached();
```

## Intents

Sticker data flows over the gateway only when the right intents are enabled.

| Surface | Required intent |
|---|---|
| `GUILD_CREATE` sticker snapshot (seeds the cache on connect) | `DiscordIntent.Guilds` |
| `GUILD_STICKERS_UPDATE` (real-time refresh) | `DiscordIntent.GuildExpressions` |
| REST `GET /guilds/{id}/stickers` (always reachable) | None |

Without `GuildExpressions` the cache stays at the snapshot received during `GUILD_CREATE` and
becomes stale after any admin edits — for live data either enable the intent or call
`Get(..., StickerFetchMode.RestOnly).ExecuteAsync()` when freshness matters.

See [Gateway Intents](Gateway-Intents) for the full intent reference.

## Defaults summary

| Knob | Default | Override |
|---|---|---|
| Sticker cache | `StickerCacheFlag.None` | `WithStickerCache(StickerCacheFlag flags)` |
| Fetch mode | `StickerFetchMode.CacheThenRest` | Pass explicit `mode` to `IGuildStickers.Get` / `IGuildStickers.GetAll` / `IStickerManager.Get` |

## See also

- [Presence Cache](Presence-Cache) — same cache-flag pattern applied to presence data.
- [Member Cache](Member-Cache) — policy-driven member cache with the same `Get / OfGuild` surface
  shape used here.
- [Gateway Intents](Gateway-Intents) — privileged intents reference, including `GuildExpressions`.
