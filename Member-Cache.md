# Member Cache

In-memory cache for `IMember` with a policy filter that decides which members the SDK keeps.
Two knobs control behavior:

1. **Policy** — which members to cache (preset enum + builder for custom filters).
2. **Surface** — how to read them (`IDiscordClient.Members`, `IGuild.Members`).

Storage is a process-local `ConcurrentDictionary` partitioned by guild — the SDK does not expose
a pluggable backend.

## Quick start

```csharp
var client = DiscordClientBuilder.Create("token")
    .WithIntents(DiscordIntent.Guilds | DiscordIntent.GuildMembers)
    .WithMemberCachePolicy(MemberCachePolicy.Online)
    .Build();

// Per-guild surface (cache + REST + gateway op-8, all deferred via IRestAction):
var members = guild.Members;

// Cache-then-REST resolve (default mode):
var member = await members.Get(userId).ExecuteAsync();

// Cache-only — never hits REST:
var cached = await members.Get(userId, MemberFetchMode.CacheOnly).ExecuteAsync();

// Sync cache iteration (in-memory, no I/O):
foreach (var m in members.GetCached())
    Console.WriteLine(m.EffectiveName);

int count = members.GetCachedCount();

// Cross-guild manager — same engine, IRestAction shape, takes (guildId, userId):
var byId = await client.Members.Get(guildId, userId).ExecuteAsync();
var scope = client.Members.OfGuild(guildId); // same IGuildMembers as guild.Members
```

Defaults:
- Policy: every member observed by the gateway is cached.
- Fetch mode: `CacheThenRest` — cache first, REST on miss, policy decides whether REST results are written back.

## Preset policies

Cover the most common scenarios. Pass directly to `.WithMemberCachePolicy(...)`.

| Preset | Caches |
|---|---|
| `MemberCachePolicy.None` | Nothing. Every lookup goes through REST. |
| `MemberCachePolicy.All` | Every member observed by the gateway. |
| `MemberCachePolicy.Owner` | The guild owner. |
| `MemberCachePolicy.Online` | Members whose presence is not offline. |

The Online preset requires the `DiscordIntent.GuildPresences` intent and a populated presence cache (see [Intents](#intents)).

## Custom policies — `MemberCachePolicyBuilder`

Builder composes criteria with a combinator mode. Default mode is `PolicyMode.All` — the safer, more restrictive choice. Override to `PolicyMode.Any` when one criterion is enough.

```csharp
// "Cache members holding the moderator role AND boosting the guild":
var policy = new MemberCachePolicyBuilder()
    .IncludeRoles(modRoleId)
    .IncludeBoosters()
    .Build();

client = DiscordClientBuilder.Create(token)
    .WithMemberCachePolicy(policy)
    .Build();
```

`PolicyMode.Any` for "online OR owner":

```csharp
var policy = new MemberCachePolicyBuilder(PolicyMode.Any)
    .IncludeOnline()
    .IncludeOwner()
    .Build();
```

Available `Include*` methods: `IncludeOwner`, `IncludeOnline`, `IncludeBoosters`, `IncludePending`, `IncludeRoles(params Snowflake[])`, `IncludeWhere(Func<IMember, bool>)`.

### Nested groups

Two ways to nest. Inline action subgroups via `IncludeAny` / `IncludeAll`:

```csharp
// "Online OR Owner OR (Mod role AND Booster)":
var policy = new MemberCachePolicyBuilder(PolicyMode.Any)
    .IncludeOnline()
    .IncludeOwner()
    .IncludeAll(g => g
        .IncludeRoles(modRoleId)
        .IncludeBoosters())
    .Build();
```

Or pre-built reusable subgroups via `Include(builder)`:

```csharp
var staffActive = new MemberCachePolicyBuilder()
    .IncludeAny(any => any.IncludeRoles(modRoleId, adminRoleId))
    .IncludeBoosters()
    .IncludeWhere(m => m.TimeJoined > DateTimeOffset.UtcNow.AddDays(-30));

var policy = new MemberCachePolicyBuilder(PolicyMode.Any)
    .IncludeOwner()
    .Include(staffActive)
    .IncludeWhere(m => m.User.Username.StartsWith("VIP_", StringComparison.Ordinal))
    .Build();
```

Empty groups have well-defined semantics:
- Empty `PolicyMode.All` group evaluates to `true` (vacuous truth).
- Empty `PolicyMode.Any` group evaluates to `false`.

Builders are single-use — calling `Build()` finalizes them and any further mutation throws.

### Action overload on the client builder

Compose the policy inline without instantiating the builder manually:

```csharp
client = DiscordClientBuilder.Create(token)
    .WithMemberCachePolicy(PolicyMode.Any, p => p
        .IncludeOnline()
        .IncludeOwner())
    .Build();
```

## Reading the cache — `IMemberManager` & `IGuildMembers`

Two entry points:

- `IDiscordClient.Members` (`IMemberManager`) — cross-guild engine. `Get(guildId, userId, mode)` returning `IRestAction<IMember?>`, plus `OfGuild(guildId)` for the per-guild surface. Use when only the IDs are available.
- `IGuild.Members` (`IGuildMembers`) — per-guild surface pre-bound to the wrapper. Every public method returns an `IRestAction<T>` or a deferred builder, matching the rest of `IGuild`.

### `IGuildMembers` surface

| Method | Returns | Notes |
|---|---|---|
| `Get(userId, mode = CacheThenRest)` | `IRestAction<IMember?>` | Single resolve. `MemberFetchMode` controls cache/REST traversal. |
| `List()` | `IMemberPaginationAction` | Paginated REST `List Guild Members`. Requires `GuildMembers` intent. |
| `Search(query, limit?)` | `IRestAction<IReadOnlyList<IMember>>` | Username/nickname prefix search via REST. |
| `Request()` | `IRequestGuildMembersAction` | Gateway op-8 Request Guild Members — buffered or streamed. |
| `GetCached()` | `IEnumerable<IMember>` | **Sync.** Lazy enumerator over the in-memory partition. No I/O. |
| `GetCachedCount()` | `int` | **Sync.** Current partition size. |
| `GuildId` | `Snowflake` | The pre-bound guild id. |

Cache reads are deliberately **synchronous** — the storage is a process-local `ConcurrentDictionary`, so there is no I/O to await. Network-touching methods (`Get`, `List`, `Search`, `Request`) are deferred via `IRestAction`/builder so callers can configure them before execution.

### `MemberFetchMode`

Controls how `Get` traverses the cache and the REST fallback:

| Mode | Behavior |
|---|---|
| `CacheOnly` | Return cache hit or `null`. Never calls REST. |
| `CacheThenRest` (default) | Cache hit returns immediately. Miss falls back to REST and writes back when the policy accepts the result. |
| `RestOnly` | Skip the cache entirely. REST result is still written back when the policy accepts it. |

## Lifecycle

The SDK manages the partition lifecycle automatically:
- The cache is **seeded from the `GUILD_CREATE` snapshot** — every entry in the payload's
  `members[]` array is evaluated against the policy and accepted entries land in the cache
  before any user code runs. Large guilds (above Discord's `large_threshold`) ship an empty
  array; for those, use `guild.Members.Request()` (gateway op-8) to populate the cache via
  `GUILD_MEMBERS_CHUNK`.
- Entries are upserted on `GUILD_MEMBER_ADD` and `GUILD_MEMBER_UPDATE` when the policy accepts.
  When an update flips the policy decision to reject, the existing entry is evicted so the
  cache reflects the current rule.
- Entries are removed on `GUILD_MEMBER_REMOVE`.
- The entire per-guild partition is dropped on `GUILD_DELETE` so leaving a guild releases its memory.

The member cache is the **single source of truth** for member data. After `GUILD_CREATE`
seeding, the SDK clears the `members[]` array on the cached `Guild` POCO so the same data
never lives in two places.

## Intents

The member cache is fed by gateway events. Without the right intents Discord never sends those events, so the cache remains empty even with a permissive policy.

| Feature | Required intent |
|---|---|
| `GUILD_MEMBER_ADD/UPDATE/REMOVE` events | `DiscordIntent.GuildMembers` (privileged) |
| `MemberCachePolicy.Online` (`OnlinePolicy`) | `DiscordIntent.GuildPresences` (privileged) + `PresenceCacheFlag.ClientStatus` enabled (see [Presence Cache](Presence-Cache)) |
| `IGuild.Members.Get(userId, RestOnly)` REST call | None |
| `IGuild.Members.List()` | `DiscordIntent.GuildMembers` (privileged) |
| `IGuild.Members.Request()` (full list) | `DiscordIntent.GuildMembers` (privileged) |
| `IGuild.Members.Request().SetPresences(true)` | + `DiscordIntent.GuildPresences` (privileged) |

See [Gateway Intents](Gateway-Intents) for the full intent reference.
For status / activity reads via `IMember.OnlineStatus` / `Activities` (which `OnlinePolicy`
depends on under the hood) refer to [Presence Cache](Presence-Cache) — those properties only
return real data when the presence cache is populated and the matching `PresenceCacheFlag`
bit is enabled.

## Defaults summary

| Knob | Default | Override |
|---|---|---|
| Policy | `MemberCachePolicy.All` | `WithMemberCachePolicy(preset)` / `WithMemberCachePolicy(IMemberCachePolicy)` / `WithMemberCachePolicy(MemberCachePolicyBuilder)` / `WithMemberCachePolicy(PolicyMode, Action<MemberCachePolicyBuilder>)` |
| Fetch mode | `MemberFetchMode.CacheThenRest` | Pass explicit `mode` to `IGuildMembers.Get` / `IMemberManager.Get` |
