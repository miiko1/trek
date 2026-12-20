# TREK Docker Compose

A Docker Compose deployment for [TREK](https://github.com/liketrek/TREK), a self-hosted travel planner with real-time collaboration, interactive maps, budgets, and packing lists.

The stack runs a single TREK container with SQLite storage, persistent uploads, health checks, log rotation, and security hardening. It is designed to sit behind Caddy running on a separate machine.

## Prerequisites

- Linux with Docker Engine and Docker Compose v2
- OpenSSL for generating the encryption key
- Network access from the Caddy machine to TCP port `3000` on the TREK host
- A public DNS record pointing to the Caddy machine when using HTTPS

## Deployment

### 1. Clone the repository

```bash
git clone https://gitea.miikonet.net/miikonet/trek.git
cd trek
```

### 2. Create the environment file

Generate a persistent encryption key:

```bash
printf 'ENCRYPTION_KEY=%s\n' "$(openssl rand -hex 32)" > .env
chmod 600 .env
```

Keep this key stable and store a secure backup. Do not commit `.env` or share the key.

Add the public URL and proxy settings to `.env`:

```dotenv
TZ=UTC
LOG_LEVEL=info
ALLOWED_ORIGINS=https://trek.example.com
FORCE_HTTPS=true
TRUST_PROXY=1
```

Replace `trek.example.com` with the actual public hostname. `TRUST_PROXY=1` is appropriate when exactly one trusted reverse proxy sits in front of TREK.

TREK listens on all host interfaces by default so a separate Caddy machine can connect. To restrict it to one host address, add:

```dotenv
TREK_BIND=192.168.1.54
```

Replace `192.168.1.54` with the TREK host's LAN address. Use firewall rules to allow TCP port `3000` only from the Caddy machine.

### 3. Validate and start

```bash
docker compose config --quiet
docker compose pull
docker compose up -d --wait
docker compose ps
```

The container is healthy when `http://localhost:3000/api/health` responds successfully inside the container.

## Caddy on a separate machine

Add this site to the Caddy machine's `Caddyfile`:

```caddyfile
trek.example.com {
	reverse_proxy 192.168.1.54:3000
}
```

Replace both the hostname and the TREK host's LAN address. Reload Caddy after changing the file. Caddy automatically handles the WebSocket upgrades required by TREK's real-time features.

Do not expose port `3000` to the internet. Only the Caddy machine needs direct access to TREK.

## Configuration

Compose reads these values from `.env`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `ENCRYPTION_KEY` | Required | Key used to protect application secrets; generate with `openssl rand -hex 32` |
| `TREK_BIND` | `0.0.0.0` | Host address on which TREK listens |
| `TREK_PORT` | `3000` | Host port published for TREK |
| `TZ` | `UTC` | Timezone for logs, reminders, and scheduled tasks |
| `LOG_LEVEL` | `info` | Application log verbosity |
| `ALLOWED_ORIGINS` | Empty | Comma-separated public origins used for CORS and application links |
| `FORCE_HTTPS` | `false` | Enables HTTPS redirects, HSTS, and secure cookies; set to `true` behind an HTTPS proxy |
| `TRUST_PROXY` | `1` | Number of trusted reverse-proxy hops |

The Compose file interpolates `.env` values only where they are explicitly referenced in the `environment` or `ports` sections.

## Persistent data

| Volume | Container path | Contents |
| --- | --- | --- |
| `trek_data` | `/app/data` | SQLite database, logs, encryption state, and backup copies |
| `trek_uploads` | `/app/uploads` | Uploaded photos, documents, covers, and avatars |

Back up both volumes and `.env`. Stop TREK before taking a filesystem-level backup of the live SQLite database.

`docker compose down` preserves the named volumes. Do not use `docker compose down -v` unless you intend to delete the application's data.

## Updates

The image uses the `latest` tag. Review TREK's release notes and back up the persistent data before updating.

```bash
docker compose pull
docker compose up -d --wait
docker compose ps
```

Check the logs and exercise the application after an update. Application database migrations may not be reversible, so rolling back the image alone may not be sufficient.

## Routine operations

```bash
# Show container and health status
docker compose ps

# Follow recent logs
docker compose logs -f --tail=100 trek

# Restart TREK
docker compose restart trek

# Stop while preserving containers and volumes
docker compose stop

# Remove containers and the managed network while preserving volumes
docker compose down
```

## Security defaults

The Compose file enables a read-only root filesystem, drops all Linux capabilities before adding back only those required by TREK, prevents privilege escalation, limits PIDs, and provides a small writable in-memory `/tmp`.

These settings do not replace network controls. Keep the host port restricted to the Caddy machine, protect the encryption key, and maintain tested backups.

## Troubleshooting

- **Container restart-looping on boot**: almost always a missing/invalid `ENCRYPTION_KEY` — the
  stack requires it (`:?` interpolation). Generate with `openssl rand -hex 32`; changing it later
  makes previously stored encrypted data unreadable.
- **Healthcheck never passes**: it probes `http://localhost:3000/api/health` inside the container;
  check `docker compose logs trek` for the real error (usually DB migration or the encryption key).
- **OAuth metadata reports `http://localhost:3000`**: that's the container's view of itself. Behind
  a proxy set `FORCE_HTTPS=true` and `TRUST_PROXY=1`, and register clients against the public URL.
- **Site 502 from Caddy**: confirm the upstream — on this homelab `trek.miikonet.net` points at
  `192.168.1.21:3000`; the old `192.168.1.31:3000` backend is dead.
- **SQLite locked/corrupt after a hard kill**: stop the container before filesystem-level backups;
  restore from a volume snapshot taken while stopped.

## Upstream documentation

- [TREK repository](https://github.com/liketrek/TREK)
- [Official Docker Compose file](https://github.com/liketrek/TREK/blob/main/docker-compose.yml)
- [Docker Compose installation guide](https://github.com/liketrek/TREK/blob/main/wiki/Install-Docker-Compose.md)
- [Reverse-proxy guide](https://github.com/liketrek/TREK/blob/main/wiki/Reverse-Proxy.md)
