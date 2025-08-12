# Configuration (config.yml)

This page documents all keys in `plugins/Momentum/config.yml` and how they affect the plugin.

When you first run the plugin, a default `config.yml` is generated. Edit and reload with `/momentum reload` (requires `momentum.reload`).

## Top-level keys

- `afkTimeoutMinutes` (int, default: 5)
  - Minutes of inactivity before a player is considered AFK. While AFK, playtime does not increase and tiers will not unlock.

## Claim settings

```
claim:
  allowClaimAll: true
  allowIndividualClaim: true
```
- `allowClaimAll` (bool)
  - Shows a "Claim All" button in the GUI and allows `/momentum claim all`.
- `allowIndividualClaim` (bool)
  - Allows claiming single tiers. If set to false, players must use "Claim All".

## Redis (optional, for cross-server)
```
redis:
  enabled: false
  host: "localhost"
  port: 6379
  user: ""
  password: ""
  ssl: false
  ssl_verify_peer: true
```
- `enabled` (bool)
  - Enables Redis-backed session handoff across servers (e.g., proxy networks). If disabled, all Redis functionality is skipped.
- `host` (string)
  - Redis host or URL. If using SSL without auth, you may specify a URI.
- `port` (int)
  - Redis port.
- `user` (string)
  - Optional username for ACL-based auth.
- `password` (string)
  - Password/secret for Redis auth.
- `ssl` (bool)
  - Enables SSL/TLS. When enabled, connections use an SSL socket factory.
- `ssl_verify_peer` (bool)
  - When true, enables hostname verification (recommended in production).

Behavior:
- Momentum temporarily stores session data and a short-lived "leaving" flag in Redis keys:
  - `momentum:leaving:<uuid>` (TTL 30s)
  - `momentum:session:<uuid>` (TTL 30s, JSON-encoded)

## GUI
```
gui:
  title: "Session Rewards"
  playtime_item:
    name: "&eCurrent Playtime"
    lore:
      - "&7You have been active for:"
      - "&a%momentum_minutes% minutes"
  claim_all_item:
    name: "&bClaim All Rewards"
    lore:
      - "&7Click to claim all"
      - "&7unlocked rewards!"
  tier_item:
    locked:
      name: "&c%tier_name% (Locked)"
      lore:
        - "&7Unlock in: &e%time_left% minutes"
        - "&7Rewards:"
        - "%rewards%"
    claimable:
      name: "&aTier %tier_name% (Claimable)"
      lore:
        - "&7Click to claim your rewards!"
        - "&7Rewards:"
        - "%rewards%"
    claimed:
      name: "&9Tier %tier_name% (Claimed)"
      lore:
        - "&7You have already claimed this."
```
- `title` (string)
  - Inventory title for the rewards GUI.
- `playtime_item.*`
  - Name and lore for the info item showing current active minutes.
- `claim_all_item.*`
  - Name and lore for the Claim All button (only shown when `allowClaimAll` is true).
- `tier_item.locked|claimable|claimed`
  - Templates used to render each tier state.

### Template variables used by the GUI
- `%momentum_minutes%` — Player's active minutes (PlaceholderAPI or internal replacement).
- `%tier_id%` — The numeric ID of the tier.
- `%tier_name%` — The display name (key) of the tier from `rewards.yml`.
- `%time_left%` — Minutes remaining until unlock (for locked tiers).
- `%rewards%` — Expanded list of visible rewards for that tier, auto-inserted into lore.

## Reloading
- Use `/momentum reload` to re-read `config.yml` and `rewards.yml`. This also logs a startup summary to console.
