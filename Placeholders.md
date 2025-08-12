# Placeholders (PlaceholderAPI)

If PlaceholderAPI is installed, Momentum registers the `momentum` expansion and exposes placeholders you can use in scoreboards, chat, GUIs, etc.

## Available placeholders
- `%momentum_minutes%`
  - Player's current active minutes tracked by Momentum.
- `%momentum_next_minutes%`
  - Minutes remaining until the next unclaimed tier is unlockable.
  - Returns `Ready!` when already unlockable, or `All claimed!` when no tiers remain.

## Notes
- The expansion is registered automatically on plugin enable if PlaceholderAPI is present.
- Values update once per minute (when playtime ticks) and when claiming.

## Example usage
- In another plugin's config (e.g., scoreboard):
  - `&ePlaytime: &a%momentum_minutes% min`
  - `&eNext Reward In: &a%momentum_next_minutes%`
