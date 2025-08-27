# Configuration

Momentum is highly customizable through its configuration files. You can find them in the `plugins/Momentum/` directory.

## Main Configuration (`config.yml`)

This file controls the core settings of the plugin.

```yaml
afkTimeoutMinutes: 5 # After how many minutes players are considered afk
language: "en_US" # Language of the plugin
claim:
  allowClaimAll: true
  allowIndividualClaim: true
  recycle:
    enabled: true
    recycleMultiplier: 1.5 # new player multiplier = player multiplier * recycleMultiplier

redis: # For cross-server sync
  enabled: false
  host: "localhost"
  port: 6379
  password: ""
  ssl: false
  ssl_verify_peer: true
```

## GUI Configuration (GUI.yml)
```yaml
title: "Session Rewards (Page: %page%)"
playtime_item:
  material: "CLOCK"
  name: "&eCurrent Playtime"
  lore:
    - "&7You have been active for:"
    - "&a%momentum_minutes% minutes"
page:
  up:
    material: "DEFAULT" # DEFAULT = Player Head with texture
    name: "&6Page up"
    lore:
      - ""
  down:
    material: "DEFAULT" # DEFAULT = Player Head with texture
    name: "&6Page Down"
    lore:
      - ""
claim_all_item:
  material: "CHEST"
  name: "&bClaim All Rewards"
  lore:
    - "&7Click to claim all"
    - "&7unlocked rewards!"
recycle_item:
  material: "FIREWORK_ROCKET"
  name: "&9Recycle"
  lore:
    - "Multiply: %multiplier%"
    - "New Multiplier: %new_multiplier%"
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

## Rewards Configuration (`rewards.yml`)

This is where you define the reward tiers that players can unlock. You can create as many tiers as you want.
[Reward Config](./Reward-Tiers)
