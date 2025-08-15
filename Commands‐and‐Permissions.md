# Commands and Permissions

## Commands

### Main Command
- **Command**: `/momentum`
  - **Aliases**: `/session`, `/sessionperks`
  - **Permission**: `momentum.use` (default: `true`)
  - **Description**: Opens the Momentum rewards GUI where players can view and claim their session rewards.
  - **Usage**:
    - `/momentum` - Opens the rewards menu
    - `/momentum reload` - Reloads the plugin configuration (requires `momentum.reload` permission)

## Permissions

### Basic Permissions
- `momentum.use`
  - **Default**: `true`
  - **Description**: Allows players to use the main `/momentum` command and access the rewards menu.

- `momentum.reload`
  - **Default**: `op`
  - **Description**: Allows reloading the plugin configuration using `/momentum reload`.

### Multiplier Permissions (After v1.2.0)
- `momentum.multiplier`
  - **Default**: `false`
  - **Description**: Parent node for all multiplier permissions. Granting this alone does nothing.
  - **Children**:
    - `momentum.multiplier.1_0` (default: `true`)
    - `momentum.multiplier.2_0` (default: `false`)
    - `momentum.multiplier.3_0` (default: `false`)

#### How Multiplier Permissions Work
- When a player joins, the plugin checks all their permissions starting with `momentum.multiplier.`
- The number after the dot is parsed as a multiplier (with `_` replaced by `.`)
- The highest valid multiplier permission is applied to the player
- Example: If a player has `momentum.multiplier.2_0`, they'll receive 2x rewards

## Permission Examples

### Basic Player Setup
```yaml
permissions:
  - momentum.use
  - momentum.multiplier.1_0  # Default 1x multiplier
```

### VIP Player with 2x Multiplier
```yaml
vip:
  permissions:
    - momentum.multiplier.2_0
```

### Admin with Reload Permission
```yaml
admin:
  permissions:
    - momentum.reload
    - momentum.multiplier.3_0
```

## Permission Plugin Integration

### LuckPerms Example
```
/lp group default permission set momentum.use true
/lp group vip permission set momentum.multiplier.2_0
/lp group admin permission set momentum.reload true
/lp group admin permission set momentum.multiplier.3_0
```

### PEX (PermissionsEx) Example
```yaml
permissions:
  default:
    - momentum.use
    - momentum.multiplier.1_0
  vip:
    - momentum.multiplier.2_0
  admin:
    - momentum.reload
    - momentum.multiplier.3_0
```

## Important Notes
1. The `momentum.multiplier` permission is just a parent node - you should grant specific multiplier values (e.g., `momentum.multiplier.2_0`).
2. Multipliers affect all reward types that support multiplication (e.g., money, XP).
3. Players can increase their multiplier further by using the Recycle feature (see Recycling and Multipliers wiki).
4. The `momentum.reload` permission is automatically given to OPs by default.
5. All commands and permissions support tab-completion in-game.
