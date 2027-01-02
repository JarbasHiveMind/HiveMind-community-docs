# Admin Panel
<!-- agent-hint
covers: The hivemind-admin-panel launcher, its flags, web features, authentication and Docker Compose stack.
source: JarbasHiveMind/hivemind-admin-panel:hivemind_admin_panel/__main__.py, JarbasHiveMind/hivemind-admin-panel:hivemind_admin_panel/api.py, JarbasHiveMind/hivemind-admin-panel:hivemind_admin_panel/_auth.py, JarbasHiveMind/hivemind-admin-panel:hivemind_admin_panel/_chat.py, JarbasHiveMind/hivemind-admin-panel:docker-compose.yml, JarbasHiveMind/hivemind-admin-panel:Dockerfile, JarbasHiveMind/hivemind-admin-panel:docker/server.json, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py
generated: no
verify: mkdocs build --strict
see: ovos-server.md
-->

If editing JSON by hand and juggling CLI flags isn't your idea of a good evening, this
is the door you want. The Admin Panel is a web dashboard for your whole hive. One
command starts `hivemind-core` and serves a web page to run it from.

Open that page in your browser. There you can add a satellite and copy its credentials from the pairing
dialog. You can also change the permissions of a client, install a plugin and watch the
mesh on a topology graph. These tasks need no manual edit of `server.json`.

!!! abstract "In a nutshell"
    - One command starts `hivemind-core` in-process and serves a web UI to administer it.
    - Manage clients, per-client ACLs, personas, plugins, and config from the browser, with a pairing dialog and an ACL-enforcing test chat.
    - A privileged control plane: authenticated with a login form, bound to `127.0.0.1` by default, with a forced first-run password change.

!!! tip "New here? Start with the panel"
    If the CLI flow in the [Quick Start](../quickstart.md) feels like a lot, use this
    instead. `pip install --pre "hivemind-admin-panel>=0.3.17a1"`, run one command, and add satellites
    from a web page. You can always drop down to the CLI later.

## What it is

[`hivemind-admin-panel`](https://github.com/JarbasHiveMind/hivemind-admin-panel) is a
standalone, optional package (a FastAPI backend plus a single-page web UI). It administers
[`hivemind-core`](ovos-server.md) ([source](https://github.com/JarbasHiveMind/HiveMind-core)).
From the browser you can:

- **Clients & access keys** — create, list, update, and revoke satellite credentials.
  A pairing dialog shows the key, password, host and port of a client. It also shows a
  QR code of this data as JSON. Copy the values into the satellite. With `hivemind-core`
  5.4.17a1 or later, the server disconnects a revoked client within `revoke_check_interval`
  seconds (default `30`).
- **Per-client ACLs** — allow message types, blacklist skills/intents, toggle the
  admin / escalate / propagate flags, and apply reusable ACL templates.
- **Test Chat** — an in-browser chat that connects with the credentials of a client and talks through the
  server to the real agent, **enforcing that client's real ACLs** — so you test the actual
  permission path, not a bypass. Make a separate client for the test, because hivemind-core pins
  one key for each client. On a host with no `~/.config/hivemind/_identity.json` file, Test Chat
  does not connect
  ([hivemind-admin-panel#141](https://github.com/JarbasHiveMind/hivemind-admin-panel/issues/141)).
  To create the file, run `hivemind-client --shared set-identity --siteid admin-panel`.
- **Personas & agents** — manage personas and the agent backend, with a memory-aware
  test chat and pre-activation validation.
- **Plugins** — install, upgrade, and uninstall plugins (with an active-module guard),
  and save named **plugin presets** (`{module, config}` for STT/TTS/WW/VAD/agent/network).
- **Config safety**: the panel takes a **snapshot** of `server.json` before it saves a config edit,
  enables or disables a plugin, activates a persona, applies a preset, changes the policy or
  restores a backup. The Operations page provides a diff and a one-click **revert**. A password
  change, a database profile activation or a database migration takes no snapshot.
- **Live monitoring** — SSE-streamed metrics, the `hivemind-core` log tail, an audit log, and an
  interactive **topology graph** (`hivemind-core` ↔ satellites with online status).
- **Backup and restore** of the server configuration and all clients. The file holds the access keys, the
  passwords and the admin flags. Keep it secret. When you restore it, a client that you deleted after
  the backup can connect again. If your Redis has no password, or ever ran without one, do not restore a backup from
  before the [repair](docker.md#redis-is-open).
- **Security self-check**, **self-signed TLS cert generation**, and
  one-click creation of the client credentials for the
  [Matrix](../integrations/matrix.md), [Twitch](../integrations/twitch.md),
  [Mattermost](../integrations/mattermost.md), [DeltaChat](../integrations/deltachat.md) and
  [HackChat](../integrations/hackchat.md) bridges. You install and run the bridge yourself.

!!! warning "A new client can send nothing"
    A client that you add on the **Clients** page has an empty list of allowed message types.
    The server denies each utterance until you grant its type. Open **Permissions**, select the
    client and apply the **Minimal** template (`recognizer_loop:utterance`). The listener of the
    voice satellite sends `ovos.utterance.handle`. For that satellite, add this type to the
    allowed message types too. See the [Quick Start](../quickstart.md).

---

## The key idea: one launcher

!!! note "The panel *is* the `hivemind-core` launcher"
    By default the panel starts `hivemind-core` **in-process on the main thread** (so it can
    handle `SIGINT`/`SIGTERM`) and serves the admin UI itself in a background daemon thread on
    top of it. So a single command gives you a running `hivemind-core` **plus** a place to
    administer it — you do **not** run `hivemind-core` separately.

    Pass `--no-core` to serve the panel against on-disk config/database only (useful
    when a `hivemind-core` is managed elsewhere on the host, or to provision clients
    without touching a live service). In that mode the live-connection views are
    empty, but everything backed by the database and config still works.

!!! warning "The panel does not include an assistant"
    The default agent backend is `hivemind-ovos-agent-plugin`. It needs an OVOS messagebus
    on `127.0.0.1:8181`, and `ovos-core` with skills to answer. Install and start them first:
    see step 1 of the [Quick Start](../quickstart.md) and the
    [OpenVoiceOS technical manual](https://openvoiceos.github.io/beta-technical-manual/).
    As an alternative, use a persona as the agent backend
    ([Persona Server](persona-server.md)).

---

## Install & run

```bash
pip install --pre "hivemind-admin-panel>=0.3.17a1"
```

Installing the panel also pulls in `hivemind-core`. Then:

```bash
hivemind-admin-panel --host 127.0.0.1 --port 8100
```

Open <http://127.0.0.1:8100>. The page shows its own login form (see
below). The `hivemind-core` transports (WebSocket on `:5678`, etc.) are configured in
`server.json`, independently of the panel's `--host` / `--port`.

!!! warning "Restart the process, not the service"
    The **Restart HiveMind**, **Restart Now** and **Restart Service** buttons and
    `POST /api/config/restart` do not restart `hivemind-core`.
    To apply a change to plugins, the agent or the transports, stop the
    `hivemind-admin-panel` process and start it again.

| Flag | Default | Meaning |
|---|---|---|
| `--host` | `127.0.0.1` | bind address for the panel UI |
| `--port` | `8100` | port for the panel UI |
| `--no-core` | off | serve the panel only; don't start an in-process `hivemind-core` |
| `--reload` | off | dev auto-reload (implies `--no-core`) |
| `--log-level` | `INFO` | log level for the in-process `hivemind-core` |
| `--i-know-what-im-doing` | off | override the refusal to start on a non-loopback `--host` while `admin`/`admin` credentials are still in effect |
| `--version` | | print the panel version and exit |

### Docker

A bundled Docker / Compose stack runs Valkey (a Redis-compatible server) plus the panel. It
publishes the WebSocket transport (`5678`) on all interfaces and the panel UI (`8100`) on
`127.0.0.1` only. The Compose file is in the repository, not in the PyPI package:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-admin-panel
cd hivemind-admin-panel
```

Edit `docker/server.json` before the first start:

1. The file names a database plugin that
   [does not exist](https://github.com/JarbasHiveMind/hivemind-admin-panel/issues/140). In the
   `database` block, change `hivemind-redis-database` to `hivemind-redis-db-plugin` in both places.

2. Set `admin_pass`. The value in the repository is public. The panel does not treat it as a
   default password, so it shows no warning.

3. Add an `admin_token_secret` key with a random value (`openssl rand -hex 32`). The file is
   mounted read-only, so the panel cannot save this secret. Without the key, the panel rejects
   each session token after login.

4. Set the `host` of `hivemind-ovos-agent-plugin` in the `agent_protocol` block to an OVOS
   messagebus that the container can reach. The stack does not run one.

The container runs as the user `hivemind`, but the image does not have the folders of the two
named volumes. Docker makes these folders and their parent folders for `root`. The process then
cannot write its log, and it stops. To prevent this, add this line to `Dockerfile`, immediately
before the line `USER hivemind`:

```dockerfile
RUN mkdir -p /home/hivemind/.config/hivemind-core /home/hivemind/.local/share/hivemind-core && chown -R hivemind:hivemind /home/hivemind
```

Then start the stack:

```bash
docker compose up --build
# open http://127.0.0.1:8100
```

The panel cannot save changes to `server.json` in this stack. To change the password, the
plugins, the persona or the policy, edit the file and restart the container.

---

## Configuration & security

The panel reads the **same** `~/.config/hivemind-core/server.json` that `hivemind-core` uses.

The API is served under `/api`. Authentication is HTTP Basic, or a bearer token from
`POST /api/auth/login`, on every API endpoint except `GET /api/health` and
`POST /api/auth/login`. The generated API description (`/api/openapi.json`, `/api/docs`
and `/api/redoc`) also needs no login. The web page uses the bearer token, and a one-time
ticket for the live event stream. Credentials
come from the `admin_user` / `admin_pass` keys (both default `admin`). Comparison is timing-safe and new passwords are stored hashed (PBKDF2).

On your **first login with the default password, the panel forces a password change**
(a modal that blocks the whole UI until you set a new one). A dashboard **security
self-check** then flags, in red/yellow/green, whether the password is still default and
whether the panel is bound to a non-loopback address. It stays red until the critical items clear.

A new password must have at least 12 characters. It must not be a known default such as
`change-me-before-exposing`. After 10 failed logins for one user in 5 minutes, the panel
answers `429`.

The `users` key in `server.json` adds accounts (`username`, `password`,
`role`). The role is `operator` (default) or `admin`. An operator cannot change clients,
read client passwords, write the configuration or install plugins.

!!! danger "Never expose the default credentials to a network"
    The panel is a **privileged control plane**. Through it an account with the
    `admin` role can install packages into the server's interpreter, change the database
    and make client credentials. Treat access as equivalent to shell access on the host.

    - Keep the bind on `127.0.0.1` (the default) unless it sits behind a trusted,
      TLS-terminating, authenticating reverse proxy.
    - The proxy must send the original `Host` header (nginx:
      `proxy_set_header Host $http_host;`). The panel answers `403` to a `POST`, `PUT` or
      `DELETE` whose `Origin` does not match `Host`, and the login is a `POST`.
    - **Change `admin` / `admin` immediately** — the forced first-run change exists for
      exactly this reason; don't defeat it by pre-seeding a weak password.
    - `--host 0.0.0.0` binds all interfaces — only do that behind a proxy / firewall. The
      Docker image also binds all interfaces inside the container, so publish its port on
      `127.0.0.1` as the bundled Compose file does.
    - The panel refuses to start (exit code 2) on a non-loopback `--host` while default
      credentials are still in effect, unless you pass `--i-know-what-im-doing`. Change the
      credentials instead of reaching for that flag.

---

## See also

- [Quick Start](../quickstart.md) — the CLI flow; the panel is the easier alternative to it.
- [OVOS Skills Server](ovos-server.md) — what the in-process `hivemind-core` actually runs.
- [Security](../concepts/security.md) — access keys, certificates, and permissions.
- [Operations](operations.md), [Docker Deployment](docker.md) and [Persona Server](persona-server.md)
- [Databases](../concepts/databases.md) and the [Configuration reference](../reference/config.md)

---

## Source

Validated against the HiveMind source:

- [`hivemind_admin_panel/__main__.py`](https://github.com/JarbasHiveMind/hivemind-admin-panel/blob/HEAD/hivemind_admin_panel/__main__.py) — the launcher, the `--host` / `--port` / `--no-core` / `--reload` flags, and the in-process `HiveMindService`
- [`hivemind_admin_panel/api.py`](https://github.com/JarbasHiveMind/hivemind-admin-panel/blob/HEAD/hivemind_admin_panel/api.py) covers the REST API, pairing, snapshots and restart
- [`hivemind_admin_panel/_auth.py`](https://github.com/JarbasHiveMind/hivemind-admin-panel/blob/HEAD/hivemind_admin_panel/_auth.py) covers accounts, roles and session tokens
- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-admin-panel/blob/HEAD/docs/getting-started.md) — install, first run, and the forced first-login password change
- [`docs/security.md`](https://github.com/JarbasHiveMind/hivemind-admin-panel/blob/HEAD/docs/security.md) — auth model, the security self-check, and the privileged endpoints
