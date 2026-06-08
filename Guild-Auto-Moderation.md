# Guild Auto-Moderation

Per-guild auto-moderation surface. Covers `/guilds/:id/auto-moderation/rules*`.

Access via `IGuild.AutoModeration` (`IGuildAutoModeration`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `GetAll()` | `IRestAction<IReadOnlyList<IAutoModerationRule>>` | Deferred REST listing every rule. |
| `Get(ruleId)` | `IRestAction<IAutoModerationRule>` | Deferred REST retrieving a single rule. |
| `Create(name, eventType, triggerType)` | `ICreateAutoModerationRuleAction` | Deferred fluent action. Configure trigger metadata + actions on the builder before executing. |

## Usage

```csharp
// Keyword-trigger rule that times out the offender for 10 minutes.
await guild.AutoModeration.Create(
        "Block raid keywords",
        AutoModerationEventType.MessageSend,
        AutoModerationTriggerType.Keyword)
    .SetKeywordFilter("raid-attempt-pattern", "another-pattern")
    .AddTimeoutAction(TimeSpan.FromMinutes(10))
    .SetEnabled(true)
    .WithReason("Surge of raid coordination in #general")
    .ExecuteAsync();

// List every rule for an audit.
foreach (var rule in await guild.AutoModeration.GetAll().ExecuteAsync())
    Console.WriteLine($"{rule.Name} — enabled={rule.Enabled}");

// Single rule.
var rule = await guild.AutoModeration.Get(ruleId).ExecuteAsync();
```

## Notes

- Per-rule `Edit` / `Delete` live on the [`IAutoModerationRule`](Stateful-Fluent-Builders) wrapper (`Delete` accepts `WithReason`).
- Maximum 6 rules per guild for keyword triggers; Discord enforces it server-side.
- Trigger metadata depends on `triggerType` — the builder exposes only fields the chosen type accepts.

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageGuild` for `Create` / `Edit` / `Delete`.
