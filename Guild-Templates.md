# Guild Templates

Per-guild template surface. Covers `/guilds/:id/templates*`.

Access via `IGuild.Templates` (`IGuildTemplates`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `GetAll()` | `IRestAction<IReadOnlyList<IGuildTemplate>>` | Deferred REST listing every template owned by this guild. |
| `Create(name, description = null)` | `IRestAction<IGuildTemplate>` | Deferred REST that creates a template from the current configuration. |

## Usage

```csharp
// Snapshot the current guild as a template.
var tpl = await guild.Templates.Create(
        name: "Community Server v3",
        description: "Standard layout — roles, channels, perms")
    .ExecuteAsync();
Console.WriteLine($"Share at https://discord.new/{tpl.Code}");

// List owned templates.
foreach (var t in await guild.Templates.GetAll().ExecuteAsync())
    Console.WriteLine($"{t.Code} — {t.Name}");
```

## Notes

- Per-template `Sync`, `Modify`, `Delete` live on the [`IGuildTemplate`](Stateful-Fluent-Builders) wrapper.
- A guild may own at most one template at a time (Discord limit).

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageGuild` for `Create` and per-template mutations.
