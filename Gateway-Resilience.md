# Gateway Resilience

How DiscoSdk keeps a shard connected when the Discord gateway misbehaves: heartbeats,
reconnects, and the contract between the receive loop and the heartbeat task.

This page describes the **current** behaviour. Close-code discrimination, exponential
backoff and the public event surface (`GatewayDisconnected`, `GatewayReconnecting`,
`IGatewayRecoveryPolicy`, manual `ReconnectShardAsync`, `AutoReconnect` kill switch)
land in later stages.

## Heartbeat

After `HELLO`, the shard arms a heartbeat loop at the interval Discord supplies
(`heartbeat_interval`, in milliseconds). The loop is a fire-and-forget task driven by
`pool.TimeProvider`, so unit tests using `FakeTimeProvider` advance virtual time without
ever sleeping.

On every tick the shard checks an `_heartbeatAck` flag that is flipped to `true` whenever
op `11` (`HEARTBEAT_ACK`) arrives on the receive loop. If the flag is still `false` when
the next tick fires, Discord did not acknowledge the previous heartbeat — the link is
considered dead.

## Missed-ack recovery

A missed ack does **not** throw directly out of the heartbeat task (it is fire-and-forget
— nothing would observe the exception). Instead, the heartbeat:

1. Parks a `WebSocketException` in `_pendingTransportFault` (one-shot, lost-update-safe
   via `Interlocked.CompareExchange(..., null)`).
2. Calls `_socket.Close()`. In production this disposes the underlying `ClientWebSocket`,
   which causes any pending `ReadAsync` to throw the transport exception.
3. Returns. The heartbeat task is done.

The receive loop then unblocks (either because the read throws or because it re-enters
the loop). At each iteration it calls `ThrowIfPendingTransportFault()` both before and
after `ReadAsync`, so the parked exception is observed exactly once and re-thrown into
`RunLoopAsync`'s catch.

## RunLoopAsync catch

The catch is the single recovery decision point today:

```text
exception → SignalConnectionLost()
          → pool.OnConnectionLostAsync(this, ex)
          → if ex is DiscordSocketException or WebSocketException:
                wait ReconnectDelay (virtual-time-aware)
                ReconnectAsync() → fresh ConnectAsync + Identify
```

Other exception types fall through without reconnecting — the assumption is they came
from user code paths (event handlers, deserialization) and reconnecting would mask the
real bug. This will be revisited in the close-code-mapping stage.

The catch also clears `_pendingTransportFault`. Without that, a fault that the read
loop saw before the parked-fault check could re-fire on the next iteration and cause a
double reconnect.

## StartAsync guard

`StartAsync` is idempotent for "good" states (`Ready`, `PendingAck`) and a no-op call
into a healthy shard does nothing. It does proceed if the shard is in `PendingHello`
(initial state) or `ConnectionLost` (waiting for the catch path to recover) — those are
the only two states where a new connection attempt is sensible.

```csharp
if (_status is not (ShardStatus.PendingHello or ShardStatus.ConnectionLost))
    return;
```

Earlier versions of this check used `is not PendingHello and ConnectionLost`, which the
C# pattern-matching grammar reads as `(is not PendingHello) AND (is ConnectionLost)`.
That accidentally allowed re-entrant `StartAsync` from `Ready` (spawning a duplicate
connection) and silently refused a manual restart from `ConnectionLost` (because both
conditions can never be true at once). The `or` form expresses the intent.

## Test infrastructure

`FakeGatewaySocket` is the test double for `IGatewaySocket`. To make `Close()` mirror the
production transport behaviour, it:

- Recreates the inbox `Channel<T>` on every `ConnectAsync`, so a reconnect after a close
  has a fresh, usable channel.
- Completes the inbox writer with a `WebSocketException` on `Close()`, so any pending
  `ReadAsync` unblocks with that exception.
- Unwraps the `ChannelClosedException` returned by `Channel<T>.Reader.ReadAsync` into
  its inner exception. A real `ClientWebSocket` throws the transport exception directly;
  the channel abstraction wraps it.

Together these let a test simulate "the gateway disappeared on us" by enqueuing a
`HELLO` and waiting, without enqueuing a heartbeat ack:

```csharp
await shard.StartAsync();
await socket.EnqueueInbound(TestFrames.Hello(heartbeatIntervalMs: 5000));
await socket.EnqueueInbound(TestFrames.Ready());
await WaitFor(() => shard.Status == ShardStatus.Ready);
await WaitForOpcodeCount(OpCodes.Heartbeat, 1);

time.Advance(TimeSpan.FromSeconds(5));        // heartbeat tick → fault
await WaitFor(() => pool.ConnectionLostEvents.Count > 0);

time.Advance(TimeSpan.FromSeconds(5));        // past ReconnectDelay
await WaitFor(() => socket.ConnectCount >= 2);
```

## Staying in control

The SDK reconnects automatically by default, but the bot author is never locked out.
Three primitives cover the spectrum from "tell me what happened" to "I'll do it myself":

### `GatewayDisconnected` event

Async event fired every time a shard's gateway link drops, before any retry attempt.

```csharp
client.GatewayDisconnected += async args =>
{
    logger.LogWarning(args.Exception,
        "Shard {Id} disconnected. Auto-reconnect: {Will}", args.Shard.Id, args.WillReconnect);
    await alerts.SendAsync($"Shard {args.Shard.Id} dropped");
};
```

Handlers run sequentially in subscription order and are awaited before the next shard
event is dispatched. A throwing handler routes through `UnhandledError`. The args are
observational — they describe the SDK's intent, they don't vote on the decision (see
`IGatewayRecoveryPolicy` in the roadmap for that). The carried `args.Shard` is the same
`IShard` instance found on `client.Shards` (see below) — call `ReconnectAsync` on it
right from the handler when you want to take over.

### `AutoReconnect = false` kill switch

```csharp
DiscordClientBuilder.Create(token)
    .WithIntents(...)
    .WithAutoReconnect(false)
    .Build();
```

The shard still publishes the fault (`GatewayDisconnected` fires; `WillReconnect = false`
so the handler knows nothing will happen automatically) and then stays in
`ConnectionLost`. The `RunLoopAsync` task exits cleanly — no tight loop, no resource
leak. The bot is expected to call `ReconnectShardAsync` when ready.

### Fatal-error propagation through `WaitShutdownAsync` / `WaitReadyAsync`

A common bot entry point is:

```csharp
await client.StartAsync();
await client.WaitShutdownAsync();   // blocks until the bot is told to stop
```

If a shard hits a non-transport exception (JSON parse error, an internal bug, anything
the reconnect path cannot handle), the recovery code can't help — the shard's run loop
exits. To prevent `WaitShutdownAsync` from returning as if the shutdown was graceful in
that case, the client captures the first such exception and rethrows it from every
`Wait*` method wrapped in `DiscordFatalException`:

```csharp
try
{
    await client.WaitShutdownAsync();
}
catch (DiscordFatalException ex)
{
    logger.LogCritical(ex.InnerException, "Bot terminated unexpectedly.");
    Environment.ExitCode = 1;
}
```

The same exception surfaces from `WaitReadyAsync` — if the bot can never become ready
because shard 0 died on startup, awaiters should observe the cause instead of hanging.
Multiple shards failing only preserve the first cause; subsequent fatals are dropped so
the root error is not lost.

Today the only producer of a fatal is the non-transport branch of `Shard.RunLoopAsync`.
Stage 2 wires Discord close codes (`4004`, `4010`–`4014`) into the same channel, so
invalid token / disallowed intents crash explicitly instead of looping forever.

### `IDiscordClient.ReconnectAsync` soft global override

There is no per-shard manual reconnect API. The SDK manages each shard's connection
lifecycle (with exponential backoff retry that survives long outages); per-shard nudges
add race surface for negligible practical benefit.

For the rare case where the bot needs to forcibly reconcile the gateway link of every
shard — suspected zombie session, admin-triggered reset — call
`client.ReconnectAsync()`:

```csharp
await client.ReconnectAsync();
```

This is intentionally distinct from `StopAsync` + `StartAsync`. It tears down and
reopens every shard's WebSocket, but does NOT:

- Re-run `ILifetimeDiscoModule.OnPreInitializeAsync` / `OnGatewayReadyAsync`.
- Re-fetch gateway info via REST.
- Re-register slash commands.

`_isInitialized` stays set, so the first-ready work block in `OnReadyAsync` is skipped.
Soft reset, full state preserved.

### `IShard` is observation-only

```csharp
public interface IShard
{
    int Id { get; }
    bool IsReady { get; }
}
```

Use `client.Shards` to inspect counts, identify which shards are currently up, or feed
custom metrics. The internal `ShardStatus` enum still mixes state-machine details
(`PendingAck`, `PendingHello`) that should not leak into a stable public contract — a
properly-scoped public status enum is part of the close-code-mapping work.

## Roadmap

- **Close-code mapping** — discriminate `4004`, `4010`-`4014` (fatal) from `4009`,
  `4000`-`4008` (resume) from `1000`/`1001` (reconnect). Today every transport failure
  results in a fresh `Identify`; nothing crashes on a permanently invalid token.
- **Exponential backoff + jitter** — `ReconnectDelay` is a fixed `TimeSpan`. A fleet
  reconnects in phase after a Discord outage; jitter prevents that thundering herd.
- **`IGatewayRecoveryPolicy`** — replaceable per-disconnect decision interface returning
  `Resume`, `Reconnect`, or `Abort` (plus an optional delay override). The default
  classifies close codes; bot authors swap it to enforce their own rules without
  disabling auto-reconnect entirely.
- **`GatewayReconnecting` / `GatewayResumed` / `GatewayFatal`** — companion events for
  the rest of the recovery lifecycle, with attempt counters.
