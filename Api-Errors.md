# API Errors

> Every Discord REST failure surfaces as a `DiscordApiException` — or, when the Discord JSON error code identifies a well-known failure mode, as one of four typed subclasses. Catch by type to react specifically; catch by base type to handle everything. The mapping is centralized in `DiscordRestClient.BuildException` so every client (`MessageClient`, `GuildClient`, `ChannelClient`, …) benefits without per-endpoint plumbing.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Catch a specific failure type](#51-catch-a-specific-failure-type)
  - [5.2 Read structured form-validation errors](#52-read-structured-form-validation-errors)
  - [5.3 Handle a missing resource gracefully](#53-handle-a-missing-resource-gracefully)
  - [5.4 React to a bad/expired token](#54-react-to-a-badexpired-token)
- [6. Exception hierarchy](#6-exception-hierarchy)
- [7. Mapping reference](#7-mapping-reference)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
  - [9.1 Interaction acknowledgement and code 40060](#91-interaction-acknowledgement-and-code-40060)
- [10. See also](#10-see-also)

---

## 1. When to use

You'll touch this whenever you make a Discord REST call that can fail — which is essentially every operation other than reading from cache. Typed exceptions let you write narrow `catch` blocks for specific failure modes (resource gone, token bad, payload malformed, permission denied) without inspecting JSON error codes by hand.

---

## 2. Prerequisites

- A client built via `DiscordClientBuilder` (see [Home](Home)).
- `using DiscoSdk.Exceptions;` in the file where you catch.

---

## 3. Quick start

```csharp
using DiscoSdk.Exceptions;

try
{
    await channel.BulkDelete(messageIds).ExecuteAsync();
}
catch (InsufficientPermissionException ex)
{
    // 403 + Discord code 50001/50013.
    logger.LogWarning("Bot lacks the permission: {Reason}", ex.DiscordMessage);
}
catch (DiscordResourceNotFoundException ex)
{
    // 404 + a code from the Unknown X family (channel/message/role/etc.).
    logger.LogInformation("Resource gone: {Reason}", ex.DiscordMessage);
}
catch (InvalidRequestBodyException ex)
{
    // 400 + 50035. Per-field validation errors are in ex.ValidationErrors.
    foreach (var err in ex.ValidationErrors)
        logger.LogError("Field {Name}: {Messages}", err.Name, string.Join("; ", err.Messages));
}
catch (InvalidTokenException)
{
    // 401 + 40001/50014. Token is bad — bubble up; do not retry.
    throw;
}
catch (DiscordApiException ex)
{
    // Generic fallback: any other Discord-side failure.
    logger.LogError(ex, "Discord rejected the call: code {Code}", ex.DiscordCode);
}
```

Order matters: catch the more specific subtype before the base `DiscordApiException`.

---

## 4. Core concepts

- **`DiscordApiException`** — base type for every Discord REST failure. Exposes `StatusCode`, `HttpReasonPhrase`, `DiscordCode`, `DiscordMessage`, `ValidationErrors`, `Error` (the parsed payload).
- **Typed subclasses** — narrower exceptions for well-known failure modes. Every subclass *also* IS-A `DiscordApiException`, so old `catch (DiscordApiException)` handlers keep firing.
- **Discord JSON error code** — the integer in the response body's `code` field. Separate from the HTTP status. Discord's authoritative list: https://discord.com/developers/docs/topics/opcodes-and-status-codes#json.
- **`BuildException`** — the single `internal static` method in `DiscordRestClient` that picks the subtype. Adding a new mapping is a one-line change.

---

## 5. How-to recipes

### 5.1 Catch a specific failure type

```csharp
catch (DiscordResourceNotFoundException)
{
    // The bot was looking at a stale id — channel/message/etc. is gone.
    await context.Reply("That message was deleted.").ExecuteAsync();
}
```

No need to switch on `ex.DiscordCode` — the exception type itself carries the meaning.

### 5.2 Read structured form-validation errors

`InvalidRequestBodyException` re-exposes Discord's per-field error list via the inherited `ValidationErrors` collection:

```csharp
catch (InvalidRequestBodyException ex)
{
    foreach (var err in ex.ValidationErrors)
    {
        // err.Index   → null, or the list index for bulk requests
        // err.Name    → "name", "options", "embeds[0].title", etc.
        // err.Path    → fully-qualified normalized path for logging
        // err.FieldErrors[i].Code / Message → Discord's structured per-field errors
        // err.Messages → plain string messages (when Discord didn't include code)
        logger.LogError("Validation failed at {Path}: {Reason}",
            err.Path ?? err.Name,
            err.FieldErrors.Count > 0
                ? string.Join("; ", err.FieldErrors.Select(f => f.Message))
                : string.Join("; ", err.Messages));
    }
}
```

### 5.3 Handle a missing resource gracefully

Common when reacting to stale gateway cache or user-supplied ids:

```csharp
try
{
    var msg = await channel.GetMessage(messageId).ExecuteAsync();
    return msg.Content;
}
catch (DiscordResourceNotFoundException)
{
    return "(message no longer exists)";
}
```

### 5.4 React to a bad/expired token

```csharp
try
{
    await client.StartAsync();
}
catch (InvalidTokenException)
{
    // Don't retry — token won't fix itself. Surface the error and bail.
    Console.Error.WriteLine("Discord rejected the bot token. Rotate it and restart.");
    Environment.Exit(1);
}
```

---

## 6. Exception hierarchy

```
System.Exception
└── DiscoSdk.Exceptions.DiscoException
    └── DiscoSdk.Exceptions.DiscordApiException        (base — any Discord REST failure)
        ├── InsufficientPermissionException             (403 + 50001/50013)
        ├── InvalidTokenException                       (401 + 40001/50014)
        ├── DiscordResourceNotFoundException            (404 + 10001..10068)
        └── InvalidRequestBodyException                 (400 + 50035, carries ValidationErrors)
```

Every typed subclass derives from `DiscordApiException`. Existing code that catches the base type keeps working without changes; you opt into the typed catches when you want narrower handling.

---

## 7. Mapping reference

| HTTP | Discord code(s) | Discord message (example) | Exception thrown |
|---|---|---|---|
| 401 Unauthorized | **40001** | Unauthorized | `InvalidTokenException` |
| 401 Unauthorized | **50014** | Invalid authentication token provided | `InvalidTokenException` |
| 403 Forbidden | **50001** | Missing Access | `InsufficientPermissionException` |
| 403 Forbidden | **50013** | Missing Permissions | `InsufficientPermissionException` |
| 404 Not Found | **10001–10068** | Unknown Channel/Message/Guild/Role/User/Webhook/Thread/… | `DiscordResourceNotFoundException` |
| 400 Bad Request | **50035** | Invalid Form Body | `InvalidRequestBodyException` |
| any other | any other | — | `DiscordApiException` (generic) |

Permission-specific behavior, opt-in preflight checks, and the rationale for *not* auto-validating client-side are documented separately in [Permissions](Permissions).

---

## 8. Troubleshooting / FAQ

**I caught `DiscordApiException` everywhere — does my code still work?**
Yes. Every typed subclass derives from `DiscordApiException`, so existing handlers keep firing. To opt into a narrower path, add a more specific `catch` *before* the generic one.

**Why isn't `code 50005 Cannot edit a message authored by another user` typed?**
Because it's an operation constraint, not a permission failure. Treating it as `InsufficientPermissionException` would be misleading — the bot has all the permissions; Discord just doesn't let any user edit another user's message.

**Why isn't `code 30xxx Maximum X reached` typed?**
There are 30+ codes for various limits and the message is descriptive enough. Catching them by `DiscordCode` is fine; introducing 30+ subclasses pollutes the hierarchy for marginal benefit.

**Why isn't `code 130000 API resource is currently overloaded` typed?**
That's a transient/retryable failure. The SDK's bucket-queue retry logic already handles 429 with backoff; surfacing 130000 as a special type would push retry policy to the caller, which is worse.

**My request body looks correct but `InvalidRequestBodyException` fires anyway.**
Inspect `ex.ValidationErrors` — Discord's per-field structured errors will name the offending field. Common surprises: enum names must be exact strings, snowflakes must be strings (not numbers), localized keys must match Discord's locale codes (`pt-BR`, not `pt_BR`).

**Can I rely on `DiscordResourceNotFoundException` to know the bot was kicked from a guild?**
Yes — operations against that guild will return 404 + `10004 Unknown Guild`. Catch the exception and prune the guild from your local state.

**I want a typed exception for "Interaction has already been acknowledged" (code 40060).**
Not currently mapped to a typed exception — but the SDK does treat code 40060 specially when it surfaces from an interaction callback: see [§9.1 Interaction acknowledgement and code 40060](#91-interaction-acknowledgement-and-code-40060). A typed `InteractionAlreadyAcknowledgedException` is on the roadmap if the special-case handling isn't enough for programmatic use.

---

## 9. How it works behind the scenes

`DiscordRestClient` runs every failed response through a single static method:

```csharp
internal static DiscordApiException BuildException(
    HttpStatusCode statusCode,
    string? httpReasonPhrase,
    DiscordApiError? error)
```

The method matches on `(statusCode, error.Code)` to pick a typed subclass; falls through to the base `DiscordApiException` when nothing matches. Adding a new mapping is a single-line `if`.

Two design rules:

1. **The pair `(status, code)` is the key.** A Discord code alone is not enough — `50013` outside a 403 status should never be re-typed as a permission error. Defensive: if Discord ever moves codes around in the future, the SDK fails open (stays as generic) instead of misclassifying.
2. **Subclasses must be `catch (DiscordApiException)`-able.** This is enforced by the type hierarchy. Tests in `DiscordRestClientExceptionMappingTests` assert this contract for every typed subclass.

Because `BuildException` is the single funnel for the entire REST surface, new endpoints added later inherit the typed-exception behavior automatically — no per-endpoint plumbing.

### 9.1 Interaction acknowledgement and code 40060

Discord JSON error code **40060 — "Interaction has already been acknowledged"** has special semantics inside the SDK's interaction call sites. When a callback request (`Reply`, `LaunchActivity`, `RespondWithAutocomplete`) ends with this code, the interaction is finished on Discord's side: no further callback against the same `interaction_id` will succeed.

To prevent subsequent code in the same dispatch from hammering the API with the same error, the SDK marks the underlying `InteractionHandle.Responded` flag as `true` even though the call raised a `DiscordApiException`. Every other failure (transport, 4xx validation, 403 permission, 5xx) leaves `Responded` `false` so the caller can fall back to a different callback type or retry.

| Outcome of an interaction callback | `Responded` after the call | Exception propagated to caller |
|---|---|---|
| **2xx success** | `true` | none |
| **`DiscordApiException` with `DiscordCode == 40060`** | `true` | yes — the original exception |
| **Any other `DiscordApiException`** (`50013`, `10003`, `50035`, …) | `false` (unchanged) | yes — the original exception (possibly a typed subclass) |
| **Transport / cancellation / generic exception** | `false` (unchanged) | yes — the original exception |

The constant lives at `InteractionClient.AlreadyAcknowledgedCode` (internal) and is referenced by every interaction-response call site that decides whether to flip `Responded` — currently `InteractionClient.RespondWithAutocompleteAsync`, `LaunchActivityRestAction.ExecuteAsync`, and `SendMessageRestAction.ExecuteAsync`.

#### Why this matters for fallback code

```csharp
try
{
    await context.LaunchActivity().ExecuteAsync();
}
catch (DiscordApiException ex) when (ex.DiscordCode != InteractionClient.AlreadyAcknowledgedCode)
{
    // The interaction is still pending — fall back to a regular reply.
    await context.Reply("Activity couldn't launch; here's the info instead.").ExecuteAsync();
}
```

Before this rule was enforced, the `LaunchActivity` failure would have set `Responded=true` regardless, and the fallback `Reply()` would throw `"This interaction has already been responded to."` — masking the real failure with a misleading message.

---

## 10. See also

- Discord's authoritative JSON error code list: https://discord.com/developers/docs/topics/opcodes-and-status-codes#json
- [Permissions](Permissions) — `InsufficientPermissionException`, preflight checks, and why client-side auto-validation is an anti-pattern.
- [Gateway Intents](Gateway-Intents) — `MissingIntentException` and intent-gated operations.
- [Home](Home) — wiki index.
