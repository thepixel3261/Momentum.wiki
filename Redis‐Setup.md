# Redis Setup (optional)

Momentum can optionally use Redis to carry session data across servers (e.g., in a proxy network). This helps keep a player's momentum when switching servers by briefly storing a "leaving" flag and session snapshot.

## When to enable
- You run multiple backend servers and want session continuity across them.
- Players commonly switch between servers while keeping their progress intact.

## Enable in config.yml
```
redis:
  enabled: true
  host: "localhost"     # or a redis:// URL when using SSL without auth
  port: 6379
  user: ""              # optional ACL user
  password: ""          # secret
  ssl: false             # true for TLS
  ssl_verify_peer: true  # hostname verification (recommended)
```

## Security best practices
- Use a dedicated Redis user with least privileges when ACLs are available.
- Prefer TLS (`ssl: true`) and keep `ssl_verify_peer: true` in production.
- Do not expose Redis directly to the public internet; place it behind a firewall or private network.

## Connectivity notes
- On startup, Momentum attempts to connect and perform a `PING`.
- If connection fails, errors are logged and Redis features are disabled for safety.

## Keys used (TTL ~30s)
- `momentum:leaving:<uuid>` — Set when a player leaves a server to indicate an imminent server switch.
- `momentum:session:<uuid>` — JSON-encoded `SessionData` snapshot used by the next server.

## Troubleshooting
- "Failed to connect to Redis":
  - Verify host/port/user/password.
  - Confirm TLS settings and certificates.
  - Ensure network connectivity and that the Redis server is reachable from the Minecraft server host.
- Sessions not handed off:
  - Ensure `redis.enabled: true` on all servers.
  - Check that clocks are reasonably in sync and that players switch within ~30 seconds.
