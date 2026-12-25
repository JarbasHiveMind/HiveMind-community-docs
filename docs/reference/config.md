# Configuration Reference

<!-- agent-hint
covers: the server.json keys and defaults, the environment variables, the identity file fields and the default ports
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-http-protocol:hivemind_http_protocol/__init__.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py
generated: no
verify: mkdocs build --strict
see: cli.md
-->

One file decides how your server behaves: `~/.config/hivemind-core/server.json`. There
are no start-up flags to hunt for — every port, every cipher, every plugin choice lives
here. This page lays out that file in full, block by block, with every default spelled
out, plus the satellite identity file and the ports everything listens on.

!!! abstract "In a nutshell"
    - `hivemind-core` reads `~/.config/hivemind-core/server.json` at startup; `hivemind-core listen` takes no flags. A few settings can also come from [environment variables](#environment-variables).
    - Configurable blocks: `binarize`, `allowed_encodings`/`allowed_ciphers`, the password-strength keys, `agent_protocol`, `binary_protocol`, `presence`, `network_protocol`, `policy.chain`, `last_seen_update_interval`, `database`, `rendezvous`, `upstream`, `utterance_transformers`, `metadata_transformers`, `dialog_transformers`, `ping_flood_interval`, `max_flood_hops`, the `handshake_failure*` limits, `malformed_message_limit`, `malformed_message_window`, `handshake_timeout` and `revoke_check_interval`.
    - The database backend is selected on first run. With `ssl` on, a self-signed certificate is generated when `cert_dir` has none.
    - Satellites store credentials in `~/.config/hivemind/<app>/_identity.json`, written by `hivemind-client --app <app> set-identity`.

---

## server.json

`hivemind-core` reads `~/.config/hivemind-core/server.json` at startup. `hivemind-core listen` takes no command-line flags. Edit this file to change a setting. [`hivemind-core print-config`](cli.md#print-config) shows the configuration in effect. [`hivemind-core set-bind-host`](cli.md#set-bind-host) saves the listen address of the WebSocket and HTTP listeners.

In hivemind-core 5.4.16a1 and later, `listen` and `set-bind-host` are the only `hivemind-core` commands that write the file. `listen` writes the default values when the file does not exist, and never changes an existing file. So after `add-client` alone there is no `server.json` until the first `listen`.

Rather than describe the blocks in the abstract, here's the default configuration first.
The `server.json` that the first start makes does not contain `utterance_transformers`, `metadata_transformers`,
`dialog_transformers` and `max_flood_hops`. The values below are their defaults. It also omits the
`hivemind-http-plugin` block when the optional `hivemind-http-protocol` package is not installed. Read it once top to bottom to see the shape, then the
sections after it unpack each block key by key. Everything you can tune lives somewhere in
here:

### Full default configuration

```json
{
  "binarize": false,
  "allowed_encodings": [
    "JSON-B64", "JSON-URLSAFE-B64",
    "JSON-B91",
    "JSON-Z85B", "JSON-Z85P",
    "JSON-B32", "JSON-HEX"
  ],
  "allowed_ciphers": ["CHACHA20-POLY1305", "AES-GCM"],
  "min_password_bits": 40,
  "runtime_password_strength_check": true,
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
  "presence": {
    "enabled": true,
    "name": "HiveMind-Node",
    "zeroconf": true,
    "upnp": false
  },
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "0.0.0.0",
      "port": 5678,
      "ssl": false,
      "cert_dir": "/home/USER/.local/share/hivemind",
      "cert_name": "hivemind"
    },
    "hivemind-http-plugin": {
      "host": "0.0.0.0",
      "port": 5679,
      "ssl": false,
      "cert_dir": "/home/USER/.local/share/hivemind",
      "cert_name": "hivemind"
    }
  },
  "policy": {
    "chain": [
      {"module": "hivemind-ovos-agent-policy"}
    ]
  },
  "last_seen_update_interval": 60,
  "database": {
    "module": "hivemind-sqlite-db-plugin",
    "hivemind-sqlite-db-plugin": {
      "name": "clients",
      "subfolder": "hivemind-core"
    }
  },
  "rendezvous": {
    "enabled": false,
    "max_pending_per_mailbox": 256
  },
  "upstream": {
    "enabled": false,
    "host": "127.0.0.1",
    "port": 5678,
    "key": "",
    "password": "",
    "ssl": false,
    "self_signed": true
  },
  "utterance_transformers": {},
  "metadata_transformers": {},
  "dialog_transformers": {},
  "ping_flood_interval": 30,
  "max_flood_hops": 0,
  "handshake_failures_per_key": 5,
  "handshake_failures_per_ip": 20,
  "handshake_failure_window": 60,
  "malformed_message_limit": 10,
  "malformed_message_window": 60,
  "handshake_timeout": 120,
  "revoke_check_interval": 30
}
```

The `database` block above is selected automatically on first run: a fresh install defaults to `hivemind-sqlite-db-plugin`, while an existing JSON deployment keeps `hivemind-json-db-plugin` (see [database](#database) below). `cert_dir` defaults to `<xdg_data_home>/hivemind`. It must be an absolute path, because `~` is not expanded. Leave the key out to use the default.

### binarize

| Key | Default | Description |
|---|---|---|
| `binarize` | `false` | Enables the HiveMind binary framing protocol once it has been negotiated with the client. Defaults to `false` to stay compatible with older `hivemind-bus-client` versions that mishandle binary frames. With `true`, a `BROADCAST` for one site [reaches no satellite](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/380) that uses binary framing. |

### allowed_encodings / allowed_ciphers

| Key | Default | Description |
|---|---|---|
| `allowed_encodings` | the 7 values below | Message encodings that the server advertises, ordered by preference. |
| `allowed_ciphers` | `["CHACHA20-POLY1305", "AES-GCM"]` | Symmetric ciphers that the server advertises, ordered by preference. |

The supported encodings are: `JSON-B64`, `JSON-URLSAFE-B64`, `JSON-B91`, `JSON-Z85B`, `JSON-Z85P`, `JSON-B32`, `JSON-HEX`. Neither list changes a v3 session, and hivemind-core accepts only v3. The Noise suite sets the cipher, and the encrypted messages have no text encoding.

### min_password_bits / runtime_password_strength_check

| Key | Default | Description |
|---|---|---|
| `min_password_bits` | `40` | Guess-resistance floor, in bits, for a client password. `add-client` rejects anything weaker. |
| `runtime_password_strength_check` | `true` | Check the password again when a client connects, as a backstop against a hand-edited client database. The env var `HIVEMIND_DISABLE_PASSWORD_STRENGTH_CHECK=1` also turns it off. |

The password is the only secret that a client and the server share, so these two keys carry much of the security. See [Weak-password refusal](../concepts/security.md#weak-password-refusal).

### agent_protocol

| Key | Default | Description |
|---|---|---|
| `module` | `"hivemind-ovos-agent-plugin"` | Agent backend plugin |
| `hivemind-ovos-agent-plugin.host` | `"127.0.0.1"` | OVOS messagebus host |
| `hivemind-ovos-agent-plugin.port` | `8181` | OVOS messagebus port |
| `hivemind-ovos-agent-plugin.connection_timeout` | `10` | Seconds that the start-up waits for the OVOS bus. After that, the plugin retries in the background |

The default agent plugin connects to the messagebus of an [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) installation.

Set `module` to `"hivemind-persona-agent-plugin"` for LLM or persona mode. See [Persona Server](../server/persona-server.md) for the settings.

### binary_protocol

| Key | Default | Description |
|---|---|---|
| `module` | `null` | Binary data handler plugin. Set to `"hivemind-audio-binary-protocol-plugin"` to enable server-side audio |

When set to the audio binary protocol plugin, configure STT, TTS, VAD, and wakeword sub-keys. See [Audio Binary Protocol](../server/audio-binary-protocol.md).

### presence

Local-network discovery. `hivemind-core listen` starts the announcer itself whenever the optional `hivemind-presence` package is installed, so this block is the control surface, not a separate command.

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Announce this node on the local network. Set to `false` to stay silent. |
| `name` | `"HiveMind-Node"` | Name shown to clients that scan the network. |
| `zeroconf` | `true` | Advertise over mDNS. |
| `upnp` | `false` | Advertise over UPnP/SSDP. |

The announced port and TLS flag come from the first entry in `network_protocol`, not from this block. See [Auto Discovery](../concepts/discovery.md).

### network_protocol

Multiple network protocol plugins can be active simultaneously. Each key is the plugin name; its value is the plugin-specific config.

The keys of this block set which transports start. When an existing `server.json` has no `network_protocol` block, the installed transports start (hivemind-core 5.4.16a1 and later). When the block is `{}`, or names no installed transport, `listen` logs `No network protocols were loaded. Exiting service.` and exits with code `0`.

| Plugin | Default port | Protocol |
|---|---|---|
| `hivemind-websocket-plugin` | 5678 | WebSocket |
| `hivemind-http-plugin` | 5679 | HTTP polling. Optional package: `pip install --pre -U hivemind-http-protocol` (see [Transports](../server/transports.md#http)) |

`hivemind-websocket-plugin` also reads these keys:

| Key | Default | Description |
|---|---|---|
| `websocket_ping_interval` | `30` | Seconds between keep-alive pings |
| `websocket_ping_timeout` | `20` | Seconds to wait for the answer to a ping |
| `trusted_proxy_cidrs` | none | Networks of the reverse proxies whose client address headers are trusted |
| `trusted_client_ip_headers` | `"x-forwarded-for,x-real-ip"` | Headers that carry the client address |

`hivemind-http-plugin` also reads these keys:

| Key | Default | Description |
|---|---|---|
| `max_undelivered` | `256` | Memory backend only. Frames held between polls in each of the two queues of a client, one for text and one for binary. The oldest is dropped at the cap |
| `undelivered_ttl` | `300` | Memory backend only. Seconds without a poll before the held frames are discarded. For Redis, see `queue_ttl_s` |
| `session_backend` | `"memory"` | Where sessions are stored. Set to `"redis"` to share them between replicas |
| `replica_id` | host name | Name of this replica |
| `session_redis_url` / `redis_url` | see below | Redis address for the session store. Without a key, the plugin reads `HIVEMIND_HTTP_REDIS_URL`, then `REDIS_URL`, then the `host` of a `hivemind-redis-db-plugin` database block |
| `session_prefix` | `"hivemind-http"` | Key prefix in Redis. With a `hivemind-redis-db-plugin` database that sets `index_prefix` or `prefix`, the default is `<that prefix>:hivemind-http` |
| `session_ttl_s` / `queue_ttl_s` | `3600` / `300` | Lifetime of a session and of its queue in Redis, in seconds |

An MQTT transport is available as an alpha: package `hivemind-mqtt-protocol`,
plugin name `hivemind-mqtt-plugin`, broker port 1883 (config keys `broker_host`,
`broker_port`, `broker_username`, `broker_password`, `tls`, `topic_prefix`,
`topic_namespace`, `qos`, `idle_timeout`). Set a different `topic_namespace` on each listener
when two of them share one broker. It provides the server-side transport only. The
Usenet wormhole (`hivemind-usenet`, plugin `hivemind-usenet-wormhole`) does not work with
hivemind-core ([hivemind-usenet#19](https://github.com/JarbasHiveMind/hivemind-usenet/issues/19)).
See [Transports](../server/transports.md) for the install commands.

The WebSocket and HTTP plugins accept the following TLS keys for serving over `wss://` / `https://`:

| Key | Default | Description |
|---|---|---|
| `ssl` | `false` | Serve over TLS. When `true`, the certificate and its key are loaded from `cert_dir`/`cert_name`. When neither file exists, the plugin makes a self-signed pair. When only one exists, the listener stops with an error that names both files. This needs hivemind-websocket-protocol 1.0.13a1 or hivemind-http-protocol 0.0.23a1, or later. An older release writes a new pair over the file that exists. |
| `cert_dir` | `<xdg_data_home>/hivemind` | Directory holding the TLS certificate and key, as an absolute path. |
| `cert_name` | `"hivemind"` | Base filename for the `.crt`/`.key` pair in `cert_dir`. |

See [Security & Permissions](../concepts/security.md) for the full TLS setup.

### policy.chain

List of policy plugin modules that apply to each incoming message, in sequence, after two
always-present built-ins (`MessageTypeACLPolicy`, then `DefaultSessionPolicy`) that are
force-prepended and cannot be removed — see [Security & Permissions](../concepts/security.md#how-the-policy-chain-works).
The default configured chain contains a single entry beyond those built-ins:
`hivemind-ovos-agent-policy`, which enforces per-client skill and intent blacklists from `Client.metadata`.

Each entry of `chain` accepts these keys:

| Key | Default | Description |
|---|---|---|
| `module` | none | Name of the policy plugin |
| `config` | `{}` | Settings passed to the plugin |
| `optional` | `false` | Continue the chain when this policy raises an error while it reviews a message |

A policy in `chain` can fail to load, for example because its package is not installed. The server then starts, but it denies every bus message, query and binary payload. `optional` does not change this. Correct the configuration and restart the server.

!!! note "Removed / ignored key: `policy.fail_open`"
    The policy chain is **unconditionally fail-closed** — an error in a policy denies the message. The one exception is a chain entry with `"optional": true`: an error in that policy is logged and the chain continues. If an old `server.json` still carries a `policy.fail_open` key, `hivemind-core` **strips it on load and logs a warning**; the key has no effect. Operators upgrading a server should delete it.

### last_seen_update_interval

| Key | Default | Description |
|---|---|---|
| `last_seen_update_interval` | `60` | Seconds to debounce the `last_seen` write to the client database. `0` disables the debounce and writes on every message that the server handles after the handshake, also one that a policy denies. |

### database

| Key | Default | Description |
|---|---|---|
| `module` | `"hivemind-sqlite-db-plugin"` | Database backend plugin |

Per-plugin settings are nested under the plugin name key. See [Database Backends](../concepts/databases.md).

**Auto-selection:** when `server.json` does not already define a `database` block, the backend is chosen automatically on first run. If a legacy `clients.json` exists (in `<xdg_data_home>/hivemind-core/`) and no SQLite `clients.db` is present, the JSON backend (`hivemind-json-db-plugin`) is kept so an upgrade never strands an existing credential store. Otherwise SQLite (`hivemind-sqlite-db-plugin`) is the default. Move an existing JSON store to SQLite with `hivemind-core migrate-db --to hivemind-sqlite-db-plugin` (the default, so `--to` can be omitted). Then set `database.module` to `hivemind-sqlite-db-plugin` and restart hivemind-core.

### rendezvous

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Enables the optional `hivemind-rendezvous` store-and-forward mailbox for offline peers. |
| `max_pending_per_mailbox` | `256` | Cap on queued messages per mailbox. A full mailbox refuses the next deposit with `mailbox_full` and keeps the messages it has. |

### upstream

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Connects this node upstream to a parent HiveMind server, federating it into a mesh instead of running standalone. |
| `host` / `port` | `127.0.0.1` / `5678` | Address of the upstream server. |
| `key` / `password` | `""` / `""` | Credentials for the upstream connection. |
| `ssl` / `self_signed` | `false` / `true` | TLS settings for the upstream connection. |

The `key` and `password` are the credentials that the parent made for this node with `hivemind-core add-client`. Register this node on the parent with the message types that the parent accepts from it, for example `hivemind-core add-client --name <child> --allow recognizer_loop:utterance --allow ovos.utterance.handle`. Without these types, the parent refuses each utterance that this node forwards in a `QUERY` or `CASCADE`. See [Forwarding between tiers](../concepts/mesh.md#forwarding-between-tiers).

### utterance_transformers / metadata_transformers / dialog_transformers

| Key | Default | Description |
|---|---|---|
| `utterance_transformers` | `{}` | OPM utterance-transformer plugins to run on inbound text, keyed by plugin name. |
| `metadata_transformers` | `{}` | OPM metadata-transformer plugins to run on inbound message context, keyed by plugin name. |
| `dialog_transformers` | `{}` | OPM dialog-transformer plugins to run on `QUERY` and `CASCADE` answers, keyed by plugin name. A `speak` that reaches a client as a `BUS` message does not pass them. |

### ping_flood_interval

| Key | Default | Description |
|---|---|---|
| `ping_flood_interval` | `30` | Minimum seconds between two mesh-wide `PING` answers from this node. Inside that time the node answers only the peer that asked. |

### max_flood_hops

| Key | Default | Description |
|---|---|---|
| `max_flood_hops` | `0` | The server stops the forwarding of a `PROPAGATE` or `CASCADE` whose `route` has more hops than this number. A server can add more than one hop, so this is not the number of servers: `2N - 1` is enough for a path through `N` servers. It still handles the message locally. `0` sets no limit, which is correct for one server and its satellites. Set a limit on a large mesh or on a mesh with many cross-connections. |

### handshake_failures_per_key / handshake_failures_per_ip / handshake_failure_window

| Key | Default | Description |
|---|---|---|
| `handshake_failures_per_key` | `5` | Failed handshakes with one access key before the server refuses more. `0` turns the limit off. |
| `handshake_failures_per_ip` | `20` | Failed handshakes from one IP address before the server refuses more. `0` turns the limit off. |
| `handshake_failure_window` | `60` | Seconds in which the failures count. |

### malformed_message_limit / malformed_message_window

| Key | Default | Description |
|---|---|---|
| `malformed_message_limit` | `10` | Number of malformed messages from one connection, in one window, that get a log line each. A message whose payload has the wrong shape also gets a `hive.policy.denied` reply. A frame that the server cannot decode after the handshake gets no reply. The server drops the messages above this number without a reply and logs their count. The connection stays open. Some frames close the connection with code `1008`: after the handshake, a frame that is not a valid Noise message of the session; at any time, a `HELLO` or `HANDSHAKE` frame that the server cannot decode; and before the end of the handshake, any frame that it cannot decode. `0` sets no limit. The value must be a non-negative integer, or the server does not start. |
| `malformed_message_window` | `60` | Length of the window, in seconds. |

### handshake_timeout

| Key | Default | Description |
|---|---|---|
| `handshake_timeout` | `120` | Seconds that a connection has to complete its handshake. The server then closes it with code `1013`. The first connection of a client derives a key with argon2id, which takes seconds on a small board. `0` sets no limit. |

### revoke_check_interval

| Key | Default | Description |
|---|---|---|
| `revoke_check_interval` | `30` | Seconds between two checks of the connected clients for a revoked or changed access key. The server closes the connection of such a client with code `1008`, also when the client is idle. `0` turns this check off. The server then finds the revoked or changed key only when it handles a later message of the client or, on WebSocket, a later answer to a keep-alive ping. Requires hivemind-core 5.4.17a1 or later. |

### Environment variables

Except for the password check, a key in `server.json` has priority over its variable.

| Variable | Matching key |
|---|---|
| `HIVEMIND_DISABLE_PASSWORD_STRENGTH_CHECK` | `1` turns off the password check when a client connects (`runtime_password_strength_check`), whatever `server.json` says. `add-client` still checks the password |
| `HIVEMIND_WEBSOCKET_PING_INTERVAL` / `HIVEMIND_WEBSOCKET_PING_TIMEOUT` | `websocket_ping_interval` / `websocket_ping_timeout` |
| `HIVEMIND_TRUSTED_PROXY_CIDRS` / `HIVEMIND_TRUSTED_CLIENT_IP_HEADERS` | `trusted_proxy_cidrs` / `trusted_client_ip_headers` |
| `HIVEMIND_HTTP_SESSION_BACKEND` | `session_backend` |
| `HIVEMIND_HTTP_REPLICA_ID` | `replica_id` |
| `HIVEMIND_HTTP_REDIS_URL`, then `REDIS_URL` | `session_redis_url` / `redis_url` |

`XDG_CONFIG_HOME` (default `~/.config`) moves `server.json` and the identity files. `XDG_DATA_HOME` (default `~/.local/share`) moves the SQLite and JSON client databases and the default `cert_dir`. An existing `server.json` keeps the `cert_dir` that it holds.

---

## Identity file

`~/.config/hivemind/<app>/_identity.json` — written by `hivemind-client --app <app> set-identity`.
With `--shared` in place of `--app <app>`, the file is `~/.config/hivemind/_identity.json`.

`hivemind-core` keeps its own identity in `~/.config/hivemind/hivemind-core/_identity.json`. When that file does not exist and the shared `~/.config/hivemind/_identity.json` exists, the server reads the shared file. Back up the full `~/.config/hivemind` folder, because the [Noise key of the server](../concepts/security.md#identity-file) can be outside the `hivemind-core` folder. Satellites pin the Noise key of the server and refuse to connect when it changes.

| Field | Description |
|---|---|
| `name` | Name of the node. The default file name of the Noise key comes from it |
| `access_key` | Access credential assigned by hivemind-core |
| `password` | Makes the Noise pre-shared key, with argon2id |
| `default_master` | hivemind-core host address (ws:// or wss://) |
| `default_port` | hivemind-core port (default: 5678) |
| `site_id` | Location identifier injected into OVOS context |
| `public_key` | RSA public key string |
| `secret_key` | Path to the RSA private key (PEM) file |
| `noise_key` | Path to the protocol v3 Noise handshake's X25519 static private key, generated on first use |
| `pinned_noise_keys` | TOFU-pinned Noise static keys for known servers, keyed by `host:port`. Only the HTTP client keys them by the server's `node_id` |
| `trusted_keys` | Alias → public-key mapping for INTERCOM origin verification |

---

## Default ports

| Service | Port | Protocol |
|---|---|---|
| HiveMind WebSocket | 5678 | WebSocket (ws:// / wss://) |
| HiveMind HTTP (optional) | 5679 | HTTP |
| OVOS messagebus | 8181 | WebSocket (internal) |

---

**Next:** [CLI Reference](cli.md) · [Security & Permissions](../concepts/security.md)

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — the `_DEFAULT` config, database auto-selection, and the `policy.fail_open` strip-and-warn
- [`hivemind_core/policy.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/policy.py) — the fail-closed policy chain and `MessageTypeACLPolicy`
- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — the limits, the handshake timeout and the transformers
- [`hivemind_core/service.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/service.py) — the server identity, the plugin loading, presence, rendezvous and the upstream link
- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py) — the WebSocket keys
- [`hivemind_http_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-http-protocol/blob/HEAD/hivemind_http_protocol/__init__.py) — the HTTP keys and the Redis session store
- [`hivemind_mqtt_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol/blob/HEAD/hivemind_mqtt_protocol/__init__.py) — the MQTT keys
- [`hivemind-usenet`](https://github.com/JarbasHiveMind/hivemind-usenet) — the Usenet transport
- [`hivemind-ovos-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin), [`hivemind-persona-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin), [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) — the agent and binary protocol plugins
- [`hivemind-sqlite-database`](https://github.com/JarbasHiveMind/hivemind-sqlite-database), [`hivemind-json-db-plugin`](https://github.com/JarbasHiveMind/hivemind-json-db-plugin) — the database plugins
- [`HiveMind-presence`](https://github.com/JarbasHiveMind/HiveMind-presence), [`hivemind-rendezvous`](https://github.com/JarbasHiveMind/hivemind-rendezvous) — discovery and the mailbox
- [`hivemind_bus_client/identity.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/identity.py) — the identity file
