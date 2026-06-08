# Guild Soundboard

Per-guild soundboard surface. Covers `/guilds/:id/soundboard-sounds*` — short audio clips members can play into a voice channel.

Access via `IGuild.Soundboard` (`IGuildSoundboard`).

> Discord's built-in default sounds live on a separate global endpoint, not on this surface. They are read-only — `Modify` / `Delete` on a default sound throw `InvalidOperationException`.

## Surface

| Member | Returns | Notes |
|---|---|---|
| `GetAll()` | `IRestAction<IReadOnlyList<ISoundboardSound>>` | Deferred REST listing every soundboard sound owned by this guild. |
| `Get(soundId)` | `IRestAction<ISoundboardSound>` | Deferred REST retrieving a single sound by id. |
| `Create(name, sound)` | `ICreateSoundboardSoundAction` | Deferred fluent action. Chain `SetVolume(...)` / `SetEmoji(...)` on the builder. |

Per-sound `Modify()` / `Delete()` live on the returned `ISoundboardSound` wrapper.

## Audio payload — `DiscordSoundBuffer`

```csharp
// From a file (MIME detected from the magic header).
var buf = DiscordSoundBuffer.LoadFile("horn.mp3");

// From raw bytes; let detection pick MP3 vs OGG.
var buf = new DiscordSoundBuffer(bytes);

// Explicit MIME when detection fails.
var buf = new DiscordSoundBuffer(bytes, "audio/ogg");
```

Limits:
- ≤ 512 KiB (`DiscordSoundBuffer.MaxSizeBytes`) — exceeded throws `ArgumentException` at construction.
- ≤ 5.2 s — not pre-checked locally (codec parsing required); Discord rejects with HTTP 400.
- Format: MP3 (`audio/mpeg`) or OGG (`audio/ogg`).

## Usage

```csharp
// Create a sound bound to a Unicode emoji.
var sound = await guild.Soundboard.Create("horn", DiscordSoundBuffer.LoadFile("horn.mp3"))
    .SetVolume(0.8)
    .SetEmoji("📯")
    .ExecuteAsync();

// Or to a custom guild emoji.
await guild.Soundboard.Create("airhorn", buf)
    .SetEmoji(customEmojiId)
    .ExecuteAsync();

// List every guild sound.
foreach (var s in await guild.Soundboard.GetAll().ExecuteAsync())
    Console.WriteLine($"{s.Name} (vol={s.Volume}, available={s.Available})");

// Single sound.
var single = await guild.Soundboard.Get(soundId).ExecuteAsync();

// Modify metadata.
await single.Modify()
    .SetName("loud horn")
    .SetVolume(1.0)
    .ClearEmoji()
    .ExecuteAsync();

// Delete.
await single.Delete().ExecuteAsync();
```

## Per-tier sound quota

Discord caps how many guild soundboard sounds you can keep based on premium tier:

| Premium tier | Max sounds |
|---|---|
| Tier 0 | 8 |
| Tier 1 | 24 |
| Tier 2 | 36 |
| Tier 3 | 48 |

If the guild drops to a tier whose cap is lower than the current count, sounds over the cap stay on the server but flip `ISoundboardSound.Available` to `false` until the cap is restored or sounds are deleted.

## Intents & permissions

| Surface | Required intent / permission |
|---|---|
| `GetAll` / `Get` (REST) | None (`CreateGuildExpressions` or `ManageEmojisAndStickers` for the bot to see hidden uploaders) |
| `Create` | `CreateGuildExpressions` |
| `ISoundboardSound.Modify` (sounds the bot uploaded) | `CreateGuildExpressions` |
| `ISoundboardSound.Modify` (sounds other users uploaded) | `ManageEmojisAndStickers` |
| `ISoundboardSound.Delete` | Same as `Modify` |
| `GUILD_SOUNDBOARD_SOUND_CREATE / UPDATE / DELETE` gateway events | `DiscordIntent.GuildExpressions` (privileged) |

`ISoundboardSound.UserId` is `null` when the calling bot lacks `ManageEmojisAndStickers` — Discord redacts the uploader.

## See also

- [Guild](Guild)
- [Permissions](Permissions)
- [Gateway Intents](Gateway-Intents) — `GuildExpressions` for live cache events.
