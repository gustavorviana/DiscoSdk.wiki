Welcome to the DiscoSdk wiki!

## Architecture

- [Stateful Fluent Builders](Stateful-Fluent-Builders) — every REST entry point returns a reusable builder; "compose once, execute many", with rules for mutation, accumulation, and reuse.

## Gateway

- [Gateway Intents](Gateway-Intents) — how to declare intents, which features need which intent, and where the SDK enforces them locally.
- [Gateway Resilience](Gateway-Resilience) — how the shard keeps a connection alive: heartbeat, missed-ack recovery, reconnect catch path, `StartAsync` guard.
- [Event Dispatch](Event-Dispatch) — per-shard serial dispatch (JDA-style): ordering guarantees, backpressure, slow-handler isolation.
- [Permissions](Permissions) — how the SDK translates Discord 403 responses into `InsufficientPermissionException` and how to opt into preflight checks.
- [API Errors](Api-Errors) — typed Discord REST exception hierarchy (`DiscordApiException` + 4 subclasses) and when to catch each.
- [Observability](Observability) — Phase 1 metrics surface (`DiscoSdkDiagnostics` + 5 instruments for gateway / REST); OpenTelemetry quickstart and tag reference.

## Commands

- [Slash Commands](Slash-Commands) — attribute-driven `/`-commands with auto-discovery, options, choices, autocomplete and localization.
- [Manual Command Handling](Manual-Command-Handling) — programmatic command registration with `SlashCommandBuilder` + a single `IApplicationCommandHandler` switch.
- [Context Menu Commands](Context-Menu-Commands) — `@user` and `message` action commands.

## Guilds

- [Guild](Guild) — `IGuild` landing page: read snapshot, lifecycle ops, and the per-resource facade index.
- [Guild Channels](Guild-Channels) — `guild.Channels.*` surface: cached reads, create / modify-positions, sub-channel ids (AFK / system / rules / public-updates), `ListActiveThreads`.
- [Guild Roles](Guild-Roles) — `guild.Roles.*` surface: REST + cached snapshot.
- [Guild Emojis](Guild-Emojis) — `guild.Emojis.*` surface: create + cached snapshot.
- [Guild Auto-Moderation](Guild-Auto-Moderation) — `guild.AutoModeration.*` surface: list / get / create rules.
- [Guild Scheduled Events](Guild-Scheduled-Events) — `guild.ScheduledEvents.*` surface: Stage/Voice/External events.
- [Guild Widget](Guild-Widget) — `guild.Widget.*` surface: cached on/off + REST read/edit/image.
- [Guild Welcome Screen](Guild-Welcome-Screen) — `guild.WelcomeScreen.*` surface.
- [Guild Onboarding](Guild-Onboarding) — `guild.Onboarding.*` surface (read-then-modify or PUT-replace).
- [Guild Templates](Guild-Templates) — `guild.Templates.*` surface.
- [Guild Prune](Guild-Prune) — `guild.Prune.*` surface (count + begin).
- [Member Cache](Member-Cache) — `guild.Members.*` + `IDiscordClient.Members`: cache policies, fetch modes, intent requirements.
- [Sticker Cache](Sticker-Cache) — `guild.Stickers.*` + `IDiscordClient.Stickers`: opt-in cache flag, fetch modes.
- [Guild Soundboard](Guild-Soundboard) — `guild.Soundboard.*` surface: list / get / create sounds, audio buffer format limits, per-tier quotas.
- [Presence Cache](Presence-Cache) — configurable presence cache, `IActivity` surface, intent matrix.

## Channels

- [Direct Messages](Direct-Messages) — open 1-to-1 DMs, create OAuth-backed group DMs, manage group-DM recipients.

## Messages

- [Forwarding Messages](Forwarding-Messages) — re-post a message to another channel as a frozen snapshot via `IMessage.ForwardTo(target)`.

## Embedded apps

- [Activities](Activities) — launch the bot's embedded Discord Activity from an interaction (`LAUNCH_ACTIVITY` callback) and query running activity instances.
