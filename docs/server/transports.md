# Transports

<!-- agent-hint
covers: The HiveMind network transports (WebSocket, HTTP, MQTT, Usenet, email), how to enable them and their limits.
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-http-protocol:hivemind_http_protocol/__init__.py, JarbasHiveMind/hivemind-mqtt-protocol:hivemind_mqtt_protocol/__init__.py, JarbasHiveMind/hivemind-usenet:hivemind_usenet/wormhole.py, JarbasHiveMind/hivemind-email:hivemind_email/wormhole.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/http_client.py
generated: no
verify: mkdocs build --strict
see: ../reference/config.md
-->

Think of a transport as the road the message drives on, not the message itself. A
satellite and [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) have to agree on *a* road — a WebSocket, an HTTP request, an
MQTT broker — but the cargo riding on it is the same encrypted HiveMind protocol no
matter which they pick. Swap the road and the [encryption](../concepts/security.md) and
message format don't change a bit; the carrier cannot read the messages inside. Which is
why, for almost everyone, this page ends at one word: WebSocket.

!!! abstract "In a nutshell"
    - Transports register under the `hivemind.network.protocol` plugin entry-point group; the carrier is swappable without touching encryption or the message format.
    - WebSocket (port `5678`) is the reference and default; HTTP is request/response.
    - MQTT is broker-mediated (alpha). The broker cannot read your messages, but it [does see the handshake and the access key](#mqtt-alpha).
    - Usenet and email are store-and-forward. Their wormholes (the transport plugins) do not work with hivemind-core.

!!! tip "You rarely need to change this"
    If you don't know which transport you want, you want WebSocket — it's the
    reference implementation and the default in the quickstarts. The rest of this page is
    for people with a specific need (broker-mediated IoT, censorship-resistant relay).

---

## Status at a glance

Five roads exist, but they are not equally paved. Before you fall for a clever one, read
the **PyPI status** and **Notes** columns. They are the difference between "ship it" and "fun to read
about." All five register under the same `hivemind.network.protocol`
[plugin](../concepts/plugins.md) entry-point group:

| Transport | Package | Entry point (`hivemind.network.protocol`) | PyPI status | Notes |
|---|---|---|---|---|
| WebSocket | [`hivemind-websocket-protocol`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol) | `hivemind-websocket-plugin` | published (install with `--pre`; `hivemind-core` installs it) | Reference / default. Port **5678**. TLS via `ssl` / `cert_dir` / `cert_name`. |
| HTTP | [`hivemind-http-protocol`](https://github.com/JarbasHiveMind/hivemind-http-protocol) | `hivemind-http-plugin` | published (install with `--pre`) | Request/response, with polling for replies. Defaults to port **5679**, distinct from WebSocket's `5678`. |
| MQTT | [`hivemind-mqtt-protocol`](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol) | `hivemind-mqtt-plugin` | alpha only | Broker-mediated (good for IoT). Server side only. The broker cannot read your messages, but it sees the handshake and the access key. |
| Usenet | [`hivemind-usenet`](https://github.com/JarbasHiveMind/hivemind-usenet) | `hivemind-usenet-wormhole` (class `UsenetWormhole`) | alpha only | Experimental, store-and-forward. Does not work with hivemind-core ([#19](https://github.com/JarbasHiveMind/hivemind-usenet/issues/19)). |
| Email | [`hivemind-email`](https://github.com/JarbasHiveMind/hivemind-email) | `hivemind-email-wormhole` (class `EmailWormhole`) | alpha only | Store-and-forward. Does not work with hivemind-core ([#23](https://github.com/JarbasHiveMind/hivemind-email/issues/23)). |

!!! warning "Maturity matters"
    **MQTT and email are alpha**, and **Usenet is experimental.** All three are on PyPI only as
    pre-releases, so install them with `pip install --pre`. Treat all three as for-the-curious.

---

## Enable a transport

Each key of `network_protocol` in `~/.config/hivemind-core/server.json` is one enabled
transport. The key is the entry point name. To add a transport:

1. Install the package.
2. Add its block to `network_protocol`.
3. Restart `hivemind-core`.

This block enables WebSocket and HTTP. Merge it into your file:

```json
{
  "network_protocol": {
    "hivemind-websocket-plugin": {"port": 5678},
    "hivemind-http-plugin": {"port": 5679}
  }
}
```

When the file has a `network_protocol` block, a transport that is not in it does not start. A
file without `network_protocol` starts the WebSocket and HTTP transports that are installed.
Keep the WebSocket block if you want to keep WebSocket. When `server.json` does not exist, the
start of `hivemind-core` writes it, with a block for each of these two transports that is
installed. The start does not change a file that exists. All the keys are in the
[Configuration reference](../reference/config.md#network_protocol).

---

## WebSocket (default)

The reference transport. A persistent, bidirectional socket on port `5678`. TLS is
enabled per protocol in `server.json` by setting `ssl: true` and pointing
`cert_dir` / `cert_name` at the certificate to serve (see
[Operations → TLS](operations.md#tls)). This is what the quickstarts use.

---

## HTTP

A request/response transport for environments where a long-lived socket is awkward
(some proxies, serverless front-ends).

Install it with `pip install --pre hivemind-http-protocol`. A plain install gets an
older release that has a different default port. The plugin defaults to port `5679`, distinct from the WebSocket
listener's `5678` default. Enabling both with no `port` set works out of the box.

A session starts with `POST /connect` and ends with `POST /disconnect`. The client sends
each message with `POST /send_message`, and the response is only a status. A large message
takes more than one request.

The client gets replies by polling. After the handshake, each message from hivemind-core is
one or more binary Noise frames (encrypted frames). They arrive on `get_binary_messages`,
base64-encoded in `b64_messages`. `get_messages` carries only the text frames of the
handshake. A client must poll both.

The Python client is `HiveMindHTTPClient`. See
[HTTP client specifics](../developers/client-library.md#http-client-specifics).

Always call `disconnect()` before the client exits. After an exit without it, the same
access key gets no new handshake until a `POST /disconnect` for that key or a restart of
`hivemind-core`
([hivemind-http-protocol#77](https://github.com/JarbasHiveMind/hivemind-http-protocol/issues/77)).

With the default memory backend, the server holds at most 256 text frames and 256 binary
frames for a client between polls (`max_undelivered`). A full queue drops its oldest frame.
The server also discards the frames of a client that does not poll for 300 seconds
(`undelivered_ttl`). A lost Noise frame ends the session, because the client cannot decrypt
the frames after it.

Every HTTP request, including session open, carries the credential in a URL query parameter named `authorization`. Its value is `base64(useragent + ":" + access_key)`, the same value the WebSocket transport carries. No header or body field carries it.

The access key is an identifier, not a secret by itself. Like a user name, it can appear in a log, a URL or the browser history, and this is not a leak. The password is the secret, and no request carries it. The WebSocket transport uses the same query parameter. To hide the access key from the network, use TLS (`https://` or `wss://`) or a trusted overlay network. This is optional.

`HiveMindHTTPClient` verifies the server certificate, so it rejects the self-signed
certificate that the HTTP plugin generates. For `https://`, give the plugin a certificate
that the client trusts, with the host name of the server in its subjectAltName.

---

## MQTT (alpha)

??? note "Advanced: broker-mediated transport for IoT"
    MQTT routes HiveMind traffic through an MQTT broker instead of a direct socket —
    handy in IoT fleets that already run a broker. Because HiveMind encrypts at the
    application layer, **the broker cannot read your messages**. It does see the
    handshake, the time of each message, and the access key, which is part of the topic.
    The access key is an identifier, not a secret.

    **The plugin is the server side only.** No HiveMind client library connects over MQTT,
    so you must write the MQTT client of the satellite. The plugin docs give the steps:
    [Connect a client](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol/blob/HEAD/docs/connect.md#steps-of-a-satellite).

    Configuration keys (under the plugin's block in `server.json`):

    | Key | Default | Meaning |
    |---|---|---|
    | `broker_host` | `localhost` | MQTT broker address |
    | `broker_port` | `1883` | MQTT broker port |
    | `broker_username` / `broker_password` | — | broker credentials, if required |
    | `tls` | `false` | Enable TLS to the broker |
    | `tls_ca_certs` / `tls_certfile` / `tls_keyfile` | — | CA bundle path / client cert path / client key path (mTLS) |
    | `topic_prefix` | `hivemind` | prefix for the topics used |
    | `topic_namespace` | — | one topic level that scopes the topics of this listener |
    | `qos` | `1` | QoS of the inbound subscription and the handshake frames (the server publishes Noise frames with QoS 0) |
    | `idle_timeout` | `300` | seconds of silence before the server drops a satellite; `0` disables this |

    More keys are in the
    [plugin README](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol#configuration-keys)
    and in its [configuration page](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol/blob/HEAD/docs/configuration.md).

    The topics of one satellite are:

    | Direction | Without `topic_namespace` | With `topic_namespace` |
    |---|---|---|
    | satellite to server | `<topic_prefix>/<access_key>/in` | `<topic_prefix>/<topic_namespace>/c2s/<access_key>` |
    | server to satellite | `<topic_prefix>/<access_key>/out` | `<topic_prefix>/<topic_namespace>/s2c/<access_key>` |
    | presence | `<topic_prefix>/<access_key>/status` | `<topic_prefix>/<topic_namespace>/status/<access_key>` |

    When the server drops an idle satellite, it sends nothing on the server to satellite topic.
    It only publishes a retained `offline` on the presence topic of that satellite. The satellite
    has no session then, and its next message is lost
    ([hivemind-mqtt-protocol#29](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol/issues/29)).

    This is **alpha** — pin and test before relying on it.

---

## Usenet (experimental)

??? note "Advanced: censorship-resistant store-and-forward"
    The Usenet transport (`hivemind-usenet`, class `UsenetWormhole`, entry point
    `hivemind-usenet-wormhole`) is designed to relay HiveMind traffic over Usenet, a
    store-and-forward, censorship-resistant carrier. It is **experimental**. Install
    it with `pip install --pre hivemind-usenet`, on Python 3.11 or 3.12.

    **The wormhole does not work with hivemind-core.** It cannot complete the handshake,
    so it delivers no messages. See
    [hivemind-usenet#19](https://github.com/JarbasHiveMind/hivemind-usenet/issues/19).

---

## Email (alpha)

??? note "Advanced: store-and-forward over email"
    The email transport (`hivemind-email`, class `EmailWormhole`, entry point
    `hivemind-email-wormhole`) is designed to relay HiveMind traffic over SMTP and IMAP.
    Install it with `pip install --pre hivemind-email`, on Python 3.11 or 3.12.

    **The wormhole does not work with hivemind-core.** It cannot complete the handshake,
    so it delivers no messages. See
    [hivemind-email#23](https://github.com/JarbasHiveMind/hivemind-email/issues/23).

---

## Not a transport: the audio binary protocol

The [Audio Binary Protocol](audio-binary-protocol.md) is a *different* kind of plugin.
It is **not** a network transport — it's a binary **payload handler** (entry-point group
`hivemind.binary.protocol`, package
[`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol))
that runs *on top of* whichever transport you chose, so the
server can receive raw audio, run wake-word/STT/TTS, and stream audio back. You can use it
with WebSocket, HTTP or MQTT. See [Audio Binary Protocol](audio-binary-protocol.md).

---

## How this all plugs together

Every transport is a [plugin](../concepts/plugins.md) discovered by entry point, which
is why swapping the carrier doesn't touch the encryption or the message format. See
[Plugin Architecture](../concepts/plugins.md) for how `hivemind-core` resolves and loads them.

---

## Source

Validated against the HiveMind source:

- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py) — the default WebSocket transport, port `5678`, and TLS keys
- [`hivemind_http_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-http-protocol/blob/HEAD/hivemind_http_protocol/__init__.py) — the HTTP transport and its default port `5679`
- [`hivemind-mqtt-protocol`](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol) — the alpha MQTT transport and its broker config keys
- [`hivemind-usenet`](https://github.com/JarbasHiveMind/hivemind-usenet) — the experimental Usenet transport
- [`hivemind-email`](https://github.com/JarbasHiveMind/hivemind-email): the alpha email transport
- [`hivemind-core`](https://github.com/JarbasHiveMind/HiveMind-core): loads the transports from `network_protocol`
- [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol): the audio binary payload handler
