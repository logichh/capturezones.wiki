# CaptureZones Wiki

This wiki reflects the current `CaptureZones` behavior from source for version `1.3.0`.

## Quick Overview

CaptureZones adds capturable zones with per-zone rules, rewards, reinforcements, map markers, shops, statistics, KOTH mode, conquest mode, territories, battlefield repair, Discord alerts, and localization.

Core goals:
- Highly configurable global + per-zone behavior.
- Works with Towny or without Towny (standalone/scoreboard owner platforms).
- Supports both circle and cuboid zones.
- Supports Towny-wide money payouts, capturer-bound potion rewards, Dynmap, BlueMap, and Pl3xMap.
- Individual and team KOTH, including recurring rotations.
- Several conquest matches at once.
- Territories built from several capture points.
- Automatic battlefield repair after fights, with optional WorldEdit arena snapshots.
- Non-destructive schema repair for upgrades, with automatic backups.

New in 1.3.0: see [Upgrading To 1.3.0](#upgrading-to-130), [Territories](#territories) and [Battlefield Repair](#battlefield-repair).

## Table Of Contents

- Installation
- Upgrading To 1.3.0
- Create Your First Zone
- Requirements
- File Layout And Generated Data
- Command Reference
- Permission Reference
- Global Configuration Reference (`config.yml`)
- Per-Zone Configuration Reference (`zone-template.yml` and `zones/*_config.yml`)
- Setup Guides With Examples
- Capture Mechanics
- KOTH Mechanics
- Conquest Mechanics
- Territories
- Battlefield Repair
- Configuration Validation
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
- Addon API
- Developer Notes

## Installation

1. Stop the server.
2. Place `capturezones.jar` in `plugins/`.
3. Start server once to generate data files.
4. Edit `plugins/CaptureZones/config.yml`.
5. Restart or run `/cap admin reload`.
6. Run `/cap admin validate` and fix anything it reports.

Notes:
- Legacy folder migration is supported: `plugins/TownyCapture/` -> `plugins/CaptureZones/`.
- If your server already has existing config/data, use `/cap admin repair` after updating.

## Upgrading To 1.3.0

Every new 1.3.0 feature is off by default. An upgraded server behaves like 1.2.0 until you turn something on.

1. Stop the server and copy `plugins/CaptureZones/` somewhere safe.
2. Replace the old jar with the 1.3.0 jar.
3. Start the server. The migration adds new keys and keeps your existing values. Every file it changes is first copied to `plugins/CaptureZones/backups/1.3.0/<same path>.bak`. If a backup cannot be written, that file is left alone.
4. Run `/cap admin validate`.

Behaviour changes to know about:
- Zones and KOTH hills are shown with particles. Physical beacon and hill marker blocks are no longer placed. Remove any old marker blocks left in the world by hand.
- Explosions no longer break blocks across a protected zone's edge.
- PvP rules apply to arrows, tridents and other projectiles, not only melee.
- Shops compare the full item, so renamed or enchanted copies are not accepted as plain items.
- If the economy rejects a shop payment, the purchase or sale is reversed.
- Creative and spectator players cannot capture unless `settings.allow-creative` or `settings.allow-spectators` is enabled.

To go back to 1.2.0: stop the server, put back the 1.2.0 jar, and restore the `.bak` files from `backups/1.3.0/`. Territories, team KOTH results and repair jobs are ignored by 1.2.0.

## Create Your First Zone

Zone creation commands must be run in game by an operator or a player with `capturezones.admin.create`.

### Create a circular zone

Stand where the center of the zone should be, then run:
```text
/cap admin create <id> <type> <radius> <reward>
```

Example:
```text
/cap admin create spawn_outpost outpost 3 1000
```

Arguments:
- `id`: unique zone ID, up to 32 characters and without spaces. This is used in commands and file names.
- `type`: descriptive zone type, such as `outpost`, `mine`, or `castle`.
- `radius`: radius in chunks; `1` represents approximately 16 blocks.
- `reward`: base economy reward. Use `0` if the zone should not pay money.

The zone center is the player's current location. The plugin creates:
```text
plugins/CaptureZones/zones/<id>_config.yml
```

### Create a cuboid zone with the selector

Start the selector:
```text
/cap admin createcuboid <id> <type> <reward>
```

Example:
```text
/cap admin createcuboid castle courtyard 1500
```

The plugin gives you a Cuboid Corner Selector:

1. Left-click a block to set corner 1.
2. Right-click a block to set corner 2.
3. The zone is created automatically after both corners are selected.

Both corners must be in the same world. The selected Y coordinates define the cuboid's vertical limits.

You can also create a cuboid directly from coordinates:
```text
/cap admin createcuboid <id> <type> <x1> <y1> <z1> <x2> <y2> <z2> <reward>
```

### Configure and verify the zone

Show its boundary:
```text
/cap showzone <id>
```

Inspect it:
```text
/cap info <id>
```

Common configuration examples:
```text
/cap admin zoneconfig <id> set capture.preparation.duration 1
/cap admin zoneconfig <id> set capture.capture.duration 5
/cap admin zoneconfig <id> set rewards.reward-type hourly
/cap admin zoneconfig <id> set rewards.hourly-interval 3600
```

Preparation and capture durations are measured in minutes; the hourly reward interval is measured in seconds.

You can also edit `plugins/CaptureZones/zones/<id>_config.yml` directly, then apply changes with:
```text
/cap admin reload
```

To test the zone, stand inside it and run:
```text
/cap capture
```

Before testing, confirm:
- Your ownership platform is configured under `capture-owners`.
- The player belongs to an allowed owner type.
- `settings.min-online-players` is satisfied.
- The zone's time, weather, cooldown, and recapture conditions allow a capture.
- Vault and an economy provider are installed if the zone uses money rewards.

To permanently remove a zone:
```text
/cap admin deletezone <id>
/cap admin deletezone <id> CONFIRM
```

## Requirements

Required:
- Paper, Purpur or Leaf 1.21.x through 26.3. Paper 26.4 is experimental.
- Java 21 for Minecraft 1.21.x.
- Java 25 for Minecraft 26.1 and newer.

Build target:
- The jar is built for Java 21 and declares `api-version: 1.21`.
- GitHub builds check Paper 1.21, 1.21.11, 26.1, 26.2, 26.3 and 26.4.
- Test results and known limits for 1.3.0: [docs/VERIFICATION.md](https://github.com/logichh/capturezones/blob/main/docs/VERIFICATION.md).

Optional (recommended depending on feature set):
- Towny
- Vault + economy plugin
- Dynmap
- BlueMap
- Pl3xMap
- PlaceholderAPI
- MythicMobs
- WorldGuard (region PvP checks)
- WorldEdit (needed only for `SNAPSHOT` battlefield repair)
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
  potion_rewards.yml
  command-reward-cooldowns.yml
  conquest-state.yml
  territory-state.yml
  koth-schedule.yml
  statistics.json
  zones/
    <zone_id>_config.yml
  shops/
    <zone_id>_shop.yml
  lang/
    en.json
  restoration/
    <zone_id>.job
    <zone_id>.changes
    <zone_id>.schem
    <zone_id>.layout
  backups/
    <version>/
```

Meaning of each file:
- `config.yml`: global plugin settings.
- `zone-template.yml`: defaults for new zone config files.
- `zones/<id>_config.yml`: per-zone behavior overrides.
- `capture_points.yml`: runtime zone state, ownership, coordinates, cooldown state.
- `potion_rewards.yml`: tracks which capturer currently owns each plugin-managed potion reward.
- `command-reward-cooldowns.yml`: persistent per-player and per-zone/event command reward cooldowns. It is created after a command reward first updates cooldown state.
- `shops/<id>_shop.yml`: per-zone shop data.
- `statistics.json`: tracked stats and records.
- `lang/*.json`: localizable text.
- `conquest-state.yml`: active conquest matches, restored after a restart or reload.
- `territory-state.yml`: territory owners and hold progress.
- `koth-schedule.yml`: recurring KOTH timer and last hill, so the rotation continues after a restart.
- `restoration/`: battlefield repair jobs. `.job` and `.changes` hold a running repair; `.schem` and `.layout` hold a saved arena snapshot.
- `backups/<version>/`: copies of files taken before a migration changed them.

Plugin data files are written to a temporary file first and then swapped in, so a crash cannot leave a half-written file.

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
- `/cap territory list`
- `/cap territory info <territory_id>`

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
- `/cap admin conquest <start|stop|status|assign|unassign|zones> [profile] [zone_id]`
- `/cap admin reload`
- `/cap admin reloadlang`
- `/cap admin togglechat <on|off>`
- `/cap admin repair`
- `/cap admin migrate` (alias of `repair`, same behavior)
- `/cap admin validate [zone_id]`

### Admin Territory Commands

- `/cap admin territory create <territory_id>`
- `/cap admin territory add <territory_id> <zone_id>`
- `/cap admin territory remove <territory_id> <zone_id>`
- `/cap admin territory reset <territory_id> confirm`
- `/cap admin territory delete <territory_id> confirm`

Territories cannot be changed while one of their points is in a battle or being repaired. A zone can belong to one territory only, and cannot also be a KOTH or conquest zone.

### Admin Battlefield Repair Commands

- `/cap admin rollback [status]`: show all repair jobs.
- `/cap admin rollback preview <zone_id>`: show what a repair would do.
- `/cap admin rollback pause <zone_id>`
- `/cap admin rollback resume <zone_id>`
- `/cap admin rollback <zone_id> confirm`: repair now.
- `/cap admin snapshot save <zone_id> confirm`: save the arena layout for `SNAPSHOT` mode.
- `/cap admin snapshot info <zone_id>`

### Admin KOTH Commands

- `/cap admin koth status`
- `/cap admin koth start [zone_id ...]`
- `/cap admin koth stop [zone_id|all]`
- `/cap admin koth assign <zone_id>`
- `/cap admin koth unassign <zone_id>`
- `/cap admin koth zones`
- `/cap admin koth pause`: pause the recurring KOTH timer.
- `/cap admin koth resume`
- `/cap admin koth next`: skip to the next recurring event.

KOTH start behavior:
- `/cap admin koth start` with no IDs starts only from assigned zone pool (`koth.activation.zones`).
- If IDs are passed, unassigned IDs are skipped.

### Admin Conquest Commands

Conquest is disabled by default. Enable `conquest.enabled: true` before using these commands.

- `/cap admin conquest start [profile]`
- `/cap admin conquest stop [profile|all]`
- `/cap admin conquest status [profile]`
- `/cap admin conquest assign [profile] <zone_id>`
- `/cap admin conquest unassign [profile] <zone_id>`
- `/cap admin conquest zones [profile]`

Conquest command behavior:
- `profile` defaults to `conquest.default-profile` when omitted.
- `assign` and `unassign` update `config.yml` directly and save it.
- Only zones that exist are used when a match starts.
- Active conquest-managed zones can only be captured by participating configured teams.
- Conquest v1 is intended for Towny owner gameplay. Use `capture-owners.platform: towny` or `auto` with Towny installed.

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

Set a money payout mode:
```text
/cap admin zoneconfig zone1 set rewards.money.payout-mode EACH_ONLINE
```

Set a max money payout recipient cap:
```text
/cap admin zoneconfig zone1 set rewards.money.max-recipients 100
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
- `capturezones.admin.conquest`
- `capturezones.admin.update-notify`
- `capturezones.admin.validate`
- `capturezones.admin.territory`
- `capturezones.admin.rollback`
- `capturezones.admin.snapshot`

All admin nodes default to operators. `/cap territory list|info` needs only `capturezones.use`.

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
- `conquest`
- `potion-rewards`
- `towny`
- `capture-owners`
- `boundary-visuals`
- `sounds`
- `statistics`
- `discord`
- `shops`
- `dynmap`
- `bluemap`
- `pl3xmap`
- `holograms`
- `capture-point`
- `blocked-commands`
- `territories`
- `rollback`

### `settings`

Main global controls:
- `show-chat-messages`
- `allow-creative`: let creative-mode players capture. Default `false`.
- `allow-spectators`: let spectators capture. Default `false`.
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
- `koth.recurring.*`
- `koth.rewards.*`
- `koth.hologram.*`

`koth.gameplay` keys:
- `capture-seconds`: how long the hill must be held.
- `hold-radius-blocks`
- `reset-progress-when-empty`
- `contested-behavior`: `PAUSE`, `RESET`, `CONTINUE` (the current holder keeps earning) or `DECAY` (progress drains).
- `decay-seconds`: progress lost per second while contested with `DECAY`.
- `empty-decay-seconds`: progress lost per second while nobody is on the hill. `0` turns this off.
- `team-mode`: towns, nations or scoreboard teams hold the hill together. Needs a team ownership platform.
- `team-rewards`: `SPLIT` (share the reward), `EACH` (every member gets the full reward) or `HOLDER` (only the player holding at the end).
- `allow-creative`, `allow-spectators`
- `max-duration`: end the event after this long. `0s` means no limit.
- `empty-timeout`: end the event if nobody has been on the hill for this long. `0s` turns this off.
- `min-participants`
- `show-outline`: draw the hill outline with particles.

`koth.recurring` keys:
- `enabled`: when on, this timer is used instead of `koth.schedule.times`.
- `interval`: time between event starts, for example `1h`.
- `downtime`: minimum gap after an event ends.
- `randomize-zones`: pick a random hill from the activation pool.
- `prevent-immediate-repeat`: never use the same hill twice in a row.
- `countdown-seconds`: warning broadcast before the start.

Durations accept values such as `30s`, `5m` and `1h30m`.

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

### `conquest`

Conquest is a ticket-based multi-zone match layer. It reuses normal capture mechanics, but an active conquest profile restricts managed zones to the configured participating owners.

Main settings:
- `conquest.enabled`
- `conquest.default-profile`
- `conquest.tick-interval-seconds`
- `conquest.allow-concurrent-matches`: run several profiles at once. Default `false`.
- `conquest.max-active-matches`
- `conquest.persist-active-matches`: save active matches to `conquest-state.yml` and restore them after a restart or reload.
- `conquest.profiles.<profile>.owner-type`
- `conquest.profiles.<profile>.starting-tickets`
- `conquest.profiles.<profile>.capture-ticket-gain`
- `conquest.profiles.<profile>.capture-ticket-loss`
- `conquest.profiles.<profile>.point-drain`
- `conquest.profiles.<profile>.min-teams`
- `conquest.profiles.<profile>.teams`
- `conquest.profiles.<profile>.zones`
- `conquest.profiles.<profile>.winner-command-rewards.*`

Example:
```yaml
conquest:
  enabled: true
  default-profile: "default"
  tick-interval-seconds: 30
  profiles:
    default:
      owner-type: "town"
      starting-tickets: 500
      capture-ticket-gain: 0
      capture-ticket-loss: 25
      point-drain: 1
      min-teams: 2
      teams:
        - Northhold
        - Southport
      zones:
        - lumber_mill
        - river_crossing
        - iron_mine
      winner-command-rewards:
        enabled: false
        recipient: "ONLINE_OWNER"
        execution: "CONSOLE"
        chance: 100.0
        cooldown:
          player-seconds: 0
          event-seconds: 0
        conditions:
          min-player-count: 1
        commands:
          - "give %player% diamond 1"
```

Ticket rules:
- Every team starts with `starting-tickets`.
- On successful capture, the new owner gains `capture-ticket-gain` tickets if greater than zero.
- The previous owner loses `capture-ticket-loss` tickets when another team takes their point.
- Every conquest tick, a team loses `point-drain` tickets for each enemy-controlled conquest point.
- The match ends when one or zero teams have tickets remaining.

Winner command rewards:
- Run after a conquest winner is determined.
- Use the same execution, chance, weighted-group, per-command, and placeholder behavior as per-zone command rewards.
- `ONLINE_OWNER` targets eligible online members of the winning owner.
- `%event%` contains the conquest profile name.
- `cooldown.event-seconds` applies a shared cooldown to that conquest profile.

Safety limits:
- Minimum tick interval is 5 seconds.
- Starting tickets are clamped to a maximum of 100000.
- Per-event ticket gain/loss/drain values are clamped.

Concurrent matches:
```yaml
conquest:
  allow-concurrent-matches: true
  max-active-matches: 10
  persist-active-matches: true
```
- Active matches cannot share zones.
- A town or nation can take part in more than one match when those matches use different zones.
- Each match keeps its own teams, tickets, zones and start time.
- Matches saved by 1.1.x cannot be restored, because those versions did not store match state.

### `potion-rewards`

Global refresh behavior for capturer-bound potion rewards.

```yaml
potion-rewards:
  refresh-interval-ticks: 160
```

Notes:
- Individual effects are configured per zone under `rewards.potion-effects`.
- The plugin refreshes short-duration effects instead of applying unsafe permanent effects.
- The previous capturer loses plugin-managed effects when another player captures the zone.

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

KOTH alert toggles added in 1.1.5:
- `alerts.koth-activated`
- `alerts.koth-stopped`
- `alerts.koth-captured`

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

### `dynmap`, `bluemap`, and `pl3xmap`

Global map defaults:
- marker-set ID/label
- center marker behavior
- icons

Pl3xMap global example:
```yaml
pl3xmap:
  enabled: true
  layer-id: capturezones
  layer-label: Capture Zones
  priority: 10
  center-marker:
    enabled: true
    icon: "blueflag"
```

Pl3xMap notes:
- Install Pl3xMap on the server first.
- Keep `Pl3xMap` as an optional dependency; CaptureZones starts without it.
- Global `pl3xmap.enabled` must be true.
- Per-zone `pl3xmap.enabled` must also be true.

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

### `territories`

Groups of capture points that are owned together. See [Territories](#territories).

```yaml
territories:
  enabled: false
  groups: {}
```

### `rollback`

Global limits for battlefield repair. Per-zone repair settings live in each zone file. See [Battlefield Repair](#battlefield-repair).

```yaml
rollback:
  tick-budget-ms: 2            # maximum time per tick spent repairing
  max-snapshot-blocks: 2000000 # largest arena a snapshot may cover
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
- `pl3xmap`
- `rollback`

### `capture`

- `capture.preparation.duration`
- `capture.preparation.show-countdown`
- `capture.capture.duration`
- `capture.capture.keep-inventory-on-death`
- PvP/build/item/explosion/teleport/claim/home toggles
- `capture.allow-commands`

### `rewards`

- `rewards.base-reward`
- `rewards.money.payout-mode`
- `rewards.money.max-recipients`
- `rewards.money.batch-size`
- `rewards.reward-type` (`hourly` or `daily`)
- `rewards.hourly-mode` (`STATIC` or `DYNAMIC`)
- `rewards.hourly-dynamic.min/max`
- `rewards.hourly-interval`
- `rewards.item-payout` (legacy)
- `rewards.item-rewards.*` (modern)
- `rewards.permission-modifiers.*`
- `rewards.permission-rewards.*`
- `rewards.potion-effects.*`
- `rewards.command-rewards.*`

Money payout modes:
- `OWNER_ACCOUNT`: default. Pays the controlling owner account, matching previous behavior.
- `SPLIT_ONLINE`: splits one configured reward across online eligible town/nation residents.
- `EACH_ONLINE`: pays each online eligible town/nation resident the full configured reward.
- `EACH_RESIDENT`: pays every resolved Towny resident account, including offline residents.

Example:
```yaml
rewards:
  base-reward: 1000.0
  money:
    payout-mode: "EACH_ONLINE"
    max-recipients: 100
    batch-size: 25
```

Town payout notes:
- Town-wide payout modes require Towny ownership and a working economy path.
- If Towny is not the active owner platform, payout falls back to owner-account behavior.
- `max-recipients: 0` means no recipient cap.
- Large resident payouts should use conservative `max-recipients` values.
- Reward statistics, broadcasts, and Discord reward messages use the actual paid total.

Capturer potion rewards:
```yaml
rewards:
  potion-effects:
    enabled: true
    duration-ticks: 260
    effects:
      - { type: "SPEED", amplifier: 0, particles: true, icon: true, ambient: true }
      - { type: "STRENGTH", amplifier: 0, duration-ticks: 260, particles: true, icon: true, ambient: true }
```

Potion notes:
- Effects go to the player who initiated the successful capture.
- Effects are tracked per zone in `potion_rewards.yml`.
- When another player captures the zone, the previous capturer stops receiving the effects.
- The plugin only removes matching short plugin-managed effects; it avoids wiping stronger or unrelated potion effects.

Command rewards:
```yaml
rewards:
  command-rewards:
    enabled: true
    execution: "CONSOLE"
    chance: 100.0
    cooldown:
      player-seconds: 300
      zone-seconds: 60
    conditions:
      min-participation-seconds: 30
      min-kills: 0
      min-player-count: 1
    commands:
      - "give %player% diamond 1"
    triggers:
      capture:
        enabled: true
        recipient: "INITIATOR"
        commands: []
      loss:
        enabled: false
        recipient: "ONLINE_OWNER"
        commands: []
      hourly-control:
        enabled: false
        recipient: "ONLINE_OWNER"
        commands: []
      daily-control:
        enabled: false
        recipient: "ONLINE_OWNER"
        commands: []
      koth-win:
        enabled: false
        recipient: "INITIATOR"
        commands: []
```

Available triggers:
- `capture`: successful normal capture.
- `loss`: the previous owner loses the zone.
- `hourly-control`: hourly control payout cycle.
- `daily-control`: daily control payout cycle.
- `koth-win`: a player wins an active KOTH.

Recipient modes:
- `INITIATOR`: the player who initiated the capture or won KOTH.
- `PARTICIPANTS`: all tracked eligible capture participants.
- `ONLINE_OWNER`: eligible online members of the reward owner.
- `MVP`: the participant with the most kills, then the most participation time.
- `RANDOM_PARTICIPANT`: one random eligible participant.
- `ALL_OWNER`: every known member of the controlling town, nation, scoreboard team or standalone owner, including offline members. Requires `CONSOLE` execution, and the command must accept offline names or UUIDs.

For large owners, `rewards.command-rewards.max-recipients` limits one reward run and `rewards.command-rewards.batch-size` spreads the commands across server ticks.

Execution modes:
- `CONSOLE`: dispatches the command as the server console.
- `PLAYER`: makes the selected online recipient execute the command.

Command reward notes:
- Command rewards are disabled by default.
- Trigger settings can override recipient, execution, chance, cooldowns, conditions, and commands.
- For `capture`, the top-level `commands` list is used when `triggers.capture.commands` is empty.
- A leading `/` in a configured command is optional.
- `chance` is a percentage from `0.0` to `100.0`.
- `min-player-count` checks the eligible player pool before a single-recipient mode chooses its recipient.
- Cooldowns persist in `command-reward-cooldowns.yml`.

Command entries may be plain strings or maps with per-command settings:
```yaml
commands:
  - { command: "give %player% diamond 1", chance: 25.0, execution: "CONSOLE" }
  - { command: "give %player% emerald 3", group: "loot", weight: 10 }
  - { command: "give %player% gold_ingot 5", group: "loot", weight: 5 }
```

Commands in the same non-empty `group` form a weighted pool; one entry is selected from that group.

Available placeholders:
- `%player%`
- `%player_uuid%`
- `%owner%`
- `%owner_type%`
- `%previous_owner%`
- `%new_owner%`
- `%zone%`
- `%zone_id%`
- `%trigger%`
- `%event%`
- `%participation_seconds%`
- `%kills%`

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
- leave decay
- leave grace
- capture cooldown + anti-instant-recapture

Contested progress policies (`capture-conditions.contested.progress-policy`):
- `PAUSE`: the timer stops while contested.
- `CONTINUE`: the side that already holds progress keeps earning while contested.
- `DECAY`: `decay-seconds` are added back to the timer for every second contested.
- `ROLLBACK`: like `DECAY`, but stronger (`rollback-seconds`).

Leave decay drains progress while nobody from the capturing side is inside:
```yaml
capture-conditions:
  leave-decay:
    enabled: true
    seconds: 1
```

`ROLLBACK` here only reverses the capture timer. It does not repair blocks; that is [Battlefield Repair](#battlefield-repair).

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
- `show-counts`: show attacker and defender counts
- contested/grace title support
- color stage settings
- death title format

### `hologram`

- per-zone hologram enable
- line templates and layout controls

### `dynmap`, `bluemap`, and `pl3xmap` (per-zone)

- marker/area visibility
- styles, colors, and details

Pl3xMap per-zone example:
```yaml
pl3xmap:
  enabled: true
  line-width: 2
  line-opacity: 0.8
  fill-opacity: 0.3
  colors:
    unclaimed: "#808080"
    controlled: "#8B0000"
    capturing: "#FFA500"
```

### `rollback` (per-zone)

Battlefield repair for this zone. Off by default.

```yaml
rollback:
  enabled: false
  mode: CHANGES        # CHANGES or SNAPSHOT
  delay: "5m"          # wait after the battle ends before repairing
  min-y: null          # required for circular SNAPSHOT arenas
  max-y: null
  triggers:
    capture-complete: true
    capture-cancelled: true
    capture-failed: true
    koth-ended: true
    conquest-ended: true
  restore:
    broken-blocks: true
    placed-blocks: true
    explosions: true
    fluids: true
    fire: true
    containers: true
  protection:
    prevent-block-drops: true
    prevent-container-looting: true
    prevent-item-duplication: true
    lock-during-restoration: true
  blocks-per-tick: 100
  cooldown-after-restore: "30s"
```

- `triggers` choose which events start a repair.
- `restore` chooses what is put back.
- Every `protection` setting must stay `true`, or validation refuses the zone. They stop players duplicating items from blocks that will be restored.

## Setup Guides With Examples

Ready-to-merge example files for the newer guides are in [docs/examples](https://github.com/logichh/capturezones/tree/main/docs/examples).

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

### Guide 7: Pay every online town member when a town owns a zone

Requirements:
- Towny enabled.
- Vault and an economy provider installed, or Towny economy support configured.
- Zone ownership should be town or nation based.

In a zone config:
```yaml
rewards:
  base-reward: 1000.0
  money:
    payout-mode: "EACH_ONLINE"
    max-recipients: 100
    batch-size: 25
```

Useful alternatives:
- `OWNER_ACCOUNT`: pay only the controlling owner account.
- `SPLIT_ONLINE`: split one reward across online owner members.
- `EACH_RESIDENT`: pay every resolved Towny resident account, including offline residents.

Reload:
```text
/cap admin zoneconfig zone1 reload
```

### Guide 8: Give the capturer a potion reward while they own the zone

In the zone config:
```yaml
rewards:
  potion-effects:
    enabled: true
    duration-ticks: 260
    effects:
      - { type: "SPEED", amplifier: 0, particles: true, icon: true, ambient: true }
```

Optional global refresh setting in `config.yml`:
```yaml
potion-rewards:
  refresh-interval-ticks: 160
```

Behavior:
- The player who started the successful capture gets the effect.
- The effect is refreshed while the zone still belongs to that capturer.
- If another player captures the zone, the old capturer stops receiving the effect and the new capturer receives it.

### Guide 9: Set up Pl3xMap markers

Requirements:
- Pl3xMap installed and enabled.
- CaptureZones 1.1.4 or newer.

In `config.yml`:
```yaml
pl3xmap:
  enabled: true
  layer-id: capturezones
  layer-label: Capture Zones
  priority: 10
  center-marker:
    enabled: true
    icon: "blueflag"
```

In each zone config or in `zone-template.yml` for new zones:
```yaml
pl3xmap:
  enabled: true
  line-width: 2
  line-opacity: 0.8
  fill-opacity: 0.3
  colors:
    unclaimed: "#808080"
    controlled: "#8B0000"
    capturing: "#FFA500"
```

Reload:
```text
/cap admin reload
```

### Guide 10: Set up a conquest minigame

Requirements:
- Towny installed and active.
- Capture owner platform set to `auto` or `towny`.
- At least two Towny owner teams.
- At least one assigned zone, preferably three or more for Battlefield-style gameplay.

Recommended owner setup:
```yaml
capture-owners:
  platform: towny
  allowed: [town]
  default-owner-type: town
```

Conquest profile example:
```yaml
conquest:
  enabled: true
  default-profile: "default"
  tick-interval-seconds: 30
  profiles:
    default:
      owner-type: "town"
      starting-tickets: 500
      capture-ticket-gain: 0
      capture-ticket-loss: 25
      point-drain: 1
      min-teams: 2
      teams:
        - Northhold
        - Southport
      zones:
        - lumber_mill
        - river_crossing
        - iron_mine
```

Admin workflow:
```text
/cap admin conquest assign default lumber_mill
/cap admin conquest assign default river_crossing
/cap admin conquest assign default iron_mine
/cap admin conquest zones default
/cap admin conquest start default
/cap admin conquest status
/cap admin conquest stop
```

Gameplay behavior:
- Only configured teams can capture conquest-managed zones while the match is active.
- Captures use normal zone capture rules, timers, protection, reinforcements, and rewards.
- Tickets appear in actionbars, admin status, and map popups.

### Guide 11: Run commands after a successful capture

Edit the zone's `zones/<zone_id>_config.yml`:
```yaml
rewards:
  command-rewards:
    enabled: true
    execution: "CONSOLE"
    cooldown:
      player-seconds: 300
      zone-seconds: 60
    conditions:
      min-participation-seconds: 30
      min-kills: 1
      min-player-count: 2
    triggers:
      capture:
        enabled: true
        recipient: "PARTICIPANTS"
        commands:
          - "give %player% diamond 1"
          - "broadcast %player% helped %owner% capture %zone%"
```

Run `/cap admin reload` after editing. Each eligible tracked participant receives the configured commands. Use `INITIATOR` if only the initiating capturer should receive them.

### Guide 12: Repair a battlefield after each fight

In the zone config, allow building during captures and turn on repair:
```yaml
capture:
  capture:
    allow-block-break: true
    allow-block-place: true
    allow-explosions: true
rollback:
  enabled: true
  mode: CHANGES
  delay: 5m
  cooldown-after-restore: 30s
  blocks-per-tick: 100
```

Then:
```text
/cap admin reload
/cap admin validate arena1
```

Five minutes after a capture ends, every block that was broken, placed, burned, flooded or blown up is put back, including chest contents.

For a dedicated arena you can restore a saved copy instead:
1. Install WorldEdit.
2. Set `rollback.mode: SNAPSHOT`. For a circular zone, also set `rollback.min-y` and `rollback.max-y`.
3. Build the arena, then run `/cap admin snapshot save arena1 confirm`.
4. If you move or resize the zone, save the snapshot again.

### Guide 13: Build a castle territory from three points

Create the three zones first (`courtyard`, `gatehouse`, `throne_room`). Then in `config.yml`:
```yaml
territories:
  enabled: true
  groups:
    castle:
      display-name: Castle
      points: [courtyard, gatehouse, throne_room]
      required-points: 3
      hold-duration: 60s
      lose-control-on-point-loss: true
      bossbar: true
      actionbar: false
      rewards:
        individual-point-rewards: false
        territory-rewards: true
        cooldown: 1h
        interval: 0s
        money: 300
        items: [EMERALD]
        permissions: []
```

Or build it with commands:
```text
/cap admin territory create castle
/cap admin territory add castle courtyard
/cap admin territory add castle gatehouse
/cap admin territory add castle throne_room
```

Set `required-points: 2` for a majority territory instead of all points.

### Guide 14: Team KOTH

In `config.yml` (a scoreboard team uses the `town` owner type):
```yaml
capture-owners:
  platform: scoreboard
  allowed: [town]
  default-owner-type: town
koth:
  enabled: true
  schedule:
    enabled: false
  activation:
    selection-mode: LIST
    zones: [hill]
  gameplay:
    capture-seconds: 180
    hold-radius-blocks: 5
    contested-behavior: CONTINUE
    team-mode: true
    team-rewards: SPLIT
    max-duration: 30m
    empty-timeout: 5m
    min-participants: 1
```

With Towny, use `platform: towny` and `allowed: [town]` or `[nation]` instead.

### Guide 15: Hourly KOTH rotation

In `config.yml`:
```yaml
koth:
  enabled: true
  schedule:
    enabled: false
  activation:
    selection-mode: RANDOM
    zones: [hill, fort]
    max-zones: 1
  recurring:
    enabled: true
    interval: 1h
    downtime: 10m
    randomize-zones: true
    prevent-immediate-repeat: true
    countdown-seconds: 30
  gameplay:
    max-duration: 30m
    contested-behavior: DECAY
    decay-seconds: 1
```

Use `/cap admin koth pause`, `resume` and `next` to control the rotation.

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
- active conquest-managed zones block non-participant captures
- creative and spectator players cannot capture unless allowed in `settings`

Protection:
- Explosions cannot break blocks across a protected zone's edge.
- Zone PvP rules apply to projectiles (arrows, tridents and similar) as well as melee.
- With WorldGuard installed, region PvP settings are respected.

## KOTH Mechanics

KOTH is optional and isolated from normal capture sessions.

Behavior:
- Scheduled, recurring or admin-started events activate selected zones.
- Players must hold the hill radius for `koth.gameplay.capture-seconds`.
- Hold radius uses square checks.
- Contested behavior supports `PAUSE`, `RESET`, `CONTINUE` or `DECAY`.
- In team mode, members of the same town, nation or scoreboard team hold the hill together and share the result.
- Events can end after `max-duration`, or after `empty-timeout` with nobody on the hill.
- Rewards can include money, items, permissions.
- The per-zone `koth-win` command reward trigger can reward the winner.
- Active KOTH info appears in map info windows.
- Optional KOTH hologram style can be enabled.
- The hill outline is drawn with particles. No blocks are placed.
- Discord can announce KOTH activation, manual stop, and capture.
- The recurring timer is saved in `koth-schedule.yml`, so the rotation continues after a restart.

## Conquest Mechanics

Conquest is optional and layered on top of normal capture zones.

Behavior:
- A profile defines teams, zones, owner type, starting tickets, and ticket drain.
- Starting a match cancels active captures in conquest-managed zones.
- Normal capture mechanics still decide who takes a point.
- Non-participant owners cannot capture conquest-managed zones while the match is active.
- Capturing a point can add tickets to the new owner and remove tickets from the previous owner.
- Ticket drain runs every `conquest.tick-interval-seconds`.
- Teams lose tickets based on enemy-controlled conquest points.
- The match ends when one team remains above zero tickets.
- The winning owner's online members can receive commands configured under `winner-command-rewards`.
- With `allow-concurrent-matches`, several profiles can run at once on separate zones.

Visibility:
- Ticket status is broadcast after capture ticket changes.
- Ticket status is sent in actionbars during conquest ticks.
- Ticket status is included in Dynmap, BlueMap, and Pl3xMap info windows/popups where supported.

## Territories

A territory is a group of capture points that are owned together, such as a castle made of a courtyard, a gatehouse and a throne room.

How control works:
- An owner gains the territory after holding `required-points` of its points for `hold-duration`.
- Set `required-points` to the number of points for "hold everything", or lower for a majority.
- With `lose-control-on-point-loss: true`, the territory returns to neutral as soon as the owner falls below the required number.
- Progress can be shown on a boss bar or action bar.
- Ownership and hold progress are saved in `territory-state.yml`.

Rewards:
- Territories can pay money, items, permissions and command rewards.
- `individual-point-rewards: false` stops the points paying their own rewards while they are part of a territory.
- `cooldown` limits how often the territory reward is paid; `interval` pays it repeatedly while held (`0s` = only on gaining control).

Rules:
- A zone can belong to one territory only.
- A territory zone cannot also be a KOTH or conquest zone.
- Territories cannot be edited while one of their points is in a battle or being repaired.

See [Guide 13](#guide-13-build-a-castle-territory-from-three-points).

## Battlefield Repair

Battlefield repair puts a zone's terrain back after a fight. It is separate from the `ROLLBACK` contested policy, which only reverses the capture timer.

Modes:
- `CHANGES`: records every block that changes inside the zone (broken, placed, burned, flooded, exploded) and puts the originals back. Chest and container contents are restored too. Needs no other plugin.
- `SNAPSHOT`: restores a saved WorldEdit copy of the whole arena. Best for dedicated arenas. Save it with `/cap admin snapshot save <zone_id> confirm`. A restore is refused if the zone no longer matches the saved layout.

How a repair runs:
1. A trigger fires (capture completed, cancelled or failed, KOTH ended, conquest ended).
2. CaptureZones waits `delay`.
3. Blocks are restored `blocks-per-tick` at a time, within `rollback.tick-budget-ms` per tick, so the server does not lag.
4. The zone cannot be captured again until `cooldown-after-restore` has passed.

Players standing in a block that is being restored are teleported to the world spawn. If the spawn is unsafe or inside the arena, the repair stops and names the player; move them clear and retry.

Crash safety:
- Progress is written to `restoration/<zone_id>.job` and `restoration/<zone_id>.changes`.
- On startup, CaptureZones finishes any repair that was running when the server stopped.
- If the saved data does not match the world (the zone was moved, the journal is incomplete, or a snapshot was interrupted), the zone is **locked** instead and the server log says why.
- To clear a lock: read the log line, check and fix the arena by hand or with WorldEdit, then stop the server and move `restoration/<zone_id>.job` and `restoration/<zone_id>.changes` out of the folder.

In testing, 100,000 blocks were restored with zero mismatches in about 11 seconds at 500 blocks per tick. Speed depends on your machine and settings.

See [Guide 12](#guide-12-repair-a-battlefield-after-each-fight).

## Configuration Validation

```text
/cap admin validate
/cap admin validate <zone_id>
```

Checks `config.yml` and every zone file, and names the exact key to fix. It reports, for example:
- KOTH selection mode, missing KOTH zones, bad durations and duplicate schedule times.
- Team KOTH enabled without a team ownership platform.
- Conquest zones that are missing or also used by a territory or KOTH.
- Territory errors.
- Repair settings that cannot work, such as `SNAPSHOT` without WorldEdit or a saved snapshot.
- Unknown item names in item rewards.
- No economy provider when money rewards are used.

Run it after every upgrade and after large config changes.

## Rewards System

Supports:
- economy rewards
- Towny-wide economy payout modes
- item rewards (legacy + modern list)
- permission-based reward modifiers
- permission grant rewards (temporary/permanent)
- capturer-bound potion effects
- trigger-based command rewards

Distribution modes:
- one-time capture completion
- scheduled zone reward behavior (hourly/daily)
- ownership loss, KOTH win, and conquest win command triggers

Economy payout mode reference:
- `OWNER_ACCOUNT`: pays the owner account only.
- `SPLIT_ONLINE`: splits the configured reward across online eligible owner members.
- `EACH_ONLINE`: pays the configured reward to every online eligible owner member.
- `EACH_RESIDENT`: pays the configured reward to every resolved Towny resident account.

Performance notes:
- Keep `rewards.money.max-recipients` realistic for large towns.
- Use conservative payout values with `EACH_ONLINE` and `EACH_RESIDENT` because total paid can exceed `base-reward`.
- Failed economy deposits are counted and logged without failing the whole reward cycle.
- Bukkit, Towny, and Vault calls stay on the server thread.

Potion reward notes:
- Potion rewards are refreshed periodically instead of being permanent.
- The effect owner is the initiating capturer, not every town member.
- On reload or player join, valid online capturers receive their active effects again.
- On disable, the plugin stops refreshing effects; short durations naturally expire.

Command reward notes:
- Capture participation time, player kills, and reinforcement kills are tracked for conditions and placeholders.
- Overall trigger chance and per-command chance are independent.
- Per-player and per-zone/event cooldowns survive restarts.
- Weighted groups select one command from each configured group; ungrouped commands are evaluated individually.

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

Safety:
- Items are compared in full, including name, enchantments and other metadata. A renamed or enchanted copy is not accepted as the plain item.
- If the economy rejects a payment, the purchase or sale is reversed, so the player keeps their items or money.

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

Pl3xMap:
- custom layer with zone polygons/circles
- optional center marker
- per-zone line/fill controls
- conquest ticket status in popups

KOTH map behavior:
- active KOTH zones show KOTH-specific info
- returns to normal when KOTH ends

Conquest map behavior:
- active conquest zones include ticket status in map info windows/popups.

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
- KOTH activation, stop, and capture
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
- `rollback_status`: battlefield repair state for the zone.
- `rollback_progress`: repair progress in percent.
- `rollback_remaining`: seconds until a pending repair starts.
- `koth_holder`: player or team holding the hill.
- `koth_team`: holding team in team mode.
- `koth_contested`
- `attackers`: players of the capturing side inside the zone.
- `defenders`: players of the owning side inside the zone.

Territory placeholders:
- `%capturezones_territory_<territoryId>_<field>%`

Supported territory `<field>` values:
- `display`
- `owner`
- `status`
- `progress`: points currently held.
- `required`
- `candidate`: the owner working towards control.

## Repair And Migration

Commands:
- `/cap admin repair`
- `/cap admin migrate` (same behavior)

Behavior:
- non-destructive add-missing schema repair
- does not overwrite valid existing values
- repairs core plugin-owned files and zone/shop/stat schemas
- copies every file to `backups/<version>/<same path>.bak` before changing it; if the copy fails, the file is left alone

Repair scope order:
1. `config.yml`
2. `zone-template.yml`
3. `capture_points.yml`
4. `potion_rewards.yml`
5. `shops/*.yml`
6. `statistics.json`
7. `zones/*_config.yml`

## Removed Legacy Commands

Removed from active command surface:
- `/cap settype`
- `/cap test`
- `/cap testall`
- `/cap protectchunk`

Admin commands are now consolidated under:
- `/cap admin ...`

## Troubleshooting

Start here:
- Run `/cap admin validate`. Most setup mistakes are reported with the exact key to fix.

Capture does not start:
- Check `settings.min-online-players`.
- Creative and spectator players cannot capture unless `settings.allow-creative` / `allow-spectators` are enabled.
- The zone may be waiting for a battlefield repair or its `cooldown-after-restore`. Check `/cap admin rollback status`.
- Check per-zone cooldown/time-window/weather rules.
- Check max active captures (`settings.capture-concurrency.*`).
- If zone is KOTH-managed, use KOTH flow instead.
- If conquest is active, confirm the capturing owner is listed in `conquest.profiles.<profile>.teams`.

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
- For town-wide payout modes, verify Towny is installed and `capture-owners.platform` is `auto` or `towny`.
- Check `rewards.money.payout-mode`; `OWNER_ACCOUNT` does not pay individual residents.
- Check `rewards.money.max-recipients`; a low cap limits who gets paid.
- For `EACH_RESIDENT`, confirm resident accounts can be resolved by Towny/economy.

No map markers:
- Ensure Dynmap/BlueMap/Pl3xMap is installed and enabled in `config.yml`.
- For Pl3xMap, check both global `pl3xmap.enabled` and per-zone `pl3xmap.enabled`.

Conquest does not start:
- Set `conquest.enabled: true`.
- Ensure the profile has at least `min-teams` valid team names.
- Ensure the profile has valid existing zone IDs.
- Ensure Towny owner names match real towns/nations for the configured `owner-type`.
- Run `/cap admin conquest zones <profile>` and `/cap admin conquest status`.

Potion reward does not apply:
- Enable `rewards.potion-effects.enabled` in the zone config.
- Use current Bukkit potion effect names such as `SPEED`, `STRENGTH`, `RESISTANCE`, or `HASTE`.
- Make sure the capturer is online; offline players receive valid active effects again on join.
- Check `potion-rewards.refresh-interval-ticks` and `rewards.potion-effects.duration-ticks`.

Command reward does not run:
- Enable both `rewards.command-rewards.enabled` and the intended trigger.
- Confirm the trigger has commands; only `capture` falls back to the top-level `commands` list.
- Check overall and per-command `chance` values.
- Check participation, kill, eligible-player, player-cooldown, and zone/event-cooldown conditions.
- `PLAYER` execution requires the selected recipient to be online and able to run the command.
- Review the server log for failed command dispatches.

Language not switching:
- Verify `settings.language` matches file name in `/lang`.
- Run `/cap admin reloadlang`.

Battlefield repair does not run:
- Check `rollback.enabled` in the zone file and that the event is enabled under `rollback.triggers`.
- Keep every `rollback.protection` setting `true`.
- `SNAPSHOT` mode needs WorldEdit and a saved snapshot that matches the zone. Save it again after moving or resizing the zone.
- Circular `SNAPSHOT` zones need `rollback.min-y` and `rollback.max-y`.
- "Restoration locked": read the server log for the zone, then follow the lock steps in [Battlefield Repair](#battlefield-repair).

Territory never changes hands:
- Check `territories.enabled: true`.
- The owner must hold `required-points` points for the full `hold-duration`.
- Check that each point is listed in only one territory and is not a KOTH or conquest zone.

Old beacon or hill blocks are still in the world:
- 1.3.0 no longer places them. Remove leftovers by hand.

## Addon API

CaptureZones registers a Bukkit service for addon plugins.

- Service interface: `com.logichh.capturezones.api.CaptureZonesApi`
- Result type: `com.logichh.capturezones.api.CaptureZonesActionResult`
- Current API version: `1.2.0` (`CaptureZonesApi.API_VERSION`)

```java
RegisteredServiceProvider<CaptureZonesApi> rsp =
    Bukkit.getServicesManager().getRegistration(CaptureZonesApi.class);
CaptureZonesApi api = rsp == null ? null : rsp.getProvider();
```

Add `depend: [CaptureZones]` to your addon's `plugin.yml`.

Exposed:
- Snapshots: overview, zones, active captures, KOTH, conquests, shops, statistics, configs, data files.
- Actions: zone lifecycle, capture controls, KOTH and conquest controls, shop controls, stats controls, config writes and reloads.
- `getCapabilities()` for feature checks.

Added in 1.1.0:
```java
api.getConquestsSnapshot();
api.startConquest("weekend_war");
api.stopConquest("weekend_war", "Event ended", true);
api.stopAllConquests("Server maintenance", true);
```

Added in 1.2.0:
```java
api.getTerritoriesSnapshot();
api.getRestorationSnapshot();
api.getValidationSnapshot();
api.manageTerritory("add", "castle", "gatehouse", false);
api.manageRestoration("restore", "arena1", true);
```

The 1.2.0 methods have default implementations, so addons built for 1.1.0 keep working.

## Developer Notes

Key classes:
- `CaptureZones`
- `CapturePoint`
- `CaptureSession`
- `CaptureCommands`
- `ZoneConfigManager`
- `DataMigrationManager`
- `KothManager`
- `ConquestManager`
- `PotionRewardManager`
- `CommandRewardManager`
- `Pl3xMapProvider`
- `TerritoryManager`
- `RollbackManager`
- `BattleCommands`
- `StateWriter`

Build from source:
```bash
mvn clean package
```

Compatibility profiles: `paper-1.21.11`, `paper-26.1`, `paper-26.2`, `paper-26.3`, `paper-26.4`. Example: `mvn -P paper-26.3 clean package`.

Changelog: [CHANGELOG.md](https://github.com/logichh/capturezones/blob/main/CHANGELOG.md)

Support:
- Wiki: https://github.com/logichh/capturezones/wiki
- Discord: https://discord.gg/t96nrf7Nav
