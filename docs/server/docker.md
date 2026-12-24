# Docker Deployment
<!-- agent-hint
covers: Running hivemind-core in Docker, with its mounts, agent, Redis backend, persona container and management commands.
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-sqlite-database:hivemind_sqlite_database/__init__.py
generated: no
verify: mkdocs build --strict
see: ovos-server.md
-->

Prefer to keep hivemind-core boxed up — one command to start, one to stop, nothing
scattered across your host? Docker is a clean way to run it: the server and its OVOS
stack live in containers, and your configuration lives in a folder you mount in. The one
habit to unlearn from other images is environment variables — hivemind-core takes its
hosts, ports, agent and database only from the `server.json` file you mount into the
container, exactly the same file you'd edit on bare metal.

!!! abstract "In a nutshell"
    - No published image contains hivemind-core and OVOS together. Run `smartgic/hivemind-listener:alpha` for hivemind-core alone. The `alpha` tag is required, because this page describes the prereleases of hivemind-core. Collaborators of the private `hivemind-skills-server-docker` repository can build its compose stack locally.
    - Hosts, ports, agent and database are not set by environment variables. They come from the `server.json` file mounted into the non-root `hivemind` user's config directory.
    - The stack runs hivemind-core with `network_mode: host`. SQLite is the default guest list; add Redis when several instances share one.

No published image contains both hivemind-core and the OVOS stack. Containers are either:

- **built locally** from the
  [`hivemind-skills-server-docker`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker)
  compose stack (`Dockerfile.hivemind` → local image `ovos/hivemind-server`,
  built `FROM debian:trixie-slim` with a non-root `hivemind` user), or
- **run from the `smartgic/*` images** published from
  [`hivemind-docker`](https://github.com/JarbasHiveMind/hivemind-docker), which also has a
  Compose file for them. `smartgic/hivemind-listener:alpha` runs `hivemind-core listen`. Use the
  `alpha` tag, because `latest` is the stable channel, and its hivemind-core has no SQLite default,
  no `add-client --allow` and no `set-bind-host`. The
  registry is `docker.io/smartgic`, with a mirror at
  `ghcr.io/jarbashivemind/hivemind-docker`.

The examples below follow the `hivemind-skills-server-docker` stack, which builds
its hivemind image locally. That repository is private, so only its collaborators can
build the stack.

Related: [HiveMind-core](https://github.com/JarbasHiveMind/HiveMind-core) ·
[Running OpenVoiceOS in containers](https://openvoiceos.github.io/beta-technical-manual/docker-deployment/) ·
[Configuration](../reference/config.md) ·
[Environment variables](../reference/config.md#environment-variables) ·
[CLI commands](../reference/cli.md) ·
[Database Backends](../concepts/databases.md) ·
[Operations](operations.md)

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
/home/hivemind/.config/hivemind        # hivemind-core/_identity.json and the server keys
/home/hivemind/.local/share/hivemind   # certificates
/home/hivemind/.local/share/hivemind-core   # clients.db (default SQLite database)
```

Keep the `.config/hivemind` folder. If the server key changes, satellites that pinned the old
key refuse to connect.

The paths are under `/home/hivemind`, not `/root`, because the image runs as the
unprivileged `hivemind` user. Mount the `hivemind-core` data folder when you use the default
SQLite database. Without that mount, a new container starts with no clients.

Create the host folders before the first start, and make them writable for the container
user. If a folder does not exist, Docker creates it as `root`, and the `hivemind` user cannot
write to it. To see the user ID of that user, run
`docker compose run --rm --no-deps --entrypoint id hivemind_core`.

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
If you use SQLite, remove each `hivemind_redis` service and each `depends_on` entry that
names it. Also remove a Redis `database` block from `server.json`. If such a
service already runs, `docker compose up -d --remove-orphans` removes its container.

`HIVEMIND_SERVER_CONFIG_FOLDER` is a host directory holding your `server.json`;
edit that file to set hosts, ports, TLS, the agent protocol, and the database
backend.

!!! note "Where do the `${...}` values come from?"
    The compose file reads `${HIVEMIND_CONFIG_FOLDER}`, `${HIVEMIND_REDIS_PORT}`,
    and friends from a `.env` file you create next to `docker-compose.yml`. The
    stack ships an example `.env` directly (there is no separate `.env.example`) —
    copy it, fill in your host paths and ports, then `docker compose up`.

The SQLite block above reads these three values. Write them in `.env` with absolute paths,
and do not commit the file:

```text
HIVEMIND_CONFIG_FOLDER=/home/<user>/hivemind/identity
HIVEMIND_SERVER_CONFIG_FOLDER=/home/<user>/hivemind/config
HIVEMIND_SHARE_FOLDER=/home/<user>/hivemind/share
```

!!! note "hivemind-core needs an agent"
    The default agent is the [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/)
    plugin. It connects to the OVOS messagebus at `127.0.0.1:8181`. The compose block above starts
    no messagebus. Run `ovos-messagebus` and `ovos-core` on the same host, or set `host` and
    `port` in the `hivemind-ovos-agent-plugin` sub-block of the
    [`agent_protocol`](../reference/config.md#agent_protocol) block in `server.json`.
    Without the messagebus, hivemind-core starts and answers an utterance with the error code
    `backend_unavailable`.

Start:

```bash
docker compose up -d --build
```

View logs:

```bash
docker compose logs -f hivemind_core
```

> The stack uses `network_mode: host`, so each listener that `server.json` enables (WebSocket
> on 5678, HTTP on 5679) is reachable directly on the host, and `ports:` has no effect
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
file next to `docker-compose.yml`. Add `DATA_BASE_DIR`, the host folder for the Redis data.
Do not commit this file:

```text
DATA_BASE_DIR=/home/<user>/hivemind/data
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

The clients of the SQLite database do not move to Redis when you change `server.json`. Add each
client again with `hivemind-core add-client`. `hivemind-core migrate-db` cannot write to a Redis
that has a password. See
[Migrating between backends](../concepts/databases.md#migrating-between-backends).

---

## Persona service

The same stack can run a `hivemind_persona` container (built from `Dockerfile.persona`, which
is `FROM smartgic/hivemind-base`) that exposes HiveMind to OpenAI/Ollama-compatible apps. It is
a client of `hivemind_core`. It is not the [Persona Server](persona-server.md), which makes
hivemind-core itself answer from an LLM.

The `VOICE_SAT_*` env vars of the container are its *client credentials*. Create them with
`hivemind-core add-client` before you start it. Allow the message type that carries utterances,
because a client without an allowed type is denied on every message:

```bash
docker compose exec hivemind_core hivemind-core add-client --name persona --allow recognizer_loop:utterance
```

---

## With SSL via reverse proxy

For production you can terminate TLS at a reverse proxy (nginx, Caddy) in front of
`hivemind-core`, or enable TLS natively per network protocol in `server.json`
(`network_protocol.<plugin>.ssl = true`, plus `cert_dir`/`cert_name`).

When proxying, don't also expose 5678/5679 directly to the internet. With the host network,
`ports:` cannot limit the listeners, and by default they listen on `0.0.0.0`. For a proxy on the
same host, bind them to the loopback address and restart the container:

```bash
docker compose exec hivemind_core hivemind-core set-bind-host 127.0.0.1
docker compose restart hivemind_core
```

To keep the real client address behind the proxy, set `trusted_proxy_cidrs` to `127.0.0.1/32`
in the WebSocket block of `server.json`. See [Operations: Reverse proxy](operations.md#reverse-proxy).

---

## Management commands

Run the CLI inside the container. Use the real service name and a **positional**
node ID:

```bash
# Add a client and allow it to send utterances, under both names of that message type.
# A client without an allowed type is denied on every message.
docker compose exec hivemind_core hivemind-core add-client --name "living-room" --allow ovos.utterance.handle --allow recognizer_loop:utterance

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
5678 (and 5679, if the HTTP transport is enabled) is reachable from the satellite network and
not firewalled.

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
6. Run `docker compose restart hivemind_core`, because it opens the client database only when it starts.
7. If you deleted the records, add each client again, with a new access key and password.

**Config changes ignored**: confirm your `server.json` is on the host folder mounted at
`/home/hivemind/.config/hivemind-core`, and restart the container after each
change. The persona file is read once at startup.

---

## Source

`hivemind-skills-server-docker` is a private repository, so the first three links resolve only
for its collaborators. Ask a maintainer for access.

- [`docker-compose.yml`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/docker-compose.yml) — the compose stack, mounts, `network_mode: host`, and Redis service
- [`Dockerfile.hivemind`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/Dockerfile.hivemind) — `FROM debian:trixie-slim`, non-root `hivemind` user, `ovos/hivemind-server` image
- [`Dockerfile.persona`](https://github.com/JarbasHiveMind/hivemind-skills-server-docker/blob/HEAD/Dockerfile.persona) — `FROM smartgic/hivemind-base`, the persona-service container
- [`docker-bake.hcl`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/docker-bake.hcl) — the published `smartgic/*` image build targets
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/README.md) — the image list, including `smartgic/hivemind-listener`, and the GHCR mirror
