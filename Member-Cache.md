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

// Read from the cache + REST fallback:
var member = await client.Members.GetAsync(guildId, userId);

// Cache-only access (no REST fallback):
var cached = await client.Members.GetAsync(guildId, userId, MemberFetchMode.CacheOnly);

// Per-guild iteration:
await foreach (var m in client.Members.OfGuild(guildId).GetCachedAsync())
    Console.WriteLine(m.EffectiveName);

// Or via IGuild:
var scope = guild.Members;
var count = await scope.GetCachedCountAsync();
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

## Reading the cache — `IMemberManager` & `IGuildMemberScope`

Two equivalent entry points:

- `IDiscordClient.Members` — cross-guild manager. Use when only the IDs are available.
- `IGuild.Members` — pre-bound scope for a known guild.

`MemberFetchMode` controls how `GetAsync` traverses the cache and the REST fallback:

| Mode | Behavior |
|---|---|
| `CacheOnly` | Return cache hit or `null`. Never calls REST. |
| `CacheThenRest` (default) | Cache hit returns immediately. Miss falls back to REST and writes back when the policy accepts the result. |
| `RestOnly` | Skip the cache entirely. REST result is still written back when the policy accepts it. |

`IGuildMemberScope.GetCachedAsync` enumerates the cache snapshot for one guild — the underlying iteration is bounded by the guild's partition, never by the global cache size.

## Lifecycle

The SDK manages the partition lifecycle automatically:
- The cache is **seeded from the `GUILD_CREATE` snapshot** — every entry in the payload's
  `members[]` array is evaluated against the policy and accepted entries land in the cache
  before any user code runs. Large guilds (above Discord's `large_threshold`) ship an empty
  array; for those, use `IGuild.RequestMembers()` to populate the cache via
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
| `IGuild.GetMember(userId)` REST call | None |

See [Gateway Intents](Gateway-Intents) for the full intent reference.
For status / activity reads via `IMember.OnlineStatus` / `Activities` (which `OnlinePolicy`
depends on under the hood) refer to [Presence Cache](Presence-Cache) — those properties only
return real data when the presence cache is populated and the matching `PresenceCacheFlag`
bit is enabled.

## Defaults summary

| Knob | Default | Override |
|---|---|---|
| Policy | `MemberCachePolicy.All` | `WithMemberCachePolicy(preset)` / `WithMemberCachePolicy(IMemberCachePolicy)` / `WithMemberCachePolicy(MemberCachePolicyBuilder)` / `WithMemberCachePolicy(PolicyMode, Action<MemberCachePolicyBuilder>)` |
| Fetch mode | `MemberFetchMode.CacheThenRest` | Pass explicit `mode` to `GetAsync` |
