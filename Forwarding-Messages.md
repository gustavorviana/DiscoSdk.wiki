# Forwarding Messages

> Discord's **Forward** mechanism re-posts a message to another channel as a frozen snapshot — the original content, embeds, attachments and components are copied at forward time and stay immutable even if the source is later edited or deleted. The SDK exposes it as `IMessage.ForwardTo(targetChannel)`; receivers see the snapshot via `IMessage.MessageSnapshots` together with a `Forward`-type `MessageReference` pointing back at the source.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Forward a message to another channel](#51-forward-a-message-to-another-channel)
  - [5.2 Detect that an incoming message is a forward](#52-detect-that-an-incoming-message-is-a-forward)
  - [5.3 Read the frozen snapshot content](#53-read-the-frozen-snapshot-content)
- [6. Reference](#6-reference)
- [7. Troubleshooting / FAQ](#7-troubleshooting--faq)
- [8. How it works behind the scenes](#8-how-it-works-behind-the-scenes)
- [9. See also](#9-see-also)

---

## 1. When to use

Use `ForwardTo` when you want to **share a message across channels** without copy-pasting its text:

- Cross-posting an announcement from a source channel to a digest channel.
- A moderation bot that mirrors flagged content to a staff channel for review.
- A bridge bot that broadcasts the same message to multiple channels.

Don't use `ForwardTo` for replies or crossposts — those have dedicated paths:

| Goal | Use |
|---|---|
| Reply in the same channel, inline-quoting the parent | `IMessage.Reply(content)` |
| Re-publish an announcement-channel message to followers | `IGuildNewsChannel.CrosspostMessage(id)` |
| Mirror a message into a different channel | **`IMessage.ForwardTo(target)`** |

---

## 2. Prerequisites

- A standard SDK setup via `DiscordClientBuilder` (see [Home](Home)).
- The bot needs **`SEND_MESSAGES`** in the target channel — forwarding is a regular message-create call under the hood.
- The bot needs **`VIEW_CHANNEL`** in the source channel (to have received the source message in the first place).
- No additional gateway intent is required beyond what your bot already uses for incoming messages.

---

## 3. Quick start

```csharp
using DiscoSdk.Models.Messages;

public class ForwardingHandler : IMessageCreateHandler
{
    public async Task HandleAsync(IMessageCreateContext context, IServiceProvider services)
    {
        // Forward every message in #announcements to #staff-mirror.
        if (context.Channel.Name != "announcements")
            return;

        var target = await client.GetChannel<ITextBasedChannel>(staffMirrorId).ExecuteAsync();
        await context.Message.ForwardTo(target!).ExecuteAsync();
    }
}
```

`ForwardTo` returns the same `ISendMessageRestAction` builder that `Reply` uses, but pre-configured with a Forward-type `message_reference` pointing back at the source. Discord builds the snapshot server-side; you don't construct it.

---

## 4. Core concepts

- **`MessageReferenceType.Forward`** — the `type` value (wire integer `1`) Discord uses inside `message_reference` to distinguish a forward from a reply (`Default`, wire `0`). The SDK omits `type` on the wire for `Default` to match historical reply payloads.
- **`message_snapshots`** — array Discord attaches to the forwarded message containing one entry per source message (currently always one). Each entry is a `MessageSnapshot` wrapping a `MessageSnapshotPayload` — a curated subset of the source `Message` (no id, no author, no channel).
- **Frozen at forward time** — the snapshot is a point-in-time copy. Editing the source later does NOT update the snapshot; deleting the source does NOT remove it.
- **Empty body** — a forwarded message has no content, no embeds, no components of its own. Calling `ForwardTo(target)` returns a builder where setting content/embeds is a no-op as far as Discord is concerned. The SDK skips the "must have content" validation specifically for forwards.

---

## 5. How-to recipes

### 5.1 Forward a message to another channel

```csharp
var target = await client.GetChannel<ITextBasedChannel>(targetChannelId).ExecuteAsync();
var forward = await sourceMessage.ForwardTo(target!).ExecuteAsync();

// The returned IMessage is the *new* message in the target channel — not the source.
Console.WriteLine($"Forwarded as message {forward.Id} in channel {forward.Channel.Id}");
```

The builder is fluent — you can chain `SetEphemeral` (when forwarding from an interaction context) or attachments, but **content / embeds / components are ignored** by Discord because the forward type leaves no slot for them.

### 5.2 Detect that an incoming message is a forward

```csharp
public Task HandleAsync(IMessageCreateContext context, IServiceProvider services)
{
    if (context.Message.MessageReference?.Type == MessageReferenceType.Forward)
    {
        // It's a forward — original lives at context.Message.MessageReference.MessageId
        // in channel context.Message.MessageReference.ChannelId.
        logger.LogInformation("Forward detected, source = {SourceMessageId}",
            context.Message.MessageReference.MessageId);
    }

    return Task.CompletedTask;
}
```

### 5.3 Read the frozen snapshot content

```csharp
foreach (var snapshot in message.MessageSnapshots)
{
    var payload = snapshot.Message;
    Console.WriteLine($"Original said: {payload.Content}");
    Console.WriteLine($"Sent at: {payload.Timestamp}");

    foreach (var embed in payload.Embeds)
        Console.WriteLine($"Embed title: {embed.Title}");

    foreach (var attachment in payload.Attachments)
        Console.WriteLine($"Attached: {attachment.Filename}");
}
```

`MessageSnapshots` is empty (`[]`) for non-forward messages; iterating it is always safe.

---

## 6. Reference

### `IMessage.ForwardTo(ITextBasedChannel target)`

Returns `ISendMessageRestAction` pre-configured for forwarding. The builder targets `target` and carries a Forward-type `message_reference` pointing at the receiver. Calling `ExecuteAsync` produces a new `IMessage` in `target` whose `MessageSnapshots[0].Message` is the frozen copy of the source. Throws `ArgumentNullException` for null target.

### `IMessage.MessageSnapshots`

`IReadOnlyList<MessageSnapshot>`. Empty for non-forward messages. Each entry has `.Message` containing the curated subset of source fields.

### `MessageReference.Type`

`MessageReferenceType?` — `Default` (or null on the wire) for replies/crossposts/pins, `Forward` for forwarded messages.

### `MessageSnapshotPayload` fields

| Field | Type |
|---|---|
| `Type` | `MessageType` |
| `Content` | `string?` |
| `Embeds` | `Embed[]` |
| `Attachments` | `Attachment[]` |
| `Timestamp` | `string` |
| `EditedTimestamp` | `string?` |
| `Flags` | `MessageFlags` |
| `Mentions` | `MessageMentionUser[]` |
| `MentionRoles` | `List<string>` |
| `StickerItems` | `StickerItem[]?` |
| `Components` | `IInteractionComponent[]?` |

Notably **absent**: `Id`, `ChannelId`, `GuildId`, `Author`, `Reactions`. A snapshot has no identity of its own — Discord intentionally strips them.

---

## 7. Troubleshooting / FAQ

**The forward doesn't show the source content.**
Check that the bot still has `VIEW_CHANNEL` in the source channel at the moment of forwarding. Discord builds the snapshot from the source at request time — if the bot can't see the message, the forward fails.

**`MessageSnapshots` is empty even though the incoming message is a forward.**
Confirm `message.MessageReference?.Type == MessageReferenceType.Forward` first. If type is Forward but snapshots is empty, the payload was likely sent through a gateway event predating snapshots — fetch the message fresh via `IDmChannel.GetMessage(id)` / channel-level read to get the full payload.

**Can I forward into a DM channel?**
Yes — `IDmChannel` and `IGroupDmChannel` both implement `ITextBasedChannel`, so they accept `ForwardTo` like any guild channel.

**Can I forward an ephemeral interaction reply?**
No. Ephemeral messages have a `MessageFlags.Ephemeral` flag — the SDK throws `EphemeralMessageException` before sending. (More precisely, ephemeral messages typically can't be retrieved as `IMessage` outside their own interaction context, so this rarely happens by accident.)

**Why are content/embeds I set on the builder ignored?**
Discord's Forward semantics explicitly forbid content/embeds on the wire — the visible payload comes entirely from the snapshot. The SDK lets you call those setters anyway (for API symmetry with the rest of the builder) but Discord silently drops them.

**Does forwarding ping users mentioned in the source?**
No — Discord's docs state forwards don't trigger mention notifications. The mentions are part of the frozen snapshot, but they don't generate new pings on the target channel.

---

## 8. How it works behind the scenes

`IMessage.ForwardTo(target)` constructs a `SendMessageRestAction` aimed at `target.Id` and calls the internal `SetMessageReference(MessageReferenceType.Forward, messageId, channelId, guildId)` overload, which builds a `MessageReference` with `Type = Forward` plus the three source ids. The action's `ExecuteAsync` checks the type and **skips** `ValidateMessageContent` on the forward path (the standard "must have content" rule doesn't apply), then dispatches the standard `POST /channels/{target_id}/messages` with `{ "message_reference": { "type": 1, ... } }` and no `content`/`embeds`/`components`.

Discord returns a complete `Message` for the new forwarded message, including the populated `message_snapshots` array. The SDK deserializes that as usual; the resulting `IMessage.MessageSnapshots` accessor surfaces the array (or `[]` when null on the wire).

On the receive side, the JSON deserializer reads `message_reference.type` directly via the `MessageReferenceType` enum (wire integers `0` and `1`); the `message_snapshots` array deserializes into the curated `MessageSnapshotPayload` shape.

---

## 9. See also

- Discord's `Message Reference Structure` + types: https://discord.com/developers/docs/resources/message#message-reference-structure
- Discord's `Message Snapshot Object`: https://discord.com/developers/docs/resources/message#message-snapshot-object
- [Direct Messages](Direct-Messages) — also a valid target for `ForwardTo`.
- [API Errors](Api-Errors) — typed exceptions returned when the forward fails (permissions, source not found, etc.).
- [Home](Home) — wiki index.
