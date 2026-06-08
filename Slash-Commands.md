# Slash Commands

> Define `/`-prefixed application commands, scan them at startup, and route every interaction Discord sends to a strongly-typed handler — with options, choices, autocomplete, localization, sub-commands and per-guild scoping.

> 💡 **Two ways to define commands.** This page covers the **attribute path** (`[SlashCommand]` on a `SlashCommandHandler` class, auto-discovered at startup). If you want to build commands programmatically with `SlashCommandBuilder` and route their interactions through an `IApplicationCommandHandler` switch, see [Manual Command Handling](Manual-Command-Handling). Both paths can run side-by-side in the same app.

## Table of contents

- [1. When to use](#1-when-to-use)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick start](#3-quick-start)
- [4. Core concepts](#4-core-concepts)
- [5. How-to recipes](#5-how-to-recipes)
  - [5.1 Accept arguments from users](#51-accept-arguments-from-users)
  - [5.2 Restrict input to a list of choices](#52-restrict-input-to-a-list-of-choices)
  - [5.3 Group related commands](#53-group-related-commands)
  - [5.4 Restrict a command to specific guilds](#54-restrict-a-command-to-specific-guilds)
  - [5.5 Inject services into a handler](#55-inject-services-into-a-handler)
  - [5.6 Suggest values as the user types](#56-suggest-values-as-the-user-types)
  - [5.7 Translate names and descriptions](#57-translate-names-and-descriptions)
  - [5.8 Register commands at startup](#58-register-commands-at-startup)
  - [5.9 Control where the command is installed and used](#59-control-where-the-command-is-installed-and-used)
  - [5.10 Keep a command out of the global auto-register](#510-keep-a-command-out-of-the-global-auto-register)
- [6. Configuration reference](#6-configuration-reference)
- [7. Extension points](#7-extension-points)
- [8. Troubleshooting / FAQ](#8-troubleshooting--faq)
- [9. How it works behind the scenes](#9-how-it-works-behind-the-scenes)
- [10. See also](#10-see-also)

---

## 1. When to use

**Use slash commands when** you want users to invoke your bot from Discord's autocomplete UI with typed arguments — e.g. `/ban user:@x reason:spam`. Slash commands are surfaced by Discord (no chat parsing), validated client-side, and support autocomplete, localization, permission gating and per-guild scoping out of the box.

**Don't use slash commands when** you need a context-menu action on a message or user — use [Context Menu Commands](Context-Menu-Commands). For free-form text triggers, listen to `MessageCreate` directly.

---

## 2. Prerequisites

- DiscoSdk added to the project (the SDK targets .NET 8+).
- A bot token with `applications.commands` scope on the OAuth invite URL.
- For commands that need member/channel context: the matching gateway intents (`DiscordIntent.Guilds`, `DiscordIntent.GuildMessages`, etc.).
- For per-guild service injection (`[FromServices]`): a registered DI container — the same `IServiceCollection` you pass to `DiscordClientBuilder`.

---

## 3. Quick start

Minimum viable handler:

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;

public class PingCommandHandler : SlashCommandHandler
{
    [SlashCommand("ping", "Replies with pong.")]
    protected Task OnExecuteAsync(ICommandContext context)
    {
        return context.Reply("pong").SetEphemeral().ExecuteAsync();
    }
}
```

Wire it up on the client builder:

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithSlashCommands(typeof(Program).Assembly)
    .Build();
```

`WithSlashCommands` scans the assembly, every `[SlashCommand]` is discovered and auto-registered on startup.

---

## 4. Core concepts

- **Handler class** — inherits `SlashCommandHandler`. One class can host multiple commands and their autocomplete methods.
- **`[SlashCommand]`** — marks the method that runs when the command is invoked. The first string is the command name, the second is the description Discord shows.
- **`[SlashOption]`** — declares a typed input shown in Discord's UI. Read at runtime via `context.GetOption<T>("name")`.
- **`ICommandContext`** — the per-invocation context: who invoked it, where, with which options, plus the reply builder.
- **Catalog vs. session** — the `CommandRegistry` is the static catalog built at startup. An `ICommandUpdateSession` is a runtime mutation scope (`OpenForGlobal` / `OpenForGuild`) used for manual registration.

---

## 5. How-to recipes

### 5.1 Accept arguments from users

Options are declared with `[SlashOption(type, name, description, required)]` on the handler method. The user value is read at runtime via `context.GetOption<T>("name")`.

#### String

```csharp
[SlashCommand("echo", "Echo a message.")]
[SlashOption(SlashCommandOptionType.String, "text", "What to echo.", required: true,
    MinLength = 1, MaxLength = 200)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var text = context.GetOption<string>("text");
    return context.Reply(text!).ExecuteAsync();
}
```

#### Integer

```csharp
[SlashCommand("roll", "Roll a die.")]
[SlashOption(SlashCommandOptionType.Integer, "sides", "How many sides.", required: false,
    MinValue = 2, MaxValue = 1000)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var sides = context.GetOption<long>("sides", 6);
    return context.Reply($"{Random.Shared.NextInt64(1, sides + 1)}").ExecuteAsync();
}
```

#### Number (double)

```csharp
[SlashCommand("convert", "Convert kilograms to pounds.")]
[SlashOption(SlashCommandOptionType.Number, "kg", "Weight in kilograms.", required: true,
    MinValue = 0.0, MaxValue = 10000.0)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var kg = context.GetOption<double>("kg");
    return context.Reply($"{kg * 2.20462:F2} lb").ExecuteAsync();
}
```

#### Boolean

```csharp
[SlashCommand("toggle", "Toggle a flag.")]
[SlashOption(SlashCommandOptionType.Boolean, "enabled", "Turn it on.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var enabled = context.GetOption<bool>("enabled");
    return context.Reply(enabled ? "on" : "off").ExecuteAsync();
}
```

#### Channel, Role, User, Mentionable, Attachment

```csharp
[SlashCommand("here", "Show the picked channel.")]
[SlashOption(SlashCommandOptionType.Channel, "channel", "Pick a channel.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var channel = context.GetOption<IChannel>("channel");
    return context.Reply($"You picked <#{channel!.Id}>").ExecuteAsync();
}
```

Swap `SlashCommandOptionType.Channel` for `Role`, `User`, `Mentionable` or `Attachment` and read back with `IRole`, `IUser`, `IUser | IRole`, or `IAttachment`. For `Mentionable`, inspect the runtime type to know whether the user picked a role or a user.

### 5.2 Restrict input to a list of choices

#### Manual list with `[Choice]`

```csharp
[SlashCommand("color", "Pick a color.")]
[SlashOption(SlashCommandOptionType.String, "value", "The color.", required: true)]
[Choice("Red", "red", OptionName = "value")]
[Choice("Green", "green", OptionName = "value")]
[Choice("Blue", "blue", OptionName = "value")]
protected Task OnExecuteAsync(ICommandContext context)
{
    var value = context.GetOption<string>("value");
    return context.Reply($"You picked {value}").ExecuteAsync();
}
```

#### From an enum with `[EnumChoices<T>]`

```csharp
[SlashCommand("status", "Update bot status.")]
[SlashOption(SlashCommandOptionType.String, "status", "New bot status.", required: true)]
[EnumChoices<OnlineStatus>(OptionName = "status", ExceptValues = [OnlineStatus.Offline])]
protected async Task OnExecuteAsync(ICommandContext context)
{
    var status = context.GetOption<OnlineStatus>("status");
    // ...
}
```

`ExceptValues` skips listed enum members. The choice value is the enum name as a string — read back with `context.GetOption<TEnum>("status")` (the SDK parses it).

### 5.3 Group related commands

Both methods belong to the **same `[SlashCommand]`** name. The scanner merges them into one parent command with two sub-commands.

```csharp
public class NotifyCommandHandler : SlashCommandHandler
{
    [SlashCommand("notify", "Notification settings.")]
    [SubCommand("enable", "Enable notifications.")]
    protected Task EnableAsync(ICommandContext context)
        => context.Reply("notifications enabled").ExecuteAsync();

    [SlashCommand("notify", "Notification settings.")]
    [SubCommand("disable", "Disable notifications.")]
    protected Task DisableAsync(ICommandContext context)
        => context.Reply("notifications disabled").ExecuteAsync();
}
```

Add `[SubCommandGroup]` between the command and the sub-command to nest one level deeper:

```csharp
public class MusicCommandHandler : SlashCommandHandler
{
    [SlashCommand("music", "Music controls.")]
    [SubCommandGroup("queue", "Queue management.")]
    [SubCommand("add", "Add a song to the queue.")]
    [SlashOption(SlashCommandOptionType.String, "song", "Song name.", required: true)]
    protected Task QueueAddAsync(ICommandContext context)
        => context.Reply($"queued {context.GetOption<string>("song")}").ExecuteAsync();

    [SlashCommand("music", "Music controls.")]
    [SubCommandGroup("queue", "Queue management.")]
    [SubCommand("clear", "Empty the queue.")]
    protected Task QueueClearAsync(ICommandContext context)
        => context.Reply("queue cleared").ExecuteAsync();
}
```

Invoked as `/music queue add song:...` and `/music queue clear`.

### 5.4 Restrict a command to specific guilds

```csharp
[SlashCommand("admin", "Admin tools.", GuildIds = ["773618860875579422"])]
protected Task OnExecuteAsync(ICommandContext context)
    => context.Reply("hello admin").ExecuteAsync();
```

The command is registered only in the listed guilds and appears nowhere else.

### 5.5 Inject services into a handler

Use `[FromServices]` on an extra method parameter — the SDK resolves it from the DI container per invocation:

```csharp
public class WeatherCommandHandler : SlashCommandHandler
{
    [SlashCommand("weather", "Get the weather.")]
    [SlashOption(SlashCommandOptionType.String, "city", "City name.", required: true)]
    protected async Task OnExecuteAsync(
        ICommandContext context,
        [FromServices] IWeatherService weather)
    {
        var city = context.GetOption<string>("city")!;
        var temp = await weather.GetTemperatureAsync(city);
        await context.Reply($"{city}: {temp}°C").ExecuteAsync();
    }
}
```

The handler class itself is constructor-injectable too — register your services in the same `IServiceCollection` you pass into the builder.

### 5.6 Suggest values as the user types

#### Inline autocomplete on the same class

A second method on the handler, decorated with `[AutocompleteHandler(commandName, optionName)]`:

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;
using DiscoSdk.Models.Commands;

public class SearchCommandHandler : SlashCommandHandler
{
    [SlashCommand("search", "Search something.")]
    [SlashOption(SlashCommandOptionType.String, "query", "What to search for.", required: true,
        MinLength = 1, MaxLength = 100)]
    protected Task OnExecuteAsync(ICommandContext context)
    {
        var query = context.GetOption<string>("query");
        return context.Reply($"You selected: **{query}**").SetEphemeral().ExecuteAsync();
    }

    [AutocompleteHandler("search", "query")]
    protected Task QueryAutocompleteAsync(IAutocompleteContext context)
    {
        return context.ReplyWithChoices([
            new SlashCommandOptionChoice { Name = "example 1", Value = "example 1" },
            new SlashCommandOptionChoice { Name = "example 2", Value = "example 2" },
        ]).ExecuteAsync();
    }
}
```

For grouped commands, supply `SubcommandGroup` and `Subcommand`:

```csharp
[AutocompleteHandler("music", "song", SubcommandGroup = "queue", Subcommand = "add")]
protected Task SongAutocompleteAsync(IAutocompleteContext context)
{
    var partial = context.FocusedOption.Value as string ?? "";
    // ... build choices ...
    return context.ReplyWithChoices([]).ExecuteAsync();
}
```

#### Dedicated, reusable autocomplete class

Two valid shapes — pick whichever fits the class. Both work in parallel; the SDK detects the shape per type.

##### Shape 1 — `IAutocomplete` only (recommended for reusable suggesters)

Plain class implementing `IAutocomplete`. **No need to inherit anything** and **no need to register in DI**. The SDK builds it on demand via `ActivatorUtilities`, so constructor injection works against the host's service container — any DI-resolvable dependency gets injected.

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;
using DiscoSdk.Models.Commands;
using DiscoSdk.Models.Enums;

public class OnlineStatusAutocomplete : IAutocomplete
{
    public Task ExecuteAsync(IAutocompleteContext context)
    {
        var value = context.FocusedOption.Value?.ToString() ?? "";
        var matches = Enum.GetNames(typeof(OnlineStatus))
            .Where(x => x.Contains(value, StringComparison.OrdinalIgnoreCase))
            .Select(x => new SlashCommandOptionChoice { Name = x, Value = x });

        return context.ReplyWithChoices(matches).ExecuteAsync();
    }
}
```

Constructor injection:

```csharp
public class TagAutocomplete(ITagRepository tags) : IAutocomplete
{
    public Task ExecuteAsync(IAutocompleteContext context)
    {
        var partial = context.FocusedOption.Value?.ToString() ?? "";
        var hits = tags.Search(partial).Take(25)
            .Select(t => new SlashCommandOptionChoice { Name = t.Name, Value = t.Id.ToString() });
        return context.ReplyWithChoices(hits).ExecuteAsync();
    }
}
```

`ITagRepository` only needs to be registered in `IServiceCollection`; the autocomplete itself does not.

##### Shape 2 — `SlashCommandHandler` + `IAutocomplete` (legacy / shared with command class)

Useful when the autocomplete lives next to slash command methods on the same class, or when it needs the `SlashCommandHandler.Init` hook. The slash command scanner already registers the type as scoped in DI.

```csharp
public class StatusCommands : SlashCommandHandler, IAutocomplete
{
    [SlashCommand("status", "set status")]
    [SlashOption(SlashCommandOptionType.String, "value", "status value", required: true,
        AutoCompleteType = typeof(StatusCommands))]
    protected Task OnExecuteAsync(ICommandContext context) => Task.CompletedTask;

    public Task ExecuteAsync(IAutocompleteContext context) { /* ... */ }
}
```

##### Wiring

Both shapes point at the class via `AutoCompleteType`. The SDK picks the resolution path automatically.

```csharp
[SlashCommand("presence", "Set presence.")]
[SlashOption(SlashCommandOptionType.String, "primary", "Primary status.", required: true,
    AutoCompleteType = typeof(OnlineStatusAutocomplete))]
[SlashOption(SlashCommandOptionType.String, "fallback", "Fallback status.", required: false,
    AutoCompleteType = typeof(OnlineStatusAutocomplete))]
protected Task OnExecuteAsync(ICommandContext context) => Task.CompletedTask;
```

##### Resolution rules

1. The SDK first tries `IServiceProvider.GetService(autoCompleteType)`. If the host registered the class explicitly, that instance is used.
2. Otherwise the SDK calls `ActivatorUtilities.CreateInstance(IServiceProvider, autoCompleteType)`. Constructor parameters are resolved from DI; missing dependencies fail loudly with the standard `ActivatorUtilities` error.
3. When the resolved instance is a `SlashCommandHandler` subclass, `SlashCommandHandler.Init(service)` runs before `ExecuteAsync`. Pure-`IAutocomplete` classes skip it (there's no such hook).
4. Validation rejects types that are neither `SlashCommandHandler`-derived nor `IAutocomplete`-implementing with `InvalidOperationException` at startup scan time, not at first invocation.

### 5.7 Translate names and descriptions

Register an `InMemoryCommandLocalizationProvider` once in `Program.cs`. The SDK calls it during the startup window and stitches the translations into the payload Discord receives.

> 💡 If you build commands with `SlashCommandBuilder` instead of `[SlashCommand]`, you localize them inline on the builder — see [Manual Command Handling → Localize commands](Manual-Command-Handling#localize-commands). The provider only sees attribute-discovered commands.

```csharp
// Program.cs
using DiscoSdk.Commands.Localization;
using DiscoSdk.Hosting.Builders;
using DiscoSdk.Models.Enums;

var provider = new InMemoryCommandLocalizationProvider();

provider.DefineCommand("ban", b => b
    .ForLocale("pt-BR", t => t
        .WithName("banir")
        .WithDescription("Bane um usuário.")
        .Option("user").WithName("usuario").WithDescription("Quem banir.")
        .Option("reason").WithName("motivo").WithDescription("Por quê.")
            .ThenChoice("spam", "Spam")
            .ThenChoice("flood", "Flood"))
    .ForLocale("es-ES", t => t
        .WithName("banear")
        .WithDescription("Banea a un usuario.")));

var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithSlashCommands(typeof(Program).Assembly)
    .WithCommandLocalization(provider)
    .Build();
```

Inside `ForLocale`, the fluent tree is **EF-style**:

- `.Option(name)` — top-level sibling at the command root.
- `.ThenOption(name)` — descends into a child option (use inside sub-commands or groups).
- `.ThenChoice(name, localizedName)` — adds a choice; chain another `.ThenChoice(...)` for siblings.
- `.ThenEnumChoice<TEnum>(x => x.For(value, "..."))` — translates choices generated by `[EnumChoices<TEnum>]` in one block.

##### Translating `[EnumChoices<T>]` choices

When the option uses `[EnumChoices<OnlineStatus>]`, the generated choice keys are the enum member names. `ThenEnumChoice<TEnum>` produces one entry per value with the correct key:

```csharp
provider.DefineCommand("presence", b => b
    .ForLocale("pt-BR", t => t
        .Option("status")
            .ThenEnumChoice<OnlineStatus>(x => x
                .For(OnlineStatus.Online, "Online")
                .For(OnlineStatus.Idle, "Ausente")
                .For(OnlineStatus.DoNotDisturb, "Não perturbe"))));
```

##### Sub-commands and groups

```csharp
provider.DefineCommand("music", b => b
    .ForLocale("pt-BR", t => t
        .SubCommandGroup("queue", g => g
            .WithName("fila")
            .ThenSubCommand("add").WithName("adicionar")
            .ThenSubCommand("clear").WithName("limpar"))));
```

##### Per-guild overrides

`DefineCommandForGuild` registers a translation tree scoped to one guild — it takes precedence over the global tree for that guild only:

```csharp
provider.DefineCommandForGuild(Snowflake.Parse("773618860875579422"), "ban", b => b
    .ForLocale("pt-BR", t => t
        .WithName("banimento")
        .WithDescription("Aplica um banimento.")));
```

By default, the provider falls back to the global table for guilds without a specific entry. Pass `strict: true` to disable fallback:

```csharp
var provider = new InMemoryCommandLocalizationProvider(strict: true);
```

### 5.8 Register commands at startup

One line on the builder scans the assembly and auto-registers everything decorated with `[SlashCommand]`:

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithSlashCommands(typeof(Program).Assembly)
    .Build();
```

Commands without `GuildIds` register globally. Commands with `GuildIds` register only in those guilds.

That's all the attribute path needs — every `[SlashCommand]`-decorated method is discovered, registered with Discord, and dispatched to automatically.

> 💡 To add commands programmatically at startup or at runtime (e.g. after a payment unlock), see [Manual Command Handling → Register commands at runtime](Manual-Command-Handling#register-commands-at-runtime).

### 5.9 Control where the command is installed and used

`IntegrationTypes` controls where the command can be **installed** (guild bot, user install, or both):

```csharp
[SlashCommand("ping", "Ping anywhere.",
    IntegrationTypes =
    [
        ApplicationIntegrationType.GuildInstall,
        ApplicationIntegrationType.UserInstall,
    ])]
protected Task OnExecuteAsync(ICommandContext context)
    => context.Reply("pong").ExecuteAsync();
```

`Contexts` controls where the command can be **used** (guild channel, the bot's DM, or arbitrary private channels / group DMs):

```csharp
[SlashCommand("dm-only", "Usable in DMs only.",
    Contexts =
    [
        InteractionContextType.BotDm,
        InteractionContextType.PrivateChannel,
    ])]
protected Task OnExecuteAsync(ICommandContext context)
    => context.Reply("hi from DM").ExecuteAsync();
```

Both default to Discord's defaults when omitted. For a grouped command (sub-commands), set these on the parent `[SlashCommand]` — sub-command declarations of the same name inherit them.

### 5.10 Keep a command out of the global auto-register

`[OnDemand]` keeps a slash command in the catalog but **skips the global auto-register**. The handler stays bound; the command simply isn't pushed to Discord at startup.

```csharp
public class PremiumStatsHandler : SlashCommandHandler
{
    [SlashCommand("premium-stats", "Premium analytics.")]
    [OnDemand]
    protected Task OnExecuteAsync(ICommandContext context)
        => context.Reply("premium data here").ExecuteAsync();
}
```

Combined with `GuildIds`, the command still auto-registers in the listed guilds and stays catalog-available for any other guild. What `[OnDemand]` always blocks is the **global** auto-register.

To activate an `[OnDemand]` command in a guild at runtime (e.g. after a payment), pull it from the catalog via the manual path — see [Manual Command Handling → Activate an OnDemand command](Manual-Command-Handling#activate-an-ondemand-command-in-a-guild).

---

## 6. Configuration reference

### `[SlashOption]` attribute properties

| Property | Type | Applies to | Default | Description |
|---|---|---|---|---|
| `Required` | `bool` | All | `false` | Whether the option must be provided. |
| `MinValue` | `double` | Integer, Number | — | Minimum accepted numeric value. |
| `MaxValue` | `double` | Integer, Number | — | Maximum accepted numeric value. |
| `MinLength` | `int` | String | — | Minimum length (1–6000). |
| `MaxLength` | `int` | String | — | Maximum length (1–6000). |
| `ChannelTypes` | `ChannelType[]` | Channel | all | Restricts the channel picker to specific types. |
| `AutocompleteType` | `Type` | All | — | Points to a class implementing `IAutocomplete`. |

### `[SlashCommand]` attribute properties

| Property | Type | Default | Description |
|---|---|---|---|
| `GuildIds` | `string[]` | `[]` (global) | Guilds where this command is registered. |
| `IntegrationTypes` | `ApplicationIntegrationType[]` | `[]` (Discord default) | Where the command can be installed (`GuildInstall`, `UserInstall`). |
| `Contexts` | `InteractionContextType[]` | `[]` (Discord default) | Where the command can be used (`Guild`, `BotDm`, `PrivateChannel`). |

### Enum values reference

| Enum | Values |
|---|---|
| `InteractionContextType` | `Guild`, `BotDm`, `PrivateChannel` |
| `ApplicationIntegrationType` | `GuildInstall`, `UserInstall` |
| `ApplicationCommandType` | `ChatInput`, `User`, `Message` |
| `SlashCommandOptionType` | `SubCommand`, `SubCommandGroup`, `String`, `Integer`, `Boolean`, `User`, `Channel`, `Role`, `Mentionable`, `Number`, `Attachment` |

---

## 7. Extension points

| Member | Where defined | When invoked |
|---|---|---|
| `ICommandLocalizationProvider` | Passed to `WithCommandLocalization(...)` | Once per command at registration time, for every `[SlashCommand]`-discovered command. |
| `IAutocomplete` | Class you implement | Every keystroke in an option whose `AutocompleteType` points to it. |

> 💡 For runtime command mutations (`CommandsUpdateWindowOpened`, `IGuildCommandUpdateFactory`), see [Manual Command Handling → Extension points](Manual-Command-Handling#extension-points).

---

## 8. Troubleshooting / FAQ

**The command shows up in Discord but my handler is never called.**
Check that the bot was invited with the `applications.commands` scope. Without it, Discord registers the command but the gateway never delivers the interaction.

**My slash command isn't appearing in the slash menu.**
Global commands can take up to 1 hour to propagate. Use `GuildIds` during development for instant updates. If the command is decorated with `[OnDemand]`, it's intentionally skipped from global auto-register — see [Manual Command Handling → Activate an OnDemand command](Manual-Command-Handling#activate-an-ondemand-command-in-a-guild).

**Localization shows the original name in some clients.**
Discord only displays a localization when the user's client locale matches a key you provided. The original `[SlashCommand]` name is the fallback. If you're testing, make sure your Discord client is set to the locale you provided.

**`[FromServices]` parameter resolves to null.**
The service must be registered in the same `IServiceCollection` you passed to `DiscordClientBuilder`. If you have multiple containers, only the one wired into the builder is consulted.

**Autocomplete suggestions don't appear.**
Discord requires the response within 3 seconds. If your autocomplete method awaits a slow upstream call, return cached or partial matches first. Also: the focused option must declare `AutocompleteType` *or* a matching `[AutocompleteHandler]` must exist — both can't coexist for the same option.

**Sub-command and group names collide between handlers.**
The scanner merges by the `[SlashCommand]` name. If two handler classes declare the same `[SlashCommand("foo", ...)]` with different descriptions, the last one scanned wins. Keep the parent declaration consistent across all sub-commands of the same command.

---

## 9. How it works behind the scenes

`WithSlashCommands` runs an assembly scan that builds a frozen `CommandRegistry` — the catalog of every `[SlashCommand]`, `[SubCommand]`, `[SubCommandGroup]`, `[Choice]`, `[EnumChoices<T>]`, `[OnDemand]` and `[AutocompleteHandler]` encountered. The registry is immutable after build, so dispatch is allocation-free.

At startup, the SDK opens a `CommandsUpdateWindow` once the gateway is ready and:

1. Bulk-PUTs the global catalog to Discord (commands without `GuildIds` and not `[OnDemand]`).
2. Per-guild PUTs for each guild that has scoped commands.
3. If a localization provider is registered, every command is run through it before the payload is sent.

At runtime, the internal `SlashCommandDispatcher` (an `IApplicationCommandHandler` itself) receives every command interaction, looks the name up in the registry, resolves options into the right CLR types, resolves `[FromServices]` parameters from the DI container, builds the `ICommandContext`, then invokes your handler method. If the dispatcher doesn't find the name in the registry, it returns silently — leaving the door open for a user-registered `IApplicationCommandHandler` (the manual path) to pick up commands that were defined programmatically.

Autocomplete follows the same path but lands on the `[AutocompleteHandler]` method or `IAutocomplete.ExecuteAsync` implementation.

---

## 10. See also

- [Manual Command Handling](Manual-Command-Handling) — define commands with `SlashCommandBuilder` and route them via an `IApplicationCommandHandler`.
- [Context Menu Commands](Context-Menu-Commands) — `@user` and `message` action commands.
- [Home](Home) — wiki index.
