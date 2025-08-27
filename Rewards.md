# Reward Tiers (`rewards.yml`)

This file is where you define the reward tiers that players can unlock. You can create as many tiers as you want.

## Tier Structure

Each tier has a unique name and a set of properties that define its behavior.

```yaml
tiers:
  Tier_1: # The name of the tier
    id: 1 # A unique numerical ID for this tier
    unlockAfterMinutes: 60 # Time in minutes a player must play to unlock this tier
    materialLocked: "BARRIER" # The material to display when the tier is locked
    materialUnlocked: "CHEST" # The material to display when the tier is unlocked but not claimed
    materialClaimed: "ENDER_CHEST" # The material to display after the tier has been claimed
    actions: # A list of actions to execute when the reward is claimed
      - type: "command"
        command: "give %player% diamond 10"
        visible: true
        lore:
          - "&7Gives you 10 diamonds."
```

## Tier Properties

*   **`id`** (Required): A unique integer that identifies the tier. This is used for tracking player progress.
*   **`unlockAfterMinutes`** (Required): The total number of minutes a player must have played on the server to unlock this tier.
*   **`materialLocked`**: The Minecraft item material to show in the GUI when the tier is locked.
*   **`materialUnlocked`**: The material to show when the tier is unlocked but has not yet been claimed.
*   **`materialClaimed`**: The material to show after the player has claimed the reward.
*   **`actions`**: A list of actions to perform when the reward is claimed.

## Actions

Actions are the core of the reward system. When a player claims a tier, all the actions listed under it are executed.

### Common Action Properties

*   **`type`** (Required): The type of action to perform.
*   **`visible`** (Optional, default: `true`): If `true`, this action will be displayed in the item's lore in the GUI.
*   **`lore`** (Optional): A list of strings to display as the lore for this action if `visible` is `true`.


You can also create your own custom action types using the [Creating Custom Reward Actions](./https://github.com/thepixel3261/Momentum/wiki/Creating‐Custom‐Reward‐Actions).
