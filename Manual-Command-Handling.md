# Manual Command Handling

> Define application commands programmatically with `SlashCommandBuilder` / `ContextMenuBuilder`, register them at startup or at any later moment, and route every interaction Discord sends through a single `IApplicationCommandHandler` switch you fully control.

> 💡 This is the **builder path**. It coexists with the attribute path described in [Slash Commands](Slash-Commands) — both can run in the same app, and the internal attribute dispatcher silently skips commands it doesn't know, leaving them for your `IApplicationCommandHandler` to handle.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Define a command with options](#51-define-a-command-with-options)
  - [5.2 Add choices](#52-add-choices)
  - [5.3 Build sub-commands and groups](#53-build-sub-commands-and-groups)
  - [5.4 Register commands at runtime](#54-register-commands-at-runtime)
  - [5.5 Localize commands](#55-localize-commands)
  - [5.6 Control where the command is installed and used](#56-control-where-the-command-is-installed-and-used)
  - [5.7 Activate an OnDemand command in a guild](#57-activate-an-ondemand-command-in-a-guild)
  - [5.8 Remove an auto-registered command from a scope](#58-remove-an-auto-registered-command-from-a-scope)
  - [5.9 Mix attribute and builder commands in the same app](#59-mix-attribute-and-builder-commands-in-the-same-app)
- [6. Configuration reference](#6-configuration-reference)
- [7. Extension points](#7-extension-points)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
- [10. See also](#10-see-also)

---

## 1. When to use

**Use the manual path when** you want full programmatic control — commands whose name, description or options come from configuration / a database / a runtime event, commands added or removed after startup (e.g. premium unlocks), or a single switch-style handler that processes every command in one place.

**Prefer the attribute path when** every command is known at compile time and a one-method-per-command handler is fine. The attribute path needs no `switch` and discovers commands automatically — see [Slash Commands](Slash-Commands).

The two paths are not mutually exclusive — see [§5.9](#59-mix-attribute-and-builder-commands-in-the-same-app).

---

## 2. Prerequisites

- DiscoSdk added to the project (targets .NET 8+).
- A bot token with `applications.commands` scope on the OAuth invite URL.
- For commands that need gateway data: the matching `DiscordIntent` flags.
- A class implementing `IApplicationCommandHandler` (and/or `IAutocompleteHandler`) registered via `.AddEventHandler<T>()` — without it, builder-registered commands appear in Discord but no code runs when invoked.

---

## 3. Quick start

Two pieces: **register** the command with the builder, **handle** it with `IApplicationCommandHandler`.

```csharp
// Program.cs
using DiscoSdk;
using DiscoSdk.Hosting.Builders;
using DiscoSdk.Models;
using DiscoSdk.Models.Enums;

var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .AddEventHandler<MyCommandHandler>()
    .Build();

client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: false)
        .AddSlash(b => b
            .WithName("ping")
            .WithDescription("Replies with pong."));

    return Task.CompletedTask;
};

await client.StartAsync();
await client.WaitShutdownAsync();
```

```csharp
// MyCommandHandler.cs
using DiscoSdk.Contexts.Interactions;
using DiscoSdk.Events;

public class MyCommandHandler : IApplicationCommandHandler
{
    public Task HandleAsync(ICommandContext context, IServiceProvider services)
    {
        return context.Name switch
        {
            "ping" => context.Reply("pong").ExecuteAsync(),
            _      => Task.CompletedTask,
        };
    }
}
```

The `CommandsUpdateWindowOpened` event fires once at startup, after the gateway is ready. Inside it you mutate the **session** (a transactional scope shared with the SDK's auto-register module, if any). When the lambda returns, the SDK flushes the union to Discord in a single PUT per scope.

---

## 4. Core concepts

- **`SlashCommandBuilder`** — fluent builder for `ApplicationCommand`. Exposes `WithName`, `WithDescription`, option methods (both flat `AddStringOption(...)` and EF-style `StringOption(name, desc, configure)`), localization, integration types and contexts.
- **`ContextMenuBuilder`** — same idea for User and Message context menu commands.
- **`ICommandUpdateSession`** — the **startup** transactional unit-of-work delivered to `CommandsUpdateWindowOpened`. Open scopes via `OpenForGlobal(overwrite)` / `OpenForGuild(guildId, overwrite)`. Re-opening the same target returns the **same** scope, so auto-register and your manual code accumulate into one PUT.
- **`IGuildCommandUpdateFactory`** — the **runtime** factory injected via DI. Use it after startup (e.g. after a webhook fires) to mutate guild commands without waiting for the next window.
- **`IApplicationCommandHandler`** — interface you implement; the gateway calls `HandleAsync(ICommandContext, IServiceProvider)` for every command interaction. Register the implementation via `.AddEventHandler<T>()`.
- **`overwrite: true` vs `overwrite: false`** — `true` does a bulk PUT (Discord replaces every command in the scope). `false` does an upsert (POST new, PATCH changed, no-op equal — never deletes).
- **Catalog (`[OnDemand]`)** — commands declared in code with `[OnDemand]` are kept in the registry but not pushed at startup; you pull them into a guild scope via `AddFromCatalog`.

---

## 5. How-to recipes

### 5.1 Define a command with options

The fluent EF-style is the modern entry point — each `StringOption` / `IntegerOption` etc. takes a `configure` callback that focuses on the option:

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("echo")
        .WithDescription("Echo a message.")
        .StringOption("text", "What to echo.", o => o
            .WithRequired()
            .WithMinLength(1)
            .WithMaxLength(200))
        .BooleanOption("ephemeral", "Reply only to you."));
```

Available top-level option methods: `StringOption`, `IntegerOption`, `NumberOption`, `BooleanOption`, `UserOption`, `ChannelOption`, `RoleOption`, `MentionableOption`, `AttachmentOption`.

Read the values inside your handler:

```csharp
public Task HandleAsync(ICommandContext context, IServiceProvider services)
{
    if (context.Name == "echo")
    {
        var text = context.GetOption<string>("text")!;
        var ephemeral = context.GetOption<bool>("ephemeral", false);
        return context.Reply(text).SetEphemeral(ephemeral).ExecuteAsync();
    }

    return Task.CompletedTask;
}
```

> 💡 The flat-array overloads (`AddStringOption(name, desc, required, ...)`) still exist for retro-compat. Prefer the fluent style for new code.

### 5.2 Add choices

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("color")
        .WithDescription("Pick a color.")
        .StringOption("value", "The color.", o => o
            .WithRequired()
            .ThenChoice("Red", "red")
            .ThenChoice("Green", "green")
            .ThenChoice("Blue", "blue")));
```

For dynamic suggestions instead of a fixed list, enable autocomplete on the option and register an `IAutocompleteHandler`:

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("search")
        .WithDescription("Search something.")
        .StringOption("query", "Search term.", o => o
            .WithRequired()
            .WithAutocomplete()));
```

```csharp
public class MyAutocompleteHandler : IAutocompleteHandler
{
    public Task HandleAsync(IAutocompleteContext context, IServiceProvider services)
    {
        if (context.Name != "search") return Task.CompletedTask;

        var partial = context.FocusedOption.Value?.ToString() ?? "";
        return context.ReplyWithChoices(
        [
            new() { Name = $"{partial} 1", Value = $"{partial}-1" },
            new() { Name = $"{partial} 2", Value = $"{partial}-2" },
        ]).ExecuteAsync();
    }
}
```

Register it with `.AddEventHandler<MyAutocompleteHandler>()`.

### 5.3 Build sub-commands and groups

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("music")
        .WithDescription("Music controls.")
        .SubCommand("play", "Play a song.", s => s
            .ThenStringOption("song", "Song name.", o => o.WithRequired()))
        .SubCommandGroup("queue", "Queue management.", g => g
            .ThenSubCommand("add", "Add a song.", s => s
                .ThenStringOption("song", "Song name.", o => o.WithRequired()))
            .ThenSubCommand("clear", "Empty the queue.")));
```

Inside the handler, route on `context.Name` + `context.SubcommandGroup` + `context.Subcommand`:

```csharp
public Task HandleAsync(ICommandContext context, IServiceProvider services)
{
    if (context.Name != "music") return Task.CompletedTask;

    return (context.SubcommandGroup, context.Subcommand) switch
    {
        (null, "play")      => HandlePlay(context),
        ("queue", "add")    => HandleQueueAdd(context),
        ("queue", "clear")  => HandleQueueClear(context),
        _                   => Task.CompletedTask,
    };
}
```

### 5.4 Register commands at runtime

#### At startup — `CommandsUpdateWindowOpened`

```csharp
client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddSlash(b => b.WithName("feedback").WithDescription("Open feedback modal."));

    var betaGuild = Snowflake.Parse("773618860875579422");
    session.OpenForGuild(betaGuild, overwrite: true)
        .AddSlash(b => b.WithName("beta-tool").WithDescription("Beta only."));

    return Task.CompletedTask;
};
```

> `overwrite: true` does a bulk PUT — Discord replaces every command in the scope (including attribute-discovered ones that share the scope, unless you also re-add them).
>
> `overwrite: false` does an upsert (POST new, PATCH changed, no-op equal), never deletes.

#### After startup — `IGuildCommandUpdateFactory`

Inject it anywhere with DI. Each call opens a fresh scope and you commit it explicitly with `ApplyAsync`:

```csharp
public class PremiumUnlocker
{
    private readonly IGuildCommandUpdateFactory _factory;

    public PremiumUnlocker(IGuildCommandUpdateFactory factory)
    {
        _factory = factory;
    }

    public Task UnlockAsync(Snowflake guildId)
    {
        return _factory.OpenForGuild(guildId, overwrite: false)
            .AddSlash(b => b
                .WithName("premium-stats")
                .WithDescription("Premium analytics."))
            .ApplyAsync();
    }
}
```

You can also queue a pre-built `ApplicationCommand`:

```csharp
session.OpenForGlobal(overwrite: false)
    .Add(prebuiltApplicationCommand);
```

### 5.5 Localize commands

Builder-built commands are **not** seen by `ICommandLocalizationProvider`. Set translations directly on the builder:

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("ban")
        .WithDescription("Ban a user.")
        .WithNameLocalizations(new()
        {
            ["pt-BR"] = "banir",
            ["es-ES"] = "banear",
        })
        .WithDescriptionLocalizations(new()
        {
            ["pt-BR"] = "Bane um usuário.",
            ["es-ES"] = "Banea a un usuario.",
        }));
```

`WithNameLocalizations` / `WithDescriptionLocalizations` are also available on every option and choice builder:

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("color")
        .WithDescription("Pick a color.")
        .StringOption("value", "The color.", o => o
            .WithRequired()
            .WithNameLocalizations(new() { ["pt-BR"] = "cor" })
            .ThenChoice("Red", "red", c => c
                .WithNameLocalizations(new() { ["pt-BR"] = "Vermelho" }))
            .ThenChoice("Blue", "blue", c => c
                .WithNameLocalizations(new() { ["pt-BR"] = "Azul" }))));
```

> 💡 If you mix a localization provider (for attribute commands) and inline builder localizations, the inline values always win on commands they target.

### 5.6 Control where the command is installed and used

```csharp
session.OpenForGlobal(overwrite: false)
    .AddSlash(b => b
        .WithName("ping")
        .WithDescription("Ping anywhere.")
        .WithIntegrationTypes(
            ApplicationIntegrationType.GuildInstall,
            ApplicationIntegrationType.UserInstall)
        .WithContexts(
            InteractionContextType.Guild,
            InteractionContextType.BotDm,
            InteractionContextType.PrivateChannel));
```

- `WithIntegrationTypes` — where the command can be **installed** (guild bot, user install, or both).
- `WithContexts` — where the command can be **used** (guild channel, the bot's DM, private channels / group DMs).

### 5.7 Activate an `[OnDemand]` command in a guild

Commands declared with `[OnDemand]` (see [Slash Commands → §5.10](Slash-Commands#510-keep-a-command-out-of-the-global-auto-register)) live in the registry but skip the global auto-register. Pull them into a guild scope via `AddFromCatalog`:

```csharp
public class PremiumActivator
{
    private readonly IGuildCommandUpdateFactory _factory;

    public PremiumActivator(IGuildCommandUpdateFactory factory)
    {
        _factory = factory;
    }

    public Task ActivateAsync(Snowflake guildId)
    {
        return _factory.OpenForGuild(guildId, overwrite: false)
            .AddFromCatalog("premium-stats", ApplicationCommandType.ChatInput)
            .ApplyAsync();
    }
}
```

`AddFromCatalog` looks up the named command in the registry, validates it is flagged `[OnDemand]`, and queues it for the current scope. The handler bound to it (via `SlashCommandHandler` + `[SlashCommand]`) is reused — you don't need to re-implement the logic in `IApplicationCommandHandler`.

### 5.8 Remove an auto-registered command from a scope

When auto-discovery adds a command you don't want in a specific scope, drop it before the commit:

```csharp
client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .Remove("legacy-cmd", ApplicationCommandType.ChatInput);

    return Task.CompletedTask;
};
```

`Remove` is a no-op if the command isn't queued. Useful when you want to keep the handler class around but temporarily hide the command from Discord.

### 5.9 Mix attribute and builder commands in the same app

Both paths share the same `CommandsUpdateWindowOpened` session. The auto-register module runs first (populates auto-discovered `[SlashCommand]` commands into the global and per-guild scopes), then your event handler runs (adds extra commands or removes some). The SDK flushes the union to Discord in one PUT per scope.

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithSlashCommands(typeof(Program).Assembly)  // attribute path
    .AddEventHandler<MyExtraCommandHandler>()      // your IApplicationCommandHandler for builder commands
    .Build();

client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddSlash(b => b.WithName("dynamic").WithDescription("Built at startup."));

    return Task.CompletedTask;
};
```

At runtime, the internal dispatcher receives every interaction. It looks the name up in the registry; if found, it calls the attribute-bound method. If not (your builder commands have no attribute), it returns silently, and your `MyExtraCommandHandler.HandleAsync` is invoked instead.

---

## 6. Configuration reference

### `SlashCommandBuilder` methods

| Method | Purpose |
|---|---|
| `WithName(string)` | Command name (1–32 chars, lowercase). |
| `WithDescription(string)` | Description (1–100 chars). |
| `WithType(ApplicationCommandType)` | Almost always `ChatInput`. |
| `WithDefaultMemberPermissions(string)` | Permission bitfield required to invoke. |
| `WithDmPermission(bool)` | Allow in DMs (legacy — prefer `WithContexts`). |
| `WithNsfw(bool)` | Mark age-restricted. |
| `WithIntegrationTypes(params ApplicationIntegrationType[])` | Install scope. |
| `WithContexts(params InteractionContextType[])` | Usage scope. |
| `WithNameLocalizations(Dictionary<string,string>)` | Translations for the name. |
| `WithDescriptionLocalizations(Dictionary<string,string>)` | Translations for the description. |
| `StringOption / IntegerOption / NumberOption / ...` | Fluent option builders (one per option type). |
| `SubCommand(name, desc, configure)` | Add a sub-command. |
| `SubCommandGroup(name, desc, configure)` | Add a sub-command group. |
| `Build()` | Produces the `ApplicationCommand` payload. |

### `ICommandUpdateScopeBuilder` (session/factory scope) methods

| Method | Purpose |
|---|---|
| `AddSlash(Func<SlashCommandBuilder, SlashCommandBuilder>)` | Queue a slash command. |
| `AddContextMenu(ContextMenuType, Func<ContextMenuBuilder, ContextMenuBuilder>)` | Queue a context menu command. |
| `Add(ApplicationCommand)` | Queue a pre-built payload. |
| `AddFromCatalog(string name, ApplicationCommandType type)` | Pull an `[OnDemand]` command from the registry. |
| `Remove(string name, ApplicationCommandType type)` | Drop a queued command (no-op if absent). |

### `overwrite` semantics

| Mode | HTTP | Effect |
|---|---|---|
| `overwrite: true` | bulk PUT | Discord replaces **every** command in the scope. Anything not queued is deleted. |
| `overwrite: false` | upsert | POST new, PATCH changed, no-op equal. Never deletes. |

---

## 7. Extension points

| Member | Where defined | When invoked |
|---|---|---|
| `CommandsUpdateWindowOpened` | `IDiscordClient` | Once at startup, after the gateway is ready, before commands are pushed. Open scopes and queue commands. |
| `IGuildCommandUpdateFactory` | Injected via DI | After startup, whenever you need to mutate commands (e.g. payment unlock, admin tool). |
| `ICommandUpdateSession` | Passed into the startup event | Memoized scopes — re-opening the same target returns the same scope. |
| `IApplicationCommandHandler` | Class you implement and register via `.AddEventHandler<T>()` | Every `InteractionType.ApplicationCommand` interaction. |
| `IAutocompleteHandler` | Class you implement and register via `.AddEventHandler<T>()` | Every `InteractionType.ApplicationCommandAutocomplete` interaction. |

---

## 8. Troubleshooting / FAQ

**My builder-registered command runs in Discord but my handler is never called.**
You probably forgot to register `IApplicationCommandHandler`. Add `.AddEventHandler<YourHandler>()` to the client builder. Without it, the gateway delivers the interaction but no user code receives it.

**`overwrite: true` deleted commands I didn't expect.**
`overwrite: true` performs a bulk PUT — Discord replaces every command in the scope. If your attribute auto-register module added 5 commands into the same scope and you then `OpenForGlobal(overwrite: true).AddSlash(...)`, the auto-registered 5 are kept (same scope accumulates) but anything not queued in this window is dropped. Use `overwrite: false` for an upsert that preserves untouched commands.

**`AddFromCatalog` throws "command not found".**
The command isn't in the registry, or it isn't flagged `[OnDemand]`. Catalog lookups are restricted to on-demand commands — see [Slash Commands → §5.10](Slash-Commands#510-keep-a-command-out-of-the-global-auto-register).

**My switch handler runs for commands that aren't mine.**
The dispatch is global: every command interaction fans out to every registered `IApplicationCommandHandler`. Filter by `context.Name` and return `Task.CompletedTask` for names you don't own.

**Autocomplete suggestions don't appear.**
Three things must align: the option declares `.WithAutocomplete()` (or `.WithAutocomplete(true)`), an `IAutocompleteHandler` is registered, and the handler returns within 3 seconds.

**The localization provider I registered isn't translating my builder command.**
The provider only sees attribute-discovered commands. Use `.WithNameLocalizations(...)` / `.WithDescriptionLocalizations(...)` inline on the builder instead — see [§5.5](#55-localize-commands).

**I want to share an option list between attribute and builder commands.**
You can't directly — they're two registration paths. Extract a method that takes a `SlashCommandBuilder` and applies options, then call it from inside `AddSlash(b => ApplyMyOptions(b))`. The attribute side reuses options via repeating `[SlashOption]`.

**Re-opening a scope at runtime gives me a different scope than at startup.**
Yes — `ICommandUpdateSession` (startup) memoizes scopes per target, but `IGuildCommandUpdateFactory` (runtime) returns a fresh scope every call. Runtime scopes commit individually via `ApplyAsync()`.

---

## 9. How it works behind the scenes

The SDK opens a `CommandsUpdateWindow` once the gateway is ready. Inside it lives a single `ICommandUpdateSession` instance handed to:

1. The internal `CommandAutoRegisterModule` (populates auto-discovered `[SlashCommand]` commands).
2. Your `CommandsUpdateWindowOpened` handler.

Both push commands into the **same** session. Opening `OpenForGlobal` (or `OpenForGuild` for the same guild id) twice returns the **same** `ICommandUpdateScopeBuilder` — that's why your `Remove(...)` and `AddSlash(...)` calls compose with what auto-register already queued.

When the window closes, the SDK flushes:

- Global scope → one PUT to `applications/{app}/commands` (mode determined by last write — last `overwrite` wins).
- One PUT per guild scope to `applications/{app}/guilds/{guild}/commands`.

If a localization provider is registered, every command attribute-discovered is passed through it before being sent. Builder commands are sent verbatim.

At runtime, the internal `SlashCommandDispatcher` is itself an `IApplicationCommandHandler`. It registers first in the pipeline and dispatches to the registry. If the command name isn't in the registry, it returns silently — and the framework continues to the next registered `IApplicationCommandHandler`, which is yours. That's why both paths coexist without conflict.

`IGuildCommandUpdateFactory.OpenForGuild(...)` and `OpenForGlobal(...)` skip the session entirely. Each call opens an independent scope and the explicit `ApplyAsync()` triggers a one-shot PUT to Discord.

---

## 10. See also

- [Slash Commands](Slash-Commands) — the attribute path (auto-discovery + `SlashCommandHandler` classes).
- [Context Menu Commands](Context-Menu-Commands) — `@user` and `message` action commands.
- [Home](Home) — wiki index.
