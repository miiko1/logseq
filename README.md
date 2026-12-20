# logseq

[Logseq](https://logseq.com) web app — outliner/knowledge-base UI served on port **16387 → 80**.
Not fronted by Caddy (no `*.miikonet.net` site); reach it at `http://192.168.1.50:16387`.
Deployed as a Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `logseq` | `ghcr.io/logseq/logseq-webapp:latest` | static webapp container |

## Architecture

```
browser ──> http://192.168.1.50:16387 ──> logseq:80
```

Single stateless container — no volumes, no env vars, no database.

### Ports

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

## Prerequisites

- Docker Engine + Compose v2. That's it — no volumes, no env, no external dependencies.
- Optional: a reverse proxy + DNS record if you want it reachable beyond the LAN (see below —
  the webapp has no built-in auth).

## Setup from scratch

### 1. Directory layout

```
logseq/
└── compose.yaml   # the whole stack
```

### 2. compose.yaml

```yaml
services:
  logseq:
    image: ghcr.io/logseq/logseq-webapp:latest
    container_name: logseq
    ports:
      - '16387:80'
    stop_signal: SIGQUIT
    security_opt:
      - label=disable
    restart: unless-stopped # Recommended to keep the service running after reboots
```

### 3. Start

```bash
docker compose config
docker compose up -d
```

## Usage

- **Web UI**: `http://192.168.1.50:16387` — open the app, then connect your graph via Logseq Sync
  (paid) or Git (free: point the webapp at a repo you control). The desktop apps handle local
  files; the webapp is for browser access to a synced graph.
- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade — stateless, zero risk
docker compose logs -f logseq
```

## Healthchecks & troubleshooting

- No healthcheck in the committed compose (stateless static server — `docker compose ps` showing
  `Up` is enough; add a `wget -qO- http://127.0.0.1:80` probe if you want one).
- **Blank page / won't load**: hard-refresh; the webapp is a SPA and caches aggressively.
- **Graph not syncing**: that's client-side (Sync/Git credentials), not the container.
- **Port 16387 in use**: change the host side of the mapping.

## Operations

- **Upgrade**: `docker compose pull && docker compose up -d` — stateless, so upgrades are trivial.
- **Access**: LAN-only by design. If you want it public, add a Caddy site block and a DNS record;
  Logseq web has no built-in auth, so put it behind Keycloak OIDC or a Caddy forward-auth if
  exposed.
- **Backup**: nothing to back up server-side; your graph lives in your sync remote.