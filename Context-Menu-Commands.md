# Context Menu Commands

User and Message context menu commands — the right-click entries that appear on a user card or a message.

## Table of contents

- [1. Quick start](#1-quick-start)
- [2. User vs Message: which base class to pick](#2-user-vs-message-which-base-class-to-pick)
- [3. The name allows spaces and mixed case](#3-the-name-allows-spaces-and-mixed-case)
- [4. Reading the target](#4-reading-the-target)
- [5. Guild-scoping](#5-guild-scoping)
- [6. Service injection](#6-service-injection)
- [7. Localization](#7-localization)
- [8. Registration](#8-registration)
- [9. On-demand](#9-on-demand)
- [10. How it works](#10-how-it-works)

---

## 1. Quick start

Minimum viable user context menu:

```csharp
using DiscoSdk.Commands;
using DiscoSdk.Contexts.Interactions;

public class WhoIsCommands : UserContextMenuHandler
{
    [ContextMenuCommand("Show User Info")]
    public Task ShowAsync(IUserCommandContext context)
    {
        return context
            .Reply($"User: **{context.TargetUser.DisplayName}**")
            .SetEphemeral()
            .ExecuteAsync();
    }
}
```

Wire it up on the client builder:

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithContextMenuCommands(typeof(Program).Assembly)
    .Build();
```

That's the whole loop — right-click any user, "Apps" -> "Show User Info" -> the handler runs.

---

## 2. User vs Message: which base class to pick

The attribute is identical for both variants; the scanner infers user vs message from the base class:

| Kind | Base class | Context type |
|---|---|---|
| Right-click a user | `UserContextMenuHandler` | `IUserCommandContext` |
| Right-click a message | `MessageContextMenuHandler` | `IMessageCommandContext` |

Use `[ContextMenuCommand("Display Name")]` on the method in both cases.

---

## 3. The name allows spaces and mixed case

Unlike slash command names, context menu names are user-facing labels — Discord allows spaces and mixed case, 1-32 characters:

```csharp
[ContextMenuCommand("Show User Info")]    // good — what users see
public Task ShowAsync(IUserCommandContext context) => Task.CompletedTask;

[ContextMenuCommand("ShowUserInfo")]      // legal but ugly
public Task ShowUglyAsync(IUserCommandContext context) => Task.CompletedTask;
```

Prefer the friendly spaced form because that string is the menu label end-users read.

---

## 4. Reading the target

### User context — `TargetUser` and `TargetMember`

Real example from TomoriBot:

```csharp
public class UserContextCommands : UserContextMenuHandler
{
    [ContextMenuCommand("Show User Info")]
    public async Task ShowUserInfoAsync(IUserCommandContext context)
    {
        var user = context.TargetUser;
        var member = context.TargetMember;

        var lines = new List<string>
        {
            $"**User:** {user.DisplayName} (`{user.Username}#{user.Discriminator}`)",
            $"**Bot:** {(user.Bot ? "Yes" : "No")}"
        };

        if (member != null)
        {
            if (!string.IsNullOrWhiteSpace(member.Nickname))
                lines.Add($"**Nickname:** {member.Nickname}");

            lines.Add($"**Guild:** {member.Guild.Name}");
        }

        await context
            .Reply(string.Join("\n", lines))
            .SetEphemeral()
            .ExecuteAsync();
    }
}
```

`TargetMember` is null when the command is invoked in a DM — `TargetUser` is always present.

### Message context — `TargetMessage`

```csharp
public class MessageContextCommands : MessageContextMenuHandler
{
    [ContextMenuCommand("Quote Message")]
    public Task QuoteAsync(IMessageCommandContext context)
    {
        var msg = context.TargetMessage;
        return context
            .Reply($"> {msg.Content}\n— {msg.Author.DisplayName}")
            .ExecuteAsync();
    }
}
```

---

## 5. Guild-scoping

```csharp
[ContextMenuCommand("DM User Ping", GuildIds = ["773618860875579422"])]
public Task PingUserAsync(IUserCommandContext context)
{
    var user = context.TargetUser;
    return context
        .Reply($"Test ping for **{user.DisplayName}** received.")
        .SetEphemeral()
        .ExecuteAsync();
}
```

Listed guilds get the command; everywhere else doesn't.

---

## 6. Service injection

The handler class is constructed from the DI container — declare dependencies on the constructor:

```csharp
public class ModerationContextCommands : UserContextMenuHandler
{
    private readonly IModerationService _moderation;

    public ModerationContextCommands(IModerationService moderation)
    {
        _moderation = moderation;
    }

    [ContextMenuCommand("Flag User")]
    public async Task FlagAsync(IUserCommandContext context)
    {
        await _moderation.FlagAsync(context.TargetUser.Id);
        await context.Reply("flagged").SetEphemeral().ExecuteAsync();
    }
}
```

Register `IModerationService` in the same `IServiceCollection` the builder uses, the same way you would for any other DI-managed class.

---

## 7. Localization

Context menu commands carry **only** a localized name on the wire — no description, no options. Like slash commands, DiscoSdk gives you two registration paths and each has its own localization style:

| If you defined the command with… | …localize it via |
|---|---|
| `[ContextMenuCommand]` attribute (auto-discovered) | A **localization provider** registered in your `Program.cs` service collection. |
| `ContextMenuBuilder` (declarative, inside `CommandsUpdateWindowOpened` or `IGuildCommandUpdateFactory`) | `WithNameLocalizations(...)` directly on the builder. |

Manual builder localizations always win over the provider when both target the same name.

### 7a. Attribute-discovered commands → use the provider

If your command comes from `[ContextMenuCommand]`, the only way to translate it is through an `IContextCommandLocalizationProvider`. Build the provider, register it as a singleton on the service collection you hand to the builder, and the SDK will resolve it from DI when registering commands.

`InMemoryContextCommandLocalizationProvider` exposes a flat `name-by-locale` overload — the name is the only field Discord exposes for context commands, so a fluent tree would be overkill:

```csharp
// Program.cs
using DiscoSdk.Commands.Localization;
using DiscoSdk.Hosting.Builders;
using Microsoft.Extensions.DependencyInjection;

var provider = new InMemoryContextCommandLocalizationProvider();

provider.RegisterCommand("Show User Info", new Dictionary<string, string>
{
    ["pt-BR"] = "Ver Informações do Usuário",
    ["es-ES"] = "Ver Información del Usuario",
});

// Same IServiceCollection you wire the builder against — register the provider as a singleton
// before Build(); the SDK resolves IContextCommandLocalizationProvider from DI.
services.AddSingleton<IContextCommandLocalizationProvider>(provider);

var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithContextMenuCommands(typeof(Program).Assembly)   // scans [ContextMenuCommand] handlers
    .Build();
```

> ⚠️ **Note:** `DiscordClientBuilder` has a `WithCommandLocalization(...)` for slash commands only. For context menus there's no builder-level shortcut — register the `IContextCommandLocalizationProvider` directly on the service collection.

#### Per-guild overrides

Call `RegisterCommand` with a `Snowflake` to scope a translation to one guild — it takes precedence over the global table for that guild only. Same provider instance, same `Program.cs`:

```csharp
// Program.cs — same provider instance, before the builder runs
provider.RegisterCommand(
    Snowflake.Parse("773618860875579422"),
    "Show User Info",
    new Dictionary<string, string>
    {
        ["pt-BR"] = "Detalhes do Membro",
    });
```

By default the provider falls back to the global table for guilds without a specific entry. Pass `strict: true` to the constructor to disable fallback:

```csharp
// Program.cs
var provider = new InMemoryContextCommandLocalizationProvider(strict: true);
// guild lookups with no per-guild entry now return null instead of falling back
```

### 7b. Builder-built commands → localize on the builder

This path only applies if you're constructing commands with `ContextMenuBuilder` — typically inside a `CommandsUpdateWindowOpened` handler at startup, or via `IGuildCommandUpdateFactory` at runtime. The provider does **not** see these commands; you set the translations directly on the builder where the command is defined.

The event signature is `Func<IDiscordClient, ICommandUpdateSession, Task>`, so the lambda receives the session you open scopes on:

```csharp
// Program.cs — after Build(), inside a CommandsUpdateWindowOpened handler
client.CommandsUpdateWindowOpened += (sender, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddContextMenu(ContextMenuType.User, b => b
            .WithName("Show User Info")
            .WithNameLocalizations(new()
            {
                ["pt-BR"] = "Ver Informações do Usuário",
                ["es-ES"] = "Ver Información del Usuario",
            }))
        .AddContextMenu(ContextMenuType.Message, b => b
            .WithName("Quote Message")
            .WithNameLocalizations(new()
            {
                ["pt-BR"] = "Citar Mensagem",
                ["es-ES"] = "Citar Mensaje",
            }));

    return Task.CompletedTask;
};
```

`ContextMenuBuilder` has no `WithDescriptionLocalizations` — context commands don't have descriptions, only a name.

> 💡 **Dica:** if you mix both paths — a provider for the `[ContextMenuCommand]` catalog and explicit `WithNameLocalizations` on a builder-built command — the manual builder values always win over anything the provider supplies for the same command name. See [Slash-Commands](Slash-Commands) for the slash-command equivalent.

---

## 8. Registration

### Automatic

```csharp
var client = DiscordClientBuilder.Create(token)
    .WithIntents(DiscordIntent.All)
    .WithContextMenuCommands(typeof(Program).Assembly)
    .Build();
```

Every `UserContextMenuHandler` / `MessageContextMenuHandler` subclass in the assembly is discovered and auto-registered. The scanner infers the type from the base class — you never pass `User` vs `Message` to the attribute.

### Manual / declarative

At startup, subscribe to `CommandsUpdateWindowOpened` and use `AddContextMenu(ContextMenuType type, ...)`:

```csharp
client.CommandsUpdateWindowOpened += (_, session) =>
{
    session.OpenForGlobal(overwrite: true)
        .AddContextMenu(ContextMenuType.User, b => b
            .WithName("Show User Info"))
        .AddContextMenu(ContextMenuType.Message, b => b
            .WithName("Quote Message"));

    return Task.CompletedTask;
};
```

At runtime, inject `IGuildCommandUpdateFactory`:

```csharp
public class GuildSetup
{
    private readonly IGuildCommandUpdateFactory _factory;

    public GuildSetup(IGuildCommandUpdateFactory factory)
    {
        _factory = factory;
    }

    public Task InstallAsync(Snowflake guildId)
    {
        return _factory.OpenForGuild(guildId, overwrite: false)
            .AddContextMenu(ContextMenuType.User, b => b
                .WithName("Show User Info"))
            .ApplyAsync();
    }
}
```

`ContextMenuType` values: `User`, `Message`. The builder is the same shape for both — the type only picks which Discord application command kind is produced.

---

## 9. On-demand

`[OnDemand]` works on context menu commands the same way as on slash commands: the scanner keeps it in the catalog, but the global auto-register skips it. Activate it per-guild at runtime:

```csharp
public class PremiumUserCommands : UserContextMenuHandler
{
    [ContextMenuCommand("Premium Tools")]
    [OnDemand]
    public Task ShowAsync(IUserCommandContext context)
        => context.Reply("premium tools").SetEphemeral().ExecuteAsync();
}
```

Pull it from the catalog when you want it active for a specific guild:

```csharp
await factory.OpenForGuild(guildId, overwrite: false)
    .AddFromCatalog("Premium Tools", ApplicationCommandType.User)
    .ApplyAsync();
```

Use `ApplicationCommandType.User` for `UserContextMenuHandler` commands and `ApplicationCommandType.Message` for `MessageContextMenuHandler` commands.

---

## 10. How it works

The scanner finds every concrete subclass of `UserContextMenuHandler` and `MessageContextMenuHandler`, reads each method's `[ContextMenuCommand]`, infers the Discord command type from the base class, and registers each method in the catalog. The context menu dispatcher routes incoming interactions to the matching method by name + type.
