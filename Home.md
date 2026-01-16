# TownyCapture Wiki

Welcome to the TownyCapture wiki, a complete guide for server owners, admins, developers and players. This document describes installation, configuration, commands, gameplay behavior, admin controls, localization, statistics, shops, map integrations and developer notes.

## Quick Overview

TownyCapture adds capturable strategic points to Towny servers. Towns prepare, fight reinforcements and claim zones for rewards. The system includes bossbars, action bars, sounds, shops, statistics, Dynmap and BlueMap integration, Discord webhooks, full JSON localization and more.

## Table of Contents

- Installation  
- Requirements  
- File Layout And Generated Data  
- Global Configuration Reference  
- Per Zone Configuration Reference  
- Commands  
- Permissions  
- Player Experience  
- Capture Mechanics And Reinforcements  
- Rewards System  
- Shop System  
- Statistics System  
- Map Integrations  
- Notifications  
- Capture Cancellation Rules  
- Discord Webhooks  
- Localization  
- Developer Notes  
- Known Gaps  
- Troubleshooting

## Installation

```1. Stop the server.  
2. Place townycapture.jar in plugins folder.  
3. Start the server to generate files.  
4. Edit config.yml and optional language files.  
5. Restart.```

## Requirements

- Spigot or Paper server matching plugin api version  
- Towny plugin required  
- Vault and economy plugin recommended  
- Optional Dynmap, BlueMap, PlaceholderAPI, MythicMobs

## File Layout And Generated Data

The plugin separates global configuration, zone templates and per zone data.

```plugins/TownyCapture/```
  ```config.yml```
  ```zone-template.yml```
  ```capture_points.yml```
  ```statistics.json```
  ```zones/```
    ```zone1_config.yml```
  ```shops/```
    ```zone1_shop.yml```
  ```lang/```
    ```en.json```

* config.yml holds global settings only  
* zone-template.yml provides defaults for new zones  
* id_config.yml contains per zone settings  
* capture_points.yml stores zone state and should not be edited  
* id_shop.yml stores shop data  
* statistics.json stores player statistics

## Global Configuration Reference

### Settings

`settings:`
  `show-chat-messages: true`
  `min-online-players: 5`
  `auto-show-boundaries: true`
  `check-for-updates: true`
  `session-timeout: 3600000`
  `error-throttle-ms: 60000`
  `debug-mode: false`
  `auto-save-interval: 300`
  `max-capture-points: 50`
  `max-active-captures: 10`
  `language: "en"`

### Boundary Visuals

`boundary-visuals:`
  `mode: "ON"`
  `on:`
    `interval-ticks: 10`
    `min-sides: 256`
    `sides-multiplier: 4.0`
    `vertical-range:`
      `min: -10`
      `max: 40`
  `reduced:`
    `interval-ticks: 30`
    `min-sides: 96`
    `sides-multiplier: 2.0`
    `vertical-range:`
      `min: -2`
      `max: 20`

### Sounds

`sounds:`
  `enabled: true`
  `capture-started:`
    `sound: "entity.wither.ambient"`
    `volume: 1.0`
    `pitch: 1.2`

### Statistics

`statistics:`
  `enabled: true`
  `auto-save-interval: 300`
  `command-cooldown: 300`

### Discord

`discord:`
  `enabled: true`
  `webhook-url: "https://discord.com/api/webhooks/..."`
  `use-embeds: true`
  `mention-role: "123456789012345678"`
  `show-coordinates: true`
  `show-rewards-amount: true`
  `rate-limit-ms: 1000`

### Shops

`shops:`
  `enabled: true`
  `defaults:`
    `access-mode: "ALWAYS"`
    `stock-system: "INFINITE"`
    `layout-mode: "SINGLE_PAGE"`
    `pricing-mode: "FIXED"`
    `restock-schedule: "HOURLY"`

### Dynmap

`dynmap:`
  `enabled: true`
  `marker-set: townycapture.markerset`
  `marker-set-label: skull`

### BlueMap

`bluemap:`
  `enabled: false`
  `marker-set: townycapture`
  `marker-set-label: Capture Points`

### Point Types

`point_types:`
  `default: Strategic Point`
  `movecraft: Movecraft`
  `resource: Resource Node`
  `military: Military Base`

### Blocked Commands

`blocked-commands:`
  `- "/home"`
  `- "/spawn"`
  `- "/tp"`

## Per Zone Configuration Reference

Each zone has its own file in zones folder.

### Capture Timing

`capture:`
  `preparation:`
    `duration: 1`
    `show-countdown: true`
  `capture:`
    `duration: 15`

### Rewards

`rewards:`
  `base-reward: 1000.0`
  `reward-type: "hourly"`
  `hourly-mode: "STATIC"`
  `hourly-dynamic:`
    `min: 50`
    `max: 100`
  `hourly-interval: 3600`
  `item-payout: "None"`

### Reinforcements

`reinforcements:`
  `enabled: true`
  `mobs-per-wave: 1`
  `wave-interval: 30`
  `max-mobs-per-point: 50`
  `mob-types:`
    `- "ZOMBIE"`
    `- "SKELETON"`

### Timer Reduction

`timer-reduction:`
  `vanilla:`
    `min: 1`
    `max: 3`

### Weekly Reset

`weekly-reset:`
  `enabled: true`
  `day: FRIDAY`
  `time: "00:00"`

## Commands

### Player Commands

`/cap help  `
`/cap list  `
`/cap info <id>  `
`/cap capture  `
`/cap showzone <id|all>  `
`/cap notifications  `
`/cap stats  `
`/cap shop`

### Admin Commands

`/cap admin  `
`/cap create <id> <type> <radius> <reward>  `
`/cap deletezone <id> CONFIRM  `
`/cap reset <id>  `
`/cap resetall  `
`/cap stop <id>  `
`/cap forcecapture <id> <town>  `
`/cap settype <id> <type>  `
`/cap reload  `
`/cap reloadlang  `
`/cap togglechat <on|off>  `
`/cap protectchunk`

### Zone Config Commands

`/cap zoneconfig <zone> set <path> <value>  `
`/cap zoneconfig <zone> reset [path]  `
`/cap zoneconfig <zone> reload`

### Shop Admin

`/cap shop edit <zone>  `
`/cap shop reload <zone>  `
`/cap shop enable <zone>  `
`/cap shop disable <zone>  `
`/cap shop restock <zone>`

## Permissions

`capturepoints.use  `
`capturepoints.admin  `
`capturepoints.admin.create  `
`capturepoints.admin.delete  `
`capturepoints.admin.reload  `
`capturepoints.admin.stop  `
`capturepoints.admin.forcecapture  `
`capturepoints.admin.reset  `
`capturepoints.admin.settype  `
`capturepoints.admin.togglechat  `
`capturepoints.admin.stats  `
`capturepoints.admin.zoneconfig  `
`capturepoints.admin.shop  `
`capturepoints.shop.use  `
`capturepoints.protectchunk`

## Player Experience

Players entering a zone receive localized messages. During preparation a bossbar shows time remaining. During capture the action bar displays progress and reinforcement kills reduce the timer. Success shows titles and broadcasts. Notifications can be toggled with /cap notifications.

## Capture Mechanics And Reinforcements

* Waves spawn every wave-interval seconds  
* No spawns in last 60 seconds  
* Maximum mobs limited per zone  
* Mobs target only the capturing town  
* Each kill reduces timer by random configured value

## Rewards System

* Per zone rewards  
* Daily or hourly distribution  
* Hourly mode supports STATIC or DYNAMIC  
* Deposits to Towny town bank

## Shop System

* Left click to buy  
* Right click to sell  
* Quantity menu for amounts  
* Uses Towny resident account  
* Admin editor with /cap shop edit

## Statistics System

* Stored in statistics.json  
* GUI via /cap stats  
* Cooldown 5 minutes  
* Admin reset available

## Map Integrations

### Dynmap

* Area colors from zone settings  
* Center marker optional  
* Info window uses language keys

### BlueMap

* Uses configured colors  
* Supports Towny map colors  
* Center skull marker supported

## Notifications

* /cap notifications toggles personal alerts  
* Global messages follow show-chat-messages  
* Action bar uses CMI if present

## Capture Cancellation Rules

* Fails if initiator dies  
* Fails if leaving zone  
* Fails if all disconnect  
* Auto timeout after session limit

## Discord Webhooks

* Embed or plain text  
* Role mentions supported  
* Rate limited  
* Events configurable per type

## Localization

* JSON files in lang folder  
* Fallback to English  
* Placeholders use braces format  
* Reload with /cap reloadlang

## Developer Notes

* Messages via Messages.get  
* Core classes CapturePoint and CaptureSession  
* Build with Maven package

## Known Gaps

Some configuration keys exist but are not yet enforced:

* time-window section  
* allow commands options  
* item-payout usage  
* max-active-captures limit

## Troubleshooting

* Language not changing  
* Check settings.language and run reloadlang.

* Rewards not depositing  
* Verify Vault and economy plugin.

* Too many mobs  
* Adjust wave-interval and max-mobs-per-point.

**Thank you for using TownyCapture.**
