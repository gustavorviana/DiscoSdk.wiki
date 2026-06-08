# Guild Roles

Per-guild role surface. Covers `/guilds/:id/roles*` plus the cached snapshot fed by gateway events (`GUILD_CREATE`, `GUILD_ROLE_*`).

Access via `IGuild.Roles` (`IGuildRoles`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `Create()` | `IRoleAction` | Deferred fluent action that creates a role. |
| `Get(roleId)` | `IRestAction<IRole?>` | Deferred REST hitting Discord's dedicated `GET /guilds/{id}/roles/{role.id}` (2024+). Returns `null` when the role does not exist. |
| `GetAll()` | `IRestAction<IReadOnlyList<IRole>>` | Deferred REST listing every role. |
| `ModifyPositions()` | `IModifyRolePositionsAction` | Builder for bulk reorder (`PATCH /guilds/{id}/roles`). Audit-log reason via `WithReason`. |
| `GetCached()` | `IReadOnlyList<IRole>` | **Sync.** Snapshot of the gateway-fed cache. |
| `GetCachedCount()` | `int` | **Sync.** Current cache size. |

## Usage

```csharp
// Build a role with permissions.
await guild.Roles.Create()
    .SetName("Moderator")
    .SetColor(0xFF6B6B)
    .SetPermissions(DiscordPermission.KickMembers | DiscordPermission.BanMembers)
    .WithReason("New mod hire")
    .ExecuteAsync();

// Single role by id without listing.
IRole? mod = await guild.Roles.Get(moderatorRoleId).ExecuteAsync();

// Reorder a few roles; omitted ones keep their position.
await guild.Roles.ModifyPositions()
    .Move(moderatorRoleId, position: 5)
    .Move(supportRoleId, position: 4, lockPermissions: true)
    .WithReason("Reorder support hierarchy")
    .ExecuteAsync();

// Sync cache access — no REST.
foreach (var role in guild.Roles.GetCached())
    Console.WriteLine($"{role.Name} (pos {role.Position})");
```

## Notes

- Sync `GetCached()` reflects the snapshot Discord sent over the gateway. Requires `DiscordIntent.Guilds`.
- `Get(roleId)` is preferred over filtering `GetAll()` client-side — Discord has a dedicated single-role endpoint since 2024 and the SDK uses it.
- The `IRole` returned by sync cache reads is the same wrapper type as REST reads — interchangeable.

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `ManageRoles` for every mutation here.
