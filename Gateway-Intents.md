# Gateway Intents

> Gateway intents are the subscription bitmask that tells Discord which event categories your bot wants to receive. DiscoSdk validates them locally before sending requests so you get a clear `MissingIntentException` for REST/gateway operations, and a warn-once diagnostic for `MessageContent`-gated property reads — instead of an opaque Discord rejection or silent empty data.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Pick the minimum intents your bot needs](#51-pick-the-minimum-intents-your-bot-needs)
  - [5.2 Enable a privileged intent in the developer portal](#52-enable-a-privileged-intent-in-the-developer-portal)
  - [5.3 Read intents inside your own code](#53-read-intents-inside-your-own-code)
  - [5.4 Guard a custom operation with `IntentGuard`](#54-guard-a-custom-operation-with-intentguard)
- [6. Intent reference](#6-intent-reference)
- [7. Where the SDK enforces intents](#7-where-the-sdk-enforces-intents)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
- [10. See also](#10-see-also)

---

## 1. When to use

Every bot **must** declare its intents — there's no way to start a gateway session without one. The set you pick controls which events Discord pushes to you and, for privileged intents, what data you see on objects you already receive.

Use the smallest set that covers your features. Subscribing to events you don't act on wastes bandwidth, makes shard scaling harder, and may force Discord whitelisting (privileged intents) above 100 servers.

---

## 2. Prerequisites

- A bot token created in the [Discord Developer Portal](https://discord.com/developers/applications).
- For **privileged intents** (`GuildMembers`, `GuildPresences`, `MessageContent`): the matching toggle enabled on the *Bot* page of your application. Above 100 guilds you also need Discord's verification + whitelist approval.
- DiscoSdk wired up via `DiscordClientBuilder` — see [Home](Home).

---

## 3. Quick start

Declare intents on the builder:

```csharp
using DiscoSdk;
using DiscoSdk.Hosting.Builders;
using DiscoSdk.Models.Enums;

var client = DiscordClientBuilder.Create(token)
    .WithIntents(
        DiscordIntent.Guilds |
        DiscordIntent.GuildMessages |
        DiscordIntent.MessageContent)
    .Build();
```

If your code later tries to access something that requires an intent you didn't declare, the SDK throws `MissingIntentException` *before* sending the request to Discord:

```csharp
// Without DiscordIntent.MessageContent:
var content = message.Content;
// MissingIntentException: Cannot access message content.
// The MessageContent intent is required but not enabled in the bot's configuration.
```

---

## 4. Core concepts

- **`DiscordIntent`** — `[Flags]` enum mapping 1:1 to Discord's gateway intent bits. Combine with `|`.
- **`WithIntents(DiscordIntent)`** — builder method that records the configured set on the client. Pass `DiscordIntent.AllUnprivileged` for everything except the three privileged intents, or `DiscordIntent.All` for the full set (privileged toggles must be enabled in the portal first).
- **Privileged intent** — `GuildMembers`, `GuildPresences`, `MessageContent`. Must be enabled in the Discord developer portal *and* whitelisted by Discord above 100 guilds.
- **`MissingIntentException`** — thrown by the SDK when an operation needs an intent you didn't enable. Carries `RequiredIntent` so callers can inspect.
- **`IntentGuard`** — static helper that does the actual check. Used internally; also exposed for your own intent-gated code.

---

## 5. How-to recipes

### 5.1 Pick the minimum intents your bot needs

Start from zero and add only what you need:

| Feature | Minimum intent |
|---|---|
| Listen to messages in guilds | `GuildMessages` |
| Read the actual text of those messages | `+ MessageContent` (privileged) |
| Listen to DMs | `DirectMessages` (+ `MessageContent` to read text) |
| React to reactions in guilds | `GuildMessageReactions` |
| Track member joins / leaves | `GuildMembers` (privileged) |
| List/search guild members via REST or op-8 (full list) | `GuildMembers` |
| Track presence (online/offline/activity) | `GuildPresences` (privileged) |
| Auto-moderation rule / action events | `AutoModerationConfiguration`, `AutoModerationExecution` |
| Poll vote events | `GuildMessagePolls` / `DirectMessagePolls` |

For a slash-command-only bot, **`DiscordIntent.Guilds` is enough** — application command interactions are delivered regardless of intents. Add more only when you start listening to gateway events.

### 5.2 Enable a privileged intent in the developer portal

1. Go to https://discord.com/developers/applications → pick your app → **Bot**.
2. Scroll to *Privileged Gateway Intents*.
3. Toggle the intent you need (`Server Members Intent`, `Presence Intent`, `Message Content Intent`).
4. **Above 100 guilds**: you must also submit your bot for Discord's whitelist review.

Without the portal toggle, the gateway will close your connection with code `4014 (Disallowed intents)` the moment you try to identify with that bit set — see [§8 Troubleshooting](#8-troubleshooting--faq).

### 5.3 Read intents inside your own code

`IDiscordClient.Intents` exposes the configured set anywhere you have the client:

```csharp
public class MyService
{
    private readonly IDiscordClient _client;

    public MyService(IDiscordClient client)
    {
        _client = client;
    }

    public bool CanReadMessageContent
        => _client.Intents.HasFlag(DiscordIntent.MessageContent);
}
```

### 5.4 Guard a custom operation with `IntentGuard`

If you're adding a feature that depends on an intent-gated event, fail fast at the call site:

```csharp
using DiscoSdk.Exceptions;

public async Task<int> CountOnlineMembersAsync(IDiscordClient client, IGuild guild)
{
    IntentGuard.Require(client, DiscordIntent.GuildPresences, "count online members");

    // ... your logic that relies on presence data ...
}
```

`IntentGuard.Require` throws `MissingIntentException` with the operation phrase you provide, so the user gets a message like `"Cannot count online members. The GuildPresences intent is required..."`.

You can also pass the configured set directly when you already have it:

```csharp
IntentGuard.Require(client.Intents, DiscordIntent.GuildMembers, "fetch the full member list");
```

---

## 6. Intent reference

| Intent | Privileged | What it enables |
|---|---|---|
| `Guilds` | no | Guild lifecycle, channel, role, thread, stage instance, scheduled event sync. Almost every bot needs it. |
| `GuildMembers` | **yes** | `GUILD_MEMBER_ADD/UPDATE/REMOVE`, member listings (REST + op-8), full member cache. |
| `GuildModeration` | no | `GUILD_AUDIT_LOG_ENTRY_CREATE`, `GUILD_BAN_ADD/REMOVE`. |
| `GuildExpressions` | no | `GUILD_EMOJIS_UPDATE`, `GUILD_STICKERS_UPDATE`. |
| `GuildIntegrations` | no | `INTEGRATION_CREATE/UPDATE/DELETE`, `GUILD_INTEGRATIONS_UPDATE`. |
| `GuildWebhooks` | no | `WEBHOOKS_UPDATE`. |
| `GuildInvites` | no | `INVITE_CREATE/DELETE`. |
| `GuildVoiceStates` | no | `VOICE_STATE_UPDATE` for other users (your own state is always delivered). |
| `GuildPresences` | **yes** | `PRESENCE_UPDATE`, presence data on member objects, `RequestGuildMembers(presences: true)`. |
| `GuildMessages` | no | `MESSAGE_CREATE/UPDATE/DELETE/DELETE_BULK` in guilds. |
| `GuildMessageReactions` | no | `MESSAGE_REACTION_ADD/REMOVE/REMOVE_ALL/REMOVE_EMOJI` in guilds. |
| `GuildMessageTyping` | no | `TYPING_START` in guilds. |
| `DirectMessages` | no | Same as `GuildMessages` but in DMs. |
| `DirectMessageReactions` | no | Same as `GuildMessageReactions` but in DMs. |
| `DirectMessageTyping` | no | Same as `GuildMessageTyping` but in DMs. |
| `MessageContent` | **yes** | The actual text of `content`, `embeds`, `attachments`, `components` on messages you didn't send and weren't @-mentioned in. |
| `GuildScheduledEvents` | no | `GUILD_SCHEDULED_EVENT_*` events. |
| `AutoModerationConfiguration` | no | `AUTO_MODERATION_RULE_CREATE/UPDATE/DELETE`. |
| `AutoModerationExecution` | no | `AUTO_MODERATION_ACTION_EXECUTION`. |
| `GuildMessagePolls` | no | `MESSAGE_POLL_VOTE_ADD/REMOVE` in guilds. |
| `DirectMessagePolls` | no | Same as above but in DMs. |
| `AllUnprivileged` | no | Aggregate of every non-privileged intent. |
| `All` | mixed | `AllUnprivileged` + the three privileged intents — only works if the portal toggles are on. |

Discord's authoritative list: https://discord.com/developers/docs/topics/gateway#gateway-intents.

---

## 7. Where the SDK enforces intents

These are the spots in DiscoSdk that pre-validate intents before reaching Discord. REST and gateway operations throw `MissingIntentException`; `MessageContent`-gated property reads return empty and warn once per field per process (see [the next subsection](#messagecontent-exemption-aware-warning)). Each row is exercised by a test in `Tests/DiscoSdk*.Tests/`.

| Operation | Required intent | Source |
|---|---|---|
| `IMessage.Content` (property read) | `MessageContent` (exemption-aware, warn-once) | `MessageWrapper.Content` |
| `IMessage.Embeds` (property read) | `MessageContent` (exemption-aware, warn-once) | `MessageWrapper.Embeds` |
| `IMessage.Attachments` (property read) | `MessageContent` (exemption-aware, warn-once) | `MessageWrapper.Attachments` |
| `IMessage.Components` (property read) | `MessageContent` (exemption-aware, warn-once) | `MessageWrapper.Components` |
| `IMessage.Poll` (property read) | `MessageContent` (exemption-aware, warn-once) | `MessageWrapper.Poll` |
| `IMessage.AddReaction / GetReactions / DeleteAllReactionsForEmoji / DeleteAllReactions` | `GuildMessageReactions` (guild msg) or `DirectMessageReactions` (DM msg) | `MessageWrapper.ValidateReactionIntent` |
| `IReaction.Delete` | `GuildMessageReactions` (guild) or `DirectMessageReactions` (DM) | `ReactionWrapper.ValidateReactionIntent` |
| `IGuild.Members.List().ExecuteAsync()` (REST list members) | `GuildMembers` | `MemberPaginationAction.ExecuteAsync` |
| `IGuild.Members.Request().GetAsync()` with empty query (full member list over gateway) | `GuildMembers` | `RequestGuildMembersAction.SendRequestAsync` |
| `IGuild.Members.Request().SetPresences(true).GetAsync()` | `GuildPresences` | `RequestGuildMembersAction.SendRequestAsync` |
| `DiscordClient.StartAsync` | logs every privileged intent (Information level) when any is set, naming `GuildMembers` / `GuildPresences` / `MessageContent` so operators have a single grep target for Discord close code `4014` | `DiscordClient.LogPrivilegedIntentReminder` |
| Every `IDiscordEventHandler` registration | declared by `[RequiresIntent(...)]` on the handler marker interface; warn-once per handler type per process if none of the required intents are set | `EventHandlerIntentWarnTracker.CheckAndWarn` |
| `client.Guilds.All` / `TryGet(id, out _)` / `GetAsync(id)` cache miss | `Guilds` — without it `GUILD_CREATE` never arrives and the cache stays empty; warn-once per process | `GuildCacheWarnTracker.WarnIfMissing` |

### MessageContent exemption-aware warning

Discord populates `content` / `embeds` / `attachments` / `components` / `poll` regardless of the `MessageContent` intent when the message is exempt — the bot is the author, the bot is in the mentions, or the channel is a DM / group DM. The SDK mirrors that exemption list and follows the same contract as JDA, discord.py, Discord.Net, and DSharpPlus: **the property returns the value as-is (empty for non-exempt messages without the intent) and never throws**. Throwing on a getter would break `?.Content`, LINQ filters, logging, serialization, and async event handlers — silent-empty + a loud diagnostic is the industry standard.

Diagnostics are explicit:

- **Startup**: `DiscordClient.StartAsync` logs every privileged intent the bot requested (see below).
- **First access on a missing-intent, non-exempt message**: a single `Warning`-level log per field per process (`Content`, `Embeds`, `Attachments`, `Components`, `Poll`). Warn-once-per-field keeps hot paths (thousands of msgs/min) quiet while still surfacing the misconfig the first time a real user hits it. Subsequent accesses return empty silently.

If the message is exempt (bot author / bot mentioned / DM / group DM), the warning is suppressed entirely — Discord populates the fields anyway, so there is nothing to warn about.

### Privileged intent startup reminder

When `DiscordClient.StartAsync` runs, it emits a single Information log naming every privileged intent the bot requested. The log is the operator's grep target when a shard close-code-4014's at boot: if the bot opted into a privileged bit without enabling the matching Developer Portal toggle, the line gives a clear "we asked for X" correlation instead of an opaque connection loop. The gateway itself remains the enforcer (Discord rejects the `IDENTIFY` and closes with `4014`); the SDK's role is purely informational.

### Registration-time event handler guard

Every handler marker interface in `DiscoSdk.Events` (e.g. `IMessageCreateHandler`, `IGuildMemberAddHandler`, `IPresenceUpdateHandler`) carries a `[RequiresIntent(...)]` attribute that declares which intents Discord needs in order to deliver the event. When a handler is registered, `EventHandlerIntentWarnTracker` checks the declaration against `client.Intents` and emits a single `Warning` log per handler type per process if none of the required intents are set:

```
Handler registered for IMessageCreateHandler but the client is missing every intent in GuildMessages, DirectMessages — Discord will not deliver this event and the handler will sit dormant. Add the intent on DiscordClientBuilder.WithIntents and (if privileged) enable it in the Developer Portal. This warning logs once per handler type per process.
```

Semantics:

- A single `[RequiresIntent(A | B)]` is an **OR** — handler is satisfied if the client has either `A` or `B` (e.g. `MessageCreate` works under `GuildMessages` *or* `DirectMessages`).
- Stacking multiple `[RequiresIntent(...)]` is an **AND** — every group must be individually satisfied.
- Handlers with no attribute (e.g. `IInteractionCreateHandler`, `IEntitlementCreateHandler`, `IUserUpdateHandler`) are never gated — they're delivered regardless of intent bitmask.

The guard is advisory, not enforcing: registration always succeeds, the handler stays callable in tests, and Discord remains the only real gate. The warning exists so a missing intent shows up as a single grep target at boot instead of as "my handler runs locally but never fires in production".

### Guild cache requires the Guilds intent

`client.Guilds` is populated by the `GUILD_CREATE` gateway frame, which Discord only sends when the bot subscribed to `DiscordIntent.Guilds`. Without the intent, the SDK **short-circuits every accessor** — `All` returns an empty dictionary without touching the cache, `TryGet(...)` returns `false` with `null`, and `GetAsync(id)` returns `null` without issuing the REST round-trip. A single `Warning` per process surfaces the misconfig the first time any accessor takes the short-circuit:

```
Read the guild cache without the Guilds intent enabled — Discord never sends GUILD_CREATE without it, so the cache will stay empty and every cached lookup returns null. Add DiscordIntent.Guilds on DiscordClientBuilder.WithIntents. This warning logs once per process.
```

The early return is intentional: hitting REST to back-fill a single guild is technically possible (Discord doesn't gate REST by intent) but the rest of the cache stays empty so the result is misleading. The bot operator has to fix the intent to get a coherent picture, and the SDK refuses to paper over it.

### Adding a new handler

When introducing a new `IXxxHandler` marker interface:

1. Look up the intent Discord requires for the event in the [official intents table](https://discord.com/developers/docs/topics/gateway#list-of-intents).
2. Add `[RequiresIntent(DiscordIntent.X)]` (or `X | Y` if the event fires under multiple intents) above the interface.
3. The dispatcher picks it up automatically — no other wiring needed.

> 💡 If you're adding a new code path that depends on an intent-gated event, call `IntentGuard.Require(client, DiscordIntent.X, "describe what")` at the entry point. See [§5.4](#54-guard-a-custom-operation-with-intentguard).

---

## 8. Troubleshooting / FAQ

**My handler runs but `message.Content` is always empty.**
You haven't declared `DiscordIntent.MessageContent`. The SDK does not throw on the getter (that would break LINQ, logging, serialization, etc.) — instead, it emits a warn-once log line the first time a non-exempt message's `Content` is accessed without the intent. Check your logs for `Accessed Message.Content without the MessageContent intent`. Add the intent on `DiscordClientBuilder.WithIntents` and enable the toggle in the portal.

**`MissingIntentException: ... The GuildMembers intent is required ...` when I just want to fetch one member.**
Fetching a *single* member by ID (`GuildClient.GetMemberAsync` / `IGuild.Members.Get(id)`) does not require `GuildMembers`. The exception fires for the **list** operations (`Members.List().ExecuteAsync()` and `Members.Request().GetAsync()` with empty query). Either supply a query/user-ids filter or enable the intent.

**The bot disconnects right after starting with code `4014`.**
You declared a privileged intent in `WithIntents(...)` but didn't enable it in the developer portal. Toggle the corresponding switch on the *Bot* page of your application.

**My bot is in 100+ servers and suddenly stopped receiving member events.**
Above 100 guilds, privileged intents require Discord verification + whitelist approval. Submit your bot from the developer portal.

**My handler class is registered but `HandleAsync` never fires.**
Check your logs for `Handler registered for IXxxHandler but the client is missing every intent in ...`. The SDK warns once per handler type per process when the registered handler's `[RequiresIntent]` is not satisfied by `client.Intents`. Add the missing intent on `DiscordClientBuilder.WithIntents` (and toggle the Developer Portal switch if the intent is privileged). See [Registration-time event handler guard](#registration-time-event-handler-guard).

**Can I check intents at runtime to feature-flag code?**
Yes — read `client.Intents` and `HasFlag` (see [§5.3](#53-read-intents-inside-your-own-code)).

---

## 9. How it works behind the scenes

1. `DiscordClientBuilder.WithIntents(...)` stores the bitmask on the client's config.
2. At connect time, the gateway shard sends the configured set inside the `IDENTIFY` op-2 payload. Discord uses it to filter the firehose of events it sends back.
3. The SDK exposes the same bitmask via `IDiscordClient.Intents`.
4. Code that needs intent-gated data calls `IntentGuard.Require(client, required, operation)`. If the bit isn't set, `MissingIntentException` is thrown with the operation phrase — the request never leaves the process.
5. For privileged intents the gateway *also* validates against the portal toggle; if the toggle is off, it closes with code `4014` regardless of what the SDK pre-check returned.

This double check is intentional: the SDK can only know what *you said* the bot would use; only Discord knows what the portal allows. The SDK's job is to make the developer-side mistake (`forgot to add the bit`) loud and immediate.

---

## 10. See also

- Discord's official intent list and recommendations: https://discord.com/developers/docs/topics/gateway#gateway-intents
- Discord's privileged-intent verification policy: https://support.discord.com/hc/en-us/articles/4410940809111
- [Slash Commands](Slash-Commands) — most slash bots only need `DiscordIntent.Guilds`.
- [Home](Home) — wiki index.
