# Guild Widget

Per-guild widget surface. Covers `/guilds/:id/widget*` plus the cached on/off flag from `GUILD_CREATE`.

Access via `IGuild.Widget` (`IGuildWidgetSurface`).

> The surface name carries a `Surface` suffix because the data model `IGuildWidget` already occupies the unqualified name.

## Surface

| Member | Returns | Notes |
|---|---|---|
| `IsEnabled` | `bool` | Whether the widget is enabled. Defaults to `false`. |
| `ChannelId` | `Snowflake?` | Channel the widget points at, or `null` when none configured. |
| `Get()` | `IRestAction<IGuildWidget>` | Deferred REST retrieving the live widget config. |
| `Edit()` | `IEditGuildWidgetAction` | Deferred fluent action that mutates the widget. |
| `GetImage(style)` | `IRestAction<Stream>` | Deferred REST returning the widget image (PNG). |

## Usage

```csharp
// Read cached on/off without a round-trip.
if (guild.Widget.IsEnabled && guild.Widget.ChannelId is { } cid)
    Console.WriteLine($"Widget points at <#{cid}>");

// REST read of the live config.
var widget = await guild.Widget.Get().ExecuteAsync();

// Enable + point at a channel.
await guild.Widget.Edit()
    .SetEnabled(true)
    .SetChannelId(welcomeChannelId)
    .WithReason("Public landing page")
    .ExecuteAsync();
```

## Notes

- `IsEnabled` and `ChannelId` come from the gateway snapshot — instant, no REST budget. They drift only on `GUILD_UPDATE`.
- `GetImage` returns raw bytes; pass through `Stream` to a file or response body. Discord renders the widget server-side.

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageGuild` for `Edit`.
