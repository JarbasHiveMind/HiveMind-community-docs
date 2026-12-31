# Developer Guide — Client Library

<!-- agent-hint
covers: The Python client library hivemind-bus-client (sync, async and HTTP clients), with identity, INTERCOM, CASCADE and reconnection.
source: JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/async_client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/http_client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/decorators.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/hive_map.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/encryption.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py
generated: no
verify: mkdocs build --strict
see: ../reference/cli.md
-->

Twenty lines of Python and you're holding a conversation with your hive. That's the
promise of `hivemind-bus-client` (the repo is named `hivemind-websocket-client`): you
create a client, call `connect()`, and send a message — and everything gnarly underneath
happens without you lifting a finger. The handshake, the key derivation, the
authenticated encryption, the wire serialization: all handled. You write "what time is
it?"; the library does the cryptography.

!!! abstract "In a nutshell"
    - Talk to hivemind-core from Python with `HiveMessageBusClient` — send and receive OVOS messages while the library handles the handshake, encryption, and serialization for you.
    - Three flavours: sync (thread-based), async (`asyncio`), and HTTP (polling). The sync and async clients share one message API. The HTTP client has `emit`, `emit_intercom`, `on` and `on_mycroft`, but none of the five `wait_for_*` message waiters, no `emit_mycroft` and no `once`. So `on_mycroft_message` and the other payload decorators do not work with it. Only the sync client reconnects on its own.
    - Higher-level helpers cover the things you'd otherwise hand-roll: blocking request/response, binary audio, topology discovery, CASCADE aggregation, end-to-end INTERCOM, and trusted-key identity.

!!! note "Building your own client in Python?"
    This page is for writing a program that talks to a hivemind-core server. To simply *use* a satellite, see [Choosing a Satellite](../satellites/index.md) instead.

`hivemind-bus-client` is available on [PyPI](https://pypi.org/project/hivemind-bus-client) and [GitHub](https://github.com/JarbasHiveMind/hivemind-websocket-client).

The server is [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). Its HTTP
transport is [hivemind-http-protocol](https://github.com/JarbasHiveMind/hivemind-http-protocol),
and its MQTT transport is
[hivemind-mqtt-protocol](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol). The
OpenVoiceOS manual describes
[HiveMind with OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/hivemind-agents/).

---

## Install

The plain PyPI "stable" release (`0.4.4`) predates the current protocol; `--pre` is
required.

```bash
pip install --pre hivemind-bus-client
```

---

## Libraries

| Library | Language | Notes |
|---|---|---|
| [hivemind-bus-client](https://github.com/JarbasHiveMind/hivemind-websocket-client) | Python | Primary client. It connects over WebSocket (sync or async) and HTTP. It has no MQTT transport |
| [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js) | JavaScript | Browser and Node.js |
| [ovos-solver-hivemind-plugin](https://github.com/JarbasHiveMind/ovos-solver-hivemind-plugin) | Python | OVOS solver plugin — chat with a hivemind-core server. Install with `pip install --pre ovos-solver-hivemind-plugin` |

For the experimental ESP32 and MicroPython clients, see
[Microcontrollers](../satellites/microcontrollers.md).

---

## Basic connection

Everything starts with two lines: make a client, connect it. Give your application a name,
so that it has its own identity file. After
[`hivemind-client --app my-app set-identity`](#identity-management), the client picks up
host, port, key, and password from that file:

```python
from hivemind_bus_client.client import HiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity

# Reads host, port, key, password from ~/.config/hivemind/my-app/_identity.json
client = HiveMessageBusClient(identity=NodeIdentity(app_name="my-app"))
client.connect()
```

Or with explicit parameters:

```python
client = HiveMessageBusClient(
    host="192.168.1.10",
    port=5678,
    key="my-access-key",
    password="my-password",
    identity=NodeIdentity(app_name="my-app")
)
client.connect()
```

The client stores the key of the server in its identity file, so it needs an identity in both
cases. Without `identity=`, it uses the shared `~/.config/hivemind/_identity.json`. If that
file does not exist and you pass the connection parameters, `connect()` raises `ValueError`.

By default, `connect()` waits for the handshake with no time limit, so a server that does not
answer blocks it. A refused access key raises `ConnectionRefusedError`. With a wrong password,
the client tries again until the server refuses the access key with `too many failed handshakes`.
Then `connect()` raises `ConnectionRefusedError`.

To set a limit, pass a number of retries:
`client.connect(handshake_max_retries=3)`. Each retry waits for 5 to 10 seconds. A wrong
password then raises `ConnectionRefusedError`, and a server that does not answer raises
`RuntimeError`.

Call `client.close()` after each of these two errors, because the client continues to
reconnect in the background. It stops by itself when the server refuses the access key.

These are the limits and errors of the sync client. See [Async client](#async-client) and
[HTTP client specifics](#http-client-specifics) for the other two.

### A changed client key

Each identity has a Noise key, which proves to the server that it is the same client. hivemind-core
pins the first Noise key that it sees for an access key, and refuses a different key with the same
access key. Give each application and each device its own access key.

A reinstall or a new identity file can give an application a new Noise key. When hivemind-core
refuses that key, `connect()` [can return without an error](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/364),
and the connection then closes. The sync client tries again until the server refuses the access key
with `too many failed handshakes`. It then stops and emits [`auth_rejected`](#reconnection).

To repair this, when you know why the key changed:

1. Stop your application, and each other program that uses the same access key. After the reset, the
   server pins the key of the first client that connects with it.
2. In the server log, look for `client Noise static key contradicts the pinned key`. If the log does
   not have it, the cause is a different one, so do not continue.
3. On the server, find the ID of the client with `hivemind-core list-clients`.
4. On the server, run
   [`hivemind-core reset-noise-pin <NODE_ID>`](../reference/cli.md#reset-noise-pin) with that ID.
   If your application sends `INTERCOM` to hivemind-core, also do the `intercom_pubkey` step of that section.
5. Wait for 60 seconds. This is the default time for which the server refuses an access key after too
   many failed handshakes.
6. Start your application again.

---

## Sending utterances

The server denies each message type that the client does not have in its whitelist. A
client that `add-client` creates without `--allow` starts with an empty list. On the server,
grant the type that this page sends:

```bash
hivemind-core allow-msg recognizer_loop:utterance <NODE_ID>
```

The server admits the exact topic. A grant for `recognizer_loop:utterance` does not grant
`ovos.utterance.handle`. The server answers a denied message with `hive.policy.denied`. The
[Quick Start](../quickstart.md) shows how to add the client.

After the connection, send an utterance. Sending an utterance is just wrapping an OVOS
`Message` in a `BUS` envelope and emitting it. It is the same
[`BUS` message](../reference/message-types.md#bus) that the
[Protocol](../concepts/protocol.md) page describes, built by hand:

```python
from ovos_bus_client.message import Message
from hivemind_bus_client.message import HiveMessage, HiveMessageType

utt = "What time is it?"
msg = HiveMessage(
    HiveMessageType.BUS,
    Message("recognizer_loop:utterance", {"utterances": [utt]})
)
client.emit(msg)
```

`emit()` sends nothing before the handshake is complete. It waits for a maximum of 10 seconds,
and then raises `HandshakeNotComplete`. When the connection is lost, `emit()` raises
`RuntimeError`, which is also a base class of `HandshakeNotComplete`.

Before `connect()` and after
`close()`, it raises `ValueError`. These are the errors of the synchronous client. The HTTP client
raises `ConnectionAbortedError` before `connect()`. A return without an exception does not prove the delivery.

---

## Handling responses

The reply comes back asynchronously, so you don't wait on the emit — you register a
callback and let it fire when the answer arrives. `on_mycroft` listens for a specific
inner OVOS message type. The reply has one of two names, and the server decides which:

| Reply from | Message type |
|---|---|
| An OVOS server (skills) | `ovos.utterance.speak` |
| A [persona server](../server/persona-server.md) or an [A2A server](../server/a2a-server.md) | `speak` |
| Any server, in the answer to a `QUERY` | `speak` |

`speak` is the older name of the same message. On an OVOS server, a skill that runs on
`ovos-workshop` older than 8.3.0a1 sends `speak`.

The OpenVoiceOS manual explains the
[bus namespace migration](https://openvoiceos.github.io/beta-technical-manual/bus-namespace-migration/)
and lists both names in its
[topic table](https://openvoiceos.github.io/beta-technical-manual/bus-events/#legacy-spec-migration).
The examples on this page are for an OVOS server with a later version:

```python
def handle_speak(message):
    print(f"AI says: {message.data['utterance']}")

client.on_mycroft("ovos.utterance.speak", handle_speak)
```

On the sync and async WebSocket clients, `on_mycroft` calls the handler for both names. The
HTTP client, the decorators and the `wait_for_*` methods
[match the exact name only](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/338).

Ask those for `ovos.utterance.speak` on an OVOS server, and for `speak` on a persona or A2A
server. With the wrong name, the handler never runs and the `wait_for_*` methods return `None`.

A [`QUERY`](../reference/message-types.md#query) asks for one answer from the nearest
hivemind-core that has one. Its answer arrives in a `QUERY` envelope, with the `speak` message
one level deeper.

After a plain `connect()`, `on_mycroft`
[does not see it](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/343).
`on_mycroft_message` and `wait_for_mycroft` do not see it either. Register a handler for the
envelope, then send the `QUERY`:

```python
def handle_query(message):
    reply = message.payload.payload  # QUERY > BUS > OVOS message
    if reply.msg_type == "speak":
        print(f"AI says: {reply.data['utterance']}")
    elif reply.msg_type == "hive.query.complete":
        print("End of the answer")
    elif reply.msg_type == "hive.query.timeout":
        print("No node answered")

client.on(HiveMessageType.QUERY, handle_query)

question = Message("recognizer_loop:utterance", {"utterances": ["What time is it?"]})
client.emit(HiveMessage(HiveMessageType.QUERY, HiveMessage(HiveMessageType.BUS, question)))
```

The last message is `hive.query.complete` after an answer, or `hive.query.timeout` when no node
answers.

When a policy denies the request, no `QUERY` message arrives. hivemind-core sends a
`BUS` message `hive.policy.denied`, which
`client.on_mycroft("hive.policy.denied", handler)` receives. Its data has `denied_type`, `code`
and `reason`, but no `query_id`.

The sync client also limits its own wait with `client.protocol.query_timeout`. The default
is 30 seconds, and `0` removes the limit. Set the value after `connect()` and before the first
`QUERY`, because the client keeps the value that it reads then. Each response restarts the time.

When the time
ends, or when the connection drops, the client emits `hive.query.timeout` on the bus that
`connect()` received. That report is not in a `QUERY` envelope, so `handle_query` does not
see it.

To get it, call `client.connect(bus=my_bus)` and add
`my_bus.on("hive.query.timeout", handler)`.

The client needs the same `recognizer_loop:utterance` grant as for a `BUS` message. It
also needs `can_escalate`, which is on by default.

Send, listen, react — that's the entire loop. Everything below is refinement on top of
these three moves: blocking instead of callbacks, binary instead of text, many nodes
instead of one.

---

## Conversational loop

```python
from hivemind_bus_client.client import HiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity
from ovos_bus_client.message import Message
from hivemind_bus_client.message import HiveMessage, HiveMessageType

client = HiveMessageBusClient(identity=NodeIdentity(app_name="my-app"))
client.connect()

def on_speak(msg):
    print(f"Response: {msg.data['utterance']}")

client.on_mycroft("ovos.utterance.speak", on_speak)

while True:
    try:
        utterance = input("You: ").strip()
        if utterance:
            client.emit(HiveMessage(
                HiveMessageType.BUS,
                Message("recognizer_loop:utterance", {"utterances": [utterance]})
            ))
    except KeyboardInterrupt:
        break
```

The synchronous `HiveMessageBusClient` runs its WebSocket on a background thread. Call `close()` to permanently stop reconnecting and close the connection; `close_connection()` is a lower-level method used internally to force a reconnect without giving up the reconnect loop.

---

## Sending binary data (audio)

```python
from hivemind_bus_client.message import (HiveMessage, HiveMessageType,
                                         HiveMindBinaryPayloadType)

audio_bytes = b"..."  # Raw PCM data
client.emit(HiveMessage(HiveMessageType.BINARY, audio_bytes),
            binary_type=HiveMindBinaryPayloadType.RAW_AUDIO)
```

Always set `binary_type`. hivemind-core ignores a [binary payload](../reference/message-types.md#binary)
with no type. The async client and the HTTP client
[do not read the `bin_type` of a message that you send](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/476). The server also needs an
[audio plugin](../server/audio-binary-protocol.md).

---

## HTTP client

For environments where a persistent WebSocket is not feasible:

```python
from hivemind_bus_client.http_client import HiveMindHTTPClient
from hivemind_bus_client.identity import NodeIdentity

client = HiveMindHTTPClient(host="http://192.168.1.10", port=5679,
                            identity=NodeIdentity(app_name="my-app"))
client.connect()
```

The server needs the optional [HTTP transport](../server/transports.md).

---

## Identity management

```bash
# Write the identity file
hivemind-client --app my-app set-identity \
  --host 192.168.1.10 \
  --port 5678 \
  --key "my-key" \
  --password "my-password" \
  --siteid living-room

# Test the stored identity
hivemind-client --app my-app test-identity
```

The identity file is at `~/.config/hivemind/my-app/_identity.json`. An application selects it with `NodeIdentity(app_name="my-app")`. Put `--app` before the subcommand, in both commands.

With `--shared` in its place, the command uses the shared `~/.config/hivemind/_identity.json`, and creates it when it does not exist. The option requires `hivemind-bus-client` 1.3.0a1 or later. With neither option, `set-identity` changes an existing shared file but refuses to create one. When both options are given, `--app` wins.

---

## Receiving binary data

Inbound binary payloads (TTS audio, files) are dispatched through a
`BinaryDataCallbacks` instance. Subclass it, override the handlers you care
about, and pass it as `bin_callbacks=` to the constructor:

```python
import os
from hivemind_bus_client.client import HiveMessageBusClient, BinaryDataCallbacks
from hivemind_bus_client.identity import NodeIdentity

class MyBinaryHandler(BinaryDataCallbacks):
    def handle_receive_tts(self, bin_data: bytes,
                           utterance: str, lang: str, file_name: str):
        # synthesized TTS audio to play back
        with open(os.path.basename(file_name), "wb") as f:
            f.write(bin_data)

    def handle_receive_file(self, bin_data: bytes, file_name: str):
        # arbitrary file pushed from hivemind-core
        with open(os.path.basename(file_name), "wb") as f:
            f.write(bin_data)

client = HiveMessageBusClient(bin_callbacks=MyBinaryHandler(),
                              identity=NodeIdentity(app_name="my-app"))
client.connect()
```

The client passes `file_name` exactly as the server sent it. Keep only the base name, so that
a path in it cannot write outside your directory.

---

## Serialization and encryption

You may have noticed you never once touched a cipher. That's deliberate — `client.emit()`
and `client.on()` do the whole cryptographic dance for you, in this order, on every
message:

1. The `HiveMessage` is serialized as JSON text or as a binary frame
2. A binary frame is compressed with zlib if `compress` is on. JSON text is not compressed
3. The Noise session encrypts the result. The default cipher is ChaCha20-Poly1305
4. The encrypted message travels as binary WebSocket frames, with no text encoding

---

## Decorator helpers

`hivemind_bus_client.decorators` provides decorators that register a function as
a handler for a given message type. Each takes a `bus=` argument (the connected
client). The OVOS-bus variant, `on_mycroft_message`, filters on the exact inner
OVOS message type. Use `speak` in this example for a persona or A2A server:

```python
from hivemind_bus_client.client import HiveMessageBusClient
from hivemind_bus_client.decorators import on_mycroft_message
from hivemind_bus_client.identity import NodeIdentity

client = HiveMessageBusClient(identity=NodeIdentity(app_name="my-app"))
client.connect()

@on_mycroft_message(payload_type="ovos.utterance.speak", bus=client)
def on_speak(message):
    print(f"AI says: {message.data['utterance']}")
```

Other decorators target specific `HiveMessageType` envelopes:
`on_hive_message`, `on_mycroft_message`, `on_payload`, `on_broadcast`, `on_propagate`,
`on_escalate`, `on_query`, `on_cascade`, and `on_shared_bus`.

Catch each exception in your handler. After an exception, all these decorators except
`on_hive_message` [do not call the handler again](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/434).

On the sync client, an exception in a handler of any decorator, or in a handler of a `HiveMessageType`
that you register with `client.on()`, also closes the connection. The client then connects again.

`PING`, `HELLO`, `HANDSHAKE` and `RENDEZVOUS` carry a plain dict. For those types use
`on_hive_message(HiveMessageType.HELLO, bus=client)`, and so on. The decorators `on_ping`,
`on_hello`, `on_handshake` and `on_rendezvous` exist, but they raise `AttributeError` on a
dict payload.

---

## Topology mapping (PING flood)

HiveMind discovers its topology with a PING flood: each node answers a `PING` by
re-emitting its own [`PING`](../reference/message-types.md#ping) carrying the same `flood_id`,
[propagated](../concepts/mesh.md) across the
hive. There is no separate `PONG` message type — replies are just more `PING`s.

```python
import uuid, time
from hivemind_bus_client.message import HiveMessage, HiveMessageType

flood_id = str(uuid.uuid4())
ping_inner = HiveMessage(
    HiveMessageType.PING,
    payload={
        "flood_id": flood_id,
        "timestamp": time.time(),
        "peer": f"{client.site_id}::{client.session_id}",
        "site_id": client.site_id,
    }
)
# PING must always be wrapped in PROPAGATE so it floods the hive
ping_outer = HiveMessage(HiveMessageType.PROPAGATE, payload=ping_inner)

def on_ping_reply(outer):
    inner = outer.payload
    if inner.msg_type != HiveMessageType.PING:
        return
    payload = inner.payload
    route = outer.route  # list of {source, targets} hop records
    print(f"PING from {payload['peer']} via {len(route)} hops")

# Responses arrive as PROPAGATE envelopes that wrap a PING with the same flood_id
client.on(HiveMessageType.PROPAGATE, on_ping_reply)
client.emit(ping_outer)
```

For automated topology collection use `HiveMapper` from
`hivemind_bus_client.hive_map`. Call `mapper.start_ping(flood_id)`. For each reply, copy the
route to the inner `PING` with `inner.replace_route(outer.route)`, then call
`mapper.on_ping(inner)`. Without the route, `mapper.edges` stays empty. Read the result from
`mapper.nodes` and `mapper.edges`.

---

## Request / response

Callbacks are great for a UI, awkward for a script that must wait for the answer. For
those, the client ships blocking helpers: emit a message, then wait on the background
thread until the matching reply lands (or a timeout gives up). All take a `timeout` (seconds, default
`3.0`) and return the received message or `None` on timeout.

```python
def wait_for_message(self, message_type, timeout=3.0)
def wait_for_payload(self, payload_type,
                     message_type=HiveMessageType.BUS, timeout=3.0)
def wait_for_mycroft(self, mycroft_msg_type, timeout=3.0)
def wait_for_response(self, message, reply_type=None, timeout=3.0)
def wait_for_payload_response(self, message, payload_type,
                             reply_type=None, timeout=3.0)
```

- `wait_for_message` — wait for the next `HiveMessage` of a given `HiveMessageType`.
- `wait_for_payload` — wait for a `HiveMessage` of `message_type` whose **inner**
  payload type matches `payload_type` (defaults the envelope to `BUS`).
- `wait_for_mycroft` — convenience wrapper: `wait_for_payload(mycroft_msg_type,
  message_type=HiveMessageType.BUS)`. Use it to wait for an inner OVOS message
  type (`"ovos.utterance.speak"` from an OVOS server, `"speak"` from a persona or A2A
  server).
- `wait_for_response` — emit `message`, then wait for a reply. `reply_type`
  defaults to `message.msg_type`. A Mycroft `Message` waits on the inner payload
  type; a `HiveMessage` waits on the envelope type.
- `wait_for_payload_response` — emit `message`, then wait for a reply envelope of
  `reply_type` whose inner payload matches `payload_type`.

The request/response idiom (ask once, block for the answer):

```python
from ovos_bus_client.message import Message
from hivemind_bus_client.message import HiveMessageType

reply = client.wait_for_payload_response(
    message=Message("recognizer_loop:utterance",
                    {"utterances": ["what time is it?"]}),
    payload_type="ovos.utterance.speak",  # "speak" on a persona or A2A server
    reply_type=HiveMessageType.BUS,
    timeout=5,
)
if reply is not None:
    print(reply.payload.data["utterance"])
```

The same five helpers exist on the async client as coroutines — `await
client.wait_for_response(...)`.

---

## INTERCOM — end-to-end satellite-to-satellite

Everything so far has been you talking to hivemind-core. `emit_intercom` is different: it
sends an [`INTERCOM`](../reference/message-types.md#intercom) to one *specific other peer*, sealed so tightly that the servers relaying
the message can't read a word of it. Reach for it when two devices need a private side
channel — one satellite nudging another — and hivemind-core should only ferry the envelope,
never open it. The one thing you must have in hand is the recipient's RSA **public key**:

```python
def emit_intercom(self, message, pubkey):  # pubkey: str | bytes | RSA.RsaKey
```

Notice you never manage a session key here — the library builds a fresh one per message.
On the WebSocket/async client the payload is hybrid-encrypted via
`hybrid_encrypt` (encryption.py): a random AES-256 key encrypts the serialized
message with AES-GCM, that AES key is RSA-OAEP-wrapped with `pubkey`, and the
ciphertext is signed with this node's private key.

The envelope is a dict with
base64 fields `encrypted_key`, `ciphertext`, `tag`, `nonce`, and `signature`,
wrapped in a `HiveMessageType.INTERCOM` message.

That message travels inside a `PROPAGATE`,
so the sender needs `can_propagate`, which is on by default. Pass `pubkey` as a PEM
string. With bytes or an `RsaKey`, the message carries no address, and a satellite drops it by default.

```python
recipient_pubkey = client.identity.trusted_keys["living-room-satellite"]
client.emit_intercom(
    HiveMessage(HiveMessageType.BUS,
                Message("speak", {"utterance": "psst"})),
    pubkey=recipient_pubkey,
)
```

The recipient needs a key pair. `hivemind-client set-identity` makes it. If `identity.public_key` is
`None`, call `identity.create_keys()` and `identity.save()` one time. Another call replaces the key,
and the copies that the peers hold are then wrong.

The inner OVOS message of an accepted `INTERCOM` does not reach the handlers that
`client.on()` or `client.on_mycroft()` registers for it. The client emits it on the bus that
`connect()` received, which is not `client.internal_bus`.

Give your own bus to `connect()`
and add the handler there. The same applies to a `PROPAGATE`, `BROADCAST` or `CASCADE`
message that the client accepts.

```python
from ovos_utils.fakebus import FakeBus

my_bus = FakeBus()
my_bus.on("speak", lambda m: print(m.data["utterance"]))
client.connect(bus=my_bus)
```

A client accepts an INTERCOM message only when its signature verifies against a key in
its `trusted_keys` (see *Identity & trusted keys* below), or against the key of its own
hivemind-core. The address alone is not sufficient: the receiver drops a message that it
cannot verify.

All three clients — sync, async, and HTTP — build the same hybrid envelope for
`emit_intercom`: a random AES-256-GCM key encrypts the payload, RSA encrypts only that
key, and the result carries `encrypted_key`, `ciphertext`, `tag`, `nonce`, and `signature`.

---

## Async client

`AsyncHiveMessageBusClient` (`hivemind_bus_client.async_client`) mirrors the sync
client on `asyncio` + the `websockets` library. Install with the extra:

```bash
pip install --pre "hivemind-bus-client[async]"
```

This client cannot send a message larger than about 65 kB. `emit()` then
[raises `NoiseInvalidMessage`](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/463).
The sync client and the HTTP client divide a large message into parts.

The connect lifecycle is explicit and all I/O is awaited:

```python
import asyncio
from hivemind_bus_client.async_client import AsyncHiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity
from hivemind_bus_client.message import HiveMessage, HiveMessageType
from ovos_bus_client.message import Message

async def main():
    bus = AsyncHiveMessageBusClient(key="my-key", password="my-password",
                                    host="192.168.1.10", port=5678,
                                    identity=NodeIdentity(app_name="my-app"))
    await bus.connect()                 # opens WS, binds protocol, awaits handshake
    try:
        await bus.emit(HiveMessage(
            HiveMessageType.BUS,
            Message("recognizer_loop:utterance", {"utterances": ["hi"]})))
        # use "speak" on a persona or A2A server
        reply = await bus.wait_for_mycroft("ovos.utterance.speak", timeout=5)
        if reply is not None:
            print(reply.payload.data["utterance"])
    finally:
        await bus.close()               # closes WS, cancels the receive task

asyncio.run(main())
```

Key coroutines: `connect(bus=None, protocol=None, site_id=None, handshake_max_retries=None)`
(`None` waits with no time limit for a server that does not answer), `close()`,
`emit(...)`, `emit_mycroft(...)`, `emit_intercom(...)`, and the five `wait_for_*`
waiters. Handler registration is **synchronous** (so existing protocol handlers
work unchanged): `on(event, func)`, `once(event, func)` (fire-once), and
`remove(event, func)`.

In `hivemind-bus-client` 1.3.25a1 or later, `connect()` raises `ConnectionRefusedError` for a wrong
password, a refused access key or a changed server key, with or without `handshake_max_retries`. In
an older release, a wrong password or a changed server key can raise `RuntimeError` or block
`connect()`. This client does not connect again by itself after the error.

Use the async client when your app already runs an event loop (aiohttp/FastAPI,
discord.py, etc.). Use the sync `HiveMessageBusClient` for scripts and
thread-based apps — it runs its WebSocket on a background thread and needs no loop.

---

## HTTP client specifics

`HiveMindHTTPClient` (`hivemind_bus_client.http_client`) is a
`threading.Thread`. Its `__init__` calls `self.start()`, so the polling thread
begins as soon as you construct it — you still must call `connect()` before
emitting (it raises `ConnectionAbortedError` otherwise).

```python
from hivemind_bus_client.http_client import HiveMindHTTPClient
from hivemind_bus_client.identity import NodeIdentity

client = HiveMindHTTPClient(host="http://192.168.1.10", port=5679,
                            identity=NodeIdentity(app_name="my-app"))
client.connect()                         # POST /connect, then awaits handshake
client.emit(some_hive_message)           # returns None, raises on a refusal
```

- `connect()` waits for the handshake for about 30 seconds by default: 5 seconds, and then 5 more
  waits of 5 seconds. `handshake_max_retries` changes the number of additional waits. A refused
  access key, a wrong password or a handshake without an answer raises `ConnectionRefusedError`.
- When no server listens at the address, `connect()` raises `requests.exceptions.ConnectionError`.
  When the server stops after `connect()`, the first `emit()` raises the same error. An
  `except ConnectionError:` does not catch it, because it is not the built-in class.
- Each later `emit()` raises the built-in `ConnectionAbortedError` until you call `connect()` again.
- `emit(message, binary_type=...)` returns `None`. Each Noise frame is one
  `POST {base_url}/send_message` with two form fields: `message`, the frame in base64, and
  `binary=1`. A refusal by the server raises the built-in `ConnectionError`.
- Pass `binary_type=` for a `BINARY` message. The HTTP client does not read the `bin_type` of
  the message.
- The background `run()` loop polls `GET {base_url}/get_messages` and
  `GET {base_url}/get_binary_messages` once per second and feeds each result to
  `on_message`. There is no server push; latency is bounded by that poll interval.
- Register handlers with `on(hive_type, func)` for envelopes and
  `on_mycroft(ovos_type, func)` for inner OVOS messages, with the exact name; `remove` /
  `remove_mycroft` unregister them.
- `disconnect()` (POST `/disconnect`) ends the session, and a later `connect()` starts another
  one on the same thread. `shutdown()` stops the thread.

---

## CASCADE aggregation

A [CASCADE](../reference/message-types.md#cascade) query is answered by many nodes across the hive. `CascadeAggregator`
(`hivemind_bus_client.protocol`) collects those responses over a window and picks
one winner.

```python
class CascadeAggregator:
    def __init__(self, timeout, select_callback, emit_callback,
                 expected_responses=None): ...
    def add_response(self, message): ...
    def cancel(self): ...
```

When the **first** response arrives a `timeout`-second timer starts; subsequent
responses are buffered. It resolves when the timer fires **or** once
`expected_responses` nodes have responded (whichever is first), at which point
`select_callback(List[HiveMessage]) -> Optional[HiveMessage]` chooses one message.

That message selects its node, which `metadata["responder_peer"]` names. `emit_callback(HiveMessage)`
gets each message of that node, in order, also those that arrive after the selection. A message
without `responder_peer` is an answer of its own. `cancel()` drops the timer and buffered responses
without emitting.

This behaviour requires `hivemind-bus-client` 1.3.17a1 or later. An earlier version counts each
message as one response and delivers only the selected message.

`HiveMindSlaveProtocol.handle_cascade` keeps one aggregator for each `query_id`, and at most 256 of
them. The oldest one is dropped first. Two queries that overlap thus have separate windows.

A response that arrives after the selection does not start another window. The client delivers it when it
comes from the selected node, and ignores it when it comes from another node. Responses with no
`query_id` are the exception: they share one window, and the first one after a selection starts
another. In a version before 1.3.17a1, one aggregator serves all the queries of the client, and a late
response starts another window.

- The window is `client.protocol.cascade_timeout`. The default is 5 seconds.
- `select_callback` is `client.protocol.cascade_select_callback`, or `random.choice`.
- `expected_responses` is the number of nodes in the `HiveMapper`. Without a mapper, only the
  timer resolves the window. The client creates an empty mapper when it receives its first
  `PING`. With a mapper that knows no node, the number is 0, and the first response to each query
  wins at once. All the streamed chunks of one node count as one response.
- `emit_callback` puts the inner BUS payload of each message of the selected node on the bus that
  `connect()` received.

---

## Identity & trusted keys

`NodeIdentity` (`hivemind_bus_client.identity`) wraps the identity file
(`~/.config/hivemind/<app_name>/_identity.json`). Pass `app_name=` to give each
application its own file, or `identity_file=` with a `json_database.JsonStorage` object for a file of your choice. Beyond the connection fields (`name`, `access_key`,
`password`, `default_master`, `default_port`, `site_id`, `public_key`,
`private_key`):

```python
from hivemind_bus_client.identity import NodeIdentity

identity = NodeIdentity(app_name="my-app")
if not identity.public_key:
    identity.create_keys()                   # a second call replaces the RSA key pair
identity.add_trusted_key("living-room-satellite",  # alias -> public key
                         peer_public_key)     # True if added, False if alias exists
identity.save()                              # persist to the identity file
identity.reload()                            # re-read from disk
print(identity.trusted_keys)                 # {alias: pubkey, ...}
```

`trusted_keys` is the alias→public-key mapping used to verify peers.

The client injects the
`BUS` message of a `PROPAGATE` or a `BROADCAST` only when the `target_site_id` of the
envelope equals the `site_id` of the client.

A `PROPAGATE` has a second condition. The client
injects it only when your application fills its `HiveMapper`, and the map
links the `route` to a key in `trusted_keys`. That check
[does not prove the sender](../concepts/security.md#bootstrapping-satellite-to-satellite-trust).
Assign your mapper to `client.protocol.hive_mapper`.

The client injects an
`INTERCOM` only when the signature verifies against a key in `trusted_keys`, or against the key of its own
hivemind-core.

The client makes no trust check on a `CASCADE` response. Any client with `can_propagate` can answer, and
nothing proves the `responder_peer` that it writes in the metadata. From `hivemind-bus-client` 1.3.17a1, the
message that your `cascade_select_callback` returns selects a `responder_peer`. The client then puts all
messages of the answer with that name on the bus, also those that arrive later, until its
`hive.query.complete`. So check the responses in the callback.

Before `hivemind-bus-client` 1.3.18a1, that callback also gets
[the requests of other clients](../concepts/security.md#per-client-defaults). A handler that you
register with `client.on(HiveMessageType.CASCADE, handler)` gets them in every version. Return from it
when `message.metadata.get("is_response")` is not true.

Related helpers:
`remove_trusted_key(alias)`, `is_trusted_key(pubkey)`,
`get_trusted_alias(pubkey)`.

---

## Reconnection

Networks drop. Whether your client copes on its own depends entirely on which one you
picked — and this catches people out, so it's worth stating plainly before you ship.

**The sync `HiveMessageBusClient` reconnects automatically; the async and HTTP
clients do not.** On a dropped websocket the sync client clears its crypto and handshake
state, and its own reconnect worker connects again and repeats the handshake. The delay
grows to a base of 60 s, resets to 5 s on each successful connect, and varies by a random
factor from 0.5 to 1.5. The client stops for good and emits `auth_rejected` when the server
refuses its access key, or when the server key does not match the pinned key.

A server that you reinstall or restore from a backup can have a different key. If you know
why the key changed, stop your application, remove the old pin, then start the application again:

```bash
hivemind-client --app my-app forget-server
```

A client that runs keeps a copy of the identity in memory, with the old pin. When it saves that
copy, it can write the old pin again
([hivemind-websocket-client#358](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/358)).

This command is for a changed key of the server. For a changed key of your application, see
[A changed client key](#a-changed-client-key).

Do not run `forget-server` for a change that you cannot explain, because another machine can answer at
that address. The error in the log gives the command for your client. If your program passes `host=` and
`port=`, add `--host` and `--port` with the same values to a command that has no `--pinned-key`. See
[forget-server](../reference/cli.md#forget-server).

The **async** (`AsyncHiveMessageBusClient`) and **HTTP** (`HiveMindHTTPClient`)
clients have **no** built-in reconnect loop. The poll loop of the HTTP client continues
after a network error, so a failed poll does not end its session.

An `emit()` whose request
fails during the outage does end it, and so does a server that answers a poll with an error.
After that, `client.connected.is_set()` is `False`, and you call `connect()` again.

If your deployment uses either
and needs resilience against dropped connections, build your own supervisor:
detect the drop (e.g. emit failures, the async receive loop emitting `"close"`,
or your own heartbeat), and call `connect()` again, with a longer delay after each failure. In
`hivemind-bus-client` 1.3.27a1 or later, the same client object can connect again.

After a normal
close by the server (code 1000 or 1001), the async client emits no `"close"` event, and
`emit()` only logs a warning. Use your own heartbeat to find this drop.

The sync and async clients emit connection events on `client.emitter`. `client.on()` does
not register for these events, because it takes the name for an OVOS message type. Register
before you call `connect()`:

```python
client.emitter.on("auth_rejected", lambda reason: print(f"Refused: {reason}"))
client.emitter.on("close", lambda: print("Connection closed"))
```

---

## Encodings & ciphers

You do not select an encoding or a cipher for a connection to hivemind-core. The Noise
session picks the cipher (see [Security](../concepts/security.md#handshake-and-encryption))
and sends binary frames. The attributes `client.json_encoding` and `client.cipher` do not
change that traffic: the handshake overwrites the first, and the Noise session does not read
the second. They apply only to an old server without protocol v3. The enums live in
`hivemind_bus_client.encryption`:

`SupportedEncodings` and `SupportedCiphers` are defined in
[`encryption.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/encryption.py).
To print the values of your installed version:

```bash
python -c "from hivemind_bus_client.encryption import SupportedEncodings as E, SupportedCiphers as C; print([e.value for e in E], [c.value for c in C])"
```

---

## See also

- [Protocol Specification](protocol-spec.md) — wire format, message types, routing
- [Testing Guide](testing.md) — writing tests with the in-process harness
- [CLI Reference](../reference/cli.md) — `hivemind-client` commands

---

## Source

Validated against the HiveMind source:

- [`hivemind_bus_client/client.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/client.py) — `HiveMessageBusClient`, `BinaryDataCallbacks`, the `wait_for_*` helpers, `emit_intercom`, reconnection, and the encoding/cipher attributes
- [`hivemind_bus_client/encryption.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/encryption.py) — `hybrid_encrypt`, `SupportedEncodings`, `SupportedCiphers`
- [`hivemind_bus_client/identity.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/identity.py) — `NodeIdentity`, `add_trusted_key`, `trusted_keys`
