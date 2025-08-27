# ⚡ Installation Guide

Follow these steps to install **Momentum** on your Minecraft server.

---

## ✅ Requirements

- **Minecraft**: `1.21.x` or `1.20.x` (Paper or Spigot recommended)
- **Java**: 21 or higher
- **Vault**: Required for economy rewards
- **Economy Plugin**: (e.g. EssentialsX, CMI, or similar)
- **Optional**:
    - [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) (for placeholders)
    - Redis (for cross-server support)

---

## 📥 Download & Setup

1. Download the latest release from [Modrinth](https://modrinth.com/plugin/momentum-rewards) or [GitHub Releases](https://github.com/thepixel3261/Momentum/releases).
2. Place the `Momentum-x.x.x.jar` file into your server’s **`/plugins`** folder.
3. Start the server once to generate the default configuration files.
4. Open the plugin folder (`/plugins/Momentum/`) and configure:
    - `config.yml` → Main settings (language, redis, etc.)
    - `rewards.yml` → Define your reward tiers and actions
    - `GUI.yml` -> Change GUI items.
    - `languages/` → Edit or add translations (optional)
    - **for more information about the config files, see the [Configuration](./Configuration) guide.**
5. Restart your server to apply changes or do /momentum reload (May not reload everything).

* **For more information to set up read [Commands and Permissions](https://github.com/thepixel3261/Momentum/wiki/Creating‐Custom‐Reward‐Actions)**
---

