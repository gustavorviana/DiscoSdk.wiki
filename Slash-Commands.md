# Slash Commands

End-to-end guide for defining, configuring and registering slash commands with DiscoSdk.

## Table of contents

- [1. Quick start](#1-quick-start)
- [2. Options](#2-options)
- [3. Choices](#3-choices)
- [4. Sub-commands and groups](#4-sub-commands-and-groups)
- [5. Guild-scoping](#5-guild-scoping)
- [6. Service injection](#6-service-injection)
- [7. Autocomplete](#7-autocomplete)
- [8. Localization](#8-localization)
- [9. Registration](#9-registration)
- [10. Installation and use contexts](#10-installation-and-use-contexts)
- [11. On-demand commands](#11-on-demand-commands)
- [12. How it works behind the scenes](#12-how-it-works-behind-the-scenes)

---

## 1. Quick start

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

## 2. Options

Options are declared with `[SlashOption(type, name, description, required)]` on the handler method. The user value is read at runtime via `context.GetOption<T>("name")`.

### String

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

### Integer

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

### Number (double)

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

### Boolean

```csharp
[SlashCommand("toggle", "Toggle a flag.")]
[SlashOption(SlashCommandOptionType.Boolean, "enabled", "Turn it on.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var enabled = context.GetOption<bool>("enabled");
    return context.Reply(enabled ? "on" : "off").ExecuteAsync();
}
```

### Channel

```csharp
[SlashCommand("here", "Show the picked channel.")]
[SlashOption(SlashCommandOptionType.Channel, "channel", "Pick a channel.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var channel = context.GetOption<IChannel>("channel");
    return context.Reply($"You picked <#{channel!.Id}>").ExecuteAsync();
}
```

### Role

```csharp
[SlashCommand("rolepick", "Show the picked role.")]
[SlashOption(SlashCommandOptionType.Role, "role", "Pick a role.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var role = context.GetOption<IRole>("role");
    return context.Reply($"You picked **{role!.Name}**").ExecuteAsync();
}
```

### User

```csharp
[SlashCommand("whois", "Show info about a user.")]
[SlashOption(SlashCommandOptionType.User, "target", "Pick a user.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var user = context.GetOption<IUser>("target");
    return context.Reply($"{user!.Username}").ExecuteAsync();
}
```

### Mentionable (user or role)

```csharp
[SlashCommand("mention", "Mention something.")]
[SlashOption(SlashCommandOptionType.Mentionable, "who", "User or role.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    // Returned object resolves to IUser or IRole at runtime — inspect as needed.
    return context.Reply("mentioned").ExecuteAsync();
}
```

### Attachment

```csharp
[SlashCommand("upload", "Receive a file.")]
[SlashOption(SlashCommandOptionType.Attachment, "file", "Upload a file.", required: true)]
protected Task OnExecuteAsync(ICommandContext context)
{
    var file = context.GetOption<IAttachment>("file");
    return context.Reply($"Got `{file!.Filename}` ({file.Size} bytes)").ExecuteAsync();
}
```

> Available properties on `[SlashOption]`: `Required`, `MinValue`, `MaxValue` (Integer / Number), `MinLength`, `MaxLength` (String), `ChannelTypes` (Channel), `AutocompleteType` (see [Autocomplete](#7-autocomplete)).

---

## 3. Choices

### Manual list with `[Choice]`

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

### From enum with `[EnumChoices<T>]`

Real example from TomoriBot:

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

`ExceptValues` skips the listed enum members. The choice value is the enum name as a string — read it back with `context.GetOption<TEnum>("status")` (the SDK parses it for you).

---

## 4. Sub-commands and groups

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

Add a `[SubCommandGroup]` between the command and the sub-command to nest further:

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

---

## 5. Guild-scoping

```csharp
[SlashCommand("admin", "Admin tools.", GuildIds = ["773618860875579422"])]
protected Task OnExecuteAsync(ICommandContext context)
    => context.Reply("hello admin").ExecuteAsync();
```

The command is registered only in the listed guilds and appears nowhere else.

---

## 6. Service injection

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

---

## 7. Autocomplete

### 7a. Inline autocomplete on the same class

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

`[AutocompleteHandler]` also exposes `Subcommand` and `SubcommandGroup` properties for grouped commands:

```csharp
[AutocompleteHandler("music", "song", SubcommandGroup = "queue", Subcommand = "add")]
protected Task SongAutocompleteAsync(IAutocompleteContext context)
{
    var partial = context.FocusedOption.Value as string ?? "";
    // ... build choices ...
    return context.ReplyWithChoices([]).ExecuteAsync();
}
```

### 7b. Dedicated, reusable autocomplete class

Inherit `SlashCommandHandler` **and** implement `IAutocomplete`, then point one or more `[SlashOption]` declarations at it via `AutocompleteType`. Both are required: `SlashCommandHandler` wires DI/context, `IAutocomplete` carries the suggestion method.

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;
using DiscoSdk.Models.Commands;
using DiscoSdk.Models.Enums;

public class OnlineStatusAutocomplete : SlashCommandHandler, IAutocomplete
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

Reuse it across any number of options:

```csharp
[SlashCommand("presence", "Set presence.")]
[SlashOption(SlashCommandOptionType.String, "primary", "Primary status.", required: true,
    AutocompleteType = typeof(OnlineStatusAutocomplete))]
[SlashOption(SlashCommandOptionType.String, "fallback", "Fallback status.", required: false,
    AutocompleteType = typeof(OnlineStatusAutocomplete))]
protected Task OnExecuteAsync(ICommandContext context) => Task.CompletedTask;
```

Same class, two options — point a second (or third, fourth) `AutocompleteType` at it whenever the suggestion logic is identical.

---

## 8. Localization

Slash commands have **two registration paths** in DiscoSdk, and each has its own localization style:

| If you defined the command with… | …localize it via |
|---|---|
| `[SlashCommand]` attribute (auto-discovered) | A **localization provider** registered once in your `Program.cs`. |
| `SlashCommandBuilder` (declarative, inside `CommandsUpdateWindowOpened` or `IGuildCommandUpdateFactory`) | Builder methods like `WithNameLocalizations(...)` right where you build the command. |

Manual builder localizations always win over the provider when both target the same field.

### 8a. Attribute-discovered commands → use the provider

If your command comes from `[SlashCommand]`, the only way to translate it is through an `ICommandLocalizationProvider`. The SDK calls the provider once per command at registration time and stitches the translations into the payload Discord receives.

Build the provider, hand it to `DiscordClientBuilder.WithCommandLocalization(...)`, and you're done — every auto-discovered command flows through it:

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
    .WithSlashCommands(typeof(Program).Assembly)   // scans [SlashCommand] handlers
    .WithCommandLocalization(provider)              // plugs the provider into the pipeline
    .Build();
```

Inside `ForLocale`, the fluent tree is **EF-style**:

- `.Option(name)` adds a top-level sibling at the command root.
- `.ThenOption(name)` descends into a child option (use inside sub-commands or groups).
- `.ThenChoice(name, localizedName)` adds a choice to the focused option; chain another `.ThenChoice(...)` to add a sibling.
- `.ThenEnumChoice<TEnum>(x => x.For(value, "..."))` translates the choices generated by `[EnumChoices<TEnum>]` in one block.

#### Translating `[EnumChoices<T>]` choices

When the option uses `[EnumChoices<OnlineStatus>]`, the generated choice keys are the enum member names (`Online`, `Idle`, `DoNotDisturb`). `ThenEnumChoice<TEnum>` is sugar that produces one entry per value with the correct key:

```csharp
// Program.cs — same provider instance, before Build()
provider.DefineCommand("presence", b => b
    .ForLocale("pt-BR", t => t
        .Option("status")
            .ThenEnumChoice<OnlineStatus>(x => x
                .For(OnlineStatus.Online, "Online")
                .For(OnlineStatus.Idle, "Ausente")
                .For(OnlineStatus.DoNotDisturb, "Não perturbe"))));
```

Equivalent to writing three `.ThenChoice("Online", "Online")` / `.ThenChoice("Idle", "Ausente")` / `.ThenChoice("DoNotDisturb", "Não perturbe")` calls manually, but the compiler enforces that you only pass valid enum values.

#### Sub-commands and groups

`SubCommandGroup` and `ThenSubCommand` are aliases that read naturally for nested trees:

```csharp
// Program.cs — same provider instance, before Build()
provider.DefineCommand("music", b => b
    .ForLocale("pt-BR", t => t
        .SubCommandGroup("queue", g => g
            .WithName("fila")
            .ThenSubCommand("add").WithName("adicionar")
            .ThenSubCommand("clear").WithName("limpar"))));
```

#### Per-guild overrides

`DefineCommandForGuild` registers a translation tree scoped to one guild — it takes precedence over the global tree for that guild only. Call it on the same provider instance, in the same `Program.cs`:

```csharp
// Program.cs — same provider instance, before Build()
provider.DefineCommandForGuild(Snowflake.Parse("773618860875579422"), "ban", b => b
    .ForLocale("pt-BR", t => t
        .WithName("banimento")
        .WithDescription("Aplica um banimento.")));
```

By default the provider falls back to the global table for guilds without a specific entry. Pass `strict: true` to the constructor to disable fallback:

```csharp
// Program.cs
var provider = new InMemoryCommandLocalizationProvider(strict: true);
// guild lookups with no per-guild entry now return null instead of falling back
```

> ⚠️ **Note:** `WithCommandLocalization` only feeds the slash pipeline. For context menu commands, see [Context-Menu-Commands](Context-Menu-Commands).

### 8b. Builder-built commands → localize on the builder

This path only applies if you're constructing commands with `SlashCommandBuilder` — typically inside a `CommandsUpdateWindowOpened` handler at startup, or via `IGuildCommandUpdateFactory` at runtime. The provider does **not** see these commands; you set the translations directly on the builder where the command is defined.

The event signature is `Func<IDiscordClient, ICommandUpdateSession, Task>`, so the lambda receives the session you open scopes on:

```csharp
// Program.cs — after Build(), inside a CommandsUpdateWindowOpened handler
client.CommandsUpdateWindowOpened += (sender, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddSlash(b => b
            .WithName("ban")
            .WithDescription("Ban a user.")
            .WithNameLocalizations(new() { ["pt-BR"] = "banir", ["es-ES"] = "banear" })
            .WithDescriptionLocalizations(new()
            {
                ["pt-BR"] = "Bane um usuário.",
                ["es-ES"] = "Banea a un usuario.",
            }));

    return Task.CompletedTask;
};
```

`WithNameLocalizations` / `WithDescriptionLocalizations` are also available on every option builder and choice builder, so you can localize at any depth. Use the EF-style `StringOption(name, description, configure)` / `ThenChoice(name, value, configure)` overloads:

```csharp
// Program.cs — inside the same handler
client.CommandsUpdateWindowOpened += (sender, session) =>
{
    session.OpenForGlobal(overwrite: true)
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

    return Task.CompletedTask;
};
```

> 💡 **Dica:** if you mix both paths — a provider for the `[SlashCommand]` catalog and explicit `WithNameLocalizations` on a builder-built command — the manual builder values always win over anything the provider supplies for the same field.

---

## 9. Registration

### 9a. Automatic (recommended)

One line on the builder scans the assembly and auto-registers everything decorated with `[SlashCommand]`:

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithSlashCommands(typeof(Program).Assembly)
    .Build();
```

Commands without `GuildIds` register globally. Commands with `GuildIds` register only in those guilds.

### 9b. Manual / declarative

Subscribe to `CommandsUpdateWindowOpened` to add commands at startup — the SDK gives you a shared `ICommandUpdateSession` you can open scopes on:

```csharp
client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddSlash(b => b
            .WithName("feedback")
            .WithDescription("Open feedback modal."));

    var betaGuild = Snowflake.Parse("773618860875579422");
    session.OpenForGuild(betaGuild, overwrite: true)
        .AddSlash(b => b
            .WithName("sdk-test-button")
            .WithDescription("Test button send and receive in message."));

    return Task.CompletedTask;
};
```

> `overwrite: true` does a bulk PUT — Discord replaces every command in the scope.
> `overwrite: false` does an upsert (POST new, PATCH changed, no-op equal), never deletes.

At runtime — for example inside an event handler after a payment completes — inject `IGuildCommandUpdateFactory`:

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
session.OpenForGlobal(overwrite: true)
    .Add(prebuiltApplicationCommand);
```

---

## 10. Installation and use contexts

`WithIntegrationTypes` controls where the command can be **installed** (guild bot, user install, or both):

```csharp
session.OpenForGlobal(overwrite: true)
    .AddSlash(b => b
        .WithName("ping")
        .WithDescription("Ping anywhere.")
        .WithIntegrationTypes(
            ApplicationIntegrationType.GuildInstall,
            ApplicationIntegrationType.UserInstall));
```

`WithContexts` controls where the command can be **used** (guild channel, the bot's DM, or arbitrary private channels / group DMs):

```csharp
session.OpenForGlobal(overwrite: true)
    .AddSlash(b => b
        .WithName("dm-only")
        .WithDescription("Usable in DMs only.")
        .WithContexts(InteractionContextType.BotDm, InteractionContextType.PrivateChannel));
```

`InteractionContextType` values: `Guild`, `BotDm`, `PrivateChannel`.
`ApplicationIntegrationType` values: `GuildInstall`, `UserInstall`.

---

## 11. On-demand commands

`[OnDemand]` keeps a slash command in the catalog but **skips the global auto-register**. You activate it per-guild at runtime:

```csharp
public class PremiumStatsHandler : SlashCommandHandler
{
    [SlashCommand("premium-stats", "Premium analytics.")]
    [OnDemand]
    protected Task OnExecuteAsync(ICommandContext context)
        => context.Reply("premium data here").ExecuteAsync();
}
```

Activate it from anywhere with DI:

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

Combined with `GuildIds`, the command still auto-registers in the listed guilds and stays catalog-available for any other guild:

```csharp
[SlashCommand("beta", "Beta tools.", GuildIds = ["773618860875579422"])]
[OnDemand]
protected Task OnExecuteAsync(ICommandContext context) => Task.CompletedTask;
```

What `[OnDemand]` always blocks is the **global** auto-register.

---

## 12. How it works behind the scenes

`WithSlashCommands` runs an assembly scan that builds a frozen `CommandRegistry`. At runtime the slash dispatcher routes each interaction to the matching `[SlashCommand]` method (or `[SubCommand]` / `[SubCommandGroup]` leaf) by name lookup, then resolves arguments, services and contexts before invoking your handler.
