# Language Support

(After version 1.2.0)\
This project supports multiple languages via YAML files stored at `src/main/resources/languages`.

- Current default language: `en_US` (configured in `config.yml`)
- Other bundled language(s): `de_DE`

## How it works
- Set your desired locale in `config.yml`:
  - `lang: "en_US"`
- The plugin loads messages from `<lang>.yml` in `src/main/resources/languages`.
- Color codes use the `&` style (e.g., `&a`, `&e`).

## Available keys (from en_US.yml)
Top-level sections and example keys:
- `afk`
  - `now-afk`, `no-more-afk`
- `command`
  - `no-permission`, `needs-player`, `reloaded`
- `claim`
  - `individual-claim-disabled`, `cannot-claim`, `success`, `all-success`, `no-claimable-tiers`, `new-tier-unlocked`, `recycle-success`
- `placeholder`
  - `all-claimed`, `ready`

Placeholders such as `%tier_name%` and others (e.g., `%time_left%`, `%rewards%`, `%momentum_minutes%`) may be used by the GUI and rewards system.

## Adding a new language
1. Create a new file in `src/main/resources/languages`, e.g., `fr_FR.yml`.
2. Copy all keys from `en_US.yml` and translate the values.
3. Keep all placeholders (e.g., `%tier_name%`) unchanged.
4. Use `&` color codes if needed.
5. Set `lang: "fr_FR"` in `config.yml`, then reload the plugin or restart the server.

Tip: Ensure all keys present in `en_US.yml` exist in your new file to avoid missing-message behavior.

## Switching languages
- Change `lang` in `config.yml` to the target locale code.
- Reload the plugin/config or restart the server. You should see the `command.reloaded` message: "[Momentum] The config(s) has been reloaded."
