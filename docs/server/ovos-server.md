# OVOS Skills Server

<!-- agent-hint
covers: How to run hivemind-core with an OpenVoiceOS backend: install, server.json, client management, audio plugin, systemd unit and other agent plugins.
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, JarbasHiveMind/hivemind-ovos-agent-plugin:pyproject.toml, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-http-protocol:hivemind_http_protocol/__init__.py, OpenVoiceOS/ovos-core:pyproject.toml, OpenVoiceOS/ovos-messagebus:pyproject.toml, OpenVoiceOS/ovos-installer:ansible/roles/ovos_installer/defaults/main.yml
generated: no
verify: mkdocs build --strict
see: ../quickstart.md
-->

This is the setup that turns your hive into a real voice assistant. You
install the skills, for example weather, timers, music or home control. Behind hivemind-core sits a full
[OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual) install, and every satellite
that you allow to send utterances gets the whole thing: ask any of them a question and an OVOS skill answers.
It's the default flavour, and the one most people want when they picture "a private
smart speaker I actually own." hivemind-core is the gateway; OVOS is the brain behind it.

!!! abstract "In a nutshell"
    - A `hivemind-core` server whose agent talks to a local `ovos-core` / `ovos-messagebus` on `127.0.0.1:8181`.
    - Every setting lives in `~/.config/hivemind-core/server.json` — `hivemind-core listen` takes no flags.
    - Manage satellites with the `hivemind-core` CLI (node IDs are positional).

---

## Prerequisites

This setup needs [`ovos-core`](https://github.com/OpenVoiceOS/ovos-core) and [`ovos-messagebus`](https://github.com/OpenVoiceOS/ovos-messagebus) on the same machine. Start them first if you can. If the messagebus is not up yet, `hivemind-core` still starts, tells clients that the backend is unavailable, and reconnects by itself. For a minimal OVOS install:

```bash
pip install --pre "ovos-core[plugins,skills-essential]" ovos-messagebus
```

The `plugins` extra installs the intent engines. The `skills-essential` extra installs the
basic skills, such as date and time. A plain `ovos-core` has neither. Other extras add more
skills: `skills-internet` includes weather.

Start the two services, each in its own terminal:

```bash
ovos-messagebus
```

```bash
ovos-core
```

See the [OVOS documentation](https://openvoiceos.github.io/beta-technical-manual) for a complete OVOS setup guide.

---

## Install

```bash
pip install --pre hivemind-core hivemind-http-protocol
```

The second package, [`hivemind-http-protocol`](https://github.com/JarbasHiveMind/hivemind-http-protocol), adds the HTTP transport. `hivemind-core` itself depends only on the WebSocket transport.

---

## Configuration

All server configuration lives at `~/.config/hivemind-core/server.json`. `hivemind-core listen` takes no command-line flags — edit the file to change any setting. Run `hivemind-core print-config` to dump the effective configuration. The [Configuration Reference](../reference/config.md) describes the keys.

With `hivemind-core` 5.4.16a1 or later, `hivemind-core listen` writes the file when it does not
exist, and does not change a file that exists. The only other command that writes it is
`hivemind-core set-bind-host`, so `add-client` does not create it. To get a file that you can
edit, start the server one time.

Don't be daunted by the block below — for a standard OVOS server you barely touch it. It
shows the keys relevant to a standard setup. `hivemind-core print-config` shows the rest at
their own defaults: password policy, presence, rendezvous, upstream, transformers and timing. The one line that matters for this setup is the
`agent_protocol` block pointing at your OVOS messagebus. On a new install, everything else
already does the right thing:

```json
{
  "binarize": false,
  "allowed_encodings": [
    "JSON-B64", "JSON-URLSAFE-B64", "JSON-B91",
    "JSON-Z85B", "JSON-Z85P", "JSON-B32", "JSON-HEX"
  ],
  "allowed_ciphers": ["CHACHA20-POLY1305", "AES-GCM"],
  "agent_protocol": {
    "module": "hivemind-ovos-agent-plugin",
    "hivemind-ovos-agent-plugin": {
      "host": "127.0.0.1",
      "port": 8181
    }
  },
  "binary_protocol": {
    "module": null
  },
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "0.0.0.0",
      "port": 5678,
      "ssl": false,
      "cert_name": "hivemind"
    },
    "hivemind-http-plugin": {
      "host": "0.0.0.0",
      "port": 5679,
      "ssl": false,
      "cert_name": "hivemind"
    }
  },
  "policy": {
    "chain": [
      {"module": "hivemind-ovos-agent-policy"}
    ]
  },
  "database": {
    "module": "hivemind-sqlite-db-plugin",
    "hivemind-sqlite-db-plugin": {
      "name": "clients",
      "subfolder": "hivemind-core"
    }
  }
}
```

!!! warning "A server that uses the JSON database"
    The `database` block shows a new install, with the
    [`hivemind-sqlite-database`](https://github.com/JarbasHiveMind/hivemind-sqlite-database)
    plugin. A server that has `~/.local/share/hivemind-core/clients.json` and no `clients.db`
    uses `hivemind-json-db-plugin`.

    On such a server, do not replace the `database` block with the one above: the server
    then reads an empty database and refuses every satellite. To move the clients to SQLite,
    run [`hivemind-core migrate-db`](../reference/cli.md#migrate-db), then set
    `database.module` yourself. See [Database Backends](../concepts/databases.md).

The WebSocket plugin defaults to port `5678` and the HTTP plugin defaults to `5679` — the
`port` keys above are the defaults spelled out explicitly, not an override.

The `agent_protocol` block points at the OVOS agent plugin. Its keys are `host`
(`127.0.0.1`, the OVOS messagebus host) and `port` (`8181`, the messagebus port).
`connection_timeout` (default `10` seconds, how long startup waits for the messagebus
before it carries on and retries in the background) is an optional override the plugin falls back to internally — it isn't part of
hivemind-core's own shipped defaults, so add it explicitly if you need a different value.
The entry-point names above — `hivemind-ovos-agent-plugin`,
`hivemind-ovos-agent-policy`, `hivemind-websocket-plugin`, `hivemind-http-plugin`, and
`hivemind-sqlite-db-plugin` — are the strings `hivemind-core` resolves at startup.

TLS is enabled per network protocol by setting `ssl` to `true` and pointing `cert_dir`/`cert_name` at the certificate to serve. The server reads `<cert_dir>/<cert_name>.crt` and `<cert_dir>/<cert_name>.key`. When neither file exists, the server creates a self-signed certificate and key, and writes both files under these names. When only one of the two files exists, the listener does not start: it logs an error that names both paths, and it writes nothing. This applies to `hivemind-websocket-protocol` 1.0.13a1 or later and `hivemind-http-protocol` 0.0.23a1 or later.

With `hivemind-websocket-protocol` 1.0.15a1 or later and `hivemind-http-protocol` 0.0.25a1 or
later, a symbolic link counts as your file, also when its target is missing. The listener then
does not start, and it does not replace the link.

`cert_dir` must be an absolute path, because `~` is not expanded. Without `cert_dir`, the server uses `hivemind` in your user data folder (`~/.local/share/hivemind` by default). See [Operations: TLS](operations.md#tls).

!!! tip "More transports than WebSocket + HTTP"
    When `server.json` does not exist, the start of `hivemind-core` writes it, with an entry for
    each installed transport of these two. The carrier is pluggable, and an MQTT transport also
    exists. See
    [Transports](transports.md) for the full status table.

---

## Starting the server

```bash
hivemind-core listen
```

The settings come from `server.json`; there are no flags to pass here. A few settings can also come from [environment variables](../reference/config.md#environment-variables).

---

## Managing clients

Client commands take the node ID as a **positional** argument. If you omit it, the CLI shows a table and asks you to pick a client. With only one client, the CLI selects that client without a question (`delete-client` still asks you to confirm). With two or more message types, `allow-msg` reads the last argument as the node ID, so you cannot omit it there.

```bash
# Add a new satellite (the command prints its Node ID, Access Key and Password)
hivemind-core add-client --name "living-room"

# Let it send utterances (use the Node ID that add-client printed)
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <NODE_ID>

# List all registered satellites
hivemind-core list-clients

# Remove a satellite (node ID 2)
hivemind-core delete-client 2

# Rename a client (new name via --name, node ID positional)
hivemind-core rename-client --name "new-name" 2
```

A new client has an empty whitelist. The server denies its messages to the agent until you
grant a type.

With `hivemind-core` 5.4.17a1 or later, the server also disconnects a client that you delete
while it is connected. It does this check every `revoke_check_interval` seconds (default `30`).
With the value `0`, the server closes the connection at the next message of the client.

Use one access key for each app. The server pins the first Noise key (the key pair of the app)
that uses an access key, and refuses another one. When you reinstall an app or move it to another
device, run [`hivemind-core reset-noise-pin <NODE_ID>`](../reference/cli.md#reset-noise-pin).

A [mic satellite](../satellites/mic-satellite.md) and a
[voice relay](../satellites/voice-relay.md) need more types: their pages list them. The
[Quick Start](../quickstart.md) shows the full round trip, and
[`add-client`](../reference/cli.md#add-client) lists its options.

See [CLI Reference](../reference/cli.md) for all commands and [Security](../concepts/security.md#permissions) for permission management.

---

## Adding server-side audio processing

To support the [mic satellite](../satellites/mic-satellite.md) and the [voice relay](../satellites/voice-relay.md), install the [audio binary protocol plugin](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol):

```bash
pip install --pre hivemind-audio-binary-protocol
```

Then configure `server.json` to enable it. See [Audio Binary Protocol](audio-binary-protocol.md).

---

## Systemd service

Once it works from the terminal, you'll want it to come back on its own after a reboot.
The unit below starts `hivemind-core` after a reboot. The `After=` and `Wants=` lines start
the messagebus first only when `ovos-messagebus.service` is a system unit.

`pip` installs no unit file. [ovos-installer](https://github.com/OpenVoiceOS/ovos-installer) creates user
units, which these lines do not reach. On a Raspberry Pi with performance tuning, it creates
system units.

Without a system unit for the messagebus, `hivemind-core` still starts, and it
connects when the bus is up. `ExecStart` expects the packages in the virtual environment
`/home/ovos/.venvs/ovos`.

```ini
# /etc/systemd/system/hivemind-core.service
[Unit]
Description=HiveMind Core
After=network.target ovos-messagebus.service
Wants=ovos-messagebus.service

[Service]
Type=simple
User=ovos
ExecStart=/home/ovos/.venvs/ovos/bin/hivemind-core listen
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable hivemind-core
sudo systemctl start hivemind-core
```

---

## Other agent flavors

Beyond the OVOS, [persona](persona-server.md), and [A2A](a2a-server.md) agent plugins, two
more agent-plugin flavors exist for advanced or experimental setups. Both are
**alpha / unpublished, and both repos are private, collaborator access only** — the
links below resolve only for collaborators.

??? note "Advanced: other agent flavors"
    **localhive** ([`hivemind-localhive-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-localhive-agent-plugin), private repo, collaborator access only)
    — an "isolated-skills" agent. It runs OVOS skills *in-process* (no separate
    `ovos-core` / `ovos-messagebus`), but each skill only ever sees its own messages.
    Here `skill_id` is purely a routing label, not a credential — one skill cannot
    eavesdrop on another's traffic. Useful when you want OVOS skills without a full
    messagebus and with strict per-skill isolation.

    **multimind** ([`hivemind-multimind-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-multimind-agent-plugin), private repo, collaborator access only)
    — a per-access-key agent *multiplexer*. Every access key gets its own isolated
    agent instance (by default a bundled MiniCroft brain), and each key's
    `{module, config}` is stored in that client's DB metadata. This is the
    multi-tenant story: one server, many independent assistants, one per satellite key.

---

## Source

Validated against the HiveMind source:

- [`hivemind_ovos_agent_plugin/__init__.py`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin/blob/HEAD/hivemind_ovos_agent_plugin/__init__.py): the `host` / `port` / `connection_timeout` agent keys
- [`pyproject.toml`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin/blob/HEAD/pyproject.toml): the `hivemind-ovos-agent-plugin` / `hivemind-ovos-agent-policy` entry points
- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py) — the WebSocket plugin's default port `5678` and TLS keys
- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — the default `server.json` (encodings, ciphers, network/agent/database blocks)
