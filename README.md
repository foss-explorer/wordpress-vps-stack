# WordPress on a Hardened Debian VPS

Self-hosted WordPress behind a Caddy reverse proxy, running as **rootless
Podman** containers with automatic HTTPS. Generic and reproducible: clone,
fill in `.env`, and `podman-compose up -d`.

## Stack

| Component   | Role                                   |
| ----------- | -------------------------------------- |
| Caddy       | Reverse proxy, static site, auto-TLS   |
| WordPress   | php8.3-apache, connected to MariaDB     |
| MariaDB 11  | Database, no published ports          |

All services communicate over a private `web` network. MariaDB is reachable
only from inside the network — the host exposes **only ports 80 and 443**
(via Caddy). Site content is mounted read-only.

## Prerequisites

- Debian 12/13 with rootless Podman installed
- Podman Compose (`pipx install podman-compose`)
- Ports 80/443 reachable (bind to unprivileged ports as rootless, or run
  behind your provider firewall / Cloudflare):
  `sysctl net.ipv4.ip_unprivileged_port_start=80`
- DNS A records for both domains pointing at the VPS

## Usage

```bash
cp .env.example .env    # fill in domains + DB credentials
podman-compose up -d
podman-compose ps       # all three services should show healthy
```

Caddy obtains Let's Encrypt certificates automatically on first start.

## Environment variables

Defined in `.env` (never committed — see `.gitignore`):

| Variable             | Purpose                        |
| -------------------- | ------------------------------ |
| `DOMAIN`             | Root domain served statically  |
| `APP_DOMAIN`         | Subdomain proxied to WordPress |
| `MYSQL_ROOT_PASSWORD`| MariaDB root password          |
| `MYSQL_DATABASE`     | WordPress database name        |
| `MYSQL_USER`         | WordPress DB user              |
| `MYSQL_PASSWORD`     | WordPress DB user password     |

## Security posture

- Rootless containers — no root daemon, firewall-respecting networking
- MariaDB not exposed to the host or public internet
- Static site volume mounted read-only
- Intended deployment: Cloudflare-proxied DNS in front, origin restricted
  to Cloudflare IP ranges (see the accompanying hardening runbook)

## Backups

Persistent data lives in named volumes: `caddy_data`, `caddy_config`,
`wp_content`, `mariadb_data`. Back up with restic (or similar):

```bash
podman volume inspect mariadb_data   # locate volume paths
restic backup ~/stacks/web $(podman volume ls -q | ...)
```

Test a restore before you need one.

## Layout

```
web/
├── compose.yml          # service definitions (Podman Compose)
├── .env.example         # template for secrets/domains
└── caddy/
    ├── Caddyfile        # {$DOMAIN} placeholders — edit via .env only
    └── site/            # static content (not tracked in this repo)
```

## License

MIT
