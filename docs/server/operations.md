# Operations

<!-- agent-hint
covers: TLS, reverse proxy, systemd service, rejected connections, bus events, the address and session of a satellite that returns, multiple instances and health checks of hivemind-core.
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/_client_ip.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/health.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/scripts.py, OpenVoiceOS/ovos-installer:ansible/roles/ovos_installer/defaults/main.yml
generated: no
verify: mkdocs build --strict
see: docker.md
-->

Getting a hive running is the easy part; keeping one up, encrypted, and observable while
real people lean on it is the day-2 job. This page is the operator's toolkit — turning on
TLS, tucking [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) behind a reverse proxy, running it as a managed service,
watching who connects and who gets turned away, and growing past a single instance. None
of it needs special flags: `hivemind-core listen` takes none. It's all
`~/.config/hivemind-core/server.json` and the ordinary system tooling you already know.

!!! abstract "In a nutshell"
    - TLS is configured per network protocol in `server.json`, or terminated at a reverse proxy in front of `hivemind-core`.
    - `hivemind-core` emits `hive.client.connect` / `disconnect` / `connection.error` events on the [OVOS messagebus](https://openvoiceos.github.io/beta-technical-manual/bus-service/), and logs most rejected connections at `ERROR`.
    - SQLite and JSON backends are single-node; Redis is the shared backend for running multiple `hivemind-core` instances against one store.

---

## TLS

TLS is configured **per network protocol** in `server.json`, not on the command line. The
relevant keys live under `network_protocol.hivemind-websocket-plugin`, the
[WebSocket listener](https://github.com/JarbasHiveMind/hivemind-websocket-protocol) (and the
[HTTP plugin](https://github.com/JarbasHiveMind/hivemind-http-protocol), if used). See also
[Transports](transports.md).

```json
{
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "0.0.0.0",
      "port": 5678,
      "ssl": true,
      "cert_dir": "/etc/hivemind/certs",
      "cert_name": "hivemind"
    }
  }
}
```

The `network_protocol` block also sets which transports start: a transport that is not in the block
does not start. If `server.json` does not exist, the first `hivemind-core listen` writes it with the
default values.

Set `ssl` to `true` and point `cert_dir`/`cert_name` at the certificate to serve
(`<cert_dir>/<cert_name>.crt` and `.key`). `cert_dir` must be an absolute path, because `~`
is not expanded. Without the key, the server uses `hivemind` in the user data folder. If
neither file exists, the server creates a self-signed certificate and key. If only one of the
two files exists, the listener does not start, and the log names the missing file. The server
does not overwrite the file that is there. This needs `hivemind-websocket-protocol` 1.0.13a1 or
later and, for the HTTP plugin, `hivemind-http-protocol` 0.0.23a1 or later. TLS is off by
default.

A certificate or key file that is a link counts as your file, also when the target of the link is
missing. The listener then stops with an error that names the link and the target, and does not replace
the link. This needs `hivemind-websocket-protocol` 1.0.15a1 or later and, for the HTTP plugin,
`hivemind-http-protocol` 0.0.25a1 or later.

**Self-signed vs real certificates.** On a trusted local network a self-signed
certificate is sufficient; satellites must then be told to accept it by passing the
self-signed-cert flag on their connect commands: `--selfsigned` for
[`hivemind-voice-sat`](../satellites/voice-sat.md)/[`hivemind-voice-relay`](../satellites/voice-relay.md),
`--self-signed` for [HiveMind-cli](../satellites/cli.md). For
anything exposed beyond the LAN, serve a CA-issued certificate so
satellites validate it normally — or terminate TLS at a reverse proxy (below) and leave
`hivemind-core` itself plaintext on the loopback interface. See
[Security](../concepts/security.md) for the certificate guidance.

A satellite must also connect with a `wss://` address, for example
`--host wss://192.168.1.10`. The voice satellite and the voice relay add `ws://` to a host
with no scheme, and a TLS listener does not accept that. HiveMind-cli refuses a host with no
scheme.

To store the address in the [identity file](../concepts/security.md#identity-file),
give it as the `--host` value of `set-identity`. The command keeps the values that the file
already has. When the application has no identity file of its own, give all the values.

---

## Reverse proxy

For production it is common to terminate TLS at nginx or Caddy in front of the WebSocket
listener rather than configuring `ssl` on `hivemind-core` itself. The proxy holds the real (CA-issued)
certificate on `443` and forwards to `hivemind-core` on `127.0.0.1:5678`, upgrading the
WebSocket connection. When you do this, do **not** also expose `5678`/`5679` directly to
the internet — only the proxy should be reachable.

This nginx example is for a proxy on the same host:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    server_name hive.example.com;

    ssl_certificate     /etc/letsencrypt/live/hive.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/hive.example.com/privkey.pem;

    location = /_healthz { return 404; }

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

In `server.json`, bind the listener to the loopback address and name the proxy that
`hivemind-core` can trust:

```json
{
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "127.0.0.1",
      "port": 5678,
      "ssl": false,
      "trusted_proxy_cidrs": ["127.0.0.1/32"]
    }
  }
}
```

Without `trusted_proxy_cidrs`, `hivemind-core` sees the proxy address for every satellite.
The [limit of failed handshakes per IP address](../reference/config.md#handshake_failures_per_key-handshake_failures_per_ip-handshake_failure_window)
then applies to all satellites together. The proxy must send the `X-Forwarded-For` or
`X-Real-IP` header.

The command [`hivemind-core set-bind-host 127.0.0.1`](../reference/cli.md#set-bind-host) also
sets the bind address. Restart `hivemind-core` after the change. Satellites then connect with
`--host wss://hive.example.com --port 443`. For a container deployment, see
[Docker Deployment](docker.md#with-ssl-via-reverse-proxy).

---

## systemd

Run `hivemind-core` as a managed service. Reuse the unit from the
[OVOS Skills Server](ovos-server.md#systemd-service) guide:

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

The `After=`/`Wants=ovos-messagebus.service` lines are for an **OVOS skills server**,
whose agent protocol talks to `ovos-messagebus`. They start the bus first when
`ovos-messagebus.service` is a **system** unit. If the bus is late or absent,
`hivemind-core` still starts and reconnects by itself. An
[A2A server](a2a-server.md) or [persona server](persona-server.md) does not require `ovos-messagebus`.
If you are not running OVOS, delete the `Wants=` line and remove `ovos-messagebus.service`
from `After=`.

A pip install of `ovos-messagebus` makes no unit. [ovos-installer](https://github.com/OpenVoiceOS/ovos-installer)
makes user units, except on a Raspberry Pi with performance tuning, where it makes system units.

---

## Connection errors and observability

When `hivemind-core` rejects a connection, it closes the socket with code `1008` and a reason,
such as `invalid api key`. `hivemind-bus-client` 1.0.7a1 or later logs the reason when a `1008`
close refuses its identity. If `hivemind-core` cannot read the client database, the code is
`1011` and the reason is `client database unavailable`.
With `hivemind-websocket-protocol` older than 1.0.16a1, a refused client can get the reason
`invalid message` in place of the real one. The server log has the real reason.

When you delete a client or change its access key, hivemind-core 5.4.17a1 or later closes its
connection with `1008`, `invalid api key`. This includes an idle client that sent its `HELLO`. The check
runs each `revoke_check_interval` seconds (default `30`, `0` makes no check). It emits no
`hive.client.connection.error`.

A connection also has a time limit for its handshake: `handshake_timeout` in `server.json`. The
default is `120` seconds, and `0` sets no limit. After that time, `hivemind-core` closes the
connection with code `1013` and the reason `handshake not complete in time`. It logs this at
`WARNING` and emits no `hive.client.connection.error`.

Server-side, `hivemind-core` emits
internal-bus events on the OVOS messagebus that its agent protocol is wired to (in OVOS
mode this is `ovos-messagebus`):

| Event                          | Emitted when                                                                 |
|--------------------------------|------------------------------------------------------------------------------|
| `hive.client.connect`          | A client completes the handshake (payload carries `key`, `peer`, `session_id`). |
| `hive.client.disconnect`       | A client disconnects (payload carries `key`, `peer`).                        |
| `hive.client.connection.error` | `hivemind-core` rejects an invalid access key, a connection that cannot offer the v3 Noise handshake, or a handshake that it ends itself. A [wrong password](#connection-errors-and-observability) does not always cause this event. |

`key` names the CLIENT and `peer` names the CONNECTION. Two connections can use the same
access key, so a consumer that keys on `key` alone cannot tell their connect and disconnect
events apart.

The two events of one connection carry no field that pairs them. `peer` is built from the
session, and the client's `HELLO` installs a new session after the connect event is sent, so
the disconnect event names a different `peer`. `key` is the only equal field. The disconnect event also carries a session in its message CONTEXT, not in its
payload, and that value is translated for a non-admin, so it does not match the connect
event's `session_id` either.

Correlate on `key` for the client, and treat each event on its own for the connection.

`handle_invalid_key_connected` (a client presented an unknown or disallowed API key) emits
`{"error": "invalid access key", "peer": <peer>}` and logs
`Client provided an invalid api key` at `ERROR` level. It also runs when `hivemind-core` itself
ends the v3 handshake of a valid key. Then `error` is
`protocol v3 handshake failed`, and the log line is
`rejecting <peer>: the protocol v3 Noise handshake failed`.

A connection that cannot offer the v3 Noise handshake is rejected the same way. This occurs when
the server has no Noise primitive, or when the client record in the server database has no
password. `handle_invalid_protocol_version` then emits `{"error": "protocol
error", "peer": <peer>}` on the same event. It also logs
`rejecting <peer>: this node requires protocol v3 (the Noise handshake) and this connection
cannot offer it` at `WARNING` and
`Client does not satisfy protocol requirements` at `ERROR`, and the connection is closed with code `1008`.

**A wrong password** gives different signs, because either side can find the fault:

| Satellite | Server log | Bus event | Close |
|---|---|---|---|
| It never connected to this server | No error. Only the `INFO` line `disconnecting client` | None | The satellite closes the connection |
| It connected before, so both sides hold a pinned key | `ERROR`: `FAILED: handshake failure: InvalidTag` | `protocol v3 handshake failed` | `1008`, `handshake failure: InvalidTag` |
| Too many failures | `ERROR`: `FAILED: too many failed handshakes` | `protocol v3 handshake failed` | `1008`, `too many failed handshakes` |

When the server log also has the line `client Noise static key contradicts the pinned key`, the
password is correct, but the Noise key is not the pinned one:

- Two applications use the access key: add a client for each one. Do not reset the pin.
- One application uses the access key, and you reinstalled or replaced the satellite, or gave the
  application an [identity of its own](../concepts/security.md#identity-file): run
  `hivemind-core reset-noise-pin <id>` on the server. Then wait one minute and restart the satellite.
- None of these: another device can have the credentials. Do not reset the pin. Delete the client
  and add a new one.

With a wrong password, the signs of the second row occur one time for each start of the satellite. The next attempts of the same
process give the signs of the first row. In both rows the satellite logs
`protocol v3 Noise handshake FAILED (wrong password or tampered negotiation)`, so look in the log of
the satellite first. For a wrong password, `hivemind-client test-identity` reports
`HiveMind refused this identity: the password is wrong: the server rejected the Noise PSK derived from it`.
This message needs `hivemind-bus-client` 1.3.16a1 or later. After too many failures it reports
`too many failed handshakes`.

`hivemind-core` refuses the next handshake after 5 failures of one access key, or 20 from one IP
address, in 60 seconds. The
[`handshake_failure*` keys](../reference/config.md#handshake_failures_per_key-handshake_failures_per_ip-handshake_failure_window) set these limits.

To correct the password, wait until that time has passed. Then store the password on the
satellite and restart the satellite:

```bash
hivemind-client --app voice-sat set-identity --password <password>
```

For a satellite that uses the shared identity file, put `--shared` in place of `--app voice-sat`.

An operator can observe rejected connections in two ways:

1. **Watch the messagebus.** Listen for `hive.client.connection.error` on the OVOS
   messagebus `hivemind-core` publishes to (for an OVOS skills server, the `ovos-messagebus` the agent
   protocol connects to) and inspect the `error`/`peer` fields. This is the structured,
   real-time signal. `invalid access key` shows an unknown or deleted key. On WebSocket and
   HTTP its `peer` does not identify the client. On MQTT its `peer` starts with the access key.
   `protocol v3 handshake failed` shows only that a handshake failed. To count these events for one
   client, use the client ID and name in `peer`, for example `::1::kitchen::`. The text before them is a
   name that the application sends, or the access key on MQTT. The text after them can be different for
   each connection. The cause can be a wrong password or a Noise key that changed.
   Look at the `FAILED:` line of the server log and at the log of the satellite. If you
   reinstalled the server, run [`forget-server`](../reference/cli.md#forget-server) on the
   satellite, and restart the satellite. A new satellite with a
   wrong password can fail with no event.
2. **Read the logs.** Each `hive.client.connection.error` event also has an `ERROR` line in
   `journalctl -u hivemind-core`. To follow these lines, use
   `journalctl -fu hivemind-core | grep ERROR`. Some rejections log only a `WARNING` and emit no event, for
   example a malformed `authorization` value, a stored password below the strength policy, or an
   unreadable frame before the handshake.

Normal `hive.client.connect` / `hive.client.disconnect` events on the same bus give you a
running picture of which satellites are attached.

---

## When a satellite returns

On the OVOS bus, each connection has an address and a session:

- The **address** is `<name>::<session id>`, for example `voice-sat::1::kitchen::<session id>`. OVOS sends
  each answer to it.
- The **session** is `<namespace>:<session id>`. OVOS keeps a conversation apart from the others with it.

The satellite selects the session id. The server makes the namespace from the client record and its own
key. So the namespace stays the same when the satellite connects again and when you restart
`hivemind-core`.

HTTP is different: hivemind-core refuses a second program with the same access key, and also a program that ended
without `disconnect()` and comes back. See [HTTP](transports.md#http). Give each HTTP program its own access key.

On WebSocket, when the server has closed the old connection, a satellite that comes back with the same
session id gets its old address and its old session:

| What occurs on WebSocket | Address | Session id in OVOS |
|---|---|---|
| The connection closes, and the program connects again with the same session id | The same | The same |
| The connection dies without a close, for example because the Wi-Fi fails, and the satellite returns before the server closes the old connection | Its own. The server adds a suffix | The same |
| The program ends, the server closes its connection, and the program starts again with a fixed session id | The same | The same |
| The program restarts, and the Python client library selects the session id | New | New, because the library makes a new id at each start |
| A second program connects while the first one is connected, with the same access key and a different session id | Its own | Its own |
| A second program connects while the first one is connected, with the same access key and the same session id | Its own. The server adds a suffix | The same as the first program |

The sync Python client, which the voice satellite uses, keeps its session id when it connects again by itself. With the default
settings, the server closes a dead WebSocket connection in less than one minute
([`websocket_ping_interval` and `websocket_ping_timeout`](../reference/config.md)).

An answer goes to the address that asked. If it is ready after the return, the satellite gets it only when
it has its old address. On WebSocket, an answer that is ready while the satellite is away is lost.

The same session id is not the same conversation. The client holds the data of the session, for example that OVOS
waits for the answer to a question. A program that restarts loses this data, also when its session id is fixed. OVOS
still finds the data that it stores itself under that id, for example the memory of a persona.

Two programs with one access key and one session id each get only their own answers, but both use one OVOS session.
If one program says "stop", this can also end a question that OVOS asked the other one. A
[persona](https://openvoiceos.github.io/beta-technical-manual/persona-pipeline/) remembers what both said. This is a
known fault of hivemind-core 5.4.23a1, and
[HiveMind-core#433](https://github.com/JarbasHiveMind/HiveMind-core/pull/433) corrects it. To prevent it, add a client for
each program with `hivemind-core add-client`, and give each program its own
[identity file](../concepts/security.md#identity-file). Programs with different access keys never share a
session, also when they use the same session id. Two admin clients are an exception, because an admin client
has no namespace.

A second device cannot use the access key of the first one. The server pins the Noise key of the first
device, and refuses the other key. See [Connection errors](#connection-errors-and-observability). If you copy
the identity files too, for example with the complete SD card, the second device has the same key. It then
counts as a second program.

To give a Python program a fixed session id, see
[Keep the session id after a restart](../developers/client-library.md#keep-the-session-id-after-a-restart).

---

## Scaling and multi-instance

A single `hivemind-core` instance keeps client and permission state in its [database
backend](../concepts/databases.md). The backend choice determines whether you can run
more than one instance against the same state:

- **SQLite** (default) and **JSON** are single-node — the database is a local file; only
  one `hivemind-core` process should own it.
- **Redis** ([`hivemind-redis-database`](https://github.com/JarbasHiveMind/hivemind-redis-database)) is the shared backend.
  Point multiple `hivemind-core` instances at the same Redis and they share client
  records and permissions, so you can run several instances (behind a load balancer, or for
  redundancy) without each maintaining its own client list. Add a client once and every
  instance sees it. A satellite that uses the Python WebSocket client pins the key of its server for
  each address. Behind one address, it refuses an instance that has a different server identity.

Give all instances the same server identity, because the Redis database does not hold it. After
the first instance accepts one satellite, copy its identity directory to each other instance
before you start that instance.

The directory is `~/.config/hivemind/hivemind-core/`, or
`~/.config/hivemind/` when only the shared identity file exists. It holds private keys, so copy
it over a secure channel. If `noise_key` in `hivemind-core/_identity.json` starts with `../`, the
Noise key is in `~/.config/hivemind/`. Copy that file too, to the same path.

Select the backend in `server.json` under the `database` block; the same configuration is
read by `listen` and by every client-management command, so they all operate on the same
store. See [Database Backends](../concepts/databases.md) for the full configuration and
the `migrate-db` workflow.

---

## Health checking

The WebSocket listener has a small health endpoint for local probes. The other checks are
practical rather than built-in:

- **Does the listener answer?** `GET /_healthz` on the WebSocket port (`5678` by default)
  returns `204`. It answers loopback callers and returns `404` to others. Behind a reverse proxy
  on the same host, each caller is a loopback caller, so block the path in the proxy.
- **Is the WebSocket port accepting handshakes?** From another machine, the most direct probe is a TCP
  connect to the configured port (`5678` by default) — if the socket accepts the
  connection the listener is up. A fuller check is to attempt a real client handshake
  with a known-good API key and confirm it succeeds; a `hive.client.connect` event on the
  bus, with no `hive.client.disconnect` immediately after it, confirms an end-to-end healthy path.
- **Service liveness.** Under systemd, `systemctl is-active hivemind-core` and the
  `Restart=on-failure` policy cover process-level health; pair that with the socket probe
  above for the network path. A listener can fail to start, for example when its port is in use,
  when only one of the `.crt` and `.key` files exists, or when it cannot write a
  self-signed certificate. The process does not stop. `systemctl is-active` then shows
  `active`, and systemd does not restart the service. When no listener is left, the log has
  `Every network protocol has stopped, this node no longer accepts clients`.
  When no transport in `network_protocol` can load, the log has
  `No network protocols were loaded. Exiting service.` and the process ends with code `0`, so
  `Restart=on-failure` does not start it again.
- **Presence announce/scan.** When the optional
  [`hivemind-presence`](https://github.com/JarbasHiveMind/HiveMind-presence) package is installed
  and enabled, `hivemind-core listen` starts the announcer itself as a background thread
  in the same process; a `hivemind-presence scan` should then find its announcement on the
  local network — a coarse confirmation that the node is reachable and advertising. Both sides
  also need the `zeroconf` package, unless UPnP is enabled. Without it the announcer starts but
  advertises nothing. With UPnP, run the scan with `hivemind-presence scan --upnp true`. The
  package not being installed, or presence being disabled in config, does not by itself
  mean `hivemind-core` is down.

---

## Next

- [Docker Deployment](docker.md) — containerized `hivemind-core`, Redis, and TLS notes for containers.
- [Database Backends](../concepts/databases.md) — single-node vs shared (Redis) state.
- [Security](../concepts/security.md) — certificates, keys, and permissions.
- [Discovery](../concepts/discovery.md) — presence announce/scan for health and reach.

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — the address (`peer`) and the session (`layer1_session_id`) of a connection, the `hive.client.connect` / `disconnect` / `connection.error` events and the invalid-key vs protocol-version rejection paths
- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — the `server.json` schema, per-protocol TLS keys, and the database block
- [`hivemind_core/service.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/service.py) — listener threads, presence start, and the server identity
- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py) — TLS certificates, trusted proxy addresses, and close reasons of the WebSocket listener
