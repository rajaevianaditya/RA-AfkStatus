# RA-AfkStatus — Documentation

**Version:** 1.0
**Author:** RajaAditya
**Website:** https://rajaaditya.my.id/
**Supported:** Paper 1.21.x (1.21, 1.21.1, 1.21.2, 1.21.3, 1.21.4)
**Dependencies:** PlaceholderAPI (required)

---

## Table of Contents

1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [AFK Detection System](#afk-detection-system)
5. [Commands](#commands)
6. [Permissions](#permissions)
7. [Configuration — config.yml](#configuration--configyml)
8. [Messages — messages.yml](#messages--messagesyml)
9. [PlaceholderAPI](#placeholderapi)
10. [Anti-Piston Abuse](#anti-piston-abuse)
11. [FAQ](#faq)

---

## Overview

RA-AfkStatus is a lightweight standalone plugin for Paper 1.21.x that detects and manages AFK (Away From Keyboard) status for players. It is designed for OneBlock servers where players frequently leave their characters idle during AFK farms.

Key features:

- Automatic AFK detection based on position tracking
- Manual AFK toggle via `/afk` command
- Anti-piston abuse protection (3-block exit threshold)
- Admin AFK list (`/afk list`)
- Live config reload (`/afk reload`)
- PlaceholderAPI support
- Separate `messages.yml` for full customization
- No island plugin dependencies
- Console-compatible commands

---

## Requirements

| Dependency     | Type     | Version |
| -------------- | -------- | ------- |
| Paper          | Server   | 1.21.x  |
| Java           | Runtime  | 21      |
| PlaceholderAPI | Required | 2.11+   |

---

## Installation

1. Download `RA-AfkStatus-1.0.jar`
2. Put it inside your server `plugins/` folder
3. Ensure PlaceholderAPI is installed
4. Start or restart the server
5. Plugin automatically generates `config.yml` and `messages.yml`
6. Run `/afk reload` after editing configuration

> No restart required after editing configuration files.

---

## AFK Detection System

### How It Works

A repeating scheduler runs every **30 seconds** and checks each online player:

1. Records player's current position
2. Compares with last recorded position
3. If position hasn't changed for `afk-timeout-minutes` → player is marked AFK
4. When AFK player moves ≥ 3 blocks from AFK entry position → AFK removed

### Automatic Detection

| Trigger                  | Action                             |
| ------------------------ | ---------------------------------- |
| No movement for X minute | Player marked AFK (auto)           |
| Moved ≥ 3 blocks         | AFK removed automatically          |
| Player join              | Initialized in tracking system     |
| Player quit              | Removed from all tracking maps     |

### Manual Toggle

| Command | Action                                       |
| ------- | -------------------------------------------- |
| `/afk`  | Toggle AFK on if not AFK, off if already AFK |

---

## Commands

Main command: `/afk`

### Player Commands

| Command | Description       | Permission |
| ------- | ----------------- | ---------- |
| `/afk`  | Toggle AFK status | None       |

### Admin Commands

| Command       | Description        | Permission             |
| ------------- | ------------------ | ---------------------- |
| `/afk list`   | List all AFK playe | `raafkstatus.list`     |
| `/afk reload` | Reload config file | `raafkstatus.reload`   |

### Command Output Examples

**`/afk` (player)**
```
[RA-AfkStatus] You are now marked as AFK.
```

**`/afk list`**
```
[RA-AfkStatus] Players currently AFK:
- Steve
- Alex
```

**`/afk reload`**
```
[RA-AfkStatus] Config and messages reloaded successfully.
```

---

## Permissions

| Permission           | Description       | Default |
| -------------------- | ----------------- | ------- |
| `raafkstatus.list`   | Use `/afk list`   | OP      |
| `raafkstatus.reload` | Use `/afk reload` | OP      |

---

## Configuration — config.yml

```yaml
# How many minutes of no movement before a player is marked as AFK
afk-timeout-minutes: 5

# The value shown in %afkstatus_status% when the player is AFK
# You can use color codes with & symbol
afk-placeholder-value: "&7[AFK]"
```

### Settings Reference

| Setting                 | Type    | Default   | Description                           |
| ----------------------- | ------- | --------- | ------------------------------------- |
| `afk-timeout-minutes`   | Integer | `5`       | Minutes of no movement before AFK     |
| `afk-placeholder-value` | String  | `&7[AFK]` | Placeholder value when player is AFK  |

---

## Messages — messages.yml

```yaml
# All messages support & color codes
# Use {player} for player name where applicable

prefix: "&8[&bRA-AfkStatus&8] "

afk-auto-enter: "{prefix}&7You are now AFK."
afk-manual-enter: "{prefix}&7You are now marked as AFK."
afk-auto-leave: "{prefix}&aWelcome back!"
afk-manual-leave: "{prefix}&aYou are no longer AFK."
afk-list-header: "{prefix}&ePlayers currently AFK:"
afk-list-entry: "&7- &f{player}"
afk-list-empty: "{prefix}&7No players are currently AFK."
afk-list-no-permission: "{prefix}&cYou do not have permission to use this command."
afk-reload-success: "{prefix}&aConfig and messages reloaded successfully."
afk-reload-no-permission: "{prefix}&cYou do not have permission to reload the config."
```

### Message Variables

| Placeholder | Description             |
| ----------- | ----------------------- |
| `{prefix}`  | Plugin message prefix   |
| `{player}`  | Player name (list only) |

### Color Codes

All messages support `&` color codes:

- `&a` → Green
- `&c` → Red
- `&e` → Yellow
- `&7` → Gray
- `&b` → Aqua
- `&8` → Dark Gray
- `&f` → White

---

## PlaceholderAPI

### Available Placeholders

| Placeholder          | Returns                                                   |
| -------------------- | --------------------------------------------------------- |
| `%afkstatus_status%` | Value from config.yml if AFK, empty string `""` if not    |

### Usage Examples

**Scoreboard:**
```
%afkstatus_status%
```

**Tablist:**
```
%player_name% %afkstatus_status%
```

**Chat Format:**
```
%afkstatus_status% %player_name%: %message%
```

---

## Anti-Piston Abuse

### Problem

Some servers use pistons or water streams to slightly move AFK players, which could falsely reset AFK status with simple position-check plugins.

### Solution

RA-AfkStatus stores the **exact position when the player became AFK**. AFK status is only removed when the player moves **≥ 3 blocks** (Euclidean distance) from that stored position. This prevents pistons, knockback, or minor adjustments from resetting AFK status.

| Condition                  | Result            |
| -------------------------- | ----------------- |
| Moved < 3 blocks from AFK  | Stay AFK          |
| Moved ≥ 3 blocks from AFK  | AFK removed       |

---

## FAQ

### How do I change AFK timeout?

Edit `afk-timeout-minutes` in `config.yml`, then run `/afk reload`.

### How do I change the placeholder text?

Edit `afk-placeholder-value` in `config.yml`, then run `/afk reload`.

### Can I customize messages?

Yes, edit `messages.yml` and run `/afk reload`.

### Does this plugin need any island plugin?

No, RA-AfkStatus has no dependencies on island or OneBlock plugins.

### Does `/afk list` work from console?

Yes, both players (with permission) and console can use `/afk list`.

### What Paper versions are supported?

Paper 1.21, 1.21.1, 1.21.2, 1.21.3, and 1.21.4.

### How do I reload the plugin?

Use `/afk reload` — no server restart needed.

### Where is player data stored?

In memory only (no flat file storage). Data resets on server restart.

---

# RA-AfkStatus v1.0

Documentation by RajaAditya
Website: https://rajaaditya.my.id/
```