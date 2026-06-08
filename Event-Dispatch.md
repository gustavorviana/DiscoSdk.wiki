# Event Dispatch

How DiscoSdk turns gateway frames into handler invocations — what runs serially, what runs in parallel, and what guarantees you can rely on.

## TL;DR

- **One shard = one serial worker.** Every event the shard receives is processed in receive order on a dedicated task.
- Discord assigns every guild deterministically to one shard (`guild_id % total_shards`). So **events for the same guild never reorder**.
- Different shards run in parallel. With 4 shards, up to 4 handlers run at once — never two for the same guild.
- Heartbeat runs on its own timer. **A slow handler cannot break the gateway connection.**
- Backpressure is built-in: when the per-shard queue fills, the WebSocket consumer awaits, which slows reads. Nothing is dropped.

This is the same model JDA uses on the JVM, recast on top of `System.Threading.Channels`.

## Architecture

```
                ┌──────────────────────────────────────────────────┐
                │                Shard #N                          │
                │                                                  │
   gateway ───► │ ReceiveLoop ──► Channel<ReceivedGatewayMessage> ──► DispatchWorker ──► handlers
                │                  (bounded, Wait on full)         │
                │                                                  │
                │ Heartbeat Timer (independent task)               │
                └──────────────────────────────────────────────────┘

   each shard owns one queue and one worker; shards run independently.
```

## Guarantees

| Property | Status |
|---|---|
| Events received from shard X are processed in receive order | ✅ |
| Two events for the same guild are never reordered | ✅ — guild lives in one shard |
| Two events for the same channel/role/member are never reordered | ✅ — same shard |
| Two events for different guilds may run in parallel (different shards) | ✅ |
| Two events for different guilds on the **same** shard run serially | ⚠️ — by design |
| A handler exception drops only that event; subsequent events still run | ✅ |
| A slow handler blocks heartbeat or other shards | ❌ — heartbeat is independent, shards are independent |
| A flood on one shard backpressures the gateway read on that shard only | ✅ |

The one trade-off: if you run with a small shard count (1 shard, ≤ 2500 guilds), every event runs serially. A slow handler in guild A delays the next event for guild B on the same shard. The fix is more shards — Discord allows it.

## Why not parallel-everywhere?

Earlier the SDK used a global thread pool that dispatched events across N workers. Two events for the same guild could land on different workers and overtake each other:

```
   t=0   GUILD_MEMBER_ADD    seq=1  → worker A (slow DB write, 100ms)
   t=10  GUILD_MEMBER_REMOVE seq=2  → worker B (fast, 5ms)
   t=15  REMOVE handler completes — your DB marks user "left"
   t=100 ADD handler completes    — your DB inserts user as "present"

   end state: user "present" in your DB; reality: they left.
```

Per-shard serial dispatch removes the race entirely.

## Backpressure

The per-shard queue is bounded (`DiscordClientBuilder.WithEventProcessor(queueCapacity: …)`). When it fills:

1. `Channel.Writer.WriteAsync(...)` awaits.
2. The receive loop awaits with it — it stops reading from the WebSocket.
3. TCP/WebSocket flow control pushes back on Discord.
4. As soon as the worker drains an event, the writer resumes.

Nothing is dropped. Discord eventually slows its sends. If your handler is permanently slower than your event rate, the queue stays full and you'll see growing latency. Watch `discosdk.gateway.event.dispatch_duration` to spot it.

## Handler exception policy

Per-shard worker wraps `await processor(message)` in `try/catch`. Exceptions are logged at `Error` level (with shard id + event type) and swallowed; the worker continues to the next event. Your handler is responsible for any retry / dead-letter logic.

## Telemetry

| Instrument | Tags | Use |
|---|---|---|
| `discosdk.gateway.events_received` (counter) | `discosdk.shard.id`, `discosdk.event.type` | Inbound traffic per shard. |
| `discosdk.gateway.event.dispatch_duration` (histogram, ms) | `discosdk.shard.id`, `discosdk.event.type` | How long each handler chain took on the worker. Spikes = slow handler. |
| `discosdk.gateway.heartbeat.latency` (histogram, ms) | `discosdk.shard.id` | Heartbeat round-trip. Independent of dispatch. |

See [Observability](Observability) for the full instrument list.

## Opting out: `[FireAndForget]`

> Default is **always** serial per shard. Most handlers should leave it alone. Only mark handlers that explicitly do not need ordering and can survive their own exceptions being swallowed.

The SDK ships an opt-in attribute `DiscoSdk.FireAndForgetAttribute` that flips a single handler — or every handler on a class — into fire-and-forget mode. The dispatch worker kicks the handler off on the thread pool and **does not await it**, then immediately picks up the next event.

```csharp
using DiscoSdk;

// Class-level: every handler / command on this class is fire-and-forget.
[FireAndForget]
public class LeaderboardLogger : IMessageCreateHandler { ... }

// Method-level: only this slash command runs detached.
public class StatsModule : SlashCommandHandler
{
    [SlashCommand("ping", "health check")]
    [FireAndForget]
    public Task PingAsync() => Context.Interaction.RespondAsync("pong");

    // This other command stays awaited.
    [SlashCommand("ban", "ban a member")]
    public Task BanAsync(IUser user, string reason)
        => Context.Guild.Bans.Ban(user.Id).WithReason(reason).ExecuteAsync();
}
```

### What it changes

| Aspect | Default (no attribute) | `[FireAndForget]` |
|---|---|---|
| Worker awaits handler | ✅ | ❌ — worker returns immediately |
| Order preserved within shard | ✅ | ❌ — handlers race against each other and against subsequent events |
| Exception propagates / can be observed | ✅ (logged, the worker continues to next event) | ❌ logged and **swallowed** — no awaiter exists |
| Dispatcher activity span captures the handler | ✅ | ✅ (with extra tag `discosdk.handler.fire_and_forget=true`) |
| Effect on heartbeat | None | None — heartbeat is on its own timer regardless |

### Where it applies

Any of these placements work:

- **`IDiscordEventHandler` class.** Every event the class handles runs fire-and-forget.
- **Slash command method (`[SlashCommand]`).** Only that command.
- **Slash command class** (the `SlashCommandHandler` subclass). Every command on it.
- **`[ContextMenuCommand]`** method or its declaring class.
- **`[AutocompleteHandler]`** method or its declaring class.

Method-level placement overrides class-level. There is no way to "subtract" — once a class is marked, every method on it is fire-and-forget.

### Where this is safe

| Event / command type | Safe? |
|---|---|
| Slash commands — each invocation independent | ✅ |
| Autocomplete — independent, must be fast (Discord 3 s cutoff still applies — your body must defer if it can't respond synchronously) | ✅ |
| `TYPING_START` | ✅ |
| `PRESENCE_UPDATE`, `VOICE_STATE_UPDATE` — last-write-wins state | ✅ |
| `MESSAGE_REACTION_ADD` / `REMOVE` — idempotent | ✅ |
| Logging / metric / webhook-forward handlers that don't mutate shared state | ✅ |
| `GUILD_MEMBER_ADD` / `UPDATE` / `REMOVE` — ordering matters for state tracking | ❌ |
| `CHANNEL_CREATE` / `UPDATE` / `DELETE` — ordering matters for cache | ❌ |
| `ROLE_CREATE` / `UPDATE` / `DELETE` — ordering matters for permission diffs | ❌ |
| `GUILD_CREATE` / `DELETE` — lifecycle | ❌ |
| Audit-log / anti-raid bots that build a sequence | ❌ |

The SDK **does not pre-validate** which events you mark. If you mark a state-mutating handler and your database ends up inconsistent, the bug is in your attribute placement, not in the dispatcher. This is the explicit trade — opt-in, on you.

### Exception policy

A fire-and-forget handler has no awaiter to catch its exception. The SDK wraps the call in `try/catch`, logs the failure at `Error` level (with handler type + command name), and continues. **There is no retry, no dead-letter, no upward propagation.** If you need any of those, do them inside the handler.

### Telemetry

When the dispatched handler fires, the activity span sets the tag `discosdk.handler.fire_and_forget=true` so traces filter the two modes. `discosdk.gateway.event.dispatch_duration` still records the wall-clock duration on the worker — but for a fire-and-forget handler that duration is "how long it took to schedule the task", not "how long it took to run".

### Real-world idiom

The most common safe use is the response-bound interaction:

```csharp
[SlashCommand("query", "run a slow query")]
[FireAndForget]
public async Task QueryAsync(string sql)
{
    await Context.Interaction.DeferAsync();      // respect Discord's 3 s window first
    var rows = await _db.QueryAsync(sql);        // can take seconds
    await Context.Interaction.FollowUpAsync(...);
}
```

The dispatcher releases the worker immediately, the user fires `/query` again without waiting, and Discord still sees the response thanks to the deferred-then-followup pattern.

## Implementation

`Src/DiscoSdk.Hosting/Gateway/Events/ShardEventDispatcher.cs` — single class, ~100 lines:

- `BoundedChannel<ReceivedGatewayMessage>` with `SingleReader=true`, `FullMode=Wait`.
- One `Task.Run` worker drains the reader and calls the processor.
- `DisposeAsync` completes the writer and awaits the worker so any in-flight backlog runs before shutdown.

Owned by `Shard`. Created in the shard constructor with the shard id and the configured queue capacity; disposed when the shard is disposed.

## See also

- [Gateway Resilience](Gateway-Resilience) — reconnect / resume mechanics.
- [Gateway Intents](Gateway-Intents) — what events the shard receives in the first place.
- [Observability](Observability) — meters and tags.
