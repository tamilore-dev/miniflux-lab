# miniflux-lab

A small Docker Compose lab: the [Miniflux](https://miniflux.app) RSS reader backed by PostgreSQL, behind an nginx reverse proxy. I built it to learn how Docker networking, network segmentation and container hardening work in practice.

## Architecture

```
browser ──127.0.0.1:80──► nginx ──"miniflux":8080──► miniflux ──"db":5432──► postgres
```

| Service | `frontend` network | `backend` network | Published to host |
|---|---|---|---|
| nginx | yes | no | `127.0.0.1:80` |
| miniflux | yes | yes | no |
| db | no | yes | no |

- Three containers on two networks. Miniflux is the only service on both, so it is the bridge.
- `backend` is `internal`, so the database has no route to the internet.
- Only nginx is published to the host, and only on `127.0.0.1`.
- nginx cannot resolve `db`, because the two share no network.
- Services find each other by name using Docker's built-in DNS.
- Database files live in a named volume, so data survives container removal.

## What this demonstrates

- Reverse proxying with nginx as the single entrance
- Network segmentation with an internal network
- Service discovery by name on user-defined bridge networks
- Published vs unpublished ports
- Binding a port to `127.0.0.1` so it is not exposed to the local network
- Healthchecks plus `depends_on: condition: service_healthy` for startup order
- Container hardening: dropped capabilities, `no-new-privileges`, read-only filesystems
- Memory, CPU and process limits on every service
- Shared settings with a YAML anchor (`x-defaults`)
- Named volumes for persistent data
- Keeping secrets out of Git with `.env` and `.env.example`

## Screenshots

**Two networks:** nginx and Miniflux share `frontend`. Miniflux and the database share `backend`. Each network has its own private subnet.

![Networks and container IPs](images/01-dns-and-network.png)

**The app running** behind nginx, with feeds stored in Postgres:

![Miniflux UI](images/02-miniflux-ui.png)

**The tables Miniflux created** in the database:

![Postgres tables](images/03-postgres-tables.png)

**Only nginx is published.** Port 8080 is refused, and port 80 reaches Miniflux through nginx:

![Compose ps and curl tests](images/04-compose-ps.png)

**Segmentation:** from inside nginx, `miniflux` resolves but `db` does not (exit code 2):

![nginx cannot see the database](images/05-segmentation.png)

**Resource limits** on every service:

![docker stats with limits](images/06-limits.png)

## Requirements

- Docker with the Compose plugin (`docker compose version` should print a version)

## Quick start

```bash
git clone https://github.com/tamilore-dev/miniflux-lab
cd miniflux-lab
cp .env.example .env
nano .env                # set real passwords
docker compose up -d
docker compose ps        # db should show (healthy)
```

Open http://localhost and log in with the admin details from your `.env`.

## Configuration

| Variable | Purpose |
|---|---|
| `POSTGRES_PASSWORD` | Password for the Postgres user `miniflux` |
| `ADMIN_USERNAME` | Miniflux admin login name |
| `ADMIN_PASSWORD` | Miniflux admin login password |

`.env` is ignored by Git. Never commit it.

> Postgres only reads `POSTGRES_PASSWORD` the first time it creates the volume. If you change it later, either keep the old value or reset with `docker compose down -v` (this deletes all data).

> `CREATE_ADMIN` only creates the admin account if it does not exist yet. Changing `ADMIN_PASSWORD` afterwards does nothing. Change it in the Miniflux settings instead.

## Hardening

Shared defaults live in one `x-defaults` block, so no service can be left unprotected. Each service can override them.

| Setting | What it does |
|---|---|
| `cap_drop: [ALL]` | Removes all special root powers from the container |
| `cap_add` (db only) | Gives back the five powers Postgres needs for its startup step |
| `no-new-privileges` | Stops a process from gaining extra privileges later |
| `read_only: true` + `tmpfs` | Container filesystem cannot be changed, temp folders stay writable |
| `mem_limit`, `cpus`, `pids_limit` | Caps memory, CPU and process count per service |
| `internal: true` on `backend` | Database network has no internet access |
| `127.0.0.1:80:8080` | Web entrance is only reachable from this machine |

| Service | Memory | CPU | PIDs |
|---|---|---|---|
| db | 512m | 0.5 | 200 |
| miniflux | 256m | 0.5 | 100 |
| nginx | 64m | 0.5 | 100 |

The `db` service has no `user:` override on purpose. The Postgres image starts as root to fix data folder ownership, then drops to the `postgres` user itself. The nginx and Miniflux images already run as non-root users.

## Networking experiments

Inspect each network and list every container's IP:

```bash
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' miniflux-lab_frontend
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' miniflux-lab_backend
```

Show that nginx can see Miniflux but not the database (the second command prints nothing):

```bash
docker compose exec nginx getent hosts miniflux
docker compose exec nginx getent hosts db; echo "exit code: $?"
```

Prove that only nginx is published (the first fails, the second works):

```bash
curl -I http://127.0.0.1:8080
curl -I http://127.0.0.1
```

Query the database interactively:

```bash
docker compose exec db psql -U miniflux -d miniflux
```

Check the resource limits:

```bash
docker stats --no-stream
```

## Useful commands

| Command | What it does |
|---|---|
| `docker compose logs -f` | Follow logs from all containers |
| `docker compose config -q` | Validate the compose file (prints nothing if valid) |
| `docker compose down` | Stop and remove containers (data kept) |
| `docker compose down -v` | Also delete the database volume |

## Project structure

```
miniflux-lab/
├── compose.yaml        services, networks, volume
├── nginx/
│   └── default.conf    reverse proxy config
├── .env.example        template for secrets
├── .gitignore          keeps .env out of Git
├── images/             README screenshots
└── README.md
```

## Notes

- This is a learning lab, not a production setup. For production, add TLS, backups and a secret manager.
- Images are pinned to specific tags so the lab stays reproducible.
- The nginx config mount uses `:z` so SELinux systems (such as Fedora) allow the container to read it. Other systems ignore it.
- Adding another app means adding a service on `frontend` with no published port, plus one `server` block in `nginx/default.conf`.

