# Protocol

<!-- agent-hint
covers: HiveMessage types, node roles, BUS routing and session NAT, SHARED_BUS, INTERCOM, QUERY, CASCADE, PING, session keys and the protocol version
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/message.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/serialization.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/hive_map.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/noise.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, OpenVoiceOS/ovos-bus-client:ovos_bus_client/message.py
generated: no
verify: mkdocs build --strict
see: ../reference/message-types.md
-->

A kitchen Pi, a server in the closet, a phone on the couch, maybe a second server
upstairs — for any of them to talk, they have to agree on two things: what a message
*looks like*, and where it goes *next*. That agreement is the HiveMind protocol. Every
message that crosses the wire is a single, uniform object — a `HiveMessage` — a JSON
envelope (or its compact binary twin) stamped with a `msg_type` that says what the
message is for and which way it should travel. The carrier underneath can be anything;
the envelope is always the same shape, so a satellite and hivemind-core never have to
guess.

!!! abstract "In a nutshell"
    - Every message is a `HiveMessage` tagged with a `msg_type`. There are only three flavours: **payloads** that carry content (`BUS`, `SHARED_BUS`, `BINARY`), **routing verbs** that steer a message up, down, or across the mesh (`ESCALATE`, `BROADCAST`, `PROPAGATE`, `QUERY`, `CASCADE`, `INTERCOM`, `PING`, `RENDEZVOUS`), and **connection** frames for setup (`HELLO`, `HANDSHAKE`).
    - `BUS` is the one you'll meet most: a single hop from a satellite to the brain and back.
    - hivemind-core tags each message with who asked and which session it belongs to. OVOS answers with `Message.reply()`, which moves the satellite's ID to `destination`, and the agent plugin delivers the answer there.

## HiveMessage types

That `msg_type` stamp is the first thing every node reads, and it always comes from one
list: the `HiveMessageType` enum in `hivemind_bus_client.message`. The list is long, but
it sorts cleanly into three jobs — carry content, route content, or set up the
connection. Meet them a group at a time.

### Payload messages

These are the ones with something *inside*: an OVOS `Message` or raw bytes. For your own
application data, send a `BUS` message with your own topic. The operator must first grant
that topic to the client with `hivemind-core allow-msg <topic> <node_id>`
([CLI reference](../reference/cli.md#allow-msg-blacklist-msg)). Without the grant,
hivemind-core drops the message and answers with `hive.policy.denied`. `BINARY` carries typed
payloads only, such as raw audio or a file
([binary payload types](../reference/message-types.md#binary-payload-types)). The receiver
ignores a frame that has no known payload type. hivemind-core denies each `BINARY` frame from a
client whose `allowed_types` list is empty. If a message is doing actual work, it's almost
certainly one of these:

| Type | Purpose | Direction |
|---|---|---|
| **`BUS`** | Single-hop message to/from the AI back-end | Bidirectional |
| **`SHARED_BUS`** | Passive monitoring of a satellite's local OVOS bus | Satellite → hivemind-core |
| **`BINARY`** | Raw binary data (audio, images, files) | Bidirectional |

Ninety-nine percent of the time you'll be sending `BUS`. The other two are for
special jobs: `SHARED_BUS` mirrors a bus, and `BINARY` carries audio and files (see
[Audio Binary Protocol](../server/audio-binary-protocol.md)).

### Transport / routing messages

The next group is about the route. `ESCALATE`, `BROADCAST`, `PROPAGATE`, `QUERY` and
`CASCADE` each *wrap another `HiveMessage`* and steer it up the tree, down the tree, or out
in every direction. `INTERCOM` carries an encrypted envelope. `PING` and `RENDEZVOUS` carry
a plain object. Read the Direction column as the shape of the journey:

| Type | Purpose | Direction |
|---|---|---|
| **`ESCALATE`** | Multi-hop upward — satellite asks parent for help | Satellite → hivemind-core (up the chain) |
| **`BROADCAST`** | Multi-hop downward — hivemind-core commands all satellites | hivemind-core → All satellites (down the chain) |
| **`PROPAGATE`** | Flood in all directions — reaches all reachable nodes | Bidirectional |
| **`QUERY`** | Routed request that one node answers, as a stream of responses | Bidirectional |
| **`CASCADE`** | Scatter/gather — each hivemind-core between the originator and the top of the tree can answer; the originator picks one | Bidirectional |
| **`INTERCOM`** | End-to-end encrypted point-to-point tunnel | To one node, within the [limits below](#intercom-end-to-end-encrypted-peer-to-peer) |
| **`PING`** | Topology probe — always wrapped inside PROPAGATE | Bidirectional (via PROPAGATE) |
| **`RENDEZVOUS`** | Store-and-forward mail for a peer that is offline | Bidirectional |

`RENDEZVOUS` works only on a hivemind-core that has the optional
[hivemind-rendezvous](https://github.com/JarbasHiveMind/hivemind-rendezvous) package and
`rendezvous.enabled` set. Each other hivemind-core answers `not_a_rendezvous_node`. See
[RENDEZVOUS](../reference/message-types.md#rendezvous).

Most of these matter once you have [more than one hivemind-core](nested-hives.md). A one-server hive uses
`BROADCAST` for a room announcement, `PROPAGATE` to carry `INTERCOM` between two
satellites, and `PING` for the hive map. The [Mesh Topology](mesh.md) page shows them in
motion; the deep dives on `QUERY`, `CASCADE`, `INTERCOM`, and `PING` are further down
this page.

### Connection management messages

The last group you'll never send by hand — the library and hivemind-core exchange them
for you before your first real message even leaves. They're listed here so you recognise
them in a packet capture, not because you have to do anything with them. The
[Protocol Specification](../developers/protocol-spec.md) gives the frames in detail:

| Type | Purpose |
|---|---|
| **`HELLO`** | Node announcement on connection (carries node ID and public key) |
| **`HANDSHAKE`** | Cryptographic key exchange: the protocol **v3** **Noise** handshake, which gives an encrypted session. See [Security](security.md#handshake-and-encryption). |

---

## Roles

A message type isn't a free-for-all: not every node may *send* every type, and not every
node will *accept* one. hivemind-core and a satellite play different parts, so they
subscribe to different halves of the list. Here's who does what:

### hivemind-core (server side)

- **Accepts**: `BUS`, `SHARED_BUS`, `BINARY`, `PROPAGATE`, `ESCALATE`, `QUERY`, `CASCADE`, `INTERCOM`, `RENDEZVOUS`, and `BROADCAST` from an admin client
- **Emits**: `BUS`, `BINARY`, `PROPAGATE`, `BROADCAST`, `QUERY`, `CASCADE`, `INTERCOM`, `RENDEZVOUS`, and `ESCALATE` to its own upstream

### Satellite (client protocol)

- **Accepts**: `BUS`, `BINARY`, `PROPAGATE`, `BROADCAST`, `QUERY`, `CASCADE`, `INTERCOM`, and the reply to a `RENDEZVOUS`
- **Emits**: `BUS`, `SHARED_BUS`, `BINARY`, `PROPAGATE`, `ESCALATE`, `QUERY`, `CASCADE`, `INTERCOM`, `RENDEZVOUS`, and `BROADCAST` if it is an admin client

Notice the asymmetry: `ESCALATE` always goes up, from a satellite or from a hivemind-core
with an upstream. `BROADCAST` always goes down. An admin client with `can_broadcast` may
send one, and hivemind-core relays it to the other clients. hivemind-core disconnects a client
that sends `BROADCAST` without both rights, with close code `4003`.

---

## BUS message — the workhorse

Everything above is scaffolding for this one message. When you ask "what's the weather?",
a `BUS` message is what carries the question and a `BUS` message is what carries the
answer home. It's a plain single hop: a satellite wraps an OVOS `Message` in a
`HiveMessage(HiveMessageType.BUS, ovos_message)` and sends it to hivemind-core, which
then walks four steps:

1. Checks the client's `allowed_types` whitelist — if the OVOS message type is not allowed, hivemind-core drops the message and sends the client a `hive.policy.denied` message with the type, a code and a reason
2. Runs the configured policy chain (by default `OVOSAgentPolicy`) which injects per-client session data including skill/intent blacklists
3. Injects the OVOS message into the local bus with routing context (`source`, `destination`, `peer`, `session`). In hivemind-core 5.4.22a1 or later, a binary protocol plugin can take the message first. Then the message does not reach the bus
4. Leaves the reply to the agent plugin, which sends each OVOS reply to the satellite named in `context["destination"]`

Step 4 is the clever bit — how does a `speak` message that a skill emits *seconds later*
know which satellite to go back to? The trick is `Message.reply()` (from
[`ovos-bus-client`](https://github.com/OpenVoiceOS/ovos-bus-client)). It swaps `source` ↔
`destination` on every reply, so every downstream skill message, `speak` included,
automatically carries the originating satellite's peer ID in `destination`. The
[OVOS agent plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin) reads that
field and sends each reply to the right connection.

The upshot for you: you send an utterance and the answer comes back to *your* device, not
someone else's, without your ever addressing it. Two satellites can ask at the same
moment and neither hears the other's reply. Here it is, one hop each way:

![A BUS message and its reply, one hop each way](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/bus.gif)

### Session isolation between clients (session NAT)

A non-admin client can declare `session_id: "default"` on a `BUS` payload, but that must
never let a remote client reach the OVOS bus's own local, device-owned `"default"`
session. That would let one satellite read or mutate another's device state.
hivemind-core prevents this with a NAT-like rewrite. On the way in, it stamps each
`BUS` message from a non-admin client with a Layer-1 session id, `"<session-namespace>:<declared-session-id>"`,
so a declared `"default"` becomes a namespaced id private to that client before the policy
chain or the bus ever sees it. The namespace is derived from the client's durable database
identity, `sha256("<public key of hivemind-core>:<client_id>")[:16]`, not from the live connection, so it stays the
same across a reconnect. It falls back to a per-connection nonce only when no durable
identity can be resolved. On the way out, `HiveMindClientConnection.send()` strips this
client's own namespace prefix back off a `BUS` message, so there the client sees the plain
session id that it declared. The session id of an admin client passes unchanged. So a normal satellite may call its session
`"default"`. Two satellites with different access keys that both do this have two different sessions, and
neither is the session of the server. [Operations](../server/operations.md#when-a-satellite-returns) shows what a satellite gets
when it comes back, and what a second live connection gets. A relayed
message can carry the internal id, for example a `CASCADE` with an utterance, so other clients can
see it.
This is symmetric and lives entirely in `hivemind-core`, so every agent and binary-protocol
plugin built on it inherits the isolation automatically.

---

## SHARED_BUS — passive monitoring

`BUS` is a satellite *asking* hivemind-core to do something. `SHARED_BUS` is the
opposite posture: a satellite letting hivemind-core *watch* its own local OVOS bus,
read-only. hivemind-core sees the traffic but never injects it into its own bus — think
one-way mirror, not a shared room. The `slave_mode` setting of the
[ovos-hivemind-pipeline-plugin](https://github.com/JarbasHiveMind/ovos-hivemind-pipeline-plugin)
is made to send this mirror. It sends nothing, because the client library
[loses the setting](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/368).

![SHARED_BUS mirrors a satellite's local bus up to hivemind-core](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/shared_bus.gif)

### Messages between the two buses

`SHARED_BUS` only watches. Two bus messages send something across the connection instead.

To send a message from a satellite to hivemind-core, emit `hive.send.upstream` on the local
bus of the satellite, with `msg_type` and `payload`. The client must have that bus bound to
the connection, and `slave_mode` does this. This part of `slave_mode` works.
hivemind-core can then also put messages on that bus.

For the other direction, emit `hive.send.downstream` on the OVOS bus of the server. The
hivemind-ovos-agent-plugin reads it there. What `peer` does depends on `msg_type`:

- With `bus`, `peer` names the destination satellite, which injects the message into its
  local bus. Without `peer`, nothing is sent and no error is reported. A `peer` that names
  no connected satellite produces `hive.client.send.error`.
- With `propagate` or `broadcast`, `peer` is ignored and the message goes to **every**
  connected client. The payload is then a nested message, `{"msg_type": "bus", "payload":
  {...}}`. Put `site_id` next to the outer `msg_type`, not in the nested message. A
  satellite acts on a nested `bus` message only when `site_id` equals its own site. When
  this event uses `propagate`, a satellite drops a nested `bus` message by default, so use
  `broadcast` to reach a site. Keep `binarize` at its default, `false`, on each
  hivemind-core of the route: a binary frame does not carry `site_id`.

These two messages are meant for HiveMind plugins and for HiveMind-specific integrations. A skill may
use them, but the project recommends against it. A skill needs no address: it answers the message that
it got, and the answer goes to the satellite that asked.

This example of an integration makes one satellite speak:

```python
bus.emit(Message("hive.send.downstream", {
    "msg_type": "bus",
    "peer": peer,
    "payload": {"type": "speak", "data": {"utterance": "hello"}, "context": {}},
}))
```

Read `peer` from `context["source"]` of a message that the satellite sent. Do not build it.
In both directions, `payload` is an object. A serialized string is refused.

---

## INTERCOM — end-to-end encrypted peer-to-peer

Every message so far passes *through* hivemind-core, which means hivemind-core can read
it. `INTERCOM` is for when two nodes want to say something that even the servers relaying
it can't overhear — a sealed letter passed hand to hand, where every courier can carry it
but only the addressee can open it.

The sealing is a **hybrid envelope**: a random AES-256-GCM session key is wrapped with the **recipient node's RSA public key** (PKCS#1 OAEP) and the payload is encrypted with AES-256-GCM. The envelope carries base64 fields `encrypted_key`, `ciphertext`, `tag`, `nonce`, and `signature`. Intermediate nodes — including hivemind-core — cannot read the payload. Only the target node, which holds the corresponding RSA private key, can unwrap the session key and decrypt it. hivemind-core also accepts a plain-RSA envelope with no `encrypted_key`. The [message-types reference](../reference/message-types.md#intercom) describes both shapes.

`INTERCOM` is usually the payload of a `PROPAGATE`, so it reaches its destination through the mesh. Intermediate nodes forward it without being able to read it. The recipient is not hidden from them. The outer `target_pubkey` field is cleartext, and each node reads it to decide whether to consume the frame or pass it on.

From Python, `client.emit_intercom(message, pubkey)` builds the signed envelope for the public key of the recipient, puts it in a `PROPAGATE` and sends it. Give `pubkey` as a PEM string. See [INTERCOM in the client library](../developers/client-library.md#intercom-end-to-end-satellite-to-satellite).

!!! warning "Origin verification is fail-closed"
    The receiving node verifies the sender's RSA signature (PSS over SHA-256) over the raw ciphertext bytes **before** it delivers the message. For a frame from a client, hivemind-core verifies first and decrypts second. For a frame from its own upstream, it acts as a Python client. The Python client decrypts first, then verifies. For its clients, hivemind-core uses the key of the connection that delivered the frame, pinned from its `HELLO`. An `INTERCOM` for the root that a satellite sends through a child therefore fails, because the root holds the key of the child. A satellite uses its `trusted_keys` and the key of its own hivemind-core. A missing signature, a signature that fails to verify, or no pinned key for the sender each drop the frame. The sender receives no error. hivemind-core does not relay or escalate a frame that it dropped from a client. A `PROPAGATE` or `BROADCAST` from its upstream is different: hivemind-core relays it to its own clients even when it dropped the `INTERCOM` inside.

    When a frame from a client has no `target_pubkey`, or has the key of hivemind-core itself,
    it must carry a signed envelope. If it does not, hivemind-core drops it and logs a warning.
    A plaintext payload gives `dropping unauthenticated message`. An envelope without a
    signature gives `dropping unverifiable origin`.

    To reach another satellite, put the `INTERCOM` in a `PROPAGATE`. An admin client can also use
    a `BROADCAST`, for the satellites of its own server and of the servers below it. hivemind-core
    relays it without a check, and the target node checks it. hivemind-core does not relay a bare `INTERCOM`.

    A satellite can also send an `INTERCOM` to its own hivemind-core, but not to a server above
    it, because the check there fails. Do not put an `INTERCOM` in a `QUERY` or a `CASCADE`:
    those types do not use the `INTERCOM` check.

See [Bootstrapping satellite-to-satellite trust](security.md#bootstrapping-satellite-to-satellite-trust) for the key-pinning rules.

---

## Request/response — QUERY

`QUERY` and `CASCADE` matter most once your hive is more than one server deep — when a
question might have to travel past the first hivemind-core to find an answer. `QUERY` is
the simpler one.

Picture a guest assistant that can't answer "what's on my shared calendar?" on its own,
so it passes the question up to the household server. `QUERY` is `ESCALATE` with a promise
of a reply: it climbs the chain like an escalation, but the node that finally answers
sends the response all the way back down to whoever asked. Reach for it when you need one
definite answer from *one* node somewhere above you.

**Request flow:**

1. A satellite wraps an OVOS `Message` in `HiveMessage(HiveMessageType.QUERY, bus_hive_message)` and sends it to hivemind-core, including a `query_id` in the message metadata.
2. Each instance in the chain attempts to answer from its local agent. hivemind-core sets no time limit, but the OVOS agent plugin stops after 10 seconds without a reply. The sync client `HiveMessageBusClient` has its own limit, `HiveMindSlaveProtocol.query_timeout` (30 seconds; `0` sets no limit). Each response chunk restarts it. When it expires, the client emits `hive.query.timeout` with `error: "no_answer"` on the bus that you gave to `connect()`. `AsyncHiveMessageBusClient` and `HiveMindHTTPClient` do not start this limit. If the local agent answers, that instance sends one QUERY response for each `speak` chunk, then a response that wraps `hive.query.complete`. Read responses until that last message.
3. If the local agent does not answer, the instance forwards the QUERY upstream via `query_to_master`. At the top-level master with no upstream, a `hive.query.timeout` error response is returned instead.

Three conditions apply to `QUERY` and `CASCADE`:

- The inner message must be an utterance, `ovos.utterance.handle` or
  `recognizer_loop:utterance`. No node answers another topic. A `QUERY` then ends with
  `hive.query.timeout` from the top hivemind-core, and a `CASCADE` gets no response.
- The utterance topic must be in the `allowed_types` of the client. If not, hivemind-core
  drops the request and sends `hive.policy.denied`.
- The client needs `can_escalate` for `QUERY` and `can_propagate` for `CASCADE`. Both flags are
  on by default. hivemind-core disconnects a client that sends one without the flag, with close
  code `4003`.

`ESCALATE` and `PROPAGATE` need the same flags. See
[allow-escalate](../reference/cli.md#allow-escalate-blacklist-escalate) and
[allow-propagate](../reference/cli.md#allow-propagate-blacklist-propagate).

**Response envelope:**

The answer needs to find its way back down to the exact node that asked, so the response
carries a little bookkeeping. A QUERY response is itself a `HiveMessage(HiveMessageType.QUERY, ...)` with `metadata["is_response"] = True`. The payload wraps an inner `BUS` `HiveMessage`, which in turn carries the OVOS reply `Message`. The `metadata` fields match the answer to its request. They do not authorize the delivery:

| Field | Value |
|---|---|
| `is_response` | `True` |
| `query_id` | UUID correlating request and response |
| `originator_peer` | Peer that issued the original request |
| `responder_peer` | RSA public key of the hivemind-core that produced the answer. It is not a peer ID |

hivemind-core does not process a QUERY response (`is_response = True`) as a new request.
When a request arrives, it records the connection that the `query_id` came from. It
delivers a response only to that connection, and only when `originator_peer` or `route`
also leads there. Those fields cannot send it to another connection. A response whose
`query_id` matches no recorded request is dropped. A satellite does not make this check. It
accepts each QUERY response that its own hivemind-core sends.

---

## Scatter/gather — CASCADE

`QUERY` wants *the* answer from one node. `CASCADE` collects an answer from each server that
can give one. It floods the hive like `PROPAGATE`, and each hivemind-core between the
originator and the top of the tree answers if its agent can. The originator gathers the
answers and picks a winner. Use it when more than one hivemind-core above you can answer an
utterance, and you want to compare the answers.

**Request flow:**

1. A satellite sends `HiveMessage(HiveMessageType.CASCADE, bus_hive_message)` with a `query_id`.
2. A hivemind-core that receives the CASCADE from one of its clients tries its local agent and
   sends each answer back as a CASCADE response. It also forwards the CASCADE to its other
   clients and to its upstream. A hivemind-core that receives the CASCADE from its upstream
   only forwards it to its own clients, and its agent does not answer. A satellite sends no
   CASCADE response.
3. Thus the answers come from the hivemind-core of the originator and from each hivemind-core
   above it.

**Response collection:**

On the client side, `CascadeAggregator` buffers responses for `cascade_timeout` seconds
(5 by default), counted from the first response. When the time expires, a
`cascade_select_callback` picks one response, and the client delivers the answer of the node
that sent it. Set `cascade_timeout` and `cascade_select_callback` on
`HiveMindSlaveProtocol`, which is `client.protocol`. The default callback picks one response
at random.

This collection behavior needs `hivemind-bus-client` 1.3.17a1 or later. It keeps one
aggregator for each `query_id`, and at most 256 of them. Responses to two requests never go
to one call of the callback. An earlier release keeps one aggregator for all `CASCADE`
requests, and it puts only the selected message on the bus.

The callback gets a list of messages. Each streamed chunk that arrives before the selection is
one message in that list, so three such chunks add three. The callback returns one message,
and that message selects its node. The client puts all the chunks of that node on its bus, in
order, also the chunks that arrive after the selection. It ignores the later answers of the
other nodes. To read the answers of all the nodes, register
`client.on(HiveMessageType.CASCADE, handler)`. Keep the messages that have `is_response` in
their metadata, and group them by `responder_peer`. The message that wraps
`hive.query.complete` ends the stream of one responder.

The aggregator also stops early when the number of nodes that responded reaches the number of
nodes in the `HiveMapper` of the protocol. The protocol adds no node to that map. Thus, after
the client receives its first `PING`, the callback gets only the first response of each
request. The client delivers the answer of that node and ignores the other nodes
([hivemind-websocket-client#414](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/414)).

**Trust model:**

Here's the catch worth remembering. A `QUERY` goes only up your own chain, so a node above
you normally answers it. hivemind-core matches the `query_id` of the answer to the request,
but it does not check which node sent the answer. With the standard software, `CASCADE`
answers come from each hivemind-core on that chain. Because the sender is not checked, do not
rely on that: an answer can come from a node in the hive that you have no particular reason to
trust. So the select callback
isn't just picking the prettiest reply — it's your one chance to vet who you're listening to before you act on it.

---

## PING and topology mapping

`PING` is how a node finds out what the hive *looks like* — who's out there, and how many
hops away. It works by echo rather than reply.

A `PING` is always wrapped inside a `PROPAGATE`, so it floods to every reachable node.
There's no `PONG`: each node that hears a `PING` simply re-emits *its own* `PING` carrying
the same `flood_id`, which floods onward in turn. A node answers a `flood_id` once, and it
forwards and maps each `(flood_id, peer)` pair once. hivemind-core sends one mesh-wide
answer in [`ping_flood_interval`](../reference/config.md#ping_flood_interval) seconds (30 by
default). Inside that window it answers only the peer that asked. The payload of an answer is
small: `{flood_id, peer, site_id, timestamp, public_key}`, and a client adds `lang`.

`HiveMapper` in `hivemind_bus_client.hive_map` collects those answers and builds a map of the
hive. hivemind-core keeps one. A connected Python satellite does not build a map by itself. To
print the map from a satellite, run [`hivemind-client ping`](../reference/cli.md#ping).
`--timeout` sets the wait and `--json` prints the raw topology. To build the map in your own
code, see [Topology mapping](../developers/client-library.md#topology-mapping-ping-flood).

The `flood_id` rule is specific to `PING`. Underneath it sits a generic rule that covers
`PROPAGATE`, `ESCALATE`, `CASCADE` and `PING` alike: every relaying node appends a `route`
hop naming its own public key, and a node does not forward a message whose `route` already
lists that key. It still handles the message locally. There is no TTL. By default there is no
hop limit. The [`max_flood_hops`](../reference/config.md#max_flood_hops) key of hivemind-core sets one
for `PROPAGATE` and `CASCADE`. A client that relays without appending its
own hop gives its peers nothing to suppress, so write that hop. See
[ESCALATE](../reference/message-types.md#escalate) for the field detail.

---

## Session and context keys

Back down at the level of a single `BUS` message: how does hivemind-core keep two
satellites' conversations from bleeding into each other, and enforce that a guest device
can't invoke the skills you blacklisted for it? The answer is a bundle of metadata it
quietly staples onto every message before handing it to OVOS. You rarely set these
yourself, but knowing they're there explains a lot of "how did it know that?" moments.
For the `Session` object and `IntentService` themselves, see the
[OVOS technical manual](https://openvoiceos.github.io/beta-technical-manual/session/):

| Key | Value | Purpose |
|---|---|---|
| `context["peer"]` | Satellite peer ID, in the form `<name>::<session_id>`, e.g. `"HiveMessageBusClientV0.0.1::1::kitchen::5db820fa-fb1f-4039-be8d-bb46da99e153"` | Identifies the originating satellite |
| `context["source"]` | Same as `peer` | OVOS origin identifier |
| `context["destination"]` | The entry-point name of the agent plugin, or `"hivemind"` | Names the agent that acts on the message. The node writes this key and a peer never does. It carries no routing meaning on the way in |
| `context["session"]` | Serialized `Session` dict | Per-satellite session state. [The server can change it](#the-server-can-change-the-session) |
| `context["session"]["session_id"]` | `<namespace>:<declared id>`, e.g. `f838ea276adf2793:default`. The namespace is 16 hex characters, one per client record, and it survives a reconnect. The id of an admin client has no namespace | Maintains conversational state across utterances |
| `context["session"]["blacklisted_skills"]` | List of skill IDs | Enforced by `IntentService` |
| `context["session"]["blacklisted_intents"]` | List of intent names | Enforced by `IntentService` |

And this is where the reply trick from the BUS section pays off: once OVOS calls
`Message.reply()`, `source` and `destination` swap, so `destination` holds the
satellite's peer ID. The OVOS agent plugin listens to every message on the OVOS bus
(`OVOSAgentProtocol.handle_internal_mycroft()`). It reads that one field and sends the
answer to that satellite.

### The server can change the session

hivemind-core can change the session and the context of each message before OVOS gets it. This is how it
enforces the permissions of a client. The default policy adds the skills and intents that the operator
blacklisted for the client to `blacklisted_skills` and `blacklisted_intents`. Another
[policy plugin](security.md#how-the-policy-chain-works) can change other fields. The server sends no
report of a change, so a client must assume that it can occur:

- The reply carries the session as the server changed it. A session that differs from the one that you
  sent is not an error.
- While the operator sets a restriction, the server adds it again to each message.
- If your client sends the returned session back, a restriction stays after the operator removes it. It is
  gone when your client sends a session without that entry, for example after a restart of the program.
- In each message that it gives to OVOS, the server replaces `source`, `peer` and `destination`. A client cannot
  select them there. In a relayed `PROPAGATE`, the other clients get the values that the sender wrote, so do not
  trust them.

---

## Protocol version

Every connection to hivemind-core speaks protocol **v3**: the **Noise** handshake
(`Noise_XXpsk2_25519_ChaChaPoly_SHA256` by default), giving an always-encrypted,
forward-secret session from an access key and a password. There is no negotiable range of
older versions to fall back to, and no legacy plaintext or pre-shared-key path. A client
that cannot complete the v3 Noise handshake is refused: the server closes the connection
with code `1008` and a reason. A connection that does not complete the handshake in
`handshake_timeout` seconds (120 by default; `0` sets no limit) is closed with code `1013`
and the reason `handshake not complete in time`. This is not a refusal, and the client can
connect again. A connection that cannot offer v3, for example because it has
no password, gets `this node requires protocol v3 (the Noise handshake)`. With a wrong password,
the client or the server finds the fault, and only the server gives a reason.
[Operations](../server/operations.md#connection-errors-and-observability) lists the signs. See
[Security → There is no legacy path](security.md#there-is-no-legacy-path).

The `ProtocolVersion` enum of hivemind-core has the values `ZERO`, `ONE`, `TWO` and `THREE`.
hivemind-core accepts only `THREE`. The `HANDSHAKE` payload of the server carries
`max_protocol_version`, and a v3 client reads it to select the Noise handshake. There is no
`min_protocol_version` key. The `ProtocolVersion` enum is not the binary-serialization
`PROTOCOL_VERSION` constant in `serialization.py`.

---

## Source

Validated against the HiveMind source:

- [`hivemind_bus_client/message.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/message.py) — `HiveMessage` and the `HiveMessageType` enum
- [`hivemind_bus_client/serialization.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/serialization.py) — JSON/binary serialization and the `PROTOCOL_VERSION` constant
- [`hivemind_bus_client/protocol.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/protocol.py) — the satellite side of `QUERY`, `CASCADE` and `PING`
- [`hivemind_ovos_agent_plugin/__init__.py`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin/blob/HEAD/hivemind_ovos_agent_plugin/__init__.py) — reply delivery (`handle_internal_mycroft`) and `hive.send.downstream`
- [`ovos_bus_client/message.py`](https://github.com/OpenVoiceOS/ovos-bus-client/blob/HEAD/ovos_bus_client/message.py) — `Message.reply()`
- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — server/client roles, `binarize` gating, routing, and the `ProtocolVersion` enum
