# Operations

Getting a hive running is the easy part; keeping one up, encrypted, and observable while
real people lean on it is the day-2 job. This page is the operator's toolkit — turning on
TLS, tucking hivemind-core behind a reverse proxy, running it as a managed service,
watching who connects and who gets turned away, and growing past a single instance. None
of it needs special flags: `hivemind-core listen` takes none. It's all
`~/.config/hivemind-core/server.json` and the ordinary system tooling you already know.

!!! abstract "In a nutshell"
    - TLS is configured per network protocol in `server.json`, or terminated at a reverse proxy in front of `hivemind-core`.
    - `hivemind-core` emits `hive.client.connect` / `disconnect` / `connection.error` events on the OVOS messagebus, and logs most rejected connections at `ERROR`.
    - SQLite and JSON backends are single-node; Redis is the shared backend for running multiple `hivemind-core` instances against one store.

---

## TLS

TLS is configured **per network protocol** in `server.json`, not on the command line. The
relevant keys live under `network_protocol.hivemind-websocket-plugin` (and the HTTP
plugin, if used):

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

Set `ssl` to `true` and point `cert_dir`/`cert_name` at the certificate to serve
(`<cert_dir>/<cert_name>.crt` and `.key`). `cert_dir` must be an absolute path, because `~`
is not expanded. Without the key, the server uses `hivemind` in the user data folder. If
the files do not exist, the server creates a self-signed certificate. TLS is off by default.

**Self-signed vs real certificates.** On a trusted local network a self-signed
certificate is sufficient; satellites must then be told to accept it by passing the
self-signed-cert flag on their connect commands: `--selfsigned` for
`hivemind-voice-sat`/`hivemind-voice-relay`, `--self-signed` for HiveMind-cli. For
anything exposed beyond the LAN, serve a CA-issued certificate so
satellites validate it normally — or terminate TLS at a reverse proxy (below) and leave
`hivemind-core` itself plaintext on the loopback interface. See
[Security](../concepts/security.md) for the certificate guidance.

---

## Reverse proxy

For production it is common to terminate TLS at nginx or Caddy in front of the WebSocket
listener rather than configuring `ssl` on `hivemind-core` itself. The proxy holds the real (CA-issued)
certificate on `443` and forwards to `hivemind-core` on `127.0.0.1:5678`, upgrading the
WebSocket connection. When you do this, do **not** also expose `5678`/`5679` directly to
the internet — only the proxy should be reachable.

The Docker deployment guide covers a concrete proxy setup; see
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
Requires=ovos-messagebus.service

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

The `After=`/`Requires=ovos-messagebus.service` lines are for an **OVOS skills server**,
whose agent protocol talks to `ovos-messagebus`. They start the bus first. If the bus is late,
`hivemind-core` still starts and reconnects by itself. An
[A2A server](a2a-server.md) or [persona server](persona-server.md) does not require `ovos-messagebus`
— drop those two lines if you are not running OVOS.

---

## Connection errors and observability

When `hivemind-core` rejects a connection, it closes the socket with code `1008` and a reason,
such as `invalid api key`. If it cannot read the client database, the code is `1011` and the
reason is `client database unavailable`. A current client logs that reason. Server-side, `hivemind-core` emits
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

A connection that cannot offer the v3 Noise handshake — no Noise primitive available, or no password presented — is rejected
the same way, via `handle_invalid_protocol_version`, which emits `{"error": "protocol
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
the satellite first. `hivemind-client test-identity` also reports `could not reach HiveMind` for a wrong
password. After too many failures it reports `too many failed handshakes`.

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

## Scaling and multi-instance

A single `hivemind-core` instance keeps client and permission state in its [database
backend](../concepts/databases.md). The backend choice determines whether you can run
more than one instance against the same state:

- **SQLite** (default) and **JSON** are single-node — the database is a local file; only
  one `hivemind-core` process should own it.
- **Redis** ([`hivemind-redis-database`](../concepts/databases.md)) is the shared backend.
  Point multiple `hivemind-core` instances at the same Redis and they share client
  records and permissions, so you can run several instances (behind a load balancer, or for
  redundancy) without each maintaining its own client list. Add a client once and every
  instance sees it. A satellite that uses the Python WebSocket client pins the key of its server for
  each address. Behind one address, it refuses an instance that has a different server identity.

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
  above for the network path.
- **Presence announce/scan.** When the optional `hivemind-presence` package is installed
  and enabled, `hivemind-core listen` starts the announcer itself as a background thread
  in the same process; a `hivemind-presence scan` should then find its announcement on the
  local network — a coarse confirmation that the node is reachable and advertising. Both sides
  also need the `zeroconf` package, unless UPnP is enabled. Without it the announcer starts but
  advertises nothing. The
  package not being installed, or presence being disabled in config, does not by itself
  mean `hivemind-core` is down.

---

## Next

- [Docker Deployment](docker.md) — containerized `hivemind-core`, Redis, and the reverse-proxy setup.
- [Database Backends](../concepts/databases.md) — single-node vs shared (Redis) state.
- [Security](../concepts/security.md) — certificates, keys, and permissions.
- [Discovery](../concepts/discovery.md) — presence announce/scan for health and reach.

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — the `hive.client.connect` / `disconnect` / `connection.error` events and the invalid-key vs protocol-version rejection paths
- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — the `server.json` schema, per-protocol TLS keys, and the database block
