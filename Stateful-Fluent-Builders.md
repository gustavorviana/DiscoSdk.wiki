# Stateful Fluent Builders

DiscoSdk's REST surface is built around **stateful, reusable fluent builders**. This page explains what that means in practice, how the lifecycle works, and what behavior is (and is not) guaranteed.

If you are looking for the message-specific builder (`SendMessageAsync(...)`, `EditAsync(...)`), it follows the same rules described here.

## Conceptual overview

Every REST entry point in DiscoSdk that takes more than two parameters returns an **action object** — an `IRestAction<T>` (or `IRestAction` for void operations) — instead of executing the call immediately. The action object exposes fluent setters (`SetX`, `AddX`, `Attach…`, `Clear…`) and is only sent to Discord when you call `Execute()` / `ExecuteAsync()`.

These action objects are:

- **Stateful** — every setter mutates fields on the same instance.
- **Reusable** — calling `Execute()` does not clear, reset, invalidate, or "consume" the builder. The state you composed survives the call.
- **Mutation-by-reference** — fluent methods return `this` (or `TSelf` via CRTP). They never return a new copy. Two references to the same builder always see the same state.

In short: **compose once, execute many.**

```csharp
var action = guild.CreateChannel("general", ChannelType.GuildText)
    .SetTopic("Welcome!")
    .SetNsfw(false);

await action.ExecuteAsync(); // creates #general
await action.ExecuteAsync(); // creates a SECOND channel with the same config
```

## Why this design

| Goal | How the pattern delivers it |
|---|---|
| **Better DX** | Setters discover the API surface in IntelliSense; "compose once, execute many" reads naturally for retries, batch jobs, and templated content. |
| **Fewer allocations** | The builder is allocated once. Only the per-request DTO (`MessageCreateRequest`, the parameter `Dictionary`, etc.) is rebuilt per `Execute()`. |
| **Configuration reuse** | A configured builder is a first-class value you can pass around, store in a field, or hand to a helper. |
| **Predictable performance** | No hidden copying or cloning. Mutation cost is one field write per setter. |

## Lifecycle

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Construct                                                 │
│    var action = client.SomeFactory(target, requiredArgs);    │
│    └─ targets/identifiers passed here are fixed for life     │
├──────────────────────────────────────────────────────────────┤
│ 2. Configure (any order, repeatable)                         │
│    action.SetA(...).SetB(...).AddC(...);                     │
│    └─ each setter mutates `this` and returns `this`/`TSelf`  │
├──────────────────────────────────────────────────────────────┤
│ 3. Execute                                                   │
│    await action.ExecuteAsync();                              │
│    └─ builds a fresh request DTO from current state,         │
│       sends it, returns a NEW domain object (or void)        │
├──────────────────────────────────────────────────────────────┤
│ 4. Mutate further (optional)                                 │
│    action.SetA(differentValue);                              │
│    └─ affects ONLY subsequent Execute() calls                │
├──────────────────────────────────────────────────────────────┤
│ 5. Execute again                                             │
│    await action.ExecuteAsync();                              │
│    └─ new operation, new request, new returned object        │
└──────────────────────────────────────────────────────────────┘
```

Key invariants:

- **The builder never stores the result of a previous `Execute()`.** It does not hold the created channel, the sent message, the new role, etc. Those are returned to you and are independent objects.
- **Construction-time arguments are fixed for the life of the builder.** A guild reference, a target message id, a target user id — these are baked in at construction and not changed by setters.
- **Mutations made after an `Execute()` only affect future executions.** Already-returned domain objects are untouched.

## Real reuse examples

### Sending the same message to many channels

```csharp
var announcement = channel.SendMessage()
    .SetContent("Server maintenance starting in 5 minutes.")
    .SetSuppressEmbeds();

foreach (var target in announcementChannels)
{
    await target.SendAsAsync(announcement); // hypothetical helper
}
```

Even when the helper boils down to a loop of `ExecuteAsync()` calls on the same builder, every execution produces an independent message — and the builder itself is unchanged.

### Retry with exponential backoff

```csharp
var action = guild.CreateChannel("ops-alerts", ChannelType.GuildText)
    .SetTopic("Operational alerts")
    .SetRateLimitPerUser(5);

for (var attempt = 0; attempt < 3; attempt++)
{
    try
    {
        var channel = await action.ExecuteAsync(ct);
        return channel;
    }
    catch (DiscordApiException ex) when (ex.IsTransient)
    {
        await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, attempt)), ct);
    }
}
```

No `Clone()`, no rebuild — the same action is retried as-is.

### Batch creation with per-iteration tweaks

```csharp
var template = guild.CreateChannel(name: "team-x", ChannelType.GuildText)
    .SetParentId(teamsCategoryId)
    .SetNsfw(false)
    .SetRateLimitPerUser(10);

foreach (var team in teams)
{
    template.SetName($"team-{team.Slug}")
            .SetTopic($"Channel for team {team.DisplayName}");

    await template.ExecuteAsync();
}
```

One builder, one allocation, N channels — each created with the right name and topic.

## Incremental mutation between executions

Setters that **replace** a single value are intuitive (`SetTopic`, `SetReason`, `SetName`). The cases worth flagging are setters that **append** to collections:

```csharp
var msg = channel.SendMessage()
    .SetContent("Status:")
    .AddActionRow(new ButtonBuilder().SetCustomId("ack").SetLabel("Acknowledge"));

await msg.ExecuteAsync(); // sends "Status:" + one row with one button

// Adding another row WITHOUT clearing keeps the first one too.
msg.AddActionRow(new ButtonBuilder().SetCustomId("escalate").SetLabel("Escalate"));

await msg.ExecuteAsync(); // sends "Status:" + TWO rows
```

If you wanted a "clean slate" between executions, you have to clear explicitly:

```csharp
msg.ClearComponents()
   .AddActionRow(new ButtonBuilder().SetCustomId("escalate").SetLabel("Escalate"));

await msg.ExecuteAsync(); // now: "Status:" + only the escalate row
```

The general rule:

| Setter shape | Behavior across executions |
|---|---|
| `SetX(value)` | Replaces the current value. |
| `SetXs(params T[])` (e.g. `SetEmbeds`) | Replaces the whole collection. |
| `AddX(item)` / `AttachX(item)` | **Appends** — accumulates between executions. Use the matching `Clear…` to reset. |
| `ClearX()` | Removes the entire collection. |

## Expected vs. incorrect assumptions

### ✅ Expected behavior

- Calling `ExecuteAsync()` twice in a row sends **two separate requests** to Discord and produces **two separate domain objects**.
- After `await action.ExecuteAsync()`, the builder is still usable — every previously-set value is still there.
- Setters return the builder itself; storing the return value of `SetX()` and storing the original variable are the same reference.

### ❌ Incorrect assumptions to avoid

| Assumption | Reality |
|---|---|
| "`ExecuteAsync` consumes the builder; I can't call it again." | False. The builder is intentionally reusable. |
| "Each setter returns a new immutable copy I can fork from." | False. Setters mutate `this`. There is no implicit fork. If you need divergent configurations, create two builders. |
| "The builder remembers the message/channel/role it just created and re-edits it on the next `Execute()`." | False. The builder never stores its own results. A second `Execute()` on a *create* builder creates a *new* resource. |
| "Mutating the builder after `Execute()` retroactively changes the previously created entity." | False. Returned domain objects are independent snapshots; the next `Execute()` will reflect the change, but past results will not. |
| "Adding components or attachments before the second `Execute()` replaces the first set." | False — `Add*` and `Attach*` accumulate. Use `ClearComponents()` / `ClearAttachments()` / `SetEmbeds()` (replacement) to reset. |
| "The builder is thread-safe — I can call `SetX()` from multiple threads concurrently." | False. Builders are not synchronized. Treat them like any mutable object: confine them to one logical owner, or guard with a lock. |

## Best practices

- **Treat the builder as a template.** Pre-configure shared bits (parent category, rate limit, default mentions, suppress flags) and only tweak per-iteration values inside the loop.
- **Reset accumulating collections explicitly.** When reusing a message builder for a different message, call `ClearComponents()` and/or `ClearAttachments()`, or replace embeds via `SetEmbeds()`.
- **Prefer one builder per logical "kind of operation".** "Send the announcement" is one builder; "send the digest" is another. Don't try to morph one into the other mid-loop.
- **Never share a single builder across threads without synchronization.** They are mutable by design.
- **For edits, remember the target is fixed.** An `EditMessageRestAction` is permanently bound to its target message id; reusing it always edits the same message.

## Pitfalls

### Accidental accumulation

```csharp
var action = channel.SendMessage().SetContent("Build OK");

foreach (var run in runs)
{
    action.AttachFile(new MessageFile($"log-{run.Id}.txt", null, run.LogBytes));
    await action.ExecuteAsync(); // run 2 attaches log-1 + log-2; run 3 attaches log-1 + log-2 + log-3
}
```

Fix:

```csharp
var action = channel.SendMessage().SetContent("Build OK");

foreach (var run in runs)
{
    action.ClearAttachments()
          .AttachFile(new MessageFile($"log-{run.Id}.txt", null, run.LogBytes));
    await action.ExecuteAsync();
}
```

### Forgetting that targets are fixed

```csharp
var edit = message.Edit().SetContent("Updated.");
await edit.ExecuteAsync();

// "Re-edit a different message" doesn't exist — this still edits the original message.
await edit.ExecuteAsync();
```

If you need to edit another message, call `Edit()` on that message and get a new builder.

### Hoping for implicit forks

```csharp
var common = guild.CreateChannel("base", ChannelType.GuildText)
    .SetParentId(categoryId);

var a = common.SetName("alpha"); // common === a, same reference
var b = common.SetName("beta");  // also same reference — "alpha" is gone

// `a` and `b` and `common` all point to the SAME builder, now configured as "beta".
```

If you need two independent configurations, build two builders. There is no implicit clone.

### Thread sharing

```csharp
// DON'T
var shared = channel.SendMessage().SetContent("…");
Parallel.ForEach(items, _ => shared.ExecuteAsync().GetAwaiter().GetResult());
```

`ExecuteAsync` reads the same fields each time. Concurrent setters from another thread will produce undefined request contents. Either build per-thread or sequence the executions.

## Audit log reason (`WithReason`)

Every mutation builder that hits a Discord endpoint capable of writing to the audit log exposes a single extra setter, `WithReason(string)`, via the `IRestActionWithReason<TSelf>` mix-in. Calling it stores the reason on the builder; the SDK URL-encodes it and sends it as the `X-Audit-Log-Reason` header on the next `ExecuteAsync` — Discord stores it verbatim against the audit-log entry generated by the action.

```csharp
await guild.Bans.Ban(userId, deleteMessageDays: 7)
    .WithReason("Repeated raid attempts after final warning")
    .ExecuteAsync();

await guild.Members.Kick(userId)
    .WithReason("Inactive 90+ days during membership purge")
    .ExecuteAsync();

await guildChannel.Delete()
    .WithReason("Stale staging channel — replaced by #staging-2")
    .ExecuteAsync();
```

### Where it's available

Two type-system carriers, depending on the surface:

- **`IRestActionWithReason<TSelf>`** — mix-in that adds `WithReason(string)` to a builder or bare action. Every audit-loggable mutation builder inherits it; `IReasonedRestAction` / `IReasonedRestAction<T>` are the bare-action specialisations for endpoints whose only configuration knob is the reason itself.
- **`IReasonedDeletable`** — the audit-loggable counterpart of `IDeletable`. Shadows `Delete()` with a covariant `IReasonedRestAction` return, so an entity that implements it exposes a `Delete().WithReason(...)` chain. Plain `IDeletable` stays on entities whose deletion Discord does not record (reactions, DM/group-DM closes, message deletes when the bot is not the author).

Implementations as of today:

| Entity | Edit/Modify builder | `Delete()` | Notes |
|---|---|---|---|
| `IGuild` | `IEditGuildAction` (`WithReason`) | `IReasonedRestAction` | |
| `IRole` | `IRoleAction` (`WithReason`) | `IReasonedRestAction` | Plus `IModifyRolePositionsAction` for bulk reorder |
| `IGuildChannelBase` | `IModifyChannelAction` (`WithReason`) | `IReasonedRestAction` | |
| `IEmoji` (guild) | `IEditEmojiAction` (`WithReason`) | `IReasonedRestAction` | Application emojis implement the same interface — `WithReason` is harmless but ignored by Discord |
| `ISticker` | `IModifyGuildStickerAction` (`WithReason`) | `IReasonedRestAction` | |
| `IWebhook` | `IModifyWebhookAction` (`WithReason`) | `IReasonedRestAction` | |
| `IInvite` | — | `IReasonedRestAction` | Invites are immutable |
| `IIntegration` | — | `IReasonedRestAction` | |
| `IGuildScheduledEvent` | `IModifyScheduledEventAction` (`WithReason`) | `IReasonedRestAction` | |
| `IAutoModerationRule` | `IModifyAutoModerationRuleAction` (`WithReason`) | `IReasonedRestAction` | |
| `IStageInstance` | `IModifyStageInstanceAction` (`WithReason`) | `IReasonedRestAction` | |
| `IMessage` | `IEditMessageRestAction` (no reason — message edits aren't audited) | `IReasonedRestAction` | Bot-author message deletes don't audit; cross-author moderator deletes do |
| `IGuildTemplate` | plain `IRestAction` | plain `IRestAction` | Discord doesn't accept reason on template ops |

The distinction is honest by design: the type system surfaces `WithReason` only where Discord actually persists the reason. The absence of `WithReason` at a call site is itself a signal that the endpoint is not audit-loggable, not a forgotten setter.

### Validation rules

`AuditLogReason.Validate(string)` runs on every `WithReason` call. It throws `ArgumentException` for null / empty / whitespace, and for any reason longer than `AuditLogReason.MaxLength` (512 characters — Discord's hard cap). The validation runs at the **setter**, not on execute: the call site, not the network, flags a bad reason.

```csharp
guild.Members.Kick(userId)
    .WithReason("");                  // throws ArgumentException now, not on ExecuteAsync
guild.Members.Kick(userId)
    .WithReason(new string('x', 600)); // throws — Discord would silently truncate
```

### Reuse semantics

`WithReason` follows the same reuse rules as every other setter. The reason is held on the builder and applies to subsequent `ExecuteAsync` calls; replaying with a different reason between executes overwrites it:

```csharp
var ban = guild.Bans.Ban(userId, 7);

ban.WithReason("Initial warning ignored");
await ban.ExecuteAsync();   // header = "Initial warning ignored"

ban.WithReason("Final removal — confirmed by admin");
await ban.ExecuteAsync();   // header = "Final removal — confirmed by admin"
```

A `WithReason` set once and reused is a totally valid pattern: cron jobs that ban members for repeated rule violations can configure the builder once with the moderation policy text, then `ExecuteAsync()` for each member.

## Cloning an embed: `EmbedBuilder.From`

When you need to mutate a received embed (flip color on a reaction, append a field on an update, edit a tagged announcement) rather than rebuild it from scratch, hydrate a builder from the existing `Embed` model via the static factory:

```csharp
var clone = EmbedBuilder
    .From(message.Embeds[0])
    .SetColor(new Color(0x00FF00))
    .AddField("Acknowledged by", actor.Mention, inline: true)
    .Build();

await message.Edit().SetEmbeds(clone).ExecuteAsync();
```

`EmbedBuilder.From` bypasses the title-required guard the public constructor enforces — Discord-issued embeds often have a null title (provider-only embeds, link previews, etc.). The clone is independent: mutating the builder does not affect the source `Embed`.

## Forking a message: `IMessage.ToBuilder`

`message.ToBuilder()` returns a fresh `ISendMessageRestAction` pre-populated with the message's content and embeds (cloned via `EmbedBuilder.From`). Use it when you want to repost a near-copy with tweaks:

```csharp
// Same channel — restate the message with a prefix.
await message
    .ToBuilder()
    .SetContent("[edited] " + message.Content)
    .ExecuteAsync();

// Different channel — copy to a log channel.
await message
    .ToBuilder(logChannel)
    .AddEmbeds(new EmbedBuilder("Forwarded from").SetDescription(message.Channel.Mention).Build())
    .ExecuteAsync();
```

What's carried over:

| Field | Source on `Message` | Builder setter | Notes |
|---|---|---|---|
| Content | `Content` | `SetContent` | Read through the guarded property — see below |
| Embeds | `Embeds` | `SetEmbeds` | Each embed is **deep-cloned** via `EmbedBuilder.From` |
| Components | `Components` | `AddComponent` per row | Wire references re-used; mutating them mutates the source |
| TTS | `Tts` | `SetTts(true)` | Only re-set when source was TTS |
| Stickers | `StickerItems[*].Id` | `SetStickers` | IDs only — Discord re-resolves server-side, max 3 |
| Poll | `Pool` | `SetPoll` | Same Poll object reference |
| `MessageReference` | `MessageReference` | `SetMessageReference` | Preserves reply *and* forward type |
| `SuppressNotifications` flag | `Flags` | `SetSuppressNotifications(true)` | |
| `SuppressEmbeds` flag | `Flags` | `SetSuppressEmbeds(true)` | |
| `Ephemeral` flag | `Flags` | `SetEphemeral(true)` | Only meaningful inside an interaction send path |

What's NOT carried over:

- **Attachments.** Discord requires fresh file bytes on every send; re-upload via `AttachFile(...)` if needed.
- **AllowedMentions.** Discord doesn't echo it on the wire — re-declare via `SetAllowedMentions(...)` if you need a non-default policy.
- **Pinned / EditedTimestamp / Author / Reactions / Mentions / etc.** These are server-side projections of the source message, not inputs to a new send.

Caveats:

- **Content / Embeds / Components / Poll reads go through the `MessageContent`-intent guard.** Without the intent and outside the exemption list (bot author / bot mentioned / DM), the warn-once log fires and those fields come back empty. See [Gateway Intents](Gateway-Intents).
- For semantically identical Discord-side forwarding (frozen snapshot, no edits, no per-field overrides), use `IMessage.ForwardTo(target)` instead — see [Forwarding Messages](Forwarding-Messages).

## Summary

Builders in DiscoSdk are **mutable, reusable handles** to a Discord operation. They configure cheaply, execute many times, and never forget their state across executions. The only collection-level surprise is that `Add*`/`Attach*` methods accumulate — pair them with `Clear*` (or replacing setters like `SetEmbeds`) when reusing the builder for a fresh payload. Audit-loggable mutations carry an extra `WithReason(string)` setter that surfaces as `X-Audit-Log-Reason` on the wire — see the section above. `EmbedBuilder.From` and `IMessage.ToBuilder` cover the "I have an existing object, give me a builder" lifecycle the constructors can't.
