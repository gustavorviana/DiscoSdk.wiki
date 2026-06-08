# Guild Welcome Screen

Per-guild welcome-screen surface. Covers `/guilds/:id/welcome-screen*`.

Access via `IGuild.WelcomeScreen` (`IGuildWelcomeScreen`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `Get()` | `IRestAction<IWelcomeScreen>` | Deferred REST retrieving the welcome-screen configuration. |
| `Edit()` | `IEditWelcomeScreenAction` | Deferred fluent action that mutates the welcome screen. |

## Usage

```csharp
var screen = await guild.WelcomeScreen.Get().ExecuteAsync();
Console.WriteLine(screen.Description);

await guild.WelcomeScreen.Edit()
    .SetEnabled(true)
    .SetDescription("Welcome! Read #rules then introduce yourself in #intros.")
    .SetWelcomeChannels(new[]
    {
        new WelcomeChannel(rulesChannelId, "📜 Read the rules"),
        new WelcomeChannel(introsChannelId, "👋 Say hi"),
    })
    .WithReason("Refresh onboarding copy")
    .ExecuteAsync();
```

## Notes

- The welcome screen is the splash shown when a discoverable / community guild is opened by a new member from Discord's discovery surface.
- Only available on guilds with the `COMMUNITY` feature; Discord returns `404` otherwise.

## See also

- [Guild](Guild)
- [Guild Onboarding](Guild-Onboarding) — sibling onboarding flow.
- [Permissions](Permissions) — `ManageGuild` for `Edit`.
