# Installation

Follow these steps to install Momentum on your Paper/Bukkit server.

## Requirements
- Java 21+
- Paper/Bukkit 1.21.x
- Vault + an economy plugin (e.g., CMI, EssentialsX) for money rewards
- PlaceholderAPI (optional)
- Redis (optional, for cross-server session continuity)

## Steps
1. Download the latest jar from the Releases page:
   - GitHub: https://github.com/thepixel3261/Momentum/releases/latest
   - Modrinth: https://modrinth.com/plugin/momentum-rewards
2. Place the jar into your server's `/plugins` folder.
3. Start the server to generate default configuration files in `plugins/Momentum/`.
4. Configure the plugin:
   - `config.yml` for general settings (AFK timeout, GUI labels, Redis)
   - `rewards.yml` for reward tiers
5. Restart or reload using `/momentum reload` (permission: `momentum.reload`).
6. Use `/momentum` in-game to open the GUI and test.

## Updating
- Replace the old jar with the new one and restart the server.
- Review the changelog for breaking changes.
- The plugin checks for updates and can notify ops on join.

## Uninstalling
1. Stop the server.
2. Remove the Momentum jar from `/plugins`.
3. Optionally remove `plugins/Momentum/` data folder.
