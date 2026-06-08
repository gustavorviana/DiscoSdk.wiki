# Guild Scheduled Events

Per-guild scheduled-event surface. Covers `/guilds/:id/scheduled-events*`.

Access via `IGuild.ScheduledEvents` (`IGuildScheduledEvents`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `GetAll(withUserCount = null)` | `IRestAction<IReadOnlyList<IGuildScheduledEvent>>` | Deferred REST listing every scheduled event. |
| `Get(eventId, withUserCount = null)` | `IRestAction<IGuildScheduledEvent>` | Deferred REST retrieving a single event. |
| `Create(name, scheduledStartTime, entityType)` | `ICreateScheduledEventAction` | Deferred fluent action; chain `SetChannel(...)` for Stage/Voice, `SetLocation(...).SetScheduledEndTime(...)` for External. |

## Usage

```csharp
// Stage / Voice event.
await guild.ScheduledEvents.Create(
        "Monthly Town Hall",
        scheduledStartTime: DateTimeOffset.UtcNow.AddDays(7),
        entityType: ScheduledEventEntityType.StageInstance)
    .SetChannel(stageChannelId)
    .SetDescription("Open Q&A with the staff team.")
    .ExecuteAsync();

// External event (off-Discord location).
await guild.ScheduledEvents.Create(
        "Community Meetup",
        scheduledStartTime: DateTimeOffset.UtcNow.AddDays(30),
        entityType: ScheduledEventEntityType.External)
    .SetLocation("Hotel California, Lobby")
    .SetScheduledEndTime(DateTimeOffset.UtcNow.AddDays(30).AddHours(4))
    .ExecuteAsync();

// List, optionally with user counts.
var events = await guild.ScheduledEvents.GetAll(withUserCount: true).ExecuteAsync();

// Single event.
var ev = await guild.ScheduledEvents.Get(eventId).ExecuteAsync();
```

## Notes

- `withUserCount: true` populates `IGuildScheduledEvent.UserCount` — defaults to `null` when omitted.
- Per-event `Edit`, `Delete`, `GetUsers` live on the [`IGuildScheduledEvent`](Stateful-Fluent-Builders) wrapper.

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageEvents` for mutations; voice/stage events additionally need the matching channel permissions.
