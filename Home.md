# TownyCapture — Plugin Wiki

Welcome to the TownyCapture wiki — a complete guide for server owners, admins, developers and players. This document describes installation, configuration, commands, gameplay behavior (what players see), admin controls, localization, and development notes for extending the plugin.

---

## Quick Overview

TownyCapture adds capturable points to Towny-based servers. Towns can prepare for and capture zones; defenses (reinforcements), sounds, bossbars, action bars and reward distribution make the gameplay engaging. The plugin supports full internationalization (JSON language files) and offers flexible reward options (daily or hourly payouts).

---

## Table of Contents

- Installation
- Requirements
- Configuration (quick reference)
- Commands (player & admin)
- What players see (UX walkthrough)
- Capture mechanics & reinforcements
- Rewards system
- Localization / Adding languages
- Admin guide: managing points and sessions
- Developer notes: Messages system & extending plugin
- Troubleshooting & FAQs

---

## Installation

1. Stop your Minecraft server.
2. Place the plugin JAR (`townycapture-1.0.3.jar`) into your server's `plugins/` folder.
3. Start the server once to generate default config files in `plugins/TownyCapture/`.
4. Adjust `config.yml` and optional `lang/*.json` files as needed.
5. Restart server to apply changes.

Files of interest after installation:
- `plugins/TownyCapture/config.yml`
- `plugins/TownyCapture/lang/en.json` (default English)
- `plugins/TownyCapture/lang/it.json` (Italian example)

---

## Requirements

- Minecraft server (Spigot/Paper) compatible with plugin's `api-version` (check `plugin.yml`).
- Towny plugin (required) — Towny is used for towns and town accounts.
- Vault + an economy plugin (recommended) for money transactions if you use the reward system.
- Optional: Dynmap, WorldGuard, PlaceholderAPI for integrations.

---

## Configuration (quick reference)

Main file: `config.yml` (excerpt — values and comments inside file)

Key sections:
- `settings.language` — Active language code (e.g., `en`, `it`). Falls back to `en` if missing.
- `capture.preparation.duration` — Minutes for preparation phase.
- `capture.capture.duration` — Minutes for capture phase.
- `rewards.reward-type` — `daily` or `hourly` distribution.
- `rewards.hourly-interval` — Seconds between hourly payouts (default 3600).
- `reinforcements.*` — Mob spawning, waves, and hat items for daylight.
- `sounds.*` — Customize sound, volume and pitch for events.
- `capture-point.*` — Min/max radius, rewards limits, cooldowns.
- `protection.*` — Settings that block actions inside zones (blocks, homes, PVP, etc.).

Tips:
- Set `settings.min-online-players` to avoid captures during low population.
- Use `max-active-captures` to limit simultaneous captures for performance.

---

## Commands

Note: command names and aliases may be customized in `plugin.yml`.

Player commands
- `/capturepoint capture` — Start capture in current zone (town-mayor by default, configurable).
- `/capturepoint list` — List capture points.
- `/capturepoint info <id>` — Show capture point info when in zone or by id.
- `/capturepoint notifications` — Toggle capture notifications (bossbars, sounds, messages).
- `/capturepoint setlang <lang>` — Change your active language (supported codes match files in `lang/`).

Admin commands
- `/capturepoint reload` — Reload config & language files.
- `/capturepoint create <id> <name> <radius> <reward>` — Create a capture point.
- `/capturepoint delete <id>` — Delete a capture point.
- `/capturepoint reset <id>` — Reset a capture point to unclaimed.
- `/capturepoint forcecapture <id> <town>` — Force a town to capture a point.
- `/capturepoint stop <id> [reason]` — Stop an active capture.
- `/capturepoint setitempayout <id> <payout>` — Configure item payouts.

Help and usage examples are localized and displayed via `messages` language files.

---

## What players see — UX walkthrough

This section describes the in-game experience from a player's perspective.

1. Entering a zone
- When a player steps into a capture zone, they will see a zone entry message in chat, e.g.: `⚠ YOU ARE ENTERING THE CAPTURE ZONE {zone}`. The exact message is localized and configurable.
- If `capture.zone.continuous` notifications are enabled, players see periodic reminders that they are inside a capture zone.

2. Preparation phase
- When a town begins preparing to capture, a broadcast message announces it (localized). Players in the capturing town will see a bossbar (optional) and hear a `capture-started` sound if sounds are enabled.
- The bossbar shows the expected capture timer during preparation.

3. Capture phase
- When the capture phase starts, the bossbar and action bar show a countdown timer and capture progress (e.g., `Town is capturing Zone - 14:32`).
- Reinforcement mobs spawn according to the phase schedule (phases spawn at :00 and :30 marks — the system is aware of kills that reduce timer and will spawn phases accordingly).
- Killing reinforcement mobs reduces the capture timer (1–3 seconds per mob, configurable) and displays a short message like `-2 seconds! Capture timer reduced!`.

4. Capture success / failure
- When capture completes, a congratulations title and chat message are shown to the winners; a global broadcast announces the capturing town.
- If the capture fails (all disconnected, timer runs out, or owner leaves), a cancellation message announces the reason (localized), e.g., death or admin cancellation.

5. Reward messages
- When a town receives its reward, a broadcast announces: `{town} has received {reward} for controlling {zone}!` (or hourly phrasing when hourly mode is active).
- Messages are localized and can include color codes.

6. Notifications toggle
- Players can toggle notifications on/off. When disabled, they won't get boss bars, sounds, or messages from TownyCapture.

---

## Capture mechanics & reinforcements

Summary:
- Preparation phase gives attackers time to assemble.
- Capture phase requires attacker presence inside zone and outnumbering defenders (configurable specifics may vary).
- Reinforcements are spawned in phases, increasing difficulty over time.
- Final minute spawns no reinforcements (a respite period).

Phase spawning rules:
- Phases spawn at :00 and :30 remaining on the capture timer.
- If timer is reduced due to mob kills and skips a phase mark, the system will immediately spawn the missed phase.
- Each phase spawns `base + phase` mobs up to `max-mobs-per-point`.

Mob behavior & daylight protection:
- Mobs wear helmets to avoid burning in daylight.
- Mob types are configurable in `config.yml`.
- Mobs target capturing-town players only (smart targeting).

Kill rewards:
- Each reinforcement mob killed reduces the capture timer by a small, configurable amount (1–3 seconds).
- Timer reduction messages are shown via the reinforcement messages.

---

## Rewards system

Two reward distribution modes:
- `daily` — Rewards are given in full once per Towny day to the controlling town(s).
- `hourly` — Towns receive `(daily_reward / 24)` each hour they control a zone.

Config knobs:
- `rewards.reward-type` — `daily` or `hourly`.
- `rewards.hourly-interval` — Interval in seconds (default 3600).
- `capture-point.reward` — The reward amount assigned to a point when creating it.

Behavior details:
- When paid, the plugin deposits funds into the controlling town's bank account (Towny API). If the Towny economy is unavailable, a warning is logged.
- Broadcast messages are localized using the `messages.reward.*` keys.

---

## Localization / Adding languages

All user-facing text is localized with a JSON-based language system.

Files live in `lang/` inside the plugin JAR and `plugins/TownyCapture/lang/` after first run.

- Default files: `en.json`, `it.json`.
- Messages are referenced by keys such as `messages.capture.started`.
- Placeholders use curly-brace format: `{town}`, `{zone}`, `{reward}`, `{player}`.

To add a language:
1. Copy `en.json` to `lang/<code>.json` (e.g., `fr.json`).
2. Translate message values, keep keys intact.
3. Put the file in `plugins/TownyCapture/lang/` or inside the JAR if bundling.
4. Set `settings.language: "fr"` in `config.yml` or let players use `/capturepoint setlang fr`.

Fallback behavior:
- If a key is missing in the selected language, the plugin falls back to English.

Developer tip: Use `Messages.get(key, Map.of("town", name))` to fetch messages programmatically.

---

## Admin guide: managing points and sessions

Create a point:
```
/capturepoint create <id> <name> <radius> <reward>
```
Example:
```
/capturepoint create spawner "Sakura" 3 1000.0
```

Reset a point:
```
/capturepoint reset <id>
```
Force capture as admin:
```
/capturepoint forcecapture <id> <townName>
```
Stop an active capture (with reason):
```
/capturepoint stop <id> "Abuse by players"
```
Reload config and languages:
```
/capturepoint reload
```

Notes:
- Resetting a point will broadcast a localized reset message.
- Force-capturing bypasses normal timers and grants the town ownership of the point.

---

## Developer notes: Messages system & extending plugin

Messages system:
- Central class: `Messages.java` (handles JSON loading, caching and placeholder replacement).
- Use `Messages.get("messages.key", Map.of("zone", zoneName))` to retrieve localized strings. The result is colorized and ready to send to players.
- Message placeholders consistently use `{name}` style.

Adding new messages:
1. Add the key to `src/main/resources/lang/en.json` with an English value.
2. Add corresponding translation(s) to other language files.
3. Use `Messages.get(...)` from code to keep logic language-agnostic.

Adding new behaviors:
- Follow current plugin structure in `com.logichh.townycapture` package.
- Capture point model: `CapturePoint.java` — controls state like `controllingTown`, `reward`, `cooldown`.
- Capture session logic: `CaptureSession.java` — deals with preparation, active capture and events.
- Events are fired inside `CaptureEvents.java` — listen here for plugin hooks.

Dynmap & integrations:
- Dynmap markers are updated by `TownUpdater` utilities in the plugin.
- WorldGuard & other integrations use toggles in config.

Testing locally:
- Build with Maven: `mvn package`
- Copy generated JAR from `target/` to a test server `plugins/` and run.

---

## Troubleshooting & FAQs

Q: Messages still appear in English after adding a language file.
- A: Verify `settings.language` in `config.yml` or the player's `setlang` selection matches the filename without `.json`. Restart or run `/capturepoint reload`.

Q: Rewards fail to deposit into town account.
- A: Ensure Towny is installed and the Towny API is available. Check console logs for error messages. Confirm economy/account access rights.

Q: Reinforcements spawn too often or too few.
- A: Adjust `reinforcements.wave-interval`, `mobs-per-wave`, and `max-mobs-per-point` in `config.yml`.

Q: I want to disable bossbars or sounds for certain players.
- A: Players can use `/capturepoint notifications` to toggle all plugin notifications (bossbars, sounds, chat). Server-side toggles are available too.

---

## Changelog
- Visit CHANGELOG.md to view full changelog with all versions.

---

## Contact & Contributing

- Repo: `https://github.com/logichh/townycapturezones`
- Discord: `https://discord.gg/t96nrf7Nav`
- Open issues and PRs for feature requests, translations, or bug fixes.

Thank you for using TownyCapture!