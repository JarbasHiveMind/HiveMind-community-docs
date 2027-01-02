# Docker Deployment
<!-- agent-hint
covers: Running hivemind-core in Docker from public images, with its mounts, agent, Redis backend, client containers and management commands.
source: JarbasHiveMind/hivemind-docker:listener/Dockerfile, JarbasHiveMind/hivemind-docker:docker-bake.hcl, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-sqlite-database:hivemind_sqlite_database/__init__.py
generated: no
verify: mkdocs build --strict
see: ovos-server.md
-->

Prefer to keep hivemind-core boxed up — one command to start, one to stop, nothing
scattered across your host? Docker is a clean way to run it: the server lives in a container,
and your configuration lives in a folder you mount in. The one
habit to unlearn from other images is environment variables — hivemind-core takes its
hosts, ports, agent and database only from the `server.json` file you mount into the
container, exactly the same file you'd edit on bare metal.

!!! abstract "In a nutshell"
    - The image is `smartgic/hivemind-listener:alpha`. It is public, so you build nothing. It holds hivemind-core and no assistant: run OpenVoiceOS beside it.
    - Hosts, ports, agent and database are not set by environment variables. They come from the `server.json` file mounted into the non-root `hivemind` user's config directory.
    - The container uses `network_mode: host`. SQLite is the default client database; add Redis when several instances on one host share one.

All examples on this page use public images:

| Image | Use |
| :--- | :--- |
| `smartgic/hivemind-listener:alpha` | hivemind-core, with the WebSocket and HTTP transports and the SQLite, JSON and Redis databases |
| `redis` | the optional [Redis backend](#redis-backend) |

Use the `alpha` tag, because this page describes the prereleases of hivemind-core. `latest` is the
stable channel: its hivemind-core has no SQLite default, no `add-client --allow` and no
`set-bind-host`. The images are for `amd64` and `arm64`. The registry is `docker.io/smartgic`, with a
mirror at `ghcr.io/jarbashivemind/hivemind-docker`, for example
`ghcr.io/jarbashivemind/hivemind-docker/hivemind-listener:alpha`.

The [`hivemind-docker`](https://github.com/JarbasHiveMind/hivemind-docker) repository builds the
images. It also has a Compose file of its own. That file runs the same hivemind-core image with the
container name `hivemind_listener`, and a second container, `hivemind_cli`, for the commands. Use one of
the two Compose files. The commands on this page are for the Compose file on this page.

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
user. See [Folders of a new installation](#folders-of-a-new-installation).

---

## Basic deployment

!!! danger "Do you already run a `hivemind_core` container?"
    First do the steps in [Keep the clients of an existing container](#keep-the-clients-of-an-existing-container).
    A changed compose file or a new image can delete all your clients at the next `docker compose up`.

### docker-compose.yml

```yaml
services:
  hivemind_core:
    image: smartgic/hivemind-listener:alpha
    container_name: hivemind_core
    hostname: hivemind_core
    restart: always
    network_mode: host
    volumes:
      # mount your server.json / identity / data into the hivemind user's home
      - ${HIVEMIND_CONFIG_FOLDER}:/home/hivemind/.config/hivemind:z
      - ${HIVEMIND_SERVER_CONFIG_FOLDER}:/home/hivemind/.config/hivemind-core:z
      - ${HIVEMIND_SHARE_FOLDER}:/home/hivemind/.local/share/hivemind:z
      # the same folder again, for the client database
      - ${HIVEMIND_SHARE_FOLDER}:/home/hivemind/.local/share/hivemind-core:z
```

This block is for SQLite, the default. For Redis, use the services in [Redis backend](#redis-backend).

`HIVEMIND_SERVER_CONFIG_FOLDER` is a host directory holding your `server.json`;
edit that file to set hosts, ports, TLS, the agent protocol, and the database
backend. If the folder has no `server.json`, `hivemind-core listen` writes one with the default
values at the first start. It does not change a file that is there (hivemind-core 5.4.16a1 or
later).

!!! note "Where do the `${...}` values come from?"
    The compose file reads `${HIVEMIND_CONFIG_FOLDER}`, `${HIVEMIND_REDIS_PORT}`,
    and friends from a `.env` file that you create next to `docker-compose.yml`. Put both
    files in a folder of your own, for example `/home/<user>/hivemind`, and run each
    `docker compose` command in that folder.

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
    no messagebus. Run `ovos-messagebus` and `ovos-core` on the same host, for example with
    [OpenVoiceOS in containers](https://openvoiceos.github.io/beta-technical-manual/docker-deployment/),
    or set `host` and
    `port` in the `hivemind-ovos-agent-plugin` sub-block of the
    [`agent_protocol`](../reference/config.md#agent_protocol) block in `server.json`.
    Without the messagebus, hivemind-core starts and answers an utterance with the error code
    `backend_unavailable`.

### Remove the Redis service

Do this only for a Redis that no hivemind-core and no other program uses. Look at `module` in the `database` block of
the `server.json` of each server. If it is `hivemind-redis-db-plugin`, with the host and the port of this Redis,
the server uses this Redis: do not remove it. Your clients are in it. To use SQLite instead, write down the
[rights and restrictions](#rights-of-a-client-that-you-add-again) of each client. You will add the clients again with
new credentials; this procedure does not copy them. Compare each right with what the client needs, because an intruder
could also change a record. Do not copy a right that you did not give. Before you change `server.json`, do the check in
[Keep the clients of an existing container](#keep-the-clients-of-an-existing-container). For this cutover, the first
line of that check is necessary even when `server.json` selects Redis, because the SQLite target is in that folder.
Make sure that `/home/hivemind/.local/share/hivemind-core` is mounted. Without that mount, a new container starts with
no clients.

1. Set `database.module` to `hivemind-sqlite-db-plugin` in `server.json`, but do not restart `hivemind_core` yet. The
   running server keeps its old database until it starts again. The CLI commands read the changed `server.json`, so they
   inspect the SQLite target while the running server still uses Redis. Do not run the restart in step 1 of
   [Clients copied from an open Redis](#clients-copied-from-an-open-redis) during this inspection.
2. Inspect the target before the server uses it. Run the printed-records command in
   [Rights of a client that you add again](#rights-of-a-client-that-you-add-again) and
   `docker compose exec hivemind_core ls -l /home/hivemind/.local/share/hivemind-core`. The listing shows `clients.db`
   and whether its `clients.db-wal` and `clients.db-shm` files exist. The printed-records command reads the database
   together with its WAL file. Continue only when the target is empty, or when you have inspected every record,
   including records in the WAL file. If a command ends with an error, do not continue.
3. Delete every record in the target with `delete-client`. Use the warnings in step 3 of
   [Clients copied from an open Redis](#clients-copied-from-an-open-redis). Delete by `api_key` when it has only
   letters, digits, `-` and `_`. For any other key, use the `client_id` form in that step, because you must not paste
   that key. When the `api_key` is safe to paste, do not use the numeric ID: the command looks for an `api_key` first
   and an ID second. While the running server still uses Redis, a client cannot reconnect to the SQLite target during
   these deletes.
4. After the target is clean, run `docker compose restart hivemind_core`. Before you remove Redis, verify that the
   running server uses SQLite. Run `docker compose logs hivemind_core | grep 'Database:'`. The last line of this output
   must contain `Database: SQLiteDB`. If the output is empty, the command ends with an error, or the last line names
   another backend, do not remove Redis.
5. Inspect the target again after the restart. Run the printed-records command in a **new terminal** in the folder of
   the `docker-compose.yml` of this server. `delete-client` prints text from the record, and an intruder can put a false
   result in the old terminal. If a stale or intruder record returns, prevent that client from reconnecting. Stop its
   satellite or block its network access. Delete the record with the same key rule as step 3, and repeat the restart,
   log check and inspection. Continue only when no stale or intruder client is present.
6. Add each client with `add-client` and new credentials. Then restore and verify every client's rights and
   restrictions, verify each new record with the printed records, and put the new credentials on each satellite.
   `list-clients` can supplement this check, but it does not always show every client.

If `host` in that block is the name of a service or a container, the server uses the Redis of that name, and the port
does not matter. If the block has no `host`, the host is `127.0.0.1`. If it has no `port`, the port is 6379. The port of a
Redis is the number before the last `:6379` in its `ports:` line. For example, the port is `6380` in
`127.0.0.1:6380:6379`. If you are not sure which Redis a server uses, remove no Redis. Examples are a `host` with a
different address, and a Redis with no `ports:` line.

If this Redis has no password, or ever ran without one, it [counts as open](#redis-is-open). Do not use the `:/data`
folder of a Redis that counts as open or that has a client that was ever in an open Redis. Also repair each other
database that has such a client.

1. This procedure changes the compose file, so first do the check in
   [Keep the clients of an existing container](#keep-the-clients-of-an-existing-container). Without it, you can lose
   your clients or the server key.
2. Remove the service of this Redis from the compose file. Keep the service of each Redis that a server or another
   program uses.
3. Remove the name of that service from each `depends_on:` in the file, also in your other services. When nothing
   else is in a `depends_on:`, remove that complete block. Without this step, Docker Compose refuses the file.
4. Remove its container. Use the container name of this Redis, not of a Redis that you keep:
   `docker rm -f <container name>`
5. Start the other services with the changed file: `docker compose up -d`

### Folders of a new installation

Make the three `HIVEMIND_*_FOLDER` folders before the first start. The user of the container must be able
to write in them. Docker makes a missing folder for `root`, and then hivemind-core stops with
`unable to open database file`. Run this command for each folder:

```bash
sudo mkdir -p <folder>
```

The user of the container normally has the ID 1000. This command shows the ID:

```bash
docker compose run --rm --no-deps --entrypoint id hivemind_core
```

Then run this command for each folder, with that ID:

```bash
sudo chown 1000:1000 <folder>
```

### Keep the clients of an existing container

!!! danger "Do this before you change the compose file"
    A folder without a mount is only inside the container. When you change the compose file and run
    `docker compose up`, Docker makes a new container and deletes the old one with that folder.
    `docker compose down` deletes it too. You can lose all clients. You can also lose the server key, and then
    satellites refuse the server.

This command shows the mounts of the container that you have:

```bash
docker inspect -f '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' hivemind_core
```

Look for a line with each of these ends:

| End of the line | What the folder holds | Folder on the host, from `.env` |
| :--- | :--- | :--- |
| `-> /home/hivemind/.local/share/hivemind-core` | The clients, with SQLite or JSON | `HIVEMIND_SHARE_FOLDER` |
| `-> /home/hivemind/.config/hivemind` | The server key, in `_identity.json` | `HIVEMIND_CONFIG_FOLDER` |
| `-> /home/hivemind/.config/hivemind-core` | `server.json` | `HIVEMIND_SERVER_CONFIG_FOLDER` |
| `-> /home/hivemind/.local/share/hivemind` | The certificates | `HIVEMIND_SHARE_FOLDER` |

- **A line is there**: keep that line in your compose file, also when its path is different from the path in
  `.env`. Your files are in the path at the start of the line.
- **A line is missing**: copy that folder with the steps below. If `server.json` selects Redis, the clients are in
  Redis, and the first line is not necessary. The other three lines are necessary with Redis too. One exception: the
  SQLite cutover in [Remove the Redis service](#remove-the-redis-service) needs the first line, because its target
  database is in that folder.

If no necessary line is missing, skip the rest of this section. If one is missing, first select a folder on the host for
each necessary line that is missing. The steps call these folders `<share folder>` (the clients and the certificates), `<identity folder>`
(the server key) and `<config folder>` (`server.json`). Normally, each one is the folder of the table. Use a new folder in
these cases:

- A line that is there starts with the same folder, with a folder or a file in it, or with a folder above it. The name
  of the value in `.env` does not matter. That folder holds files that hivemind-core uses, so do not move them.
- Another container or program uses the folder, a folder or a file in it, or a folder above it. Examples are a second
  hivemind-core and Redis.
- `.env` has no value for the folder.

A new folder is an empty folder that is not the folder of a line, not in one, and not above one. An example is
`/home/<user>/hivemind/new-identity`. Do not change a value that is in `.env`, because your compose file can use it.

Then do the steps with your old compose file, before you change it:

1. Make each selected folder that does not exist: `sudo mkdir -p <folder>`. Then write down the names of your clients:
   `docker compose exec hivemind_core hivemind-core list-clients`
2. Stop the container, but do not remove it: `docker compose stop hivemind_core`
3. Files of an earlier installation can mix with the files that you copy. Look in each folder that you selected, with
   `sudo ls -l <folder>`:
    - If you copy the clients, move all files whose names start with `clients.` from `<share folder>` to a
      different folder. Keep the other files there.
    - If you copy the server key, move all files and folders from `<identity folder>` to a different folder.
    - If you copy `server.json`, move all files and folders from `<config folder>` to a different folder.
4. Copy each folder that has no line:
    - The clients. Copy the complete folder, because `clients.db-wal` can hold clients that are not in
      `clients.db`:
      `sudo docker cp hivemind_core:/home/hivemind/.local/share/hivemind-core/. <share folder>/`
    - The server key:
      `sudo docker cp hivemind_core:/home/hivemind/.config/hivemind/. <identity folder>/`
    - `server.json`:
      `sudo docker cp hivemind_core:/home/hivemind/.config/hivemind-core/. <config folder>/`
    - The certificates. If the command finds no such folder, there are none to copy. Continue:
      `sudo docker cp hivemind_core:/home/hivemind/.local/share/hivemind/. <share folder>/`
5. Give the files to the user of the container. If the `id` command in
   [Folders of a new installation](#folders-of-a-new-installation) shows an ID other than 1000, use that ID.
   Do this for the folder of each line that was missing, also when there was no file to copy:
   `sudo chown -R 1000:1000 <folder>`
6. Look at what you copied, because step 8 deletes the old container. For each item that you copied, continue only
   if the file is there and is not empty:
    - The clients: `sudo ls -l <share folder>` shows `clients.db`, `clients.json` or `clients.ejson`.
    - The server key: `sudo ls -lR <identity folder>` shows `_identity.json`.
    - `server.json`: `sudo ls -l <config folder>` shows it.
7. Add a mount to the compose file for each necessary line that was missing, also when there were no certificates
   to copy. The first compose file on this page has the lines. If you selected a new folder, write its path
   in place of the `${...}` value. Do not replace the lines that you have. If the
   service has `build:`, you can replace it and the old `image:` line with the `image:` line above.
   If the service has a line such as `volumes: *name`, add the mount to the list in the file that has
   `&name`.
8. Start the new container: `docker compose up -d hivemind_core`
9. Run the command of step 1 again, and make sure that all your clients are in the list. Then make sure that a
   satellite can connect.

### Start

```bash
docker compose up -d
```

To update hivemind-core, run `docker compose pull hivemind_core` and then
`docker compose up -d hivemind_core`. This makes a new container. It keeps your clients, the server
key and `server.json` only when each of their folders has a mount, as in the compose file above. With Redis, the
clients are in Redis, and the other folders still need their mounts.

Then add a client for each new satellite, with the first command in [Management commands](#management-commands).
The command prints an access key and a password. Give both to the satellite, for example to a
[Voice Satellite](../satellites/voice-sat.md).

View logs:

```bash
docker compose logs -f hivemind_core
```

> The container uses `network_mode: host`, so each listener that `server.json` enables (WebSocket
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

A change from SQLite or JSON to Redis copies no clients, and it can delete the old database. Before you
change `server.json` or the compose file,
[write down the rights of each client](#rights-of-a-client-that-you-add-again). After the change, add each
client again with `hivemind-core add-client`, set its rights and restrictions, and put the new credentials on the satellite.
`hivemind-core migrate-db` cannot write to a Redis that has a password. See
[Migrating between backends](../concepts/databases.md#migrating-between-backends).

Redis holds the access key and the password of each client, so it needs a password of its own.
Use only letters and digits in it. Write the password and the port from `server.json` in the `.env`
file next to `docker-compose.yml`. Add `DATA_BASE_DIR`, the host folder for the Redis data.
Do not commit this file:

```text
DATA_BASE_DIR=/home/<user>/hivemind/data
HIVEMIND_REDIS_PORT=6379
HIVEMIND_REDIS_PASSWORD=<redis password>
```

Redis keeps its data in the folder `hivemind/redis` of `DATA_BASE_DIR`. Without this value, the data goes
to `/hivemind/redis` on the host. If your Redis already has clients, do not add or change `DATA_BASE_DIR`,
and keep your line that ends with `:/data`. With a different folder, Redis starts with no clients.

The next block is a complete compose file. If you have a compose file, do not add a second `services:`
line. Put the `hivemind_redis` service in the `services:` that is there, or replace the service of that
name, and add the `depends_on:` to `hivemind_core`. Compose does not start Redis without the password. The
`127.0.0.1` in `ports:` publishes Redis only on this host, so a hivemind-core on another machine cannot
use it:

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
    image: smartgic/hivemind-listener:alpha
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

Run these two commands to start the services, and also after each change of `.env` or of the `database`
block. `docker compose restart` alone does not read `.env`. The second command is necessary because
hivemind-core reads the `database` block only when it starts:

```bash
docker compose up -d
docker compose restart hivemind_core
```

Then try Redis without the password:

```bash
docker compose exec hivemind_redis redis-cli ping
```

The correct answer is `NOAUTH Authentication required.` The answer `PONG` means that
Redis has no password. Then do the steps in [Redis is open](#redis-is-open).

The records stay when Redis gets a password, also those of an intruder. So `NOAUTH` does not always mean that
Redis is safe. Read [Redis is open](#redis-is-open) also when the answer is `NOAUTH`, if this Redis has data or a
client that was ever in a Redis without a password. That Redis can be this one, an earlier container with the same
`:/data` folder, or a different one. The section tells you if a repair is necessary.

If you did the repair before, that section says when you must do it again.

The default backend is SQLite (stdlib, transactional); switch to Redis only if you
need it for a multi-instance / shared-store deployment.

---

## Client containers

`hivemind-docker` also has public images of programs that connect to `hivemind_core`:

| Image | Program |
| :--- | :--- |
| `smartgic/hivemind-satellite:alpha` | [Voice Satellite](../satellites/voice-sat.md) |
| `smartgic/hivemind-chatroom:alpha` | [Chatroom](../integrations/chatroom.md) |
| `smartgic/hivemind-webchat:alpha` | [HiveMind-webchat](https://github.com/JarbasHiveMind/HiveMind-webchat), a page from which your browser connects |
| `smartgic/hivemind-matrix-bot:alpha` | [Matrix](../integrations/matrix.md) bot |

The [pages of `hivemind-docker`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/docs/index.md)
give a Compose file and the settings for each one.

Before you start one, make a client for it on the server. Use a separate client for each program.
Allow the message type that carries utterances, because a client without an allowed type is denied on
every message. For the satellite, also add `--allow ovos.utterance.handle`:

```bash
docker compose exec hivemind_core hivemind-core add-client --name matrix --allow recognizer_loop:utterance
```

To make hivemind-core itself answer from an LLM, see [Persona Server](persona-server.md).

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

# Remove client with node ID 2 (asks for confirmation; --yes skips the prompt).
# hivemind-core 5.4.17a1 or later also closes the connection of that client.
docker compose exec hivemind_core hivemind-core delete-client 2

# Allow a message type for node ID 2
docker compose exec hivemind_core hivemind-core allow-msg "recognizer_loop:utterance" 2

# Blacklist a skill for node ID 2 (requires OVOSAgentPolicy in policy.chain)
docker compose exec hivemind_core hivemind-core blacklist-skill "skill-homeassistant.oscillatelabsllc" 2
```

### Rights of a client that you add again

A client that you add again is a new client. It has none of the restrictions of the old one, and it can
send no message to the assistant until you allow the type. So write down the rights and the restrictions of
each client before you delete it or change the database. A restriction is a flag that is `false`, or an entry
in a blacklist. This command prints the records of the database that `server.json`
selects:

```bash
docker compose exec hivemind_core python3 -c "from hivemind_core.database import ClientDatabase; [print(ascii(c)) for c in ClientDatabase()]"
```

If the command ends with an error, the list is not complete, so do not continue. A character that is not
ASCII shows as a code, for example `\xe9` for `é`.

A record with the `api_key` `revoked` is a deleted client. For Redis, use the command in step 5 of
[Redis is open](#redis-is-open). The records hold passwords, so do not share the output.

After you add the client again, set each right that the old client had and that it needs, and set each
restriction that the old client had. Without its restrictions, the new client can do more than the old one. `<ID>` is the new ID that
`add-client` prints. If it already gave this ID to another new client of the same client list, the new
client replaced that one. Servers with the same Redis, `db` and `index_prefix` share one client list. Before you add the replaced client again, do the workaround in
[HiveMind-core#441](https://github.com/JarbasHiveMind/HiveMind-core/issues/441). Run each command in the
container, as in the examples above:

| Field of the old record | Command for the new client |
| :--- | :--- |
| `allowed_types` | `allow-msg <type> <ID>`, one time for each type |
| `is_admin` is `true` | `make-admin <ID>` |
| `can_escalate` is `false` | `blacklist-escalate <ID>` |
| `can_propagate` is `false` | `blacklist-propagate <ID>` |
| `can_broadcast` is `false` | `blacklist-broadcast <ID>` |
| `skill_blacklist` in `metadata` | `blacklist-skill <skill> <ID>`, one time for each skill |
| `intent_blacklist` in `metadata` | `blacklist-intent <intent> <ID>`, one time for each intent |
| A key that you set yourself in `metadata` | `set-metadata <ID> --key <key> --value <value>` |

If other machines could connect to your Redis, an intruder can hide a shell command in a value of a record.
If a value has characters other than letters, digits, `-`, `_`, `.` and `:`, do not paste it. Type the value
that you gave to the client yourself.

Do not copy `noise_pubkey`, `noise_psk`, `noise_psk_for` or `intercom_pubkey`. hivemind-core writes these
keys itself, and a wrong `noise_pubkey` makes it refuse the satellite.

### Clients copied from an open Redis

Do these steps for each SQLite or JSON database that has a client that was ever in an open Redis. A Redis that ran without a
password [counts as open](#redis-is-open). It does not matter if you copied the client from that Redis, to that Redis, or
through another database, for example with `migrate-db`. An intruder can know the credentials of such a client, and your
database accepts them. The database can also have a client of the intruder, and `list-clients` does not always show it.

If no server uses the database yet, do these steps when you select it. Do not restore a backup from before the
repair, because it brings the old clients back.

Do these steps one time after each copy, and one time after each restore of an older backup. If you completed them
after the last copy and the last restore, do not do them again, because step 3 deletes all clients, also the new
ones. If you then added a client with a password that was ever in an open Redis, write down the client's
[rights and restrictions](#rights-of-a-client-that-you-add-again), delete only that client, and restart hivemind-core.
After every restart, check the printed records in
[Rights of a client that you add again](#rights-of-a-client-that-you-add-again). You can also run
`docker compose exec hivemind_core hivemind-core list-clients`. It does not always show every client, so the printed
records decide this check. If the old access key is still present, prevent that client from reconnecting: stop its
satellite or block its network access. Delete only that client again and restart again. Repeat until the old access key
is absent. Keep every other valid client. This remedy does not require the `Not revoked: []` check of step 4. Only when
the old access key is absent, add the client again with a new access key and password. Then restore and verify its
rights and restrictions, and verify the new record with the printed records.

These steps do not repair Redis itself. If you still have that Redis, also read [Redis is open](#redis-is-open).

1. Make sure that `server.json` selects this database, because the commands below change the database that
   `server.json` selects. If you change `server.json`, run `docker compose restart hivemind_core`.
2. Print the records with the command in
   [Rights of a client that you add again](#rights-of-a-client-that-you-add-again). Write down
   the rights that each client you know needs, and each restriction, also one that you remember and the record
   does not have. Do not copy a right that you did not give, because an intruder could also change a record.
3. Do not paste an `api_key` that has characters other than letters, digits, `-` and `_`, because an intruder
   can hide a shell command in it. Delete all records that are not deleted clients, also those of your own clients
   and of clients that you added after the copy. Delete them by their
   `api_key` and not by their ID, because the command looks for an `api_key` first and an ID second. Then delete the records whose `api_key` has other characters, with the
   `client_id` in place of `'<api_key>'`:

    ```bash
    docker compose exec hivemind_core hivemind-core delete-client --yes -- '<api_key>'
    ```

4. Run `docker compose restart hivemind_core`, because a deleted client can stay connected. Then open a
   **new terminal** in the folder of the `docker-compose.yml` of this server, and run the check below there.
   `delete-client` prints text from the record, and an intruder can put a false result in the old terminal.
   The check is necessary, because an `api_key` can look like `revoked` and still work, and a client that
   connects during the delete can bring its record back
   ([HiveMind-core#449](https://github.com/JarbasHiveMind/HiveMind-core/issues/449)):

    ```bash
    docker compose exec hivemind_core python3 -c "from hivemind_core.database import ClientDatabase; print('Not revoked:', ascii([(c.client_id, c.api_key) for c in ClientDatabase() if c.api_key != 'revoked']))"
    ```

5. Continue only when the last line is exactly `Not revoked: []`. If it shows records, delete each one with the same
   key rule as step 3, and do step 4 again in another new terminal. If the command ends with an error, the check is
   not complete.
6. Only after `Not revoked: []`, add your clients again with new credentials,
   [set their rights and restrictions again](#rights-of-a-client-that-you-add-again), and put the new credentials on each
   satellite.

---

## Troubleshooting

**Satellite cannot reach `hivemind-core`**: with `network_mode: host`, check the host's port
5678 (and 5679, if the HTTP transport is enabled) is reachable from the satellite network and
not firewalled.

**Cannot connect to Redis**: verify Redis is running (`docker compose ps hivemind_redis`) and that the
`database` block in `server.json` has the right host, and the port and password from `.env`.

### Redis is open

This section is for each Redis that has no password, or had none at some time. It is also for a Redis that always had
a password, if it has a client that was ever in an open Redis.
`docker compose exec hivemind_redis redis-cli ping` prints `PONG` when Redis has no password.

**A Redis that ran without a password counts as open.** A restart of the host firewall can remove the rules that
Docker wrote, so `127.0.0.1` is no proof that another machine could not connect.

Other machines that could connect to an open Redis could read the credentials of your clients and add clients of their own.
`hivemind-core list-clients` does not always show such a client. The records stay when Redis gets a password, so the
answer `NOAUTH` does not show that the repair was done.

**Repair each database that has a client that was ever in an open Redis.** It does not matter if you
copied the client from that Redis, to that Redis, or through another database. A client that you added by hand with a
password that was ever in an open Redis is also such a client. If you added a client with such a password after a
repair, write down the client's [rights and restrictions](#rights-of-a-client-that-you-add-again), delete only that
client, and restart hivemind-core. After every restart, check the printed records in
[Rights of a client that you add again](#rights-of-a-client-that-you-add-again). You can also run
`docker compose exec hivemind_core hivemind-core list-clients`. It does not always show every client, so the printed
records decide this check. If the old access key is still present, prevent that client from reconnecting: stop its
satellite or block its network access. Use the `delete-client` warnings in step 3 of
[Clients copied from an open Redis](#clients-copied-from-an-open-redis). Delete only that client again and restart
again. Repeat until the old access key is absent. Keep every other valid client. This remedy does not require the
`Not revoked: []` check of step 4. Only when the old access key is absent, add the client again with a new access key
and password. Then restore and verify its rights and restrictions, and verify the new record with the printed records.

For a SQLite or JSON database with such a client, do the steps in
[Clients copied from an open Redis](#clients-copied-from-an-open-redis). If no server uses that database, do them only
when you select it. The steps below do not repair it.

If you ran the `flushall` command of step 6 for this Redis before, do not repair it again without a reason, because
`flushall` also deletes the clients that you added after it. Repair this Redis again if one of these things occurred
**after** the last `flushall`, or if you are not sure:

- Redis had no password at some time.
- Data or clients were copied into this Redis, directly or through another database, and they were in an open Redis
  before or after that.
- Data or clients of this Redis went to a Redis that was open then or later, directly or through another database.
- You restored a backup from before the `flushall`.

A copy of clients that were never in an open Redis, before or after the copy, is not a reason. If you did the steps before without `flushall`, use the table
below again. Each other database that has a client that was ever in an open
Redis needs its own steps.

In all other cases, also for a second repair, find the case of this Redis in the table and do the steps below. For a second
repair, count only the time without a password after the last `flushall`. If you never ran `flushall`, count all the time.
A Redis that has no password always needs steps 1 to 4:

| This Redis | A server uses it | No server uses it |
| :--- | :--- | :--- |
| Has no password, or was without one at some time | Steps 1 to 8 | Steps 1 to 4, and also the `flushall` command of step 6, with the service name and password of this Redis. If you do not need this Redis, you can [remove its service](#remove-the-redis-service) in place of these steps |
| Always had a password, but has a client that was ever in an open Redis. For example, it has a copy of the `dump.rdb` file of that Redis, or you copied its clients to that Redis | Steps 5 to 8 | Only the `flushall` command of step 6, with the service name and password of this Redis |

If you have more than one Redis, repair each one that needs it. Use its own service name, container name, port,
password and folder in place of those of `hivemind_redis`, and the service name of its own server in place of
`hivemind_core`. Do not change the values of the other Redis in `.env`.

**Do not restore a backup from before the repair**: an admin panel backup, a copy of the `:/data` folder or a
`clients.*` file. It brings back the old clients, also those of an intruder. If you restored one after the
repair, do the repair again. That also deletes the clients that you added after the first repair.

If a server uses this Redis, and the Redis service has no line that ends with `:/data`, step 3 deletes all its clients. Before step 1, write
down the name and the [rights and restrictions](#rights-of-a-client-that-you-add-again) of each client with the command of
step 5. Compare each right with what the client needs, because an intruder could also change a record. If Redis
has no password, omit `-a '<redis password>'`. Do not do step 5 again after step 4.

If another hivemind-core uses this Redis, `flushall` deletes its clients too. Do step 1 also for that server.
In step 6, stop both servers before you run `flushall` one time. Then do step 7 for both. Servers with the
same Redis share one client list, so do steps 5 and 8 one time, with the service name of a server that uses
Redis. If the `database` blocks have a different `db` or `index_prefix`, each server has its own list. Then do
steps 5 and 8 for each server. In step 5, add `-n <db>` after `redis-cli`, and use
`<index_prefix>:client:<ID>` in place of `client:client:<ID>`.

Steps for Redis:

1. In `.env`, set the password, and set `HIVEMIND_REDIS_PORT` to the port that Redis has, normally `6379`.
   If another Redis uses these two variables, use variables with other names.
   If `server.json` selects this Redis, set the same password there. If not, do not change `server.json`, and
   skip steps 5 and 8 for this server.
2. Replace the service with the one in [Redis backend](#redis-backend), but keep your line that ends with `:/data`
   if it is different. With a different folder, Redis starts with no clients.
3. Run `docker compose up -d hivemind_redis`. The old Redis stays open until this command succeeds.
4. Run `docker compose exec hivemind_redis redis-cli ping` again. Continue only when the answer is
   `NOAUTH Authentication required.` and `docker port hivemind_redis` shows no address other than `127.0.0.1`.
5. Write down the name and the [rights and restrictions](#rights-of-a-client-that-you-add-again) of each client
   that you know. This command shows one record. Take the ID from `docker compose exec hivemind_core hivemind-core list-clients`:
   `docker compose exec hivemind_redis redis-cli -a '<redis password>' get client:client:<ID>`
   An intruder could also change a record. Compare each right with what the client needs, and do not copy
   a right that you did not give. Keep each restriction, also one that you remember and the record does not have.
6. Stop hivemind-core with `docker compose stop hivemind_core`. Then delete all client records:
   `docker compose exec hivemind_redis redis-cli -a '<redis password>' flushall`
7. Run `docker compose restart hivemind_core`, because it reads the `database` block only when it starts.
   This command also starts it after step 6.
8. Add each client again, with a new access key and password. Then
   [set its rights and restrictions again](#rights-of-a-client-that-you-add-again) before you put the new credentials on the
   satellite.

### Other faults

**Config changes ignored**: confirm your `server.json` is on the host folder mounted at
`/home/hivemind/.config/hivemind-core`, and restart the container after each
change. The persona file is read once at startup.

**`docker compose ps` shows `unhealthy`**: the image has a health check that opens
`ws://127.0.0.1:5678` in the container. It fails when the WebSocket listener uses another port, uses `ssl`,
or listens on an address that is not `127.0.0.1` or `0.0.0.0`. The server can still work, and Docker does not
restart it. If only the port is different, set it for the check with `HIVEMIND_PORT` in the `environment:`
of the service, for example `HIVEMIND_PORT: 5700`, and run `docker compose up -d`. This variable does not change the port of hivemind-core.

**The log has `rejecting websocket from 127.0.0.1: bad authorization` each minute**: this is the health
check. It is not an attack.

---

## Source

- [`listener/Dockerfile`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/listener/Dockerfile) — the `hivemind-listener` image, its health check and its start command
- [`base/Dockerfile`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/base/Dockerfile) — the non-root `hivemind` user with the ID 1000
- [`listener/files/requirements.txt`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/listener/files/requirements.txt) — the transports and databases in the image
- [`docker-bake.hcl`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/docker-bake.hcl) — the published `smartgic/*` image build targets
- [`docs/images.md`](https://github.com/JarbasHiveMind/hivemind-docker/blob/HEAD/docs/images.md) — the image list, the tags and the GHCR mirror
