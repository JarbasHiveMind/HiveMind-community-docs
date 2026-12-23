# Docker Deployment

Prefer to keep hivemind-core boxed up — one command to start, one to stop, nothing
scattered across your host? Docker is a clean way to run it: the server and its OVOS
stack live in containers, and your configuration lives in a folder you mount in. The one
habit to unlearn from other images is environment variables — hivemind-core takes its
hosts, ports, agent and database only from the `server.json` file you mount into the
container, exactly the same file you'd edit on bare metal.

!!! abstract "In a nutshell"
    - No published image contains hivemind-core and OVOS together. Run `smartgic/hivemind-listener` for hivemind-core alone, or build the `hivemind-skills-server-docker` compose stack locally.
    - Hosts, ports, agent and database are not set by environment variables. They come from the `server.json` file mounted into the non-root `hivemind` user's config directory.
    - The stack runs hivemind-core with `network_mode: host`. SQLite is the default guest list; add Redis when several instances share one.

No published image contains both hivemind-core and the OVOS stack. Containers are either:

- **built locally** from the
  [`hivemind-skills-server-docker`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker)
  compose stack (`Dockerfile.hivemind` → local image `ovos/hivemind-server`,
  built `FROM debian:trixie-slim` with a non-root `hivemind` user), or
- **run from the `smartgic/*` images** published from
  [`hivemind-docker`](https://github.com/JarbasHiveMind/hivemind-docker), which also has a
  Compose file for them. `smartgic/hivemind-listener` runs `hivemind-core listen`. The
  registry is `docker.io/smartgic`, with a mirror at
  `ghcr.io/jarbashivemind/hivemind-docker`.

The examples below follow the `hivemind-skills-server-docker` stack, which builds
its hivemind image locally.

---

## How config works in the container

Hosts, ports, TLS, the agent and the database come only from the
`server.json` file described in [OVOS Skills Server](ovos-server.md#configuration). A few
`HIVEMIND_*` environment variables exist for special cases, such as
`HIVEMIND_TRUSTED_PROXY_CIDRS` behind a reverse proxy. In a
container you supply it by mounting a host folder onto the config directory of the
non-root `hivemind` user:

```
/home/hivemind/.config/hivemind-core   # server.json lives here
/home/hivemind/.config/hivemind        # _identity.json
/home/hivemind/.local/share/hivemind   # certificates
/home/hivemind/.local/share/hivemind-core   # clients.db (default SQLite database)
```

The paths are under `/home/hivemind`, not `/root`, because the image runs as the
unprivileged `hivemind` user. Mount the `hivemind-core` data folder when you use the default
SQLite database. Without that mount, a new container starts with no clients.

---

## Basic deployment

### docker-compose.yml

```yaml
services:
  hivemind_core:
    build:
      context: .
      dockerfile: Dockerfile.hivemind
    image: ovos/hivemind-server
    container_name: hivemind_core
    hostname: hivemind_core
    restart: always
    network_mode: host
    volumes:
      # mount your server.json / identity / data into the hivemind user's home
      - ${HIVEMIND_CONFIG_FOLDER}:/home/hivemind/.config/hivemind:z
      - ${HIVEMIND_SERVER_CONFIG_FOLDER}:/home/hivemind/.config/hivemind-core:z
      - ${HIVEMIND_SHARE_FOLDER}:/home/hivemind/.local/share/hivemind:z
      - ${HIVEMIND_SHARE_FOLDER}:/home/hivemind/.local/share/hivemind-core:z
```

This block is for SQLite, the default. For Redis, use the services in [Redis backend](#redis-backend).
If you use SQLite, remove each `hivemind_redis` service from the file. If such a
service already runs, `docker compose up -d --remove-orphans` removes its container.

`HIVEMIND_SERVER_CONFIG_FOLDER` is a host directory holding your `server.json`;
edit that file to set hosts, ports, TLS, the agent protocol, and the database
backend.

!!! note "Where do the `${...}` values come from?"
    The compose file reads `${HIVEMIND_CONFIG_FOLDER}`, `${HIVEMIND_REDIS_PORT}`,
    and friends from a `.env` file you create next to `docker-compose.yml`. The
    stack ships an example `.env` directly (there is no separate `.env.example`) —
    copy it, fill in your host paths and ports, then `docker compose up`.

Start:

```bash
docker compose up -d --build
```

View logs:

```bash
docker compose logs -f hivemind_core
```

> The stack uses `network_mode: host`, so the WebSocket (5678) and HTTP (5679)
> listeners are reachable directly on the host, and `ports:` has no effect
> for `hivemind_core`. It does have an effect for Redis, which does not use the host network.

---

## Redis backend

Redis is a real, supported client-database backend
([hivemind-redis-database](https://github.com/JarbasHiveMind/hivemind-redis-database)).
It is **not** selected by an environment variable — set it in the `database` block of
`server.json`:

```json
{
  "database": {
    "module": "hivemind-redis-db-plugin",
    "hivemind-redis-db-plugin": {
      "host": "127.0.0.1",
      "port": 6379,
      "password": "<redis password>"
    }
  }
}
```

Redis holds the access key and the password of each client, so it needs a password of its own.
Use only letters and digits in it. Write the password and the port from `server.json` in the `.env`
file next to `docker-compose.yml`. Do not commit this file:

```text
HIVEMIND_REDIS_PORT=6379
HIVEMIND_REDIS_PASSWORD=<redis password>
```

Then add this Redis service to the compose file, or replace the one that is there. Compose does not
start it without the password. The `127.0.0.1` in `ports:` publishes Redis only on this host, so a
hivemind-core on another machine cannot use it. After a change in `.env`, run `docker compose up -d`,
because `docker compose restart` does not read the file:

```yaml
services:
  hivemind_redis:
    image: redis
    container_name: hivemind_redis
    restart: always
    command: ["redis-server", "--requirepass", "${HIVEMIND_REDIS_PASSWORD:?}"]
    ports:
      - "127.0.0.1:${HIVEMIND_REDIS_PORT}:6379"
    volumes:
      - ${DATA_BASE_DIR}/hivemind/redis:/data

  hivemind_core:
    build:
      context: .
      dockerfile: Dockerfile.hivemind
    image: ovos/hivemind-server
    container_name: hivemind_core
    restart: always
    network_mode: host
    volumes:
      - ${HIVEMIND_CONFIG_FOLDER}:/home/hivemind/.config/hivemind:z
      - ${HIVEMIND_SERVER_CONFIG_FOLDER}:/home/hivemind/.config/hivemind-core:z
      - ${HIVEMIND_SHARE_FOLDER}:/home/hivemind/.local/share/hivemind:z
    depends_on:
      hivemind_redis:
        condition: service_started
```

Start the stack with `docker compose up -d`, then try Redis without the password:

```bash
docker compose exec hivemind_redis redis-cli ping
```

The correct answer is `NOAUTH Authentication required.` The answer `PONG` means that
[Redis is open](#troubleshooting).

The default backend is SQLite (stdlib, transactional); switch to Redis only if you
need it for a multi-instance / shared-store deployment.

---

## Persona service

The same stack can run a [persona server](persona-server.md) container (`hivemind_persona`,
built from `Dockerfile.persona`, which is `FROM smartgic/hivemind-base`) that exposes
HiveMind to OpenAI/Ollama-compatible apps. Its `VOICE_SAT_*` env vars are *client
credentials* it uses to connect back to `hivemind_core`; they must first be provisioned
with `hivemind-core add-client`.

---

## With SSL via reverse proxy

For production you can terminate TLS at a reverse proxy (nginx, Caddy) in front of
`hivemind-core`, or enable TLS natively per network protocol in `server.json`
(`network_protocol.<plugin>.ssl = true`, plus `cert_dir`/`cert_name`).

When proxying, don't also expose 5678/5679 directly to the internet.

---

## Management commands

Run the CLI inside the container. Use the real service name and a **positional**
node ID:

```bash
# Add a client
docker compose exec hivemind_core hivemind-core add-client --name "living-room"

# List clients
docker compose exec hivemind_core hivemind-core list-clients

# Remove client with node ID 2 (asks for confirmation; --yes skips the prompt)
docker compose exec hivemind_core hivemind-core delete-client 2

# Allow a message type for node ID 2
docker compose exec hivemind_core hivemind-core allow-msg "recognizer_loop:utterance" 2

# Blacklist a skill for node ID 2 (requires OVOSAgentPolicy in policy.chain)
docker compose exec hivemind_core hivemind-core blacklist-skill "skill-homeassistant.openvoiceos" 2
```

---

## Troubleshooting

**Satellite cannot reach `hivemind-core`**: with `network_mode: host`, check the host's port
5678 (and 5679) is reachable from the satellite network and not firewalled.

**Cannot connect to Redis**: verify Redis is running (`docker compose ps hivemind_redis`) and that the
`database` block in `server.json` has the right host, and the port and password from `.env`.

**Redis is open**: `docker compose exec hivemind_redis redis-cli ping` prints `PONG`, so Redis has no
password. Other machines that could connect to it could read the credentials of your clients and add
clients of their own. `hivemind-core list-clients` does not always show such a client. Do these steps:

1. Set the password in `.env` and in `server.json`.
2. Replace the Redis service with the one in [Redis backend](#redis-backend).
3. Run `docker compose up -d hivemind_redis`. The old Redis stays open until this command succeeds.
4. Do the check again. Continue only when the answer is `NOAUTH Authentication required.`
5. If other machines could connect, delete all client records:
   `docker compose exec hivemind_redis redis-cli -a '<redis password>' flushall`
6. Run `docker compose restart hivemind_core`, because it reads `server.json` only when it starts.
7. If you deleted the records, add each client again, with a new access key and password.

**Config changes ignored**: confirm your `server.json` is on the host folder mounted at
`/home/hivemind/.config/hivemind-core`, and restart the container after each
change. The persona file is read once at startup.

---

## Source

Validated against the HiveMind source. `hivemind-skills-server-docker` is a private
repository — the three links below resolve only for collaborators; ask a maintainer for
access.

- [`docker-compose.yml`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/docker-compose.yml) — the compose stack, mounts, `network_mode: host`, and Redis service
- [`Dockerfile.hivemind`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/Dockerfile.hivemind) — `FROM debian:trixie-slim`, non-root `hivemind` user, `ovos/hivemind-server` image
- [`Dockerfile.persona`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/Dockerfile.persona) — `FROM smartgic/hivemind-base`, the persona-service container
- [`docker-bake.hcl`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/docker-bake.hcl) — the published `smartgic/*` image build targets
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/README.md) — the image list, including `smartgic/hivemind-listener`, and the GHCR mirror
