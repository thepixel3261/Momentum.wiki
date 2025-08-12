# Troubleshooting

This page lists common issues and how to resolve them.

## The GUI doesn't open
- Make sure the plugin is enabled: `plugins` command shows Momentum green.
- Use `/momentum` (aliases: `/session`, `/sessionperks`).
- Check console for errors on startup (misconfigured configs).

## Cannot claim a tier
- Message: "You can't claim this tier."
  - The tier must be unlocked (enough active minutes) and not already claimed.
  - Check that `claim.allowIndividualClaim` is true if claiming single tiers.
- Message: "You have to claim all rewards."
  - `claim.allowIndividualClaim` is false; use `/momentum claim all` or the GUI "Claim All" button.

## Vault money doesn't get paid
- Ensure Vault is installed and an economy plugin (e.g., CMI or EssentialsX) is present.
- Console should not show "Vault not found! Economy features will be disabled."
- Verify `type: money` actions and amounts in `rewards.yml`.

## PlaceholderAPI placeholders show nothing
- Install PlaceholderAPI.
- Reload placeholders if needed and restart the server after installing PAPI.
- Use `%momentum_minutes%` and `%momentum_next_minutes%` exactly as documented.

## AFK is too sensitive or not sensitive enough
- Adjust `afkTimeoutMinutes` in `config.yml`.
- Movement, interaction, and chat activity reset AFK state.

## Redis connection fails
- Console shows: "Failed to connect to Redis ..."
  - Check `redis.enabled`, `host`, `port`, `user`, `password`, `ssl`, and `ssl_verify_peer` in `config.yml`.
  - Verify that Redis is reachable from the server host and credentials are correct.
  - If using TLS, ensure proper certificates and hostname verification.

## Cross-server handoff not working
- Ensure `redis.enabled: true` on all servers participating in handoff.
- Players must switch servers within ~30 seconds for the receiving server to read the snapshot.
- Inspect Redis keys:
  - `momentum:leaving:<uuid>`
  - `momentum:session:<uuid>`

## Sounds or particles don't play
- Ensure the `sound` or `particle` names in `rewards.yml` match Bukkit enum names for your server version.
- Check that the player has permission to hear/see effects and is not in an environment where effects are blocked.

## Commands in rewards don't work
- Double-check the `command` string in `rewards.yml`.
- Remember commands run as console; include arguments; `%player%` is replaced with the player's name.

## Getting help
- Open an issue on GitHub with your server version, plugin version, logs, and configs (redact secrets).
- OR join the [MomentumHQ Discord server](https://discord.com/invite/J8H8qJG3qw)
