# Direct Messages

> The SDK exposes three operations for direct-message channels: opening a 1-to-1 DM with a user, **creating a new group DM** with 2–10 users (requires OAuth2 `gdm.join` tokens), and managing recipients of an existing group DM. The group-DM flow is OAuth-driven — it cannot be invoked with the bot token alone.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Open a 1-to-1 DM](#51-open-a-1-to-1-dm)
  - [5.2 List every DM opened during this session](#52-list-every-dm-opened-during-this-session)
  - [5.3 Create a new group DM](#53-create-a-new-group-dm)
  - [5.4 Add a recipient with a nickname](#54-add-a-recipient-with-a-nickname)
  - [5.5 Manage recipients of an existing group DM](#55-manage-recipients-of-an-existing-group-dm)
- [6. Reference](#6-reference)
- [7. Troubleshooting / FAQ](#7-troubleshooting--faq)
- [8. How it works behind the scenes](#8-how-it-works-behind-the-scenes)
- [9. See also](#9-see-also)

---

## 1. When to use

- **`OpenDm(userId)`** — anytime the bot needs to send a private message to one user (welcome flows, moderation DMs, slash-command results that should stay private).
- **`CreateGroupDm()`** — only relevant when your application has gone through OAuth2 authorization with multiple users (each granting the `gdm.join` scope) and wants to spin up a multi-recipient channel for them and the bot. Typical scenarios: party-invite bots, group-coordination apps built on top of OAuth2.
- **`AddRecipient` / `RemoveRecipient`** on an existing `IGroupDmChannel` — managing membership of a group DM the bot already created.

If you only ever send to one user at a time, you'll never need `CreateGroupDm()`.

---

## 2. Prerequisites

- A bot client built via `DiscordClientBuilder` (see [Home](Home)).
- For `CreateGroupDm`: **OAuth2 access tokens** from each prospective recipient, each carrying the `gdm.join` scope. Tokens are acquired through Discord's standard OAuth flow against your application — bot tokens are insufficient. See [Discord's OAuth2 docs](https://discord.com/developers/docs/topics/oauth2).
- No specific gateway intent is required for either operation.

---

## 3. Quick start

```csharp
// 1-to-1 DM — straightforward
var dm = await client.OpenDm(userId).ExecuteAsync();
await dm.Reply("Hello.").ExecuteAsync();

// Group DM — requires pre-obtained OAuth tokens
var groupDm = await client
    .CreateGroupDm()
    .AddRecipient(aliceAccessToken)
    .AddRecipient(bobAccessToken)
    .ExecuteAsync();
```

---

## 4. Core concepts

- **`IDmChannel`** — a 1-to-1 DM channel. Wrapped from a `Channel` with `Type == ChannelType.Dm`.
- **`IGroupDmChannel`** — a multi-recipient DM channel (`Type == ChannelType.GroupDm`). Inherits from `IDmChannel` and adds `AddRecipient` / `RemoveRecipient`.
- **`ICreateGroupDmAction`** — fluent builder accumulated by `client.CreateGroupDm()`. Each `AddRecipient` appends one access token (optionally paired with a user id + nickname); `ExecuteAsync` posts the bundle.
- **`gdm.join` OAuth scope** — the only scope that grants the right to be added to a group DM via this flow. Each user must grant it once.
- **`nicks` map** — Discord stores per-user nicknames inside the group DM as a `{ user_id: nick }` map. The SDK builds it implicitly from the `AddRecipient(token, userId, nick)` overload.

---

## 5. How-to recipes

### 5.1 Open a 1-to-1 DM

```csharp
var dm = await client.OpenDm(userId).ExecuteAsync();
await dm.Reply("Welcome to the server!").ExecuteAsync();
```

`OpenDm` is memoized per user-id for the lifetime of the client, so calling it twice with the same id reuses the same `IDmChannel` instance — only the first call hits the network.

### 5.2 List every DM opened during this session

`client.OpenedDms` is a synchronous read of the in-memory cache the SDK builds as you call `OpenDm`. Useful for fan-out scenarios (broadcast a message to every user you've already DM'd), bookkeeping, or surfacing the current state in a dashboard. No API call — every read returns a fresh snapshot so iteration is safe against concurrent `OpenDm` calls.

```csharp
foreach (var dm in client.OpenedDms)
    await dm.Reply("Daily reminder: stand up and stretch.").ExecuteAsync();

Console.WriteLine($"Currently caching {client.OpenedDms.Count} 1-to-1 DMs.");
```

> 💡 Group DMs aren't included. Cache scope is intentionally narrow — only 1-to-1 channels opened via `OpenDm`. If you need to track group DMs you created, hold the `IGroupDmChannel` returned by `CreateGroupDm()` yourself.

### 5.3 Create a new group DM

```csharp
var groupDm = await client
    .CreateGroupDm()
    .AddRecipient(aliceAccessToken)
    .AddRecipient(bobAccessToken)
    .AddRecipient(charlieAccessToken)
    .ExecuteAsync();

await groupDm.Reply("Welcome to the group!").ExecuteAsync();
```

The returned `IGroupDmChannel` includes the bot plus every user identified by a token. Discord enforces a hard cap of **10 recipients** per group DM — the SDK throws `InvalidOperationException` if `AddRecipient` is called past that limit. A minimum of 2 recipients is also required; `ExecuteAsync` throws otherwise.

### 5.4 Add a recipient with a nickname

Provide the user id alongside the token so the SDK can populate the `nicks` map Discord expects:

```csharp
var groupDm = await client
    .CreateGroupDm()
    .AddRecipient(aliceToken,   aliceUserId,   "Alice the Admin")
    .AddRecipient(bobToken)               // no nickname → plain entry
    .AddRecipient(charlieToken, charlieUserId, "Chuck")
    .ExecuteAsync();
```

The nickname is shown inside the group DM only; it doesn't change the user's display name elsewhere.

### 5.5 Manage recipients of an existing group DM

Once you have an `IGroupDmChannel` (either freshly created or obtained from `client.GetChannel<IGroupDmChannel>(id)`), you can add or remove members with a single call. **Adding** still requires an OAuth token with `gdm.join`:

```csharp
await groupDm.AddRecipient(daveUserId, daveAccessToken, nick: "Dave").ExecuteAsync();
await groupDm.RemoveRecipient(bobUserId).ExecuteAsync();
```

---

## 6. Reference

### `IDiscordClient.OpenDm(Snowflake userId)`

Returns `IRestAction<IDmChannel>`. Maps to `POST /users/@me/channels` with `{ recipient_id }`. Memoized per user id.

### `IDiscordClient.OpenedDms`

`IReadOnlyList<IDmChannel>`. Synchronous snapshot of every 1-to-1 DM opened during the session. Each read returns a fresh list — no API call, no concurrent-iteration hazard. Group DMs are not included.

### `IDiscordClient.CreateGroupDm()`

Returns `ICreateGroupDmAction`. Fluent builder that posts to `POST /users/@me/channels` with `{ access_tokens, nicks? }` on `ExecuteAsync`. Returns `IGroupDmChannel` on success.

### `ICreateGroupDmAction.AddRecipient(string accessToken)`

Appends one access token. Throws `ArgumentException` for null/empty/whitespace tokens. Throws `InvalidOperationException` when called more than 10 times.

### `ICreateGroupDmAction.AddRecipient(string accessToken, Snowflake userId, string nick)`

Same as the simple overload but adds an entry to the `nicks` map keyed by `userId`.

### `IGroupDmChannel.AddRecipient(Snowflake userId, string accessToken, string? nick = null)`

`PUT /channels/{channel_id}/recipients/{user_id}` with the same auth model. The user id is part of the URL here, distinct from the `CreateGroupDm` builder where it only matters for the optional nickname map.

### `IGroupDmChannel.RemoveRecipient(Snowflake userId)`

`DELETE /channels/{channel_id}/recipients/{user_id}`. Bot can only remove recipients from group DMs it created or owns.

---

## 7. Troubleshooting / FAQ

**`CreateGroupDm` throws `DiscordApiException` immediately.**
Most common causes: an access token is invalid/expired; a token lacks the `gdm.join` scope; the application is not authorized to use the OAuth flow for that user. Discord usually returns 400 — inspect `ex.DiscordMessage`.

**I'm getting `InvalidOperationException: A group DM requires at least 2 recipients`.**
The SDK enforces Discord's minimum locally so you don't waste an API call. Add at least one more `AddRecipient` before `ExecuteAsync`.

**The `nicks` map seems to be ignored.**
Discord's `nicks` map is keyed by *user id of the token owner*. If `userId` passed to `AddRecipient` doesn't match the user the access token belongs to, Discord silently drops the entry. Make sure your OAuth flow records the correct user id alongside each token.

**Can I `CreateGroupDm` with bot-only auth?**
No. Group-DM creation is an OAuth2-only endpoint — Discord refuses bot tokens. The SDK doesn't pre-check this (it would require introspecting the underlying auth header), so the failure surfaces as a `DiscordApiException` at the request layer.

**Why don't `AddRecipient` on `IGroupDmChannel` and `ICreateGroupDmAction` have the same parameter order?**
Because Discord's request shape differs: the `AddRecipient` endpoint puts the user id in the URL (so the SDK takes it as the first argument), while the `Create Group DM` endpoint puts the user id only inside the optional `nicks` map (so the SDK keeps the token first and treats user id + nick as an optional bundle).

---

## 8. How it works behind the scenes

`OpenDm(userId)` goes through `DmChannelRepository`, which memoizes the resulting `IDmChannel` per user id in a `SnowflakeCollection`. The first call hits `ChannelClient.CreateDMAsync` (POST `/users/@me/channels` with `{ recipient_id }`); subsequent calls return the cached wrapper without touching the network.

`CreateGroupDm()` instantiates a `CreateGroupDmAction` that accumulates `(access_token, optional user_id, optional nick)` tuples into a private list. `ExecuteAsync` validates the recipient count (2–10), builds the internal `CreateGroupDmRequest` DTO (`access_tokens` array + optional `nicks` dictionary), and dispatches a single `POST /users/@me/channels` through `ChannelClient.CreateGroupDmAsync`. The returned `Channel` (always `Type == GroupDm` for this endpoint) is wrapped in `GroupDmChannelWrapper` before being handed to the caller.

`AddRecipient` and `RemoveRecipient` on `IGroupDmChannel` go straight to `ChannelClient.AddGroupDmRecipientAsync` / `RemoveGroupDmRecipientAsync` — they don't touch the create-group-DM builder at all.

---

## 9. See also

- Discord's `Create Group DM` endpoint: https://discord.com/developers/docs/resources/user#create-group-dm
- Discord's OAuth2 docs (`gdm.join` scope acquisition): https://discord.com/developers/docs/topics/oauth2
- Discord's `Group DM Add/Remove Recipient` endpoints: https://discord.com/developers/docs/resources/channel#group-dm-add-recipient
- [API Errors](Api-Errors) — typed exceptions returned by these endpoints.
- [Home](Home) — wiki index.
