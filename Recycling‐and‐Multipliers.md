# Recycling and Multipliers
(After version 1.2.0)\
This page explains how Momentum’s recycling feature and reward multipliers work, how to configure them, and how players can obtain multipliers.

## Overview
- Recycling lets a player “restart” their reward tier progression for the current session after claiming everything, while increasing their personal reward multiplier.
- Multipliers scale certain rewards (e.g., money, XP) by a factor, either granted via permissions or increased via recycling.

## Configuration
Defined in `src/main/resources/config.yml`:

```yml
claim:
  allowClaimAll: true
  allowIndividualClaim: true
  recycle:
    enabled: true
    recycleMultiplier: 1.5

gui:
  recycle_item:
    name: "&9Recycle"
    lore:
      - "Multiply: %multiplier%"
      - "New Multiplier: %new_multiplier%"
```

- `claim.recycle.enabled`: Enables the recycle feature.
- `claim.recycle.recycleMultiplier`: The factor applied to a player’s current `multiplier` when they recycle. For example, if a player has `1.2` and this is `1.5`, after recycling they will have `1.2 × 1.5 = 1.8`.
- GUI `recycle_item` is shown only when recycling is available.

## When is the Recycle button shown?
The recycle item is added to the menu only if:
- The player has claimed all available reward tiers in the current cycle; and
- `claim.recycle.enabled` is `true` in the config.

If both are met, a “Recycle” item appears (slot 49) showing the current multiplier and the new multiplier after recycling. The lore placeholders:
- `%multiplier%` – The recycle factor (from config) or the current/player multiplier depending on view context.
- `%new_multiplier%` – The product of the current session multiplier and the recycle factor.

## What happens when a player recycles?
When a player clicks Recycle:
1. Their `lastRecycle` timestamp (in playtime minutes) is set to the current `totalPlayMinutes`.
2. Their session `multiplier` is multiplied by `claim.recycle.recycleMultiplier`.
3. Their `claimedTiers` and `unlockedTiers` are reset, so they can progress through tiers again.
4. The player receives the localized message `claim.recycle-success`.

This effectively restarts tier progression for that session with a higher multiplier.

## How multipliers are determined
There are two sources of multipliers:

1) Permission-based initial multiplier
- On session start, the plugin scans the player’s effective permissions for nodes under `momentum.multiplier.*`.
- It parses the suffix as a numeric value by converting underscores to dots. Examples:
  - `momentum.multiplier.1_0` → 1.0
  - `momentum.multiplier.2_0` → 2.0
  - `momentum.multiplier.3_5` → 3.5
- The highest valid value among granted permissions becomes the player’s initial session `multiplier`.

2) Recycling multiplier
- Each recycle multiplies the current session `multiplier` by `claim.recycle.recycleMultiplier`.


## Permissions
Defined in `plugin.yml`:
- Base node: `momentum.multiplier` (descriptive parent).
- Example children (you can add more in your permission plugin):
  - `momentum.multiplier.1_0`
  - `momentum.multiplier.2_0`
  - `momentum.multiplier.3_0`

Granting a higher child node results in a larger initial multiplier for that player.

## Localization
Messages are stored in `src/main/resources/languages/<lang>.yml`. Relevant keys:
- `claim.recycle-success` – Shown to the player after a successful recycle.

See the “Language Support” page for details on adding and switching languages.

## Tips and best practices
- Choose a reasonable `recycleMultiplier` (e.g., 1.2–1.5) to keep progression rewarding without runaway inflation.
- Consider gating recycling behind having claimed all tiers to encourage full progression loops (already required by the plugin’s logic).
- Use permission-based multipliers to differentiate ranks or donators while keeping gameplay progression via recycling for everyone.
