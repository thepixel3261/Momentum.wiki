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
- Installation: [Installation](Installation.md)
- Configuration (config.yml): [Configuration](Configuration.md)
- Rewards (rewards.yml): [Rewards](Rewards.md)
- Multipliers and recycling: [Multipliers-Recycling](Recycling-and-Multipliers.md)
- Commands & Permissions: [Commands and Permissions](Commands-and-Permissions.md)
- Placeholders (PlaceholderAPI): [Placeholders](Placeholders.md)
- Language Support: [Language](Language-Support.md)
- Architecture overview: [Architecture](Architecture.md)
- Redis setup: [Redis Setup](Redis-Setup.md)
- Troubleshooting: [Troubleshooting](Troubleshooting.md)

## Requirements
- Minecraft: 1.21.x
- Server: Paper/Bukkit
- Java: 21+
- Vault (recommended) + economy plugin
- PlaceholderAPI (optional)
- Redis (optional, for cross‑server)
