# Mesh Topology

Start with one server and a handful of devices and you have the whole picture most
people ever need. But nothing says a HiveMind stops there. A server can itself connect
*upward* to a bigger server, the way a room reports to a household and a household to a
whole building. Give every housemate their own hivemind-core, wire them all into a
shared one that owns the front-door lock and the living-room speakers, and you have a
tree — questions climb toward whoever can answer them, announcements roll back down to
whoever needs to hear. The pieces are the same as before; you've just stacked them.

!!! abstract "In a nutshell"
    - Every hivemind-core connects to an agent and accepts satellites. Stack two of them and the lower one wears two hats at once: a client to its parent, a server to its own satellites.
    - Messages know which way to go: `ESCALATE` and `QUERY` climb toward the root, `BROADCAST` rolls down to the leaves, and `PROPAGATE`/`CASCADE` flood everywhere.
    - Each node checks `allowed_types` when a message enters its own agent. The root judges everything that comes through a child by the grants of that child.
    - Relayed `PROPAGATE` and `ESCALATE` frames depend on two client flags that are on by default, not on `allowed_types`.

## hivemind-core and satellites

Start with the simplest shape, the one nearly everyone runs. At the centre is a single
**hivemind-core instance** (the protocol also calls it a *master*); around it sit one or
more **satellites** (also called *clients* or *slaves*). hivemind-core connects to
the brain, which is an OVOS skills server or a persona/LLM, and waits for satellites. A satellite dials in,
sends what it heard, and gets an answer back. That's the whole loop:

```
[Satellite A] ──┐
[Satellite B] ───┤──→ [hivemind-core] ──→ OVOS / LLM
[Satellite C] ───┘
```

Notice what the diagram *doesn't* pin down: the arrows aren't any particular wire. The
protocol is transport-agnostic — WebSocket is the default, but HTTP, MQTT, and others plug
in underneath without changing the picture.

---

## site_id

One small tag makes a satellite location-aware. Every satellite carries a `site_id` — a
free-form label for where it physically is, like `"living-room"` or `"kitchen"`.
hivemind-core slips that tag into the OVOS message context, so a skill can answer
differently depending on the room, and so you can aim a `BROADCAST` at one place instead
of the whole house. Hold onto `site_id` — it's what makes "announce dinner *in the
kitchen*" possible a few sections from now.

---

## Nested hives

Here's where the single-server picture opens up. A hivemind-core instance doesn't only
accept satellites — it can also become a satellite of *another* hivemind-core. When it
does, it wears two hats at once: a client to its parent (sending `ESCALATE` up) and a
server to its own satellites (sending `BROADCAST` down). Stack a few of those and you get
a tree:

```
[Root hivemind-core]
    ├──→ [Child A]  ──→ [Satellite A1]
    │               └──→ [Satellite A2]
    └──→ [Child B]  ──→ [Satellite B1]
```

Once there's a tree, a message needs to know which way to travel through it — and that's
exactly what the routing verbs from the [Protocol](protocol.md) page are for. Each one is
a direction of travel. Watch them move:

### ESCALATE — upward routing

`ESCALATE` travels from a satellite up through intermediate hivemind-core instances toward the root. Every node forwards it, handled or not. A node gives the inner `BUS` message to its own agent only when `target_site_id` equals the `site_id` of that node. To ask upward and stop at the first node that answers, use `QUERY`.

![ESCALATE climbs toward the root](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/escalate.gif)

### BROADCAST — downward routing

`BROADCAST` travels from a hivemind-core instance down to all connected satellites. Every connected satellite receives the frame. A satellite acts on the inner `BUS` message only when `target_site_id` equals its own `site_id`, so set that field on every `BROADCAST` that carries a `BUS` message. For example, `target_site_id: "kitchen"` announces dinner in the kitchen.

![BROADCAST rolls down to every satellite](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/broadcast.gif)

### PROPAGATE — all-directions flood

`PROPAGATE` delivers a message to all connected nodes, both up and down the tree simultaneously. It carries topology discovery (PING is always wrapped in PROPAGATE) and `INTERCOM` between nodes. A satellite acts on a propagated `BUS` message only when `target_site_id` matches its site and its `route` names a node with a trusted key. This check [does not prove the sender](security.md#bootstrapping-satellite-to-satellite-trust). For an announcement, use `BROADCAST` with `target_site_id`.

![PROPAGATE floods the whole mesh](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/propagate.gif)

A flood in a mesh with a cycle would circle forever, so every forwarding node leaves a mark. Before it forwards a `PROPAGATE`, `ESCALATE`, `CASCADE`, or `PING`, the node appends a hop naming itself to the message `route`, keyed on the node's public key. If a message arrives whose route already names the node, the node does not forward it again and the flood dies there.

This stops the forwarding only. A node named in the route still handles the message locally, so callbacks, local bus delivery, and PING mapping all still run. It withholds the onward fan-out and the upstream forward.

### QUERY — routed request with response

`QUERY` travels upward like `ESCALATE`, but expects a response back. Each node in the chain attempts to answer from its local agent; the first node that can answer returns a response routed back downstream to the originator. A node asks its agent only when the QUERY carries an utterance (`recognizer_loop:utterance` or `ovos.utterance.handle`). It forwards any other message type. If no node can answer, the root returns a `hive.query.timeout` error response.

```mermaid
sequenceDiagram
    participant S as Satellite
    participant M as Middle hive
    participant R as Root hive
    S->>M: QUERY
    M->>M: local agent can answer?
    M-->>R: no match, forward QUERY
    R->>R: local agent can answer?
    R-->>M: response
    M-->>S: response routed back downstream
```

*Diagram: a QUERY climbs the tree until a node can answer; the response then routes back down the same path to the originator. If no node answers, the root returns `hive.query.timeout`.*

### CASCADE — scatter/gather

`CASCADE` floods in all directions like `PROPAGATE`, and every node that can answer sends a response back. The originator collects responses via `CascadeAggregator` and applies a `cascade_select_callback` to pick the best answer. See [Protocol — CASCADE](protocol.md).

```mermaid
flowchart TD
    O[Originator] -->|CASCADE| A[Node A]
    O -->|CASCADE| B[Node B]
    O -->|CASCADE| C[Node C]
    A -.->|response| G[CascadeAggregator]
    B -.->|response| G
    C -.-> |no answer| X[dropped]
    G --> P{select callback}
    P --> W[best answer returned to originator]
```

*Diagram: CASCADE floods every direction at once; only nodes that can answer respond, the collector gathers what comes back, and a select callback picks the best one.*

> **Note:** `RENDEZVOUS` carries store-and-forward mail between nodes that are never online together. Core routes it to a mailbox when the optional [hivemind-rendezvous](https://github.com/JarbasHiveMind/hivemind-rendezvous) package is installed and enabled; every other node answers `not_a_rendezvous_node`. See [Message types — RENDEZVOUS](../reference/message-types.md#rendezvous).

---

## Forwarding between tiers

A child in the tree usually answers for itself. But sometimes you want a middle node that
*doesn't* — one that just passes traffic through in both directions, like a repeater
extending the hive one hop further. There is nothing extra to install for that: it is the
same hivemind-core with an upstream, wired to a parent above and satellites below.

You give a hivemind-core an upstream in the
[`upstream` block of `server.json`](../reference/config.md#upstream). Set `enabled`, `host`,
`port`, and the `key` and `password` that the parent issued with `add-client`. Code that
embeds the protocol can call `HiveMindListenerProtocol.bind_upstream(slave_protocol)`
instead. The node then relays traffic both ways:

- `BROADCAST` and `PROPAGATE` from the upstream master are fanned out to all downstream clients.
- `QUERY` and `CASCADE` from the upstream master are also fanned out downstream.
- Downstream `PROPAGATE`, `ESCALATE`, `QUERY`, and `CASCADE` are forwarded upstream.

This is transparent to both the satellites below and the master above. The chain can be arbitrarily deep:

```
[Root hivemind-core]
    └──→ [Middle hivemind-core]  ──→ [Satellite A]
                                 └──→ [Satellite B]
```

A QUERY sent by Satellite A travels up through the middle node. If that node's local agent answers, the response returns directly. If not, the QUERY continues to the root. The response retraces the path back to Satellite A.

A CASCADE sent by Satellite A is forwarded to both Satellite B and up to the root (and its satellites). Responses flow back from all of them.

---

## Permissions across nested hives

Stacking servers raises a fair worry: if a guest connects to a child hive, could it reach
past that child and command the root? Yes, within the rights of the child. The child relays
the `ESCALATE` and `PROPAGATE` frames of the guest to the root, because both permissions are
on for a new client. The root then checks the grants that it gave to the *child*. It does not
see the narrower list that the child gave to the guest.

To keep a guest on the child, turn both flags off there:

```bash
hivemind-core blacklist-escalate <node_id>
hivemind-core blacklist-propagate <node_id>
```

hivemind-core disconnects a client that sends an `ESCALATE` or `PROPAGATE` without the flag.
The guest [still receives relayed messages](security.md#per-client-defaults).

??? note "Advanced: which check runs where"
    `MessageTypeACLPolicy` (`HiveMind-core/hivemind_core/policy.py`) checks `allowed_types` when a message enters the agent of *that* node. This covers a `BUS` message and the utterance in a `QUERY` or `CASCADE`. A binary frame needs a list that is not empty.

    Every routed frame also needs a flag on the client record: `can_propagate` for `PROPAGATE` and `CASCADE`, `can_escalate` for `ESCALATE` and `QUERY`. `BROADCAST` needs an admin client with `can_broadcast`.

    A child is a client of the root. When a relayed message targets the site of the root, the root checks it against the `allowed_types` of the child. A type that the root never granted to the child does not reach the agent of the root.

    For concrete multi-hop routing tables and worked topology examples, see the [hivemind-test-harness docs](https://github.com/JarbasHiveMind/hivemind-test-harness/blob/HEAD/docs/index.md) (`07-message-routing.md` and `03-topologies.md` in particular).

---

## Use cases

That's a lot of machinery; here's what it's *for*. Three shapes people actually build,
each leaning on a different piece of what you just read.

**Multi-room home**: One root hivemind-core runs OVOS. Each room has a child instance that controls local devices. Satellites in each room connect to the child instance. Skills running on the root can BROADCAST to specific rooms.

**Shared household**: Two housemates each run their own OVOS instance (John and Jane). Both connect to a shared root hivemind-core (George) that controls shared smart-home devices. John and Jane send shared-home commands to George, for example with [ovos-hivemind-pipeline-plugin](https://github.com/JarbasHiveMind/ovos-hivemind-pipeline-plugin) in their own OVOS. They keep personal data (calendars, playlists) local to their own instances.

**Guest access**: A guest instance is created temporarily under the root. Guest satellites connect to it. The root grants the guest instance limited permissions; when the guest leaves, the entry is removed.

```
[George / Root hivemind-core]
    ├──→ [John's instance] ──→ phone, personal skills
    ├──→ [Jane's instance] ──→ phone, personal skills
    └──→ [Guest instance]  ──→ voice satellites in living room
```

---

## Local hives (no network)

One last shape, and it barely looks like a network at all. A "local hive" is a
hivemind-core instance and a satellite running on the *same machine* — no real hop between
them. Why bother? Because it lets two processes on one host talk over the HiveMind
protocol as if they were across the room. For example, one OVOS instance can pass the
utterances that it does not handle to a second one through
[ovos-hivemind-pipeline-plugin](https://github.com/JarbasHiveMind/ovos-hivemind-pipeline-plugin).
Store the credentials of that plugin with
`hivemind-client --app ovos-hivemind-pipeline-plugin set-identity`.

---

**Next:** [Protocol](protocol.md) for the message types in detail, or [Security](security.md) for how permission chains compose across hops.

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — `bind_upstream`, upstream and downstream fan-out, and ESCALATE/BROADCAST/PROPAGATE/QUERY/CASCADE routing
- [`hivemind_core/policy.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/policy.py) — the `allowed_types` check on messages that enter the agent of a node
- [hivemind-test-harness `docs/`](https://github.com/JarbasHiveMind/hivemind-test-harness/blob/HEAD/docs/index.md) — multi-hop routing tables and topology examples
