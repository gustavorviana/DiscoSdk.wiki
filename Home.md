Welcome to the DiscoSdk wiki!

## Architecture

- [Stateful Fluent Builders](Stateful-Fluent-Builders) — every REST entry point returns a reusable builder; "compose once, execute many", with rules for mutation, accumulation, and reuse.

## Gateway

- [Gateway Intents](Gateway-Intents) — how to declare intents, which features need which intent, and where the SDK enforces them locally.
- [Gateway Resilience](Gateway-Resilience) — how the shard keeps a connection alive: heartbeat, missed-ack recovery, reconnect catch path, `StartAsync` guard.
- [Permissions](Permissions) — how the SDK translates Discord 403 responses into `InsufficientPermissionException` and how to opt into preflight checks.
- [API Errors](Api-Errors) — typed Discord REST exception hierarchy (`DiscordApiException` + 4 subclasses) and when to catch each.
- [Observability](Observability) — Phase 1 metrics surface (`DiscoSdkDiagnostics` + 5 instruments for gateway / REST); OpenTelemetry quickstart and tag reference.

## Commands

- [Slash Commands](Slash-Commands) — attribute-driven `/`-commands with auto-discovery, options, choices, autocomplete and localization.
- [Manual Command Handling](Manual-Command-Handling) — programmatic command registration with `SlashCommandBuilder` + a single `IApplicationCommandHandler` switch.
- [Context Menu Commands](Context-Menu-Commands) — `@user` and `message` action commands.

## Guilds

- [Guild](Guild) — `IGuild` surface index: read snapshot, member management, channels, roles, emojis / stickers / soundboard sounds, audit logs, auto-moderation, scheduled events, templates, prune, incident actions.
- [Member Cache](Member-Cache) — pluggable member cache: preset policies, custom policy builder, swappable storage backend (`ICacheProvider`), per-guild stores, intent requirements.
- [Presence Cache](Presence-Cache) — configurable presence cache (`PresenceCacheFlag`), `IActivity` read surface with sub-type wrappers (`IActivityTimestamps`, `IActivityParty`, …), `ActivityFlag` reference, intent matrix.
- [Sticker Cache](Sticker-Cache) — opt-in sticker cache (`StickerCacheFlag`), `IStickerManager` / `IGuildStickerScope` routed surface, `StickerFetchMode` cache + REST traversal, intent matrix.

## Channels

- [Direct Messages](Direct-Messages) — open 1-to-1 DMs, create OAuth-backed group DMs, manage group-DM recipients.

## Messages

- [Forwarding Messages](Forwarding-Messages) — re-post a message to another channel as a frozen snapshot via `IMessage.ForwardTo(target)`.

## Embedded apps

- [Activities](Activities) — launch the bot's embedded Discord Activity from an interaction (`LAUNCH_ACTIVITY` callback) and query running activity instances.
