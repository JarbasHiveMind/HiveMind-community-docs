# Developer Guide — Client Library

Twenty lines of Python and you're holding a conversation with your hive. That's the
promise of `hivemind-bus-client` (the repo is named `hivemind-websocket-client`): you
create a client, call `connect()`, and send a message — and everything gnarly underneath
happens without you lifting a finger. The handshake, the key derivation, the
authenticated encryption, the wire serialization: all handled. You write "what time is
it?"; the library does the cryptography.

!!! abstract "In a nutshell"
    - Talk to hivemind-core from Python with `HiveMessageBusClient` — send and receive OVOS messages while the library handles the handshake, encryption, and serialization for you.
    - Three flavours share one message API: sync (thread-based), async (`asyncio`), and HTTP (polling). Only the sync client reconnects on its own.
    - Higher-level helpers cover the things you'd otherwise hand-roll: blocking request/response, binary audio, topology discovery, CASCADE aggregation, end-to-end INTERCOM, and trusted-key identity.

!!! note "Building your own client in Python?"
    This page is for writing a program that talks to a hivemind-core server. To simply *use* a satellite, see [Choosing a Satellite](../satellites/index.md) instead.

`hivemind-bus-client` is available on [PyPI](https://pypi.org/project/hivemind-bus-client) and [GitHub](https://github.com/JarbasHiveMind/hivemind-websocket-client).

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
| [hivemind-bus-client](https://github.com/JarbasHiveMind/hivemind-websocket-client) | Python | Primary client; WebSocket + HTTP + async. A satellite-side MQTT client is planned, not yet shipped |
| [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js) | JavaScript | Browser and Node.js |
| [ovos-solver-hivemind-plugin](https://github.com/JarbasHiveMind/ovos-solver-hivemind-plugin) | Python | OVOS solver plugin — chat with a hivemind-core server. Install with `pip install --pre ovos-solver-hivemind-plugin` |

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
file does not exist, `connect()` raises `ValueError`.

hivemind-core pins the first Noise key that it sees for an access key. Give each application
and each device its own access key.

---

## Sending utterances

Connected. Now say something. Sending an utterance is just wrapping an OVOS `Message` in a
`BUS` envelope and emitting it — the same `BUS` message from the protocol page, built by
hand:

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
`RuntimeError`, which is also a base class of `HandshakeNotComplete`. Before `connect()` and after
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
`ovos-workshop` older than 8.3.0a1 sends `speak`. The examples on this page are for an OVOS
server with a later version:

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
one level deeper. After a plain `connect()`, `on_mycroft`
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
answers. When a policy denies the request, no `QUERY` message arrives. hivemind-core sends a
`BUS` message `hive.policy.denied`, which
`client.on_mycroft("hive.policy.denied", handler)` receives. Its data has `denied_type`, `code`
and `reason`, but no `query_id`.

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

Always set `binary_type`. hivemind-core ignores a binary payload with no type. The server also
needs an [audio plugin](../server/audio-binary-protocol.md).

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

`PING`, `HELLO`, `HANDSHAKE` and `RENDEZVOUS` carry a plain dict. For those types use
`on_hive_message(HiveMessageType.HELLO, bus=client)`, and so on. The decorators `on_ping`,
`on_hello`, `on_handshake` and `on_rendezvous` exist, but they raise `AttributeError` on a
dict payload.

---

## Topology mapping (PING flood)

HiveMind discovers its topology with a PING flood: each node answers a `PING` by
re-emitting its own `PING` carrying the same `flood_id`, propagated across the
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

Callbacks are great for a UI, awkward for a script that just wants an answer *now*. For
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
lets you whisper to one *specific other peer*, sealed so tightly that the servers relaying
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
ciphertext is signed with this node's private key. The envelope is a dict with
base64 fields `encrypted_key`, `ciphertext`, `tag`, `nonce`, and `signature`,
wrapped in a `HiveMessageType.INTERCOM` message. That message travels inside a `PROPAGATE`,
so the sender needs `can_propagate`, which is on for a new client. Pass `pubkey` as a PEM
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
and the copies that the peers hold are then wrong. An accepted message does not reach the handlers of
`client.on()` or `client.on_mycroft()`. The client emits it on its internal bus, so give that bus
to the client with `client.connect(bus=my_bus)` and add the handler there.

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
(`None` retries forever; pass a bound so a failed handshake fails fast), `close()`,
`emit(...)`, `emit_mycroft(...)`, `emit_intercom(...)`, and the five `wait_for_*`
waiters. Handler registration is **synchronous** (so existing protocol handlers
work unchanged): `on(event, func)`, `once(event, func)` (fire-once), and
`remove(event, func)`.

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

- `emit(message, binary_type=...)` returns `None`. Each Noise frame is one
  `POST {base_url}/send_message` with two form fields: `message`, the frame in base64, and
  `binary=1`. A refusal raises `ConnectionError`.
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

A CASCADE query is answered by many nodes across the hive. `CascadeAggregator`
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
`expected_responses` responses have arrived (whichever is first), at which point
`select_callback(List[HiveMessage]) -> Optional[HiveMessage]` chooses the winner
and `emit_callback(HiveMessage)` delivers it. `cancel()` drops the timer and
buffered responses without emitting.

Inside `HiveMindSlaveProtocol.handle_cascade`, a node builds one per query:
`select_callback` defaults to `random.choice` (or the protocol's
`cascade_select_callback`), `expected_responses` defaults to the number of nodes
known to the `HiveMapper`, and `emit_callback` injects the winner's inner BUS
payload onto the internal bus.

---

## Identity & trusted keys

`NodeIdentity` (`hivemind_bus_client.identity`) wraps the identity file
(`~/.config/hivemind/<app_name>/_identity.json`). Pass `app_name=` to give each
application its own file, or `identity_file=` for a file of your choice. Beyond the connection fields (`name`, `access_key`,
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

`trusted_keys` is the alias→public-key mapping used to verify peers. The client injects a
`PROPAGATE` that wraps a `BUS` message only when your application fills its `HiveMapper`, and the map
links the `route` to a key in it. That check
[does not prove the sender](../concepts/security.md#bootstrapping-satellite-to-satellite-trust). It injects an
`INTERCOM` when the signature verifies against a key in it, or against the key of its own
hivemind-core. It makes no trust check on a `CASCADE` response. Any client with `can_propagate` can answer, and
nothing proves the `responder_peer` that it writes in the metadata. From `hivemind-bus-client` 1.3.17a1, the
message that your `cascade_select_callback` returns selects a `responder_peer`: the client puts all messages
of that answer with that name on the bus, also those that arrive later, until its `hive.query.complete`. Before
`hivemind-bus-client` 1.3.18a1, that callback also gets
[the requests of other clients](../concepts/security.md#per-client-defaults). A handler that you
register with `client.on(HiveMessageType.CASCADE, handler)` gets them in every version: return from it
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
refuses its credentials, or when the server key does not match the pinned key.

The **async** (`AsyncHiveMessageBusClient`) and **HTTP** (`HiveMindHTTPClient`)
clients have **no** built-in reconnect loop. The poll loop of the HTTP client continues
after a network error, so a short outage does not end its session. If your deployment uses either
and needs resilience against dropped connections, build your own supervisor:
detect the drop (e.g. emit failures, the async receive loop emitting `"close"`,
or your own heartbeat) and re-run `connect()` on a fresh client with backoff.

---

## Encodings & ciphers

You do not select an encoding or a cipher for a connection to hivemind-core. The Noise
session picks the cipher (see [Security](../concepts/security.md#handshake-and-encryption))
and sends binary frames. The attributes `client.json_encoding` and `client.cipher` do not
change that traffic: the handshake overwrites the first, and the Noise session does not read
the second. They apply only to an old server without protocol v3. The enums live in
`hivemind_bus_client.encryption`:

`SupportedEncodings` (string values): `JSON_B91` (`"JSON-B91"`), `JSON_Z85B`
(`"JSON-Z85B"`), `JSON_Z85P` (`"JSON-Z85P"`), `JSON_B64` (`"JSON-B64"`),
`JSON_URLSAFE_B64` (`"JSON-URLSAFE-B64"`), `JSON_B32` (`"JSON-B32"`), `JSON_HEX`
(`"JSON-HEX"`).

`SupportedCiphers`: `AES_GCM` (`"AES-GCM"`), `CHACHA20_POLY1305`
(`"CHACHA20-POLY1305"`).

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
