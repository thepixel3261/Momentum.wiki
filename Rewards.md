# Rewards (rewards.yml)

Define reward tiers and the actions executed when a tier is claimed. The file lives at `plugins/Momentum/rewards.yml`.

## Structure
```
tiers:
  <Tier Display Name>:
    id: <int>
    unlockAfterMinutes: <int>
    materialLocked: <MATERIAL>
    material: <MATERIAL>            # Unlocked material (GUI currently uses defaults; optional)
    materialClaimed: <MATERIAL>
    actions:
      - type: money
        amount: <double>
        visible: true
        lore:
          - "&eCustom line"
      - type: xp
        amount: <int>
      - type: command
        command: "give %player% diamond 1"
        visible: false
      - type: sound
        sound: "ENTITY_PLAYER_LEVELUP"
        volume: 1.0
        pitch: 1.2
      - type: particle
        particle: "VILLAGER_HAPPY"
        count: 10
        lore:
          - "&aA cool particle effect!"
```

Notes
- `id` must be unique per tier and is used internally to track unlock/claim state.
- `unlockAfterMinutes` controls when the tier becomes claimable (active minutes, not counting AFK time).
- `materialLocked`, `material`, `materialClaimed` are optional visuals for tiers. Valid values are Bukkit `Material` names.
- `actions` are executed at claim time in the order listed.

## Action types
- `money`
  - Keys: `amount` (double)
  - Requires Vault + economy plugin. Deposits money into the player account.
- `xp`
  - Keys: `amount` (int). Gives raw experience points to the player.
- `command`
  - Keys: `command` (string). Runs from console. Supports `%player%` placeholder for the player name.
- `sound`
  - Keys: `sound` (Bukkit Sound enum name), `volume` (float), `pitch` (float). Plays at player location.
- `particle`
  - Keys: `particle` (Bukkit Particle enum name), `count` (int). Spawns at player location.

## Visibility and custom lore
- `visible` (bool, default `true`): if false, the action runs but does not appear in the GUI's rewards list.
- `lore` (list of strings, optional): if present, it replaces the default auto-generated line for this action in the GUI.

## Example
```
tiers:
  Tier 1:
    id: 1
    unlockAfterMinutes: 30
    materialLocked: GRAY_DYE
    material: DIAMOND
    materialClaimed: GLASS_PANE
    actions:
      - type: money
        amount: 100
      - type: xp
        amount: 50
        lore:
          - "&b+50 Experience Points"
          - "&7- Level up your skills!"
      - type: command
        command: "give %player% diamond 1"
        visible: false
      - type: sound
        sound: "ENTITY_PLAYER_LEVELUP"
        volume: 1.0
        pitch: 1.2
      - type: particle
        particle: "VILLAGER_HAPPY"
        count: 10
        lore:
          - "&a- A cool particle effect!"
```
