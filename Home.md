# CaptureZones Wiki

This wiki reflects the current `CaptureZones` behavior from source for version `1.1.2`.

## Quick Overview

CaptureZones adds capturable zones with per-zone rules, rewards, reinforcements, map markers, shops, statistics, KOTH mode, Discord alerts, and localization.

Core goals:
- Highly configurable global + per-zone behavior.
- Works with Towny or without Towny (standalone/scoreboard owner platforms).
- Supports both circle and cuboid zones.
- Non-destructive schema repair for upgrades.

## Table Of Contents

- Installation
- Requirements
- File Layout And Generated Data
- Command Reference
- Permission Reference
- Global Configuration Reference (`config.yml`)
- Per-Zone Configuration Reference (`zone-template.yml` and `zones/*_config.yml`)
- Setup Guides With Examples
- Capture Mechanics
- KOTH Mechanics
- Rewards System
- Shop System
- Statistics System
- Map Integrations
- Discord Webhooks
- Localization
- PlaceholderAPI
- Repair And Migration
- Removed Legacy Commands
- Troubleshooting
- Developer Notes

## Installation

1. Stop the server.
2. Place `capturezones.jar` in `plugins/`.
3. Start server once to generate data files.
4. Edit `plugins/CaptureZones/config.yml`.
5. Restart or run `/cap admin reload`.

Notes:
- Legacy folder migration is supported: `plugins/TownyCapture/` -> `plugins/CaptureZones/`.
- If your server already has existing config/data, use `/cap admin repair` after updating.

## Requirements

Required:
- Java 17+
- Paper/Spigot 1.20+

Optional (recommended depending on feature set):
- Towny
- Vault + economy plugin
- Dynmap
- BlueMap
- PlaceholderAPI
- MythicMobs
- WorldGuard
- Dynmap-Towny

Towny is optional in current versions. Ownership can run with:
- `capture-owners.platform: auto`
- `capture-owners.platform: standalone`
- `capture-owners.platform: scoreboard`

## File Layout And Generated Data

```text
plugins/CaptureZones/
  config.yml
  zone-template.yml
  capture_points.yml
  statistics.json
  zones/
    <zone_id>_config.yml
  shops/
    <zone_id>_shop.yml
  lang/
    en.json
```

Meaning of each file:
- `config.yml`: global plugin settings.
- `zone-template.yml`: defaults for new zone config files.
- `zones/<id>_config.yml`: per-zone behavior overrides.
- `capture_points.yml`: runtime zone state, ownership, coordinates, cooldown state.
- `shops/<id>_shop.yml`: per-zone shop data.
- `statistics.json`: tracked stats and records.
- `lang/*.json`: localizable text.

## Command Reference

Primary command:
- `/capturezones`
- aliases: `/capturepoint`, `/cap`

### Player Commands

- `/cap help`
- `/cap list`
- `/cap info <zone_id>`
- `/cap capture`
- `/cap tp [zone_id]`
- `/cap showzone <zone_id|all>`
- `/cap notifications`
- `/cap stats`
- `/cap shop`

Notes:
- `/cap tp` only appears in help/tab-complete when `settings.capture-teleport-enabled: true`.
- `/cap shop` opens nearest zone shop (within ~100 blocks).

### Admin Commands

All admin actions are subcommands of `/cap admin`.

- `/cap admin help`
- `/cap admin create <id> <type> <radius> <reward>`
- `/cap admin createcuboid <id> <type> <reward>`
- `/cap admin createcuboid <id> <type> <x1> <y1> <z1> <x2> <y2> <z2> <reward>`
- `/cap admin deletezone <zone_id> [CONFIRM]`
- `/cap admin stop <zone_id> [reason]`
- `/cap admin forcecapture <zone_id> <owner_name>`
- `/cap admin reset <zone_id>`
- `/cap admin resetall`
- `/cap admin zoneconfig <zone_id> <set|reset|reload|itemrewards> ...`
- `/cap admin shop <edit|reload|restock|enable|disable> <zone_id>`
- `/cap admin stats <remove|reset> ...`
- `/cap admin reload`
- `/cap admin reloadlang`
- `/cap admin togglechat <on|off>`
- `/cap admin repair`
- `/cap admin migrate` (alias of `repair`, same behavior)

### Admin KOTH Commands

- `/cap admin koth status`
- `/cap admin koth start [zone_id ...]`
- `/cap admin koth stop [zone_id|all]`
- `/cap admin koth assign <zone_id>`
- `/cap admin koth unassign <zone_id>`
- `/cap admin koth zones`

KOTH start behavior:
- `/cap admin koth start` with no IDs starts only from assigned zone pool (`koth.activation.zones`).
- If IDs are passed, unassigned IDs are skipped.

### Zone Config Command Examples

Set a boolean:
```text
/cap admin zoneconfig zone1 set reinforcements.enabled false
```

Set an integer:
```text
/cap admin zoneconfig zone1 set capture.capture.duration 20
```

Set a decimal:
```text
/cap admin zoneconfig zone1 set rewards.base-reward 2500.0
```

Reset one path:
```text
/cap admin zoneconfig zone1 reset capture-conditions.capture-cooldown.duration-ms
```

Reset full zone config file from template:
```text
/cap admin zoneconfig zone1 reset
```

Open item reward GUI editor:
```text
/cap admin zoneconfig zone1 itemrewards
```

### Shop Command Examples

```text
/cap shop
/cap admin shop edit zone1
/cap admin shop enable zone1
/cap admin shop restock zone1
```

### Statistics Admin Examples

```text
/cap stats
/cap admin stats remove PlayerName
/cap admin stats reset CONFIRM
```

## Permission Reference

Canonical namespace:
- `capturezones.*`

Core nodes from `plugin.yml`:
- `capturezones.use`
- `capturezones.shop.use`
- `capturezones.admin`
- `capturezones.admin.create`
- `capturezones.admin.delete`
- `capturezones.admin.reload`
- `capturezones.admin.migrate`
- `capturezones.admin.stop`
- `capturezones.admin.forcecapture`
- `capturezones.admin.reset`
- `capturezones.admin.togglechat`
- `capturezones.admin.stats`
- `capturezones.admin.stats.nocooldown`
- `capturezones.admin.zoneconfig`
- `capturezones.admin.zoneconfig.set`
- `capturezones.admin.zoneconfig.reset`
- `capturezones.admin.zoneconfig.reload`
- `capturezones.admin.shop`
- `capturezones.admin.shop.restock`
- `capturezones.admin.koth`
- `capturezones.admin.update-notify`

Declared legacy/reserved nodes still present in `plugin.yml`:
- `capturezones.admin.setitempayout`
- `capturezones.admin.timewindow`

Backward permission compatibility:
- `capturepoints.*` is still accepted.
- `townycapture.*` is still accepted.

## Global Configuration Reference (`config.yml`)

Top-level sections:
- `settings`
- `reinforcements`
- `koth`
- `towny`
- `capture-owners`
- `boundary-visuals`
- `sounds`
- `statistics`
- `discord`
- `shops`
- `dynmap`
- `bluemap`
- `holograms`
- `capture-point`
- `blocked-commands`

### `settings`

Main global controls:
- `show-chat-messages`
- `min-online-players`
- `auto-show-boundaries`
- `capture-teleport-enabled`
- `bossbar-visibility-radius-chunks`
- `check-for-updates`
- `session-timeout`
- `error-throttle-ms`
- `debug-mode`
- `auto-save-interval`
- `max-capture-points`
- `capture-concurrency.allow-multiple-zones`
- `capture-concurrency.max-active-zones`
- `language`

Example:
```yaml
settings:
  min-online-players: 2
  capture-teleport-enabled: true
  max-capture-points: 200
  capture-concurrency:
    allow-multiple-zones: true
    max-active-zones: 25
```

### `koth`

Main sections:
- `koth.enabled`
- `koth.schedule.*`
- `koth.activation.*`
- `koth.gameplay.*`
- `koth.rewards.*`
- `koth.hologram.*`

Example (assigned-list scheduled KOTH):
```yaml
koth:
  enabled: true
  schedule:
    enabled: true
    days: [FRIDAY, SATURDAY]
    times: ["20:00", "23:00"]
    allow-overlap: false
  activation:
    selection-mode: "LIST"
    zones:
      - zone1
      - zone2
    max-zones: 1
  gameplay:
    capture-seconds: 180
    hold-radius-blocks: 5.0
    contested-behavior: "PAUSE"
```

### `capture-owners` and `towny`

Owner platform modes:
- `auto`
- `towny`
- `standalone`
- `scoreboard`

Allowed owner types:
- `player`
- `town`
- `nation`

### `boundary-visuals`

Modes:
- `ON`
- `REDUCED`
- `OFF`

### `sounds`

Event keys:
- `capture-started`
- `capture-progress`
- `capture-phase-started`
- `capture-complete`
- `capture-failed`
- `point-reset`

### `discord`

Controls webhook behavior and event toggles:
- `enabled`
- `webhook-url`
- `use-embeds`
- `mention-role`
- `show-coordinates`
- `show-rewards-amount`
- `rate-limit-ms`
- `embed.*`
- `alerts.*`

### `shops`

Global shop defaults for new shops:
- `shops.enabled`
- `shops.defaults.access-mode`
- `shops.defaults.stock-system`
- `shops.defaults.layout-mode`
- `shops.defaults.pricing-mode`
- `shops.defaults.restock-schedule`
- `shops.dynamic-pricing.*`
- `shops.filler.*`

### `dynmap` and `bluemap`

Global map defaults:
- marker-set ID/label
- center marker behavior
- icons

### `holograms`

Global fallback for per-zone holograms:
- `enabled`
- `provider`
- update/performance settings
- default lines and layout

### `capture-point`

Global validation bounds for zone creation:
- radius min/max
- reward min/max
- min/max players

### `blocked-commands`

Global command block list active during zone restrictions.

Example:
```yaml
blocked-commands:
  - "/home"
  - "/spawn"
  - "/tpa"
```

## Per-Zone Configuration Reference

Per-zone files live in:
- `plugins/CaptureZones/zones/<zone_id>_config.yml`

Template source:
- `plugins/CaptureZones/zone-template.yml`

Main sections:
- `capture`
- `rewards`
- `reinforcements`
- `time-window`
- `weekly-reset`
- `protection`
- `capture-conditions`
- `infowindow`
- `colors`
- `bossbar`
- `hologram`
- `dynmap`
- `bluemap`

### `capture`

- `capture.preparation.duration`
- `capture.preparation.show-countdown`
- `capture.capture.duration`
- `capture.capture.keep-inventory-on-death`
- PvP/build/item/explosion/teleport/claim/home toggles
- `capture.allow-commands`

### `rewards`

- `rewards.base-reward`
- `rewards.reward-type` (`hourly` or `daily`)
- `rewards.hourly-mode` (`STATIC` or `DYNAMIC`)
- `rewards.hourly-dynamic.min/max`
- `rewards.hourly-interval`
- `rewards.item-payout` (legacy)
- `rewards.item-rewards.*` (modern)
- `rewards.permission-modifiers.*`
- `rewards.permission-rewards.*`

### `reinforcements`

- wave timing/scaling (`mobs-per-wave`, `wave-phase-increase`, `wave-interval`)
- spawn limits (`max-mobs-per-wave`, `max-mobs-per-point`)
- spawn throttles (`spawn-rate.max-per-tick`)
- targeting mode and range
- MythicMobs controls
- timer reduction ranges

Y-level control modes:
- `SURFACE`
- `ZONE_CENTER`
- `ORIGIN_PLAYER`
- `CLAMPED`

### `capture-conditions`

- allowed hours + weather checks
- self-capture prevention
- auto-capture
- recapture policy
- speed modifiers
- contested behavior
- leave grace
- capture cooldown + anti-instant-recapture

### `time-window`

- zone-level start/end schedule restriction.

### `weekly-reset`

- zone weekly reset day/time
- first-capture bonus range

### `protection`

- non-capture protection toggles
- optional buffer-zone ring

### `bossbar`

- master enable
- contested/grace title support
- color stage settings
- death title format

### `hologram`

- per-zone hologram enable
- line templates and layout controls

### `dynmap` and `bluemap` (per-zone)

- marker/area visibility
- styles, colors, and details

## Setup Guides With Examples

### Guide 1: Create a basic zone

```text
/cap admin create zone1 Capital 3 1000
```

Then set custom reward schedule:
```text
/cap admin zoneconfig zone1 set rewards.reward-type hourly
/cap admin zoneconfig zone1 set rewards.hourly-interval 1800
```

### Guide 2: Create a cuboid zone with selector tool

```text
/cap admin createcuboid arena1 Arena 2500
```

Workflow:
1. Run command.
2. Left-click first corner.
3. Right-click second corner.
4. Zone is created from selected corners.

### Guide 3: Enable keep-inventory only in one zone

```text
/cap admin zoneconfig zone1 set capture.capture.keep-inventory-on-death true
```

### Guide 4: Indoor-friendly reinforcement spawning

```text
/cap admin zoneconfig zone1 set reinforcements.spawn-location.y-mode ZONE_CENTER
/cap admin zoneconfig zone1 set reinforcements.spawn-location.min-distance 4.0
/cap admin zoneconfig zone1 set reinforcements.spawn-location.max-distance 10.0
```

### Guide 5: KOTH assigned-zone workflow

1. Enable KOTH in `config.yml`:
```yaml
koth:
  enabled: true
```
2. Assign zones:
```text
/cap admin koth assign zone1
/cap admin koth assign zone2
```
3. Start manually from assigned pool:
```text
/cap admin koth start
```

### Guide 6: Enable active-capture teleport

In `config.yml`:
```yaml
settings:
  capture-teleport-enabled: true
```

Use:
```text
/cap tp
/cap tp zone1
```

## Capture Mechanics

Normal capture lifecycle:
1. Preparation phase starts.
2. Capture phase starts.
3. Reinforcement waves spawn based on zone settings.
4. Contested and grace rules apply if enabled.
5. Capture completes or is cancelled.

Common cancellation reasons:
- mover too far from zone
- all participants disconnected
- grace timer expired
- session timeout

Additional enforcement:
- global min online players
- max concurrent captures
- per-zone cooldown and recapture locks
- schedule/weather restrictions
- KOTH-managed zones block normal `/cap capture`

## KOTH Mechanics

KOTH is optional and isolated from normal capture sessions.

Behavior:
- Scheduled or admin-started events activate selected zones.
- Players must hold the hill radius for `koth.gameplay.capture-seconds`.
- Hold radius uses square checks.
- Contested behavior supports `PAUSE` or `RESET`.
- Rewards can include money, items, permissions.
- Active KOTH info appears in map info windows.
- Optional KOTH hologram style can be enabled.
- Surface outline ring is applied during active KOTH and restored on stop/end.

## Rewards System

Supports:
- economy rewards
- item rewards (legacy + modern list)
- permission-based reward modifiers
- permission grant rewards (temporary/permanent)

Distribution modes:
- one-time capture completion
- scheduled zone reward behavior (hourly/daily)

## Shop System

Shop capabilities:
- per-zone shops
- buy/sell support
- stock systems (`INFINITE`, `LIMITED`, `FINITE`)
- layouts (`SINGLE_PAGE`, `CATEGORIES`, `PAGINATED`)
- pricing (`FIXED`, `DYNAMIC`)
- restock schedules (`HOURLY`, `DAILY`, `WEEKLY`, `MANUAL`)

Usage:
- Players: `/cap shop`
- Admin manage: `/cap admin shop ...`

## Statistics System

Stats are persisted in `statistics.json`.

- Player UI: `/cap stats`
- Cooldown controlled by `statistics.command-cooldown`
- Admin actions:
  - `/cap admin stats remove <player>`
  - `/cap admin stats reset CONFIRM`

## Map Integrations

Dynmap:
- marker set + area polygon + optional center marker
- per-zone style overrides supported

BlueMap:
- marker set + optional center marker
- per-zone line/fill controls

KOTH map behavior:
- active KOTH zones show KOTH-specific info
- returns to normal when KOTH ends

## Discord Webhooks

Enable and configure in `config.yml` under `discord`.

Features:
- embed or plain text mode
- role mention support
- per-zone rate limiting
- per-alert toggles

Alert groups include:
- capture lifecycle
- rewards
- reinforcement phase
- player deaths
- zone create/delete
- weekly reset
- optional records/milestones

## Localization

Language files are JSON in:
- `plugins/CaptureZones/lang/`

Set active language:
```yaml
settings:
  language: "en"
```

Reload after edits:
```text
/cap admin reloadlang
```

## PlaceholderAPI

Identifier:
- `%capturezones_*%`

Supported examples:
- `%capturezones_total_zones%`
- `%capturezones_active_zones%`
- `%capturezones_contested_zones%`
- `%capturezones_player_zone_id%`
- `%capturezones_player_zone_name%`
- `%capturezones_player_zone_status%`

Contextual placeholders:
- `%capturezones_here_<field>%`
- `%capturezones_zone_<zoneId>_<field>%`

Supported `<field>` values:
- `zone_id`
- `zone_name`
- `active`
- `status`
- `phase`
- `contested`
- `grace_active`
- `grace_left`
- `owner`
- `owner_type`
- `capturing_owner`
- `capturing_owner_type`
- `progress`
- `reward`
- `base_reward`
- `item_reward`
- `time_left`
- `time_left_formatted`

## Repair And Migration

Commands:
- `/cap admin repair`
- `/cap admin migrate` (same behavior)

Behavior:
- non-destructive add-missing schema repair
- does not overwrite valid existing values
- repairs core plugin-owned files and zone/shop/stat schemas

Repair scope order:
1. `config.yml`
2. `zone-template.yml`
3. `capture_points.yml`
4. `shops/*.yml`
5. `statistics.json`
6. `zones/*_config.yml`

## Removed Legacy Commands

Removed from active command surface:
- `/cap settype`
- `/cap test`
- `/cap testall`
- `/cap protectchunk`

Admin commands are now consolidated under:
- `/cap admin ...`

## Troubleshooting

Capture does not start:
- Check `settings.min-online-players`.
- Check per-zone cooldown/time-window/weather rules.
- Check max active captures (`settings.capture-concurrency.*`).
- If zone is KOTH-managed, use KOTH flow instead.

Cannot create more zones:
- Check `settings.max-capture-points`.

`/cap tp` missing from help/tab-complete:
- Set `settings.capture-teleport-enabled: true`.

Repair command changed my data unexpectedly:
- Current repair is add-missing-only for valid values.
- If a value type is incompatible, schema normalization may correct it.

Shop command says disabled:
- Set `shops.enabled: true` and reload.

No economy payouts:
- Verify Vault + an economy provider plugin.

No map markers:
- Ensure Dynmap/BlueMap installed and enabled in `config.yml`.

Language not switching:
- Verify `settings.language` matches file name in `/lang`.
- Run `/cap admin reloadlang`.

## Developer Notes

Key classes:
- `CaptureZones`
- `CapturePoint`
- `CaptureSession`
- `CaptureCommands`
- `ZoneConfigManager`
- `DataMigrationManager`
- `KothManager`

Build from source:
```bash
mvn clean package
```

Support:
- Wiki: https://github.com/logichh/capturezones/wiki
- Discord: https://discord.gg/t96nrf7Nav
