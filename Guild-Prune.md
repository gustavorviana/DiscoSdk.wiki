# Guild Prune

Per-guild prune surface. Covers `/guilds/:id/prune*`.

Access via `IGuild.Prune` (`IGuildPrune`).

## Surface

| Member | Returns | Notes |
|---|---|---|
| `Count(days, includeRoles)` | `IRestAction<int>` | Deferred REST that returns how many members would be pruned. |
| `Begin(days, includeRoles)` | `IReasonedRestAction<int>` | Deferred REST that performs the prune. Audit-log reason via `WithReason`. |

## Usage

```csharp
// Dry run — how many would be pruned?
int candidates = await guild.Prune.Count(days: 30).ExecuteAsync();
Console.WriteLine($"Would prune {candidates} inactive members.");

// Include role(s) in the prune universe.
int candidatesWithRole = await guild.Prune.Count(
    days: 30,
    includeRoles: new[] { lurkerRoleId }
).ExecuteAsync();

// Execute the prune.
int actuallyPruned = await guild.Prune.Begin(days: 30)
    .WithReason("Quarterly inactivity sweep")
    .ExecuteAsync();
```

## Notes

- `days` is the inactivity threshold (1–30). Discord rejects values outside that range.
- Members with **any** role not listed in `includeRoles` are excluded from the prune. By default that means anyone with a role is safe — pass role ids explicitly to include them.
- The count endpoint can be slow on large guilds; Discord allows a few hundred ms per call.

## See also

- [Guild](Guild)
- [Permissions](Permissions) — `KickMembers` is the matching Discord permission.
