# Observability

> DiscoSdk publishes metrics on a single <code>System.Diagnostics.Metrics.Meter</code> named <code>"DiscoSdk"</code> and distributed traces on a matching <code>System.Diagnostics.ActivitySource</code> of the same name. Every instrument and activity is a no-op until a listener attaches — bots that don't opt in pay zero overhead. All entries are emitted from the BCL primitives; the SDK ships zero OpenTelemetry references, so consumers pick their own exporter pipeline.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. Phase 1 instruments](#5-phase-1-instruments)
  - [5.1 Gateway](#51-gateway)
  - [5.2 REST](#52-rest)
- [6. How-to recipes](#6-how-to-recipes)
  - [6.1 Subscribe via OpenTelemetry](#61-subscribe-via-opentelemetry)
  - [6.2 Subscribe via raw `MeterListener`](#62-subscribe-via-raw-meterlistener)
  - [6.3 Export to Prometheus](#63-export-to-prometheus)
  - [6.4 Filter or aggregate a single instrument](#64-filter-or-aggregate-a-single-instrument)
- [7. Tag reference](#7-tag-reference)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
- [10. See also](#10-see-also)

---

## 1. When to use

You'll subscribe to DiscoSdk metrics when:

- You operate the bot in production and need dashboards for gateway health, REST throughput / latency, and 429 frequency.
- You want SLO alerts (REST p99, missed-heartbeat spikes, rate-limit storms).
- You ship OpenTelemetry — DiscoSdk already speaks the convention.

You won't need any of this when:

- You're running locally and `ILogger` is enough.
- You don't have a metrics backend (Prometheus, OTLP collector, Datadog, AppInsights, Grafana Cloud) wired up. Subscribing without an exporter just discards the data.

---

## 2. Prerequisites

- A bot client built via `DiscordClientBuilder` (see [Home](Home)).
- For OpenTelemetry: the `OpenTelemetry.Extensions.Hosting` + an exporter package (Prometheus / OTLP / Console).
- No additional intent or permission required. Observability is process-local.

---

## 3. Quick start

```csharp
using DiscoSdk.Hosting.Observability;
using OpenTelemetry.Metrics;

services.AddOpenTelemetry()
    .WithMetrics(b => b
        .AddMeter(DiscoSdkDiagnostics.MeterName)
        .AddPrometheusExporter());
```

That's it. Every Phase 1 instrument starts emitting immediately when a measurement happens — bot startup, the first REST call, the first gateway dispatch.

---

## 4. Core concepts

The SDK exposes two static singletons:

| Singleton | Type | Purpose |
|---|---|---|
| `DiscoSdkDiagnostics.MeterName` | `const string` (`"DiscoSdk"`) | Subscribe to all SDK metrics with `AddMeter(...)`. |
| `DiscoSdkDiagnostics.ActivitySourceName` | `const string` (`"DiscoSdk"`) | Subscribe to SDK activities with `AddSource(...)`. Activity emission lands in a later phase; the name is reserved now so dashboards can be wired ahead. |

Each instrument is created from a single shared `Meter` — there is no per-client meter. Multiple bots in the same process share one metric stream; use the per-shard / per-route tags to discriminate.

Tag naming follows two rules:

- HTTP keys use the OpenTelemetry semantic-convention names (`http.method`, `http.status_code`) so OTel-aware dashboards autodetect them.
- Discord-specific keys are prefixed `discord.` (`discord.shard.id`, `discord.event.type`, `discord.route`, `discord.scope`). The `DiagnosticTags` class is the source of truth.

---

## 5. Instruments

### 5.1 Gateway

| Instrument | Type | Tags | What it measures |
|---|---|---|---|
| `discosdk.gateway.events_received` | `Counter<long>` | `discord.shard.id`, `discord.event.type` | One increment per inbound dispatch event the SDK observes. Per-shard / per-event-type spike detection. |
| `discosdk.gateway.heartbeat.latency` | `Histogram<double>` (ms) | `discord.shard.id` | Round-trip from heartbeat send to `HEARTBEAT_ACK` receipt. Equivalent to the "ping" Discord clients display — sustained high values mean gateway degradation. |
| `discosdk.gateway.lifecycle` | `Counter<long>` | `discord.shard.id`, `discord.gateway.phase` | Every lifecycle transition the SDK observes (`connect` / `identify` / `resume` / `ready` / `disconnect` / `invalidate`). Use to chart shard health, ready cadence, invalidate spikes. |
| `discosdk.gateway.reconnects` | `Counter<long>` | `discord.shard.id` | One increment per reconnect attempt (fresh identify or resume). Spike = unstable upstream link. |

### 5.2 REST

| Instrument | Type | Tags | What it measures |
|---|---|---|---|
| `discosdk.rest.requests` | `Counter<long>` | `discord.route`, `http.method`, `http.status_class` | One increment per REST attempt completed, status-bucketed into `2xx` / `3xx` / `4xx` / `5xx` to keep tag cardinality bounded. |
| `discosdk.rest.latency` | `Histogram<double>` (ms) | `discord.route`, `http.method` | End-to-end HTTP round-trip per attempt. Drive p95 / p99 alerts and detect a slow upstream route. |
| `discosdk.rest.rate_limited` | `Counter<long>` | `discord.route`, `discord.scope` | One increment per 429 response. The `discord.scope` tag (`user` / `shared` / `global`) tells you whether the limit is yours, shared with other routes, or bot-wide. |

### 5.3 Cache

| Instrument | Type | Tags | What it measures |
|---|---|---|---|
| `discosdk.cache.lookups` | `Counter<long>` | `discosdk.cache.entity`, `discosdk.cache.result` | One increment per cache lookup. `discosdk.cache.entity` is `member` / `sticker` / `presence`; `discosdk.cache.result` is `hit` / `miss` / `rest` (the last means the SDK satisfied a miss via REST fallback). |
| `discosdk.cache.evictions` | `Counter<long>` | `discosdk.cache.entity` | One increment per entry the SDK actively evicts because a policy decision flipped (e.g. a member who no longer satisfies the configured policy after an update). |

### 5.4 Event handlers

| Instrument | Type | Tags | What it measures |
|---|---|---|---|
| `discosdk.handler.invocations` | `Counter<long>` | `discosdk.handler.type`, `discord.event.type`, `discosdk.handler.outcome`, `exception.type` | One increment per handler invocation. `discosdk.handler.outcome` is `ok` or `error`; `exception.type` is populated only on error rows. Use to chart per-handler error rates. |
| `discosdk.handler.latency` | `Histogram<double>` (ms) | `discosdk.handler.type`, `discord.event.type` | Handler execution time. Detect slow handlers that back up the dispatcher. |

### 5.5 Traces (`ActivitySource "DiscoSdk"`)

| Activity | Kind | Tags | Spans |
|---|---|---|---|
| `discosdk.gateway.dispatch` | `Consumer` | `discord.event.type` | Wraps the dispatcher's handling of a single inbound gateway event. Wrap your own handler logic with a child activity to attach business context. |
| `discosdk.rest.request` | `Client` | `discord.route` | Wraps the bucketed HTTP request (including 429 retries) end-to-end. |
| `discosdk.handler.invoke` | `Internal` | `discosdk.handler.type`, `discord.event.type`; status `Error` on throw | One per registered handler invocation. Status flips to `Error` when the handler throws. |

> **Note on `discord.route`**: the tag carries the Discord *bucket* key, not a per-request URL. Discord buckets are a stable, low-cardinality identifier for a route family (e.g. all message-create endpoints in a channel share a bucket). This keeps dashboards usable without exploding cardinality.

---

## 6. How-to recipes

### 6.1 Subscribe via OpenTelemetry

```csharp
using DiscoSdk.Hosting.Observability;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

services.AddOpenTelemetry()
    .WithMetrics(b => b
        .AddMeter(DiscoSdkDiagnostics.MeterName)
        .AddRuntimeInstrumentation()
        .AddHttpClientInstrumentation()
        .AddPrometheusExporter())
    .WithTracing(b => b
        .AddSource(DiscoSdkDiagnostics.ActivitySourceName)
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
```

`AddHttpClientInstrumentation()` complements the SDK's own REST instruments with raw `HttpClient` spans, so a slash command shows up as one tree spanning the dispatch, the handler, and every outbound Discord call.

### 6.2 Subscribe via raw `MeterListener`

For pipelines that don't use OpenTelemetry:

```csharp
using System.Diagnostics.Metrics;
using DiscoSdk.Hosting.Observability;

var listener = new MeterListener
{
    InstrumentPublished = (instr, listener) =>
    {
        if (instr.Meter.Name == DiscoSdkDiagnostics.MeterName)
            listener.EnableMeasurementEvents(instr);
    },
};

listener.SetMeasurementEventCallback<long>((instr, value, tags, _) =>
    Console.WriteLine($"{instr.Name} {value} {{ {string.Join(", ", tags.ToArray())} }}"));
listener.SetMeasurementEventCallback<double>((instr, value, tags, _) =>
    Console.WriteLine($"{instr.Name} {value:F2} {{ {string.Join(", ", tags.ToArray())} }}"));

listener.Start();
```

### 6.3 Export to Prometheus

```csharp
app.MapPrometheusScrapingEndpoint(); // exposes /metrics
```

The SDK instruments use OTel-compatible names and tags, so a default Prometheus scrape produces sensible series names (`discosdk_rest_requests_total`, `discosdk_rest_latency_ms_bucket`, …).

### 6.4 Filter or aggregate a single instrument

OpenTelemetry's `MeterProvider` lets you keep only specific instruments or rewrite their tags. Example: keep `discosdk.rest.latency` but drop the `discord.route` tag for a per-process summary:

```csharp
.WithMetrics(b => b
    .AddMeter(DiscoSdkDiagnostics.MeterName)
    .AddView("discosdk.rest.latency", new MetricStreamConfiguration
    {
        TagKeys = new[] { "http.method" }, // drops discord.route
    })
    .AddOtlpExporter());
```

---

## 7. Tag reference

`DiscoSdk.Hosting.Observability.DiagnosticTags` is the source of truth. The values below match Phase 1 instruments.

| Constant | String | Type | Used on |
|---|---|---|---|
| `DiagnosticTags.ShardId` | `discord.shard.id` | `int` | `gateway.events_received`, `gateway.heartbeat.latency` |
| `DiagnosticTags.EventType` | `discord.event.type` | `string` | `gateway.events_received` |
| `DiagnosticTags.Route` | `discord.route` | `string` | `rest.requests`, `rest.latency`, `rest.rate_limited` |
| `DiagnosticTags.Scope` | `discord.scope` | `string` (`user`/`shared`/`global`) | `rest.rate_limited` |
| `DiagnosticTags.HttpMethod` | `http.method` | `string` (`GET`/`POST`/…) | `rest.requests`, `rest.latency` |
| `DiagnosticTags.HttpStatusClass` | `http.status_class` | `string` (`2xx`/`3xx`/`4xx`/`5xx`) | `rest.requests` |

---

## 8. Troubleshooting / FAQ

**My dashboard is empty even though the bot is running.**
The bot might not have hit the path yet — REST instruments fire only when a request completes, gateway counters only on inbound dispatches. Trigger a slash command or wait for a heartbeat (every ~41 s in production).

**Why is `discord.route` the bucket key instead of the route template?**
Lower tag cardinality. Discord groups many distinct request URLs under one bucket; tagging on the bucket means dashboards have ~50 distinct values per bot instead of millions. Phase 3 will add a separate `discord.route.template` tag for the high-fidelity view.

**`rest.requests` reports my 5xx error multiple times for a single call.**
Expected. The SDK's transient-retry policy retries 5xx automatically; each attempt records once. The counter reflects HTTP attempts, not logical operations.

**`discord.scope` on `rest.rate_limited` is `user` but Discord didn't send the header.**
Discord omits `X-RateLimit-Scope` on bucket-scoped 429s — the implicit default is `user`. The SDK normalises absent to `user` so the tag has a stable closed set of values.

**I subscribed via `AddMeter("DiscoSdk")` but nothing arrives in my exporter.**
Verify the meter name matches `DiscoSdkDiagnostics.MeterName` (use the constant, not a literal) and that an exporter (Prometheus / OTLP / Console) is attached to the same `MeterProvider`. A `MeterProvider` without an exporter discards measurements silently.

---

## 9. How it works behind the scenes

Every Phase 1 instrument lives on the singleton `DiscoSdkDiagnostics.Meter`. The Meter is created with the assembly version, so OTel exporters can pivot by SDK version when correlating metrics across deployments.

**Gateway events_received** is incremented inside `DiscordClient.OnReceiveMessageAsync` immediately after the SDK classifies a frame as a dispatch (`OpCodes.Dispatch` + non-empty `EventType`). Heartbeat acks and other system frames do not increment.

**Gateway heartbeat.latency**: the shard records a monotonic `Stopwatch.GetTimestamp()` snapshot inside `Shard.MarkHeartbeatSent` immediately before each heartbeat send. On the matching `HEARTBEAT_ACK`, `Shard.RecordHeartbeatLatency` computes `Stopwatch.GetElapsedTime(snapshot).TotalMilliseconds` and records on the histogram. The send timestamp is volatile-written so the ack handler running on the receive loop sees the producer's write.

**REST instruments** are recorded inside `BucketRequestQueue.SendWithRetriesAsync` per HTTP attempt. The `discord.route` tag is the bucket name the queue was constructed with. The HTTP method is observed via a callback from the request-factory invocation (so a custom-handler test stub that doesn't set `HttpResponseMessage.RequestMessage` still gets the correct tag).

`Counter<long>` and `Histogram<double>` are zero-cost when no `MeterListener` is attached — the runtime short-circuits before allocating tag arrays. The SDK passes tags as `KeyValuePair<string, object?>` directly to avoid the ambient `TagList` allocation.

---

## 10. See also

- [Home](Home) — top-level wiki index
- [Gateway Resilience](Gateway-Resilience) — the heartbeat / reconnect path observed by `gateway.heartbeat.latency`
- [Stateful Fluent Builders](Stateful-Fluent-Builders) — every REST action that lands on `rest.requests` / `rest.latency`
- [Gateway Intents](Gateway-Intents) — picking the minimum set of events you actually want counted
- [docs/observability-roadmap.html](../docs/observability-roadmap.html) — full instrument catalog (current + planned)
