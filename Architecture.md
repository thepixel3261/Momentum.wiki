# Architecture

This page explains how the main components of Momentum fit together at runtime.

## High-level flow
1. Plugin enables in `Main.onEnable()`:
   - Sets up Vault economy (optional)
   - Instantiates managers: `RewardManager`, `SessionManager`, `AfkManager`, `ConfigLoader`, `RedisManager`, `MomentumMenu`, `VersionUtil`
   - Wires dependencies between managers
   - Loads `config.yml` and `rewards.yml`
   - Connects to Redis if enabled
   - Registers listeners and the `/momentum` command
   - Starts the AFK checker and the minute-based reward checker
   - Registers PlaceholderAPI expansion if present
   - Starts bStats metrics

2. Players accumulate active minutes in `SessionManager.startRewardChecker()` (once per minute):
   - If not AFK, `totalPlayMinutes++`
   - Unlocks tiers when `totalPlayMinutes >= unlockAfterMinutes`

3. Players claim tiers via GUI clicks or `/momentum claim`.
   - `RewardManager.claimTier()` executes actions (money, xp, command, sound, particle)

4. Optional cross-server session handoff is handled by `RedisManager`.

## Modules

### Main (entrypoint)
- Class: `de.thepixel3261.momentum.Main`
- Responsibilities:
  - Dependency initialization and wiring
  - Register commands/listeners
  - Connect/disconnect external services (Redis)
  - Startup summary and update notifications

### Session
- Classes: `SessionManager`, `SessionListener`, `SessionData`
- Responsibilities:
  - Track per-player session state (join time, last activity, total minutes)
  - Minute timer to increment minutes and unlock tiers
  - Start/end sessions on join/quit, interoperate with Redis for handoff

### AFK
- Classes: `AfkManager`, `AfkListener`
- Responsibilities:
  - Detect inactivity based on movement, interaction, chat
  - Mark session `isAfk=true` after `afkTimeoutMinutes`
  - Pause minute accumulation while AFK

### Rewards
- Classes: `RewardManager`, `RewardTier`, `RewardAction`
- Responsibilities:
  - Load tiers from `rewards.yml` via `ConfigLoader`
  - Track claimed/unlocked tier IDs per session
  - Execute reward actions on claim

### GUI
- Classes: `MomentumMenu`, `MomentumMenuHolder`, `GuiListener`
- Responsibilities:
  - Render inventory GUI with playtime, claim-all button, and tier items
  - Translate color codes and build lore (`ItemUtil`)
  - Handle clicks to claim tiers and refresh UI

### Command
- Class: `MomentumCommand`
- Responsibilities:
  - `/momentum` opens GUI
  - `/momentum claim <id|all>` for claiming
  - `/momentum reload` to reload configs

### Redis (optional)
- Class: `RedisManager`
- Responsibilities:
  - Connect to Redis with optional SSL/auth
  - Store short-lived keys for leaving/session data to allow cross-server continuity

### Utilities
- `PlaceholderUtil` — PlaceholderAPI expansion: `%momentum_minutes%`, `%momentum_next_minutes%`
- `ItemUtil` — Builds named/lored ItemStacks
- `VersionUtil` — Checks GitHub releases and notifies ops if an update is available
- `BstatsUtil` — bStats metrics: tiers/actions counters, dependency drilldown, etc.

## Data model
- `SessionData`
  - `uuid`: player UUID
  - `joinTime`, `lastActivity`: timestamps
  - `totalPlayMinutes`: active minutes
  - `unlockedTiers`, `claimedTiers`: integer sets
  - `isAfk`: boolean

## Timers
- Reward checker: every 60s (1 minute)
- AFK checker: every 10s

## Extensibility tips
- New reward types: add new sealed subclass to `RewardAction` and extend the executor in `RewardManager` and loader in `ConfigLoader`.
- GUI customization: edit GUI templates in `config.yml` and expand rendering in `MomentumMenu`.
- Cross-server logic: adjust Redis keys/TTL in `RedisManager` to fit your network needs.
