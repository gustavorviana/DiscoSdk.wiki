# Guild

> A Discord **guild** (informally: server) is the top-level container that holds everything a bot interacts with — channels, threads, roles, members, emojis, stickers, audit logs, bans, scheduled events and auto-moderation rules. The SDK surfaces it as `IGuild`: a read-snapshot of properties (`Name`, `Roles`, `Emojis`, `PremiumTier`, …) plus a wide REST surface of [stateful fluent builders](Stateful-Fluent-Builders) for everything you can mutate. This page is the index for that surface — for any sub-feature with its own page (intents, permissions), follow the link.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
  - [4.1 `IGuild` is a read snapshot + a builder factory](#41-iguild-is-a-read-snapshot--a-builder-factory)
  - [4.2 Identity vs lifecycle](#42-identity-vs-lifecycle)
  - [4.3 Bulk fetch vs single fetch vs cache](#43-bulk-fetch-vs-single-fetch-vs-cache)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Fetch a guild by id](#51-fetch-a-guild-by-id)
  - [5.2 Edit guild metadata](#52-edit-guild-metadata)
  - [5.3 Manage members (kick, ban, timeout, modify, search)](#53-manage-members-kick-ban-timeout-modify-search)
  - [5.4 Pull every member into memory](#54-pull-every-member-into-memory)
  - [5.5 Find a user by name in the user picker](#55-find-a-user-by-name-in-the-user-picker)
  - [5.6 Warm the member cache for a large guild](#56-warm-the-member-cache-for-a-large-guild)
  - [5.7 Create / reorder / delete channels](#57-create--reorder--delete-channels)
  - [5.8 Create / modify roles](#58-create--modify-roles)
  - [5.9 Upload emojis and stickers](#59-upload-emojis-and-stickers)
  - [5.10 Read audit logs](#510-read-audit-logs)
  - [5.11 Auto-moderation rules](#511-auto-moderation-rules)
  - [5.12 Scheduled events](#512-scheduled-events)
  - [5.13 Prune inactive members](#513-prune-inactive-members)
  - [5.14 Templates, invites, integrations, webhooks](#514-templates-invites-integrations-webhooks)
  - [5.15 Suspend invites or DMs (incident response)](#515-suspend-invites-or-dms-incident-response)
- [6. Method index](#6-method-index)
- [7. Troubleshooting / FAQ](#7-troubleshooting--faq)
- [8. How it works behind the scenes](#8-how-it-works-behind-the-scenes)
- [9. See also](#9-see-also)

---

## 1. When to use

Any time the bot does something **per-server**: send a message, kick a member, create a role, list bans, configure auto-mod — it starts from an `IGuild`. Most operations on Discord are guild-scoped; the few that aren't (user DMs, application-level emoji, OAuth flows) live on [`IDiscordClient`](Home) instead.

You will **not** use `IGuild` directly when:

- Reacting to a slash-command interaction in a guild — the interaction context already carries `IGuild` for you.
- Sending a DM to a user — that's [Direct Messages](Direct-Messages), not guild-scoped.
- Listing the bot's own application-owned emojis — that's `IDiscordClient.ApplicationEmojis`, not the guild surface.

---

## 2. Prerequisites

- A bot client built via `DiscordClientBuilder` (see [Home](Home)).
- A `Snowflake` for the target guild (typically captured from a gateway event or a slash-command context).
- For a few surfaces, specific intents — see the relevant subsection below or the [Gateway Intents](Gateway-Intents) page:
  - Listing / streaming members (`Members.List`, `Members.Request` full): `GuildMembers` (privileged).
  - Auto-moderation events: `AutoModerationConfiguration` / `AutoModerationExecution`.
- For destructive operations: the matching Discord permission on the bot's member object in the guild (e.g. `KickMembers` for `Members.Kick`, `ManageRoles` for `CreateRole`). Failures surface as [`InsufficientPermissionException`](Permissions).

---

## 3. Quick start

```csharp
// Get the guild reference from the client.
var guild = await client.Guilds.GetAsync(guildId);

// Read snapshot properties.
Console.WriteLine($"{guild.Name} — {guild.ApproximateMemberCount} members, tier {guild.PremiumTier}");

// Mutate via fluent builders.
await guild.Edit()
    .SetName("Renamed")
    .SetVerificationLevel(VerificationLevel.Medium)
    .ExecuteAsync();

// Spawn child resources.
var role = await guild.CreateRole()
    .SetName("Moderators")
    .SetPermissions(DiscordPermission.KickMembers | DiscordPermission.BanMembers)
    .ExecuteAsync();
```

Every `*Async` call returns a fresh domain object built from Discord's response — the original `IGuild` is not mutated. To see your own edits reflected, re-fetch via `client.Guilds.GetAsync(guildId)` or rely on the gateway events that populate the cache.

---

## 4. Core concepts

### 4.1 `IGuild` is a read snapshot + a builder factory

Property getters (`Id`, `Name`, `Roles`, `Emojis`, `Description`, `MaxMembers`, …) return whatever the SDK had at the moment the cached `IGuild` was last refreshed by a gateway event. They never trigger an HTTP call.

Every method returning `IRestAction*` or a builder action (`Edit`, `CreateChannel`, `Bans.Ban`, `Members.List`, `GetAuditLogs`, …) constructs an action object — see [Stateful Fluent Builders](Stateful-Fluent-Builders). No request is issued until you call `ExecuteAsync` / `GetAsync` / `StreamAsync` on it.

### 4.2 Identity vs lifecycle

- `IGuild.Id`, `IGuild.OwnerId`, `IGuild.ApplicationId` — fixed for the life of the guild.
- `IGuild.Roles`, `IGuild.Emojis`, `IGuild.Features`, `IGuild.PremiumTier`, `IGuild.PremiumSubscriptionCount`, …  — change on gateway events; treat them as eventually consistent.
- `IGuild.Unavailable` — set to `true` during a Discord outage. The SDK still hands you the wrapper; most operations will fail until the guild becomes available again.

### 4.3 Bulk fetch vs single fetch vs cache

Member retrieval has three distinct shapes. Pick the right one for your workload:

| Method | Transport | Input | Cost | Best for |
|---|---|---|---|---|
| `Members.List()` | REST `GET /guilds/:id/members` (paginated, 1000/page) | none — walks every member | REST bucket budget; needs **GuildMembers** | One-off snapshot of a small/medium guild. |
| `Members.Search(query, limit)` | REST `GET /guilds/:id/members/search` | username/nickname prefix | One REST call; no intent | Autocomplete / user-picker by typed name. |
| `Members.Request()` | Gateway op 8 (WebSocket) | full / prefix / user-id list | Zero REST budget; intent depends on shape | Warming cache for a large guild, or fetching a known batch of IDs cheaply. |
| `Members.Get(userId)` | Cache → REST fallback (mode-controlled) | single user id | One REST call worst case; no intent | Resolving a known member by id. |

All four sit on the `IGuildMembers` surface returned by `IGuild.Members` — see [Member Cache](Member-Cache) for the cache-side methods (`GetCached`, `GetCachedCount`) and `MemberFetchMode`.

If you only need a handful of named users, use `Members.Search`. If you need the whole guild, prefer `Members.Request()` over `Members.List()` — it doesn't compete with your other REST calls for bucket budget.

---

## 5. How-to recipes

### 5.1 Fetch a guild by id

```csharp
var guild = await client.Guilds.GetAsync(guildId);
if (guild is null)
    return; // bot isn't in that guild, or it doesn't exist
```

### 5.2 Edit guild metadata

```csharp
await guild.Edit()
    .SetName("New name")
    .SetIcon(DiscordImageBuffer.LoadFile("icon.png"))
    .SetAfkChannelId(afkChannelId)
    .SetAfkTimeout(900) // seconds — Discord allows 60 / 300 / 900 / 1800 / 3600
    .ExecuteAsync();
```

Every setter is optional. Unset setters omit the field from the PATCH body — Discord leaves those properties untouched.

### 5.3 Manage members (kick, ban, timeout, modify, search)

```csharp
await guild.Members.Kick(userId)
    .WithReason("Repeated harassment after final warning")
    .ExecuteAsync();

await guild.Bans.Ban(userId, deleteMessageDays: 7)
    .WithReason("Raid coordination — autoban list")
    .ExecuteAsync();

await guild.Bans.Unban(userId)
    .WithReason("Appeal accepted by mod team")
    .ExecuteAsync();

await guild.Bans.BulkBan(new[] { user1, user2, user3 }, deleteMessageSeconds: 60 * 60 * 24)
    .WithReason("Spam ring identified by anti-raid bot")
    .ExecuteAsync();

// Timeout (member.communication_disabled_until) — use the builder, not a sentinel timestamp.
await guild.Members.Modify(userId)
    .Timeout(DateTimeOffset.UtcNow + TimeSpan.FromMinutes(30))
    .WithReason("Cooldown after heated argument in #general")
    .ExecuteAsync();

await guild.Members.Modify(userId).ClearTimeout().ExecuteAsync();

// Move someone to a voice channel without joining/leaving the call.
await guild.Members.Modify(userId).MoveToVoiceChannel(voiceChannelId).ExecuteAsync();
```

Every moderation builder accepts `WithReason(string)` — see the [Audit log reason](Stateful-Fluent-Builders#audit-log-reason-withreason) section for the full type contract and validation rules.

### 5.4 Pull every member into memory

```csharp
// REST batch fetch (requires GuildMembers intent). Returns a single materialised array.
IMember[] members = await guild.Members.List().ExecuteAsync();

// True streaming uses the gateway path — no REST budget, members arrive chunk-by-chunk.
await foreach (var member in guild.Members.Request().StreamAsync())
{
    // process member as soon as it arrives
}
```

Use the REST batch when the guild is small (≤ a few thousand) and you want a deterministic snapshot. Use the gateway stream for large guilds or warm-ups — see [5.6 Warm the member cache](#56-warm-the-member-cache-for-a-large-guild).

### 5.5 Find a user by name in the user picker

```csharp
var matches = await guild.Members.Search(query: "alice", limit: 20).ExecuteAsync();
```

No intent required. Returns up to 1000 results; do not use to paginate the whole guild.

### 5.6 Warm the member cache for a large guild

```csharp
// Requires GuildMembers intent for empty query; cache events come back as GUILD_MEMBERS_CHUNK.
await guild.Members.Request().GetAsync();

// Or fetch a known batch of users without touching the REST budget:
await guild.Members.Request()
    .SetUserIds(new[] { id1, id2, id3 })
    .GetAsync();
```

### 5.7 Create / reorder / delete channels

```csharp
var general = await guild.CreateChannel("general", ChannelType.GuildText)
    .SetTopic("General chat")
    .SetNsfw(false)
    .ExecuteAsync();

await guild.ModifyChannelPositions(new[]
{
    new ChannelPosition(general.Id, Position: 0),
}).ExecuteAsync();
```

Channel deletion is exposed on the concrete channel wrapper returned by `IDiscordClient.GetChannel` — call `Delete()` on the wrapper directly. The interface-level surface keeps reads and structural mutations separate; destructive removal lives on the wrapper.

### 5.8 Create / modify roles

```csharp
var role = await guild.CreateRole()
    .SetName("Moderators")
    .SetColor(0x3498DB)
    .SetMentionable(true)
    .SetPermissions(DiscordPermission.KickMembers | DiscordPermission.BanMembers)
    .ExecuteAsync();

await guild.Members.AddRole(userId, role.Id).ExecuteAsync();
await guild.Members.RemoveRole(userId, role.Id).ExecuteAsync();
```

### 5.9 Upload emojis and stickers

```csharp
// Emoji — image (PNG/JPEG/GIF, 256 KiB cap).
await guild.CreateEmoji("party", DiscordImageBuffer.LoadFile("party.png"))
    .SetRoles(roleId1)
    .ExecuteAsync();

// Sticker — PNG / APNG / Lottie / GIF, 512 KiB cap.
await guild.Stickers.Create("fancy", "fancy mood",
        new MessageFile("fancy.png", description: null, buffer: bytes, contentType: "image/png"))
    .SetDescription("Fancy reaction sticker")
    .ExecuteAsync();
```


### 5.10 Read audit logs

```csharp
IAuditLogEntry[] entries = await guild.GetAuditLogs()
    .SetActionType(AuditLogActionType.MemberKick)
    .SetUserId(actingMemberId)
    .Limit(50)
    .ExecuteAsync();

foreach (var entry in entries)
    Console.WriteLine($"{entry.UserId} kicked {entry.TargetId} at {entry.Id.CreatedAt}: {entry.Reason}");
```

Pre-pagination filtering by action and acting user is server-side (`SetActionType`, `SetUserId`); full-text filtering on `Reason` must happen client-side. The entry's creation timestamp is encoded in its snowflake id — read it via `entry.Id.CreatedAt`.

### 5.11 Auto-moderation rules

```csharp
var rule = await guild.CreateAutoModerationRule(
        "no slurs",
        AutoModerationEventType.MessageSend,
        AutoModerationTriggerType.Keyword)
    .SetTriggerMetadata(new AutoModerationTriggerMetadata
    {
        KeywordFilter = new[] { "badword1", "badword2" },
    })
    .SetActions(
        new AutoModerationAction { Type = AutoModerationActionType.BlockMessage },
        new AutoModerationAction
        {
            Type = AutoModerationActionType.SendAlertMessage,
            Metadata = new AutoModerationActionMetadata { ChannelId = alertChannelId },
        })
    .ExecuteAsync();

var rules = await guild.GetAutoModerationRules().ExecuteAsync();
foreach (var r in rules.Where(r => r.Name.StartsWith("temp-")))
    await r.Delete().ExecuteAsync();
```

To receive `AUTO_MODERATION_ACTION_EXECUTION` events at runtime, enable the `AutoModerationExecution` intent.

### 5.12 Scheduled events

```csharp
var ev = await guild.CreateScheduledEvent(
        "Game night",
        scheduledStartTime: DateTimeOffset.UtcNow.AddDays(1),
        entityType: ScheduledEventEntityType.External)
    .SetLocation("https://meet.example.com/abc")
    .SetScheduledEndTime(DateTimeOffset.UtcNow.AddDays(1).AddHours(2))
    .SetDescription("Casual round of board games.")
    .ExecuteAsync();
```

For Stage / Voice events chain `SetChannel(channelId)` instead of `SetLocation(...)`.

### 5.13 Prune inactive members

```csharp
var count = await guild.GetPruneCount(days: 30, includeRoles: roleId).ExecuteAsync();
var pruned = await guild.BeginPrune(days: 30, includeRoles: roleId).ExecuteAsync();
```

`GetPruneCount` is a dry run (returns the number that *would* be pruned); `BeginPrune` actually removes them.

### 5.14 Templates, invites, integrations, webhooks

```csharp
var templates = await guild.GetTemplates().ExecuteAsync();
var template = await guild.CreateTemplate("Starter pack", description: "Default channels + roles").ExecuteAsync();

var invites = await guild.GetInvites().ExecuteAsync();
var integrations = await guild.GetIntegrations().ExecuteAsync();
var webhooks = await guild.GetWebhooks().ExecuteAsync();
```

### 5.15 Suspend invites or DMs (incident response)

```csharp
await guild.ModifyIncidentActions(
    invitesDisabledUntil: DateTimeOffset.UtcNow.AddHours(2),
    dmsDisabledUntil:     DateTimeOffset.UtcNow.AddHours(2)
).ExecuteAsync();

// Lift early — pass null for either argument:
await guild.ModifyIncidentActions(invitesDisabledUntil: null, dmsDisabledUntil: null).ExecuteAsync();
```

---

## 6. Method index

The full surface is on [`IGuild`](../Src/DiscoSdk/Models/IGuild.cs). Grouped by purpose:

| Group | Methods |
|---|---|
| Group | Surface |
|---|---|
| Lifecycle | `Edit`, `Delete`, `Leave` |
| **Members** ([wiki](Member-Cache)) | `guild.Members.*` — read / write / gateway (`Get`, `List`, `Search`, `GetCached`, `GetCachedCount`, `Add`, `Modify`, `ModifyCurrent`, `AddRole`, `RemoveRole`, `Kick`, `Request`) |
| **Bans** | `guild.Bans.*` — `Get`, `List`, `Ban`, `Unban`, `BulkBan` |
| **Channels** ([wiki](Guild-Channels)) | `guild.Channels.*` — sub-channel ids (`AfkId`, `SystemId`, …), `Create`, `Get`, `GetAll`, `GetText`, `GetVoice`, `GetAfk`, `GetSystem`, `GetRules`, `GetPublicUpdates`, `ModifyPositions`, `ListActiveThreads` |
| **Roles** ([wiki](Guild-Roles)) | `guild.Roles.*` — `Create`, `Get`, `GetAll`, `ModifyPositions`, `GetCached`, `GetCachedCount` |
| **Emojis** ([wiki](Guild-Emojis)) | `guild.Emojis.*` — `Create`, `GetCached`, `GetCachedCount` |
| **Stickers** ([wiki](Sticker-Cache)) | `guild.Stickers.*` — `Get`, `GetAll`, `GetCached`, `GetCachedCount`, `Create` |
| **Soundboard** ([wiki](Guild-Soundboard)) | `guild.Soundboard.*` — `GetAll`, `Get`, `Create` |
| **Auto-moderation** ([wiki](Guild-Auto-Moderation)) | `guild.AutoModeration.*` — `Get`, `GetAll`, `Create` |
| **Scheduled events** ([wiki](Guild-Scheduled-Events)) | `guild.ScheduledEvents.*` — `Get`, `GetAll`, `Create` |
| **Widget** ([wiki](Guild-Widget)) | `guild.Widget.*` — `IsEnabled`, `ChannelId`, `Get`, `Edit`, `GetImage` |
| **Welcome screen** ([wiki](Guild-Welcome-Screen)) | `guild.WelcomeScreen.*` — `Get`, `Edit` |
| **Onboarding** ([wiki](Guild-Onboarding)) | `guild.Onboarding.*` — `Get`, `Edit` |
| **Templates** ([wiki](Guild-Templates)) | `guild.Templates.*` — `GetAll`, `Create` |
| **Prune** ([wiki](Guild-Prune)) | `guild.Prune.*` — `Count`, `Begin` |
| **Commands** | `guild.Commands.*` — per-guild application-command operations |
| Audit logs | `GetAuditLogs` |
| Invites / integrations / webhooks | `GetInvites`, `GetIntegrations`, `GetWebhooks` |
| Voice / preview / vanity | `GetVoiceRegions`, `GetPreview`, `GetVanityUrl` |
| MFA / incidents | `ModifyMfaLevel`, `ModifyIncidentActions` |

Read snapshot: every direct property on `IGuild` is a non-async getter. See the [interface source](../Src/DiscoSdk/Models/IGuild.cs) for the full list.

### 6.1 Roles — single fetch + bulk reorder

```csharp
// Fetch a single role without pulling the entire list. Backed by Discord's
// dedicated GET /guilds/{guild.id}/roles/{role.id} (introduced 2024).
IRole? mod = await guild.GetRole(moderatorRoleId).ExecuteAsync();

// Bulk reorder — Discord rebalances neighbours automatically. Omitted roles
// keep their current position. Optional audit-log reason.
await guild
    .ModifyRolePositions()
    .Move(moderatorRoleId, position: 5)
    .Move(supportRoleId, position: 4, lockPermissions: true)
    .WithReason("Reorder support hierarchy")
    .ExecuteAsync();
```

### 6.2 Onboarding write-side

`IGuild.EditOnboarding()` returns the same builder you'd get from `(await guild.GetOnboarding().ExecuteAsync()).Modify()`, without the read round-trip — use it when the new config is independent of the current state. The endpoint is a `PUT` so every set field replaces the corresponding slot; fields you leave untouched are preserved by Discord.

```csharp
await guild.EditOnboarding()
    .SetEnabled(true)
    .SetMode(OnboardingMode.OnboardingDefault)
    .SetDefaultChannelIds(rulesChannelId, generalChannelId, helpChannelId)
    .AddPrompt(p => p
        .SetTitle("Pick your tribe")
        .SetType(OnboardingPromptType.MultipleChoice)
        .SetRequired(true)
        .AddOption(o => o
            .SetTitle("Devs")
            .SetDescription("Backend, infra, tooling")
            .AddChannel(generalChannelId)
            .AddRole(devsRoleId)
            .SetUnicodeEmoji("🛠️"))
        .AddOption(o => o
            .SetTitle("Artists")
            .AddRole(artistsRoleId)
            .SetCustomEmoji(paletteEmojiId)))
    .WithReason("Quarterly onboarding refresh")
    .ExecuteAsync();
```

For a more imperative shape — building options/prompts ahead of time and reusing them — use the standalone `OnboardingPromptBuilder` / `OnboardingPromptOptionBuilder` and pass them via `SetPrompts(...)` / `AddOption(builder)` / `AddOption(prebuiltOption)`. The inline `Action<...>` overloads and the prebuilt overloads are interchangeable.

Server-side rules to know:

- When `Enabled` is `true` and the guild lacks the `COMMUNITY` feature, `DefaultChannelIds` must include at least seven channels — Discord rejects fewer.
- Prompts cap at 50 (the builder also caps options-per-prompt at 50).
- `OnboardingPromptBuilder.SetId(...)` round-trips an existing prompt's id so Discord matches it to the current row during the PUT replace. Omit it for newly created prompts; Discord assigns the id and returns it on the response.
- `WithReason(...)` writes the audit-log entry (the endpoint accepts `X-Audit-Log-Reason`).

### 6.3 Active threads in a guild

```csharp
// Returns every non-archived thread the bot can see across every parent channel.
// Membership state for threads the bot already joined arrives via THREAD_MEMBER_UPDATE
// / THREAD_MEMBERS_UPDATE events — the call itself just enumerates threads.
IReadOnlyList<IGuildThreadChannel> active = await guild.ListActiveThreads().ExecuteAsync();
```

---

## 7. Troubleshooting / FAQ

**`MissingIntentException` when I call `Members.List()`.**
Discord's *List Guild Members* endpoint requires the privileged `GuildMembers` intent. The SDK pre-validates and throws before hitting the network — see [Gateway Intents](Gateway-Intents). Either enable the intent in the builder *and* in the developer portal, or switch to `Members.Search(query)` (no intent) for name lookups.

**My `Edit()` returned without error but the change didn't appear.**
Property getters on `IGuild` return the cached snapshot, not the just-edited state. Re-fetch via `client.Guilds.GetAsync(guildId)` or wait for the `GUILD_UPDATE` gateway event to refresh the cache.

**`InsufficientPermissionException` on a destructive call.**
The bot is missing the matching Discord permission on its member object in this guild. See [Permissions](Permissions) for catching by exception type and inspecting which permission is missing.

**`Roles` / `Emojis` is `null` or empty.**
These are populated from the `GUILD_CREATE` payload. If the guild was loaded via REST (`Guilds.GetAsync` against an uncached id), Discord's response includes them; if it was loaded from gateway with `Guilds` intent disabled, you'll see stubs. Enable the `Guilds` intent.

---

## 8. How it works behind the scenes

`IGuild` is an interface; the runtime implementation is `GuildWrapper`, which holds a raw `DiscoSdk.Models.Guild` POCO (the on-the-wire Discord guild payload) plus a reference back to the `DiscordClient`. Property getters delegate to the POCO; every action method either:

- Returns a wrapper-action (e.g. `Edit`, `CreateChannel`) that constructs the request body lazily on `ExecuteAsync`, or
- Routes through one of the REST clients on `DiscordClient` (`GuildClient`, `RoleClient`, `StickerClient`, `AutoModerationClient`, `GuildScheduledEventClient`, `GuildTemplateClient`, `WebhookClient`).

The route templates are built with `DiscordRoute`, which automatically routes every request through the correct rate-limit bucket — see the bucket discussion in [Stateful Fluent Builders](Stateful-Fluent-Builders) and the REST internals in the codebase.

Gateway events that mutate guild state (`GUILD_UPDATE`, `GUILD_MEMBER_ADD/UPDATE/REMOVE`, `GUILD_ROLE_*`, `CHANNEL_*`, `GUILD_EMOJIS_UPDATE`, `GUILD_STICKERS_UPDATE`, `AUTO_MODERATION_RULE_*`, `GUILD_SCHEDULED_EVENT_*`) feed back into the cached `Guild` POCO so subsequent property reads on the same `IGuild` reflect the new state — eventual consistency, not transactional.

---

## 9. See also

- [Home](Home) — top-level wiki index
- [Stateful Fluent Builders](Stateful-Fluent-Builders) — how every guild action object behaves under reuse / mutation
- [Gateway Intents](Gateway-Intents) — which intents gate which guild surfaces
- [Permissions](Permissions) — `InsufficientPermissionException` and pre-flight checks
- [Direct Messages](Direct-Messages) — the non-guild-scoped 1-to-1 / group DM surface
- [Forwarding Messages](Forwarding-Messages) — `IMessage.ForwardTo` across guild channels
- [Activities](Activities) — launching the bot's embedded activity inside a guild voice channel
