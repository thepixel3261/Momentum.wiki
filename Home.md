# Momentum Wiki

Welcome to the Momentum plugin wiki. This documentation explains how to install, configure, and operate Momentum on your Paper/Bukkit server, along with an overview of the internal architecture.

- Project repository: https://github.com/thepixel3261/Momentum
- Latest release: https://github.com/thepixel3261/Momentum/releases/latest
- Modrinth page: https://modrinth.com/plugin/momentum-rewards
- MomentumHQ Discord: https://discord.com/invite/J8H8qJG3qw

## What is Momentum?
Momentum rewards your players based on active playtime. The longer they play (and are not AFK), the more reward tiers they unlock. Rewards include Vault money, XP, console commands, sounds, and particle effects. A built‑in GUI lets players view progress and claim rewards.

## Key Features
- Reward tiers unlock based on active minutes
- AFK detection pauses progress
- Session continues across server switches (optional Redis)
- Fully configurable `config.yml` and `rewards.yml`
- GUI to view and claim rewards
- PlaceholderAPI placeholders
- Vault economy support
- Free and open source (AGPL-3.0-or-later)

## Quick Start
1) Place Momentum jar in `/plugins`
2) Install Vault and an economy plugin (CMI, EssentialsX, etc.)
3) (Optional) Configure Redis for cross‑server sessions
4) Start the server to generate default configs
5) Edit `plugins/Momentum/config.yml` and `plugins/Momentum/rewards.yml`
6) Use `/momentum` in‑game to open the GUI

## Documentation
- Installation: [Installation](https://github.com/thepixel3261/Momentum/wiki/Installation)
- Configuration (config.yml): [Configuration](https://github.com/thepixel3261/Momentum/wiki/Configuration)
- Rewards (rewards.yml): [Rewards](https://github.com/thepixel3261/Momentum/wiki/Rewards)
- Multipliers and recycling: [Multipliers-Recycling](https://github.com/thepixel3261/Momentum/wiki/Recycling‐and‐Multipliers)
- Commands & Permissions: [Commands and Permissions](https://github.com/thepixel3261/Momentum/wiki/Commands‐and‐Permissions)
- Placeholders (PlaceholderAPI): [Placeholders](https://github.com/thepixel3261/Momentum/wiki/Placeholders)
- Language Support: [Language](https://github.com/thepixel3261/Momentum/wiki/Language‐Support)
- Architecture overview: [Architecture](https://github.com/thepixel3261/Momentum/wiki/Architecture)
- Redis setup: [Redis Setup](https://github.com/thepixel3261/Momentum/wiki/Redis‐Setup)
- Troubleshooting: [Troubleshooting](https://github.com/thepixel3261/Momentum/wiki/Troubleshooting)

## Requirements
- Minecraft: 1.21.x
- Server: Paper/Bukkit
- Java: 21+
- Vault (recommended) + economy plugin
- PlaceholderAPI (optional)
- Redis (optional, for cross‑server)
