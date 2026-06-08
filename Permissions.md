# Permissions

> When a Discord operation requires a permission the bot doesn't have, the SDK surfaces an `InsufficientPermissionException` (a subtype of `DiscordApiException`) instead of a raw HTTP 403 — so you can `catch` permission failures by name rather than by status-code introspection. The SDK does **not** pre-validate permissions before sending requests; Discord remains the source of truth.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Catch permission failures by exception type](#51-catch-permission-failures-by-exception-type)
  - [5.2 Inspect the Discord error payload](#52-inspect-the-discord-error-payload)
  - [5.3 Pre-check permissions before a destructive operation](#53-pre-check-permissions-before-a-destructive-operation)
  - [5.4 Compute effective channel permissions for a member](#54-compute-effective-channel-permissions-for-a-member)
- [6. Reference](#6-reference)
- [7. Why no client-side auto-validation?](#7-why-no-client-side-auto-validation)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
- [10. See also](#10-see-also)

---

## 1. When to use

You'll deal with permissions when:

- A REST call to Discord fails because the bot lacks the right channel/guild permission (typed as `InsufficientPermissionException`).
- You want to **pre-check** a destructive operation (kick, ban, bulk delete) before sending the request — useful UX in CLIs, dashboards, command frameworks.
- You're computing whether a non-bot member can do something (moderation tools).

You will **not** deal with permissions when:

- Sending a normal slash-command reply — Discord's interaction endpoints don't gate by permission.
- Reading data from cache — permission checking is for *writes*, not reads.

---

## 2. Prerequisites

- A bot client built via `DiscordClientBuilder` (see [Home](Home)).
- The `DiscordIntent.Guilds` intent at minimum (gives you channel/role data to compute permissions). No privileged intent is needed for the bot's own permissions — Discord sends them in `GUILD_CREATE` regardless.

---

## 3. Quick start

The most common pattern: just `catch InsufficientPermissionException`:

```csharp
using DiscoSdk.Exceptions;

try
{
    await message.Delete().ExecuteAsync();
}
catch (InsufficientPermissionException ex)
{
    // ex.DiscordCode is 50013 ("Missing Permissions") or 50001 ("Missing Access").
    // ex.DiscordMessage is the human-readable text from Discord.
    logger.LogWarning("Bot can't delete that message: {Reason}", ex.DiscordMessage);
}
```

That's it for the "use Discord as source of truth" path. The exception fires automatically whenever Discord returns 403 with a permission error code — no setup, no opt-in.

---

## 4. Core concepts

- **`DiscordPermission`** — `[Flags]` enum mapping 1:1 to Discord's 40+ permission bits.
- **`InsufficientPermissionException`** — thrown when a REST call gets HTTP 403 with Discord code `50001` or `50013`. Inherits from `DiscordApiException`, so generic catches still work.
- **`DiscordApiException`** — the base type for every Discord REST failure. Carries `StatusCode`, `DiscordCode`, `DiscordMessage`, `ValidationErrors`.
- **`IGuildChannel.GetPermission(IMember)`** — synchronous helper that computes a member's effective permission bitmask in a channel (role base + overwrites + Admin/owner bypass).
- **`InsufficientPermissionException.Operation(perm, op)`** — factory for SDK-side preflight checks where you already know the permission name (e.g. the existing `Follow` and `Edit` paths).

---

## 5. How-to recipes

### 5.1 Catch permission failures by exception type

`InsufficientPermissionException` derives from `DiscordApiException`. You can catch either depending on how specific you want to be:

```csharp
try
{
    await channel.BulkDelete(messageIds).ExecuteAsync();
}
catch (InsufficientPermissionException ex)
{
    // Specific path: bot lacks MANAGE_MESSAGES (or similar).
    await context.Reply($"I can't do that here. ({ex.DiscordMessage})").ExecuteAsync();
}
catch (DiscordApiException ex)
{
    // Fallback: any other Discord-side failure (not_found, rate_limit residue, validation).
    logger.LogError(ex, "Discord rejected bulk delete: code {Code}", ex.DiscordCode);
}
```

Order matters: catch the more specific type first.

### 5.2 Inspect the Discord error payload

`InsufficientPermissionException` carries the full Discord error payload via the inherited `DiscordApiException` members:

```csharp
catch (InsufficientPermissionException ex)
{
    // From the HTTP response:
    Console.WriteLine(ex.StatusCode);          // HttpStatusCode.Forbidden
    Console.WriteLine(ex.HttpReasonPhrase);    // "Forbidden"

    // From Discord's JSON body:
    Console.WriteLine(ex.DiscordCode);         // 50013 (Missing Permissions) or 50001 (Missing Access)
    Console.WriteLine(ex.DiscordMessage);      // Human-readable, e.g. "Missing Permissions"

    // SDK-side preflight exceptions also populate this:
    Console.WriteLine(ex.RequiredPermission);  // "MANAGE_MESSAGES" — or null for API-derived exceptions
}
```

> 💡 Discord does **not** name the specific permission in the 403 payload, so `RequiredPermission` is `null` for exceptions raised from a REST response. It's only populated when the SDK itself raises the exception from a preflight check.

### 5.3 Pre-check permissions before a destructive operation

For high-stakes ops (kick, ban, mass delete) you may want to verify the bot's permission before firing the request. Use `IGuildChannel.GetPermission(member)` to compute effective permissions, then `HasFlag` to check:

```csharp
using DiscoSdk.Exceptions;
using DiscoSdk.Models.Enums;

async Task BulkDeleteSafelyAsync(IGuildTextChannel channel, Snowflake[] messageIds)
{
    var self = await channel.Guild.Members.Get(Snowflake.Parse(client.BotUser.Id)).ExecuteAsync()
        ?? throw new InvalidOperationException("Bot is not a member of this guild.");

    var perms = channel.GetPermission(self);
    if (!perms.HasFlag(DiscordPermission.ManageMessages))
        throw InsufficientPermissionException.Operation("MANAGE_MESSAGES", "bulk-delete messages");

    await channel.BulkDelete(messageIds).ExecuteAsync();
}
```

> 💡 The pre-check is **opt-in** and your responsibility. The SDK doesn't do it automatically because gateway role-update events can lag — pre-checking against a stale cache would produce false-negative `InsufficientPermissionException`s for actions the bot can in fact perform. See [§7](#7-why-no-client-side-auto-validation).

### 5.4 Compute effective channel permissions for a member

`GetPermission` handles the full Discord algorithm: `@everyone` base perms, OR'd role perms, role overwrites (in role-position order), then member overwrites, plus Admin / guild-owner short-circuit.

```csharp
var perms = channel.GetPermission(member);
// perms is a DiscordPermission flags value.

if (perms.HasFlag(DiscordPermission.ViewChannel))
    Console.WriteLine($"{member.Username} can see #{channel.Name}");
```

Works the same way for the bot itself — pass the bot's `IMember`.

---

## 6. Reference

### Translation table — HTTP 403 → exception type

| HTTP | Discord code | Discord message (example) | Exception thrown |
|---|---|---|---|
| 403 Forbidden | **50001** | Missing Access | `InsufficientPermissionException` |
| 403 Forbidden | **50013** | Missing Permissions | `InsufficientPermissionException` |
| 403 Forbidden | any other code | Cannot edit a message authored by another user, etc. | `DiscordApiException` (generic) |

For the full hierarchy of typed Discord API exceptions (404 → `DiscordResourceNotFoundException`, 401 → `InvalidTokenException`, 400 + 50035 → `InvalidRequestBodyException`), see [API Errors](Api-Errors).

### `InsufficientPermissionException` shape

| Member | Type | When populated |
|---|---|---|
| `StatusCode` | `HttpStatusCode` | Always `Forbidden`. |
| `HttpReasonPhrase` | `string?` | Discord's HTTP reason phrase, when present. |
| `DiscordCode` | `int?` | `50001` or `50013` (or the preflight-synthesized `50013`). |
| `DiscordMessage` | `string?` | Discord's `message` field — already used as the .NET `Exception.Message`. |
| `Error` | `DiscordApiError?` | The parsed Discord error payload (codes, validation errors, etc.). |
| `RequiredPermission` | `string?` | The Discord permission name — only populated when the SDK raised the exception from a preflight check. `null` for exceptions derived from a Discord 403 response. |

---

## 7. Why no client-side auto-validation?

The first instinct is to pre-check every REST call and throw `InsufficientPermissionException` before the request leaves the process. We surveyed the 7 major Discord SDKs (discord.js, discord.py, Discord.Net, DSharpPlus, JDA, Discord4J, Serenity) before making this decision — **none of them do this**. Instead they expose permission-check helpers and let the caller decide.

The reasons match across the ecosystem:

1. **Stale gateway cache produces false negatives.** `GUILD_ROLE_UPDATE` can lag. A bot that just got `MANAGE_MESSAGES` would, under an auto-validating client, fail to bulk-delete with a synthetic `InsufficientPermissionException` while Discord would have accepted the call.
2. **DMs and group DMs have no permissions.** An auto-checker has to special-case them — `Discord.Net`'s `RequireBotPermission` precondition "literally always fails in DMs" exactly because of this.
3. **Threads inherit parent overwrites.** Easy to get wrong; getting it wrong means false negatives.
4. **Admin and guild-owner bypass.** Auto-validation has to know the bypass rules per-op. Drift = false negatives.
5. **Overhead on hot paths.** Every send would compute permissions, even when the caller already knows it's allowed.
6. **Discord is authoritative anyway.** The HTTP 403 is the source of truth. Pre-checking ahead of an authoritative answer with potentially-stale data is strictly worse than waiting for the answer.

The compromise: the SDK **translates** Discord's 403 into a typed `InsufficientPermissionException` so you don't have to inspect codes manually, *and* provides `GetPermission(member)` + `InsufficientPermissionException.Operation(perm, op)` so opt-in preflight checks are easy when you want them. This matches discord.js's `permissionsFor` + manual check pattern and Discord.Net's `RequireBotPermissionAttribute` precondition layer.

---

## 8. Troubleshooting / FAQ

**I catch `DiscordApiException` everywhere — does my code still work after this change?**
Yes. `InsufficientPermissionException` derives from `DiscordApiException`, so existing catches keep firing. If you want to react specifically to permission failures, add a more specific `catch (InsufficientPermissionException)` before the generic one.

**Why is `RequiredPermission` null on the exception I caught?**
Because Discord doesn't tell us which permission the bot is missing — the 403 body is just `{"message": "Missing Permissions", "code": 50013}`. `RequiredPermission` is only populated when the SDK itself raised the exception from a preflight check (where the call site knew the permission name).

**My bot has the permission but I still get `InsufficientPermissionException`.**
Three common causes:
1. The permission is set as a *channel overwrite deny* on a higher-position role.
2. The bot's *highest role* is below the target user's highest role (for moderation actions like kick/ban/role assignment).
3. The bot has the permission at the guild level but the channel category denies it.
Use `channel.GetPermission(botMember)` to see the actual computed set.

**Should I pre-check or just try-catch?**
Try-catch by default — it's correct and cheap. Pre-check only when (a) the operation is destructive and you want a softer UX, or (b) you're inside a command framework where you can report "you can't run this command here" without firing the API at all.

**The pre-check throws but the operation would have worked.**
Almost always a stale gateway cache (recent role/permission change hasn't propagated). Retry the operation directly — Discord will accept it if the cache was just behind.

---

## 9. How it works behind the scenes

Every REST call inside `DiscordRestClient` ends up in `BuildException(statusCode, reasonPhrase, error)` when the HTTP response isn't successful. The decision logic is a single rule:

```
if statusCode == 403 and error.code in (50001, 50013):
    InsufficientPermissionException
else:
    DiscordApiException
```

That means:

- Every client (`MessageClient`, `ChannelClient`, `GuildClient`, `RoleClient`, every wrapper that calls them) benefits automatically — no per-endpoint plumbing.
- New Discord endpoints added later inherit the behavior for free.
- The mapping is centralized in one place and one method (`BuildException`) for auditability.

Discord codes outside the two permission codes stay as `DiscordApiException`. That includes 403s like `50005 Cannot edit a message authored by another user` — those aren't permission failures, they're operation-not-allowed constraints, and translating them as `InsufficientPermissionException` would be misleading.

The SDK also raises `InsufficientPermissionException` from a small number of **preflight checks** that exist independently of REST responses — notably `IMessage.Edit()` (refuses to call edit-other-user's-message) and `GuildNewsChannelWrapper.Follow(targetChannel)` (refuses to follow into a channel where the bot can't write webhooks). These use `InsufficientPermissionException.Operation(perm, op)` and populate `RequiredPermission` with the Discord permission name.

---

## 10. See also

- [API Errors](Api-Errors) — full hierarchy of typed Discord API exceptions and where to use each one.
- Discord's authoritative JSON error code list: https://discord.com/developers/docs/topics/opcodes-and-status-codes#json
- Discord's permissions documentation: https://discord.com/developers/docs/topics/permissions
- [Gateway Intents](Gateway-Intents) — the other end of the "what does this bot need to do X" question.
- [Home](Home) — wiki index.
