# Activities

> Discord Activities are embedded applications that run inside the Discord client — voice-channel mini-games, watch-together apps, collaborative tools. The SDK lets a bot **launch** its associated activity in response to an interaction and later **query** the running activity instance (location, connected users) by id.

> 💡 This page is only relevant for bots whose application is flagged as **EMBEDDED** in the [Discord Developer Portal](https://discord.com/developers/applications). Bots without an embedded activity (the vast majority — moderation, music, AI chat, levels) won't use any of this.

> 🔎 Looking for "Playing X", custom statuses, Spotify, or other Rich Presence entries that
> appear on a user's profile? Those are `IActivity` instances surfaced by the presence cache —
> see [Presence Cache](Presence-Cache).

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Launch the activity from a slash command](#51-launch-the-activity-from-a-slash-command)
  - [5.2 Inspect a running activity instance](#52-inspect-a-running-activity-instance)
- [6. Reference](#6-reference)
- [7. Troubleshooting / FAQ](#7-troubleshooting--faq)
- [8. How it works behind the scenes](#8-how-it-works-behind-the-scenes)
- [9. See also](#9-see-also)

---

## 1. When to use

You need this when your Discord application includes an embedded activity (an HTML/JS app registered as `EMBEDDED` in the developer portal) and your companion bot should be able to:

- Open the activity for the invoking user in response to a slash command, button, or modal submit (instead of replying with a message).
- Read who is currently inside a running activity instance — typically to post status updates, mention participants, or coordinate with external services.

If your bot doesn't have an embedded activity registered, skip this page entirely.

---

## 2. Prerequisites

- The application's **EMBEDDED** flag enabled in the Discord Developer Portal (under *General Information* → *Application Flags*).
- The invoking user must be in a **voice channel** when `LaunchActivity` is called — Discord opens the activity there.
- A standard SDK setup via `DiscordClientBuilder` (see [Home](Home)). No additional intent is required for either operation.

---

## 3. Quick start

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;

public class PlayHandler : SlashCommandHandler
{
    [SlashCommand("play", "Open the game activity in your voice channel.")]
    protected Task OnExecuteAsync(ICommandContext context)
    {
        // Responds to the interaction by launching the bot's embedded activity for the user.
        return context.LaunchActivity().ExecuteAsync();
    }
}
```

If the application is EMBEDDED-flagged and the user is connected to a voice channel, Discord opens the activity. Other channel members see the standard "X started Y" affordance.

---

## 4. Core concepts

- **Embedded application** — a Discord application whose `EMBEDDED` flag is on. Without that flag, callback type 12 fails.
- **Activity instance** — a single live run of the activity. Discord assigns each launch a unique `instance_id` (typically prefixed with `i.`) plus a `launch_id`.
- **`LAUNCH_ACTIVITY` callback (type 12)** — the interaction response that asks Discord to open the activity. Sent via `IInteractionContext.LaunchActivity()`. The payload is `{"type": 12}` only — Discord resolves which activity to launch from the interaction's `application_id`.
- **`ActivityInstance` model** — the read-side payload returned by the GET endpoint. Carries `application_id`, `instance_id`, `launch_id`, `location` (channel + guild + kind), `users` (snowflakes of connected users).
- **`ActivityInstanceLocation`** — sub-object inside `ActivityInstance` describing where the activity runs: channel id, optional guild id, and `Kind` (`GuildChannel` or `PrivateChannel`).

---

## 5. How-to recipes

### 5.1 Launch the activity from a slash command

```csharp
[SlashCommand("poker", "Start the Poker activity in your voice channel.")]
protected Task OnExecuteAsync(ICommandContext context)
    => context.LaunchActivity().ExecuteAsync();
```

The same call works from button handlers and modal-submit handlers — anywhere you have an `IInteractionContext`. It does **not** work from autocomplete or ping interactions.

> 💡 `LaunchActivity()` cannot be used after `Defer()` — once the interaction is deferred, Discord expects a follow-up message, not an activity launch. The SDK throws `InvalidOperationException` in that case.

### 5.2 Inspect a running activity instance

When you have an instance id (typically from your activity's own client logging the id back to your bot, or from an event payload), fetch the full state:

```csharp
var instance = await client.GetActivityInstance("i.abc123").ExecuteAsync();
if (instance is null)
{
    // Discord returned 404 — instance never existed, or already ended.
    return;
}

Console.WriteLine($"Activity {instance.InstanceId} running in channel {instance.Location?.ChannelId}");
Console.WriteLine($"Connected users: {string.Join(", ", instance.Users)}");

if (instance.Location?.Kind == ActivityLocationKind.GuildChannel)
{
    Console.WriteLine($"Guild context: {instance.Location.GuildId}");
}
```

The action returns `null` when Discord responds 404 (instance unknown). Any other failure surfaces as a `DiscordApiException` subtype — see [API Errors](Api-Errors).

---

## 6. Reference

### `IInteractionContext.LaunchActivity()`

Returns `ILaunchActivityRestAction` → `IRestAction`. Sends interaction callback type 12 (`LAUNCH_ACTIVITY`) with no data payload. Throws `InvalidOperationException` if the interaction has already been responded to or deferred. Follows the [Responded-on-ack rule](Api-Errors#91-interaction-acknowledgement-and-code-40060) (handle flagged on success or Discord code 40060, left pending otherwise).

### `IDiscordClient.GetActivityInstance(string instanceId)`

Returns `IRestAction<ActivityInstance?>`. Maps to `GET /applications/{application_id}/activity-instances/{instance_id}` against the bot's own application id. Returns `null` on Discord 404 (`Unknown ...` or generic). Throws `ArgumentException` if `instanceId` is blank.

### `ActivityInstance` (model)

| Field | Type | Description |
|---|---|---|
| `ApplicationId` | `Snowflake` | Application owning the activity. |
| `InstanceId` | `string` | Unique id of this run. |
| `LaunchId` | `string?` | Launch id (one launch can produce several instances over time). |
| `Location` | `ActivityInstanceLocation?` | Channel + guild context (populated on GET response). |
| `Users` | `Snowflake[]` | User ids currently inside the activity. |
| `ChannelId` | `Snowflake?` | Legacy top-level field still emitted on `GUILD_CREATE` payloads. Prefer `Location.ChannelId` for GET responses. |

### `ActivityInstanceLocation`

| Field | Type | Description |
|---|---|---|
| `Id` | `string` | Unique location identifier. |
| `Kind` | `ActivityLocationKind` | `GuildChannel` (wire `"gc"`) or `PrivateChannel` (wire `"pc"`). |
| `ChannelId` | `Snowflake` | Channel the activity runs in. |
| `GuildId` | `Snowflake?` | Null for `PrivateChannel`. |

---

## 7. Troubleshooting / FAQ

**`LaunchActivity` throws `DiscordApiException` immediately.**
Three common causes: the application isn't flagged `EMBEDDED` in the developer portal; the invoking user isn't in a voice channel; or the interaction was already acknowledged elsewhere (defer + try to launch). Discord usually returns a generic 400 — inspect `ex.DiscordMessage` for the specific reason.

**`GetActivityInstance` returns `null` for an instance I just launched.**
There's a small window between Discord acking the launch and the instance being registered server-side. Retry after a short delay, or use the `?with_response=true` query on the launch (not yet exposed via the SDK builder — manual call required) to receive the instance id and confirm it exists.

**The `Users` array is empty but I know people are inside.**
The endpoint is eventually consistent — there's a brief lag between users joining/leaving and the GET response reflecting it. For real-time tracking, integrate with the activity's own SDK rather than polling this endpoint.

**Can I launch *another* application's activity?**
No. The `LAUNCH_ACTIVITY` callback always opens the activity belonging to the interaction's `application_id`. To launch Watch Together, Poker Night, or another official Discord activity, use the regular invite-link flow — not this callback.

**Can I launch an activity from a DM?**
No. Activities run in voice channels; DMs have no voice context.

---

## 8. How it works behind the scenes

`IInteractionContext.LaunchActivity()` builds a `LaunchActivityRestAction` over the underlying `InteractionHandle`. Executing it issues a `POST` to `/interactions/{id}/{token}/callback` with body `{"type": 12}` — no `data` field is sent (Discord rejects extraneous fields and the official SDKs all omit the key entirely).

The action follows the standard Responded-on-ack rule (see [API Errors §9.1](Api-Errors#91-interaction-acknowledgement-and-code-40060)): on success, the handle is flagged responded; on Discord code 40060, the handle is flagged and the exception propagates; on any other failure, the handle stays pending so the caller can fall back to a regular `Reply()`.

`IDiscordClient.GetActivityInstance(instanceId)` resolves the bot's own application id (waits for the gateway READY if needed via `RequireApplicationId`) and issues a `GET` to `/applications/{application_id}/activity-instances/{instance_id}`. A `DiscordResourceNotFoundException` (404 + `10xxx` Unknown code) or a generic 404 is caught and turned into `null`. Any other error — permission, transport, validation — propagates as-is.

---

## 9. See also

- Discord Activities overview: https://discord.com/developers/docs/activities/overview
- `Get Application Activity Instance` endpoint: https://discord.com/developers/docs/resources/application#get-application-activity-instance
- `LAUNCH_ACTIVITY` callback type: https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-response-object-interaction-callback-type
- [API Errors](Api-Errors) — typed exceptions returned by both endpoints, plus the Responded-on-ack rule.
- [Slash Commands](Slash-Commands) — the most common trigger for `LaunchActivity`.
- [Home](Home) — wiki index.
