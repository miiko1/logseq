# logseq

[Logseq](https://logseq.com) web app — outliner/knowledge-base UI served on port **16387 → 80**.
Not fronted by Caddy (no `*.miikonet.net` site); reach it at `http://192.168.1.50:16387`.
Deployed as a Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `logseq` | `ghcr.io/logseq/logseq-webapp:latest` | static webapp container |

## Ports

- `16387:80` — web UI

## Data

**None persisted server-side.** The Logseq webapp is a thin client — your graph lives wherever you
sync it from (Logseq Sync, Git, or iCloud via the desktop apps). The container holds no database
or graph directory, so recreating it loses nothing.

## Notable compose settings

- `stop_signal: SIGQUIT` — the container's entrypoint shuts down cleanly on SIGQUIT.
- `security_opt: label=disable` — AppArmor label off (needed by the image's init).
- `restart: unless-stopped`.
- No env vars, no volumes, no healthcheck.

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack (no env vars required).

## Operations

- **Upgrade**: `docker compose pull && docker compose up -d` — stateless, so upgrades are trivial.
- **Access**: LAN-only by design. If you want it public, add a Caddy site block and a DNS record;
  Logseq web has no built-in auth, so put it behind Keycloak OIDC or a Caddy forward-auth if
  exposed.