# Guild Onboarding

Per-guild onboarding surface. Covers `/guilds/:id/onboarding*`.

Access via `IGuild.Onboarding` (`IGuildOnboardingSurface`).

> The surface name carries a `Surface` suffix because the data model `IGuildOnboarding` already occupies the unqualified name.

## Surface

| Member | Returns | Notes |
|---|---|---|
| `Get()` | `IRestAction<IGuildOnboarding>` | Deferred REST retrieving the current onboarding config. |
| `Edit()` | `IEditGuildOnboardingAction` | Deferred fluent action that overwrites onboarding (`PUT /onboarding`) without first fetching state. |

## Usage

### Read current state, then mutate

```csharp
var current = await guild.Onboarding.Get().ExecuteAsync();
Console.WriteLine($"Onboarding enabled={current.Enabled}, mode={current.Mode}");

await current.Modify()
    .SetEnabled(true)
    .ExecuteAsync();
```

### Overwrite (no read round-trip)

`Edit()` returns the same builder as `(await Get().ExecuteAsync()).Modify()` but skips the read. Use when the new config is independent of the current state.

```csharp
await guild.Onboarding.Edit()
    .SetEnabled(true)
    .SetMode(OnboardingMode.OnboardingDefault)
    .SetDefaultChannelIds(rulesChannelId, generalChannelId, helpChannelId)
    .AddPrompt(p => p
        .SetTitle("Pick your tribe")
        .SetType(OnboardingPromptType.MultipleChoice)
        .SetRequired(true)
        .AddOption(o => o
            .SetTitle("Devs")
            .SetDescription("Backend, infra, tooling")
            .AddChannel(generalChannelId)
            .AddRole(devsRoleId)
            .SetUnicodeEmoji("🛠️"))
        .AddOption(o => o
            .SetTitle("Artists")
            .AddRole(artistsRoleId)
            .SetCustomEmoji(paletteEmojiId)))
    .WithReason("Quarterly onboarding refresh")
    .ExecuteAsync();
```

For imperative composition reuse the standalone `OnboardingPromptBuilder` / `OnboardingPromptOptionBuilder` and pass them via `SetPrompts(...)` / `AddOption(builder)`.

## Server-side rules

- When `Enabled` is `true` and the guild lacks the `COMMUNITY` feature, `DefaultChannelIds` must include at least seven channels — Discord rejects fewer.
- Prompts cap at 50; options-per-prompt cap at 50.
- `OnboardingPromptBuilder.SetId(...)` round-trips an existing prompt id so Discord matches it to the current row during the `PUT` replace. Omit it for new prompts; Discord assigns the id and returns it on the response.
- `WithReason(...)` writes the audit-log entry.

## See also

- [Guild](Guild)
- [Guild Welcome Screen](Guild-Welcome-Screen) — sibling welcome flow.
- [Permissions](Permissions) — `ManageGuild` for `Edit`.
