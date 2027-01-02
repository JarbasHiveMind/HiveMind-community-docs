# Glossary

<!-- agent-hint
covers: Definitions of HiveMind roles, network structure, protocol, credential, discovery and OpenVoiceOS voice terms.
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/policy.py, OpenVoiceOS/ovos-persona:ovos_persona/__init__.py
generated: no
verify: mkdocs build --strict
see: message-types.md
-->

**Plain-language definitions of the terms used throughout the HiveMind documentation.** The user-facing guides favour **hivemind-core** and **satellite**. The protocol and mesh references also use the lower-level vocabulary (**node**, **Mind**, **master**/**slave**). Both vocabularies describe the same network.

!!! abstract "In a nutshell"
    - Terms are grouped into roles, network structure, protocol, credentials & access control, discovery, and OVOS voice vocabulary.
    - **hivemind-core** and **satellite** are the everyday names; **Mind**, **master**, and **slave** are the equivalent protocol-level terms.
    - Keep this page open in a second tab while reading the rest of the manual.

---

## Roles

| Term | Definition |
|---|---|
| <span id="node"></span>**Node** | Any device or process that participates in a HiveMind network. |
| **[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core)** | A node that accepts connections, authenticates clients, isolates sessions, and authorizes individual messages. It sends the requests of its satellites to a back-end, such as OVOS skills or an LLM persona. A binary protocol plugin can process their audio. See [OVOS Skills backend](../server/ovos-server.md) and [Persona backend](../server/persona-server.md). |
| **Satellite** | A user-facing node that connects to hivemind-core but does not accept connections of its own. Ranges from text-only ([CLI](../satellites/cli.md)) to a full local voice stack ([voice satellite](../satellites/voice-sat.md)). See [Choosing a Satellite](../satellites/index.md). |
| **Mind** | Protocol term for a node that listens for connections and understands natural-language commands — i.e. hivemind-core. A Mind authenticates other nodes, isolates their connections, and authorizes each message. |
| **Master** | The node at the top of a hive that receives connections but does not itself connect upward as a client. |
| **Slave** | A hivemind-core instance that connects to another hivemind-core instance as a client and accepts bus messages from it; this is how [nested hives](../concepts/mesh.md#nested-hives) are formed. A satellite differs from a slave in that it is not itself a hivemind-core instance. |
| **Bridge** | A node that links an external service (Matrix, Mattermost, DeltaChat, Twitch, …) to hivemind-core, relaying messages in both directions. See [Integrations](../integrations/index.md). |
| **Relay** | A satellite that streams audio to hivemind-core for STT/TTS while keeping wakeword detection local. See [Voice Relay](../satellites/voice-relay.md). In the protocol, a relay is a hivemind-core node that also connects upstream and forwards messages. |
| **Admin** | A client with the admin flag (`make-admin`). It may send `BROADCAST`, and hivemind-core keeps the session id that it declares. The allowlist still applies to it. |

---

## Network structure

| Term | Definition |
|---|---|
| **Hive** | A collection of interconnected nodes — one hivemind-core instance and the satellites (and nested instances) attached to it. |
| **Mesh** | The network that hivemind-core instances, satellites and clients form. See [Mesh Topology](../concepts/mesh.md). |
| **Nested hive** | A hivemind-core instance that is also a client of a parent instance, so hives stack into a hierarchy. `ESCALATE` travels up the chain, `BROADCAST` travels down. See [Nested Hives](../concepts/nested-hives.md) and [Mesh Topology](../concepts/mesh.md). |
| **`site_id`** | A label identifying the physical location or grouping of a node (e.g. a room or building). It selects the site that acts on a `BROADCAST`, a `PROPAGATE` or an `ESCALATE`. More than one node can have the same `site_id`, so it does not address one device. |
| **Upstream** | The parent hivemind-core instance that a hivemind-core instance connects to as a client. |
| **Session** | The per-client context a hivemind-core instance maintains for each connected satellite — independent permissions, identity, and conversational state. |

---

## Protocol

| Term | Definition |
|---|---|
| **HiveMind protocol** | The encrypted message protocol satellites and hivemind-core instances speak. Transport-agnostic; WebSocket is the default. See [Protocol & Message Types](../concepts/protocol.md) and the [Protocol Specification](../developers/protocol-spec.md). |
| **HiveMessage** | The message object of the HiveMind protocol. Its `msg_type` field holds a `HiveMessageType` value. See [Message Types](message-types.md). |
| **Handshake** | The connection setup that proves both sides know the shared password and derives a session key without ever transmitting it. Protocol v3 runs a Noise handshake (X25519 identities, argon2id-derived PSK, ChaCha20-Poly1305). hivemind-core refuses any other handshake. See [Security & Permissions](../concepts/security.md). |
| <span id="bus-message"></span>**BUS message** | An OVOS `messagebus` message carried over the hive, the primary payload type for utterances and responses. |
| **Routing types** | The transport verbs that route messages through the mesh: `ESCALATE`, `BROADCAST`, `PROPAGATE`, `QUERY`, `CASCADE`, `INTERCOM` (defined individually below). See [Message Types](message-types.md). |
| **`ESCALATE`** | A message sent *upward* to a parent hivemind-core instance. Each node on the way forwards it. |
| **`BROADCAST`** | A message sent *downward* from hivemind-core to all of its satellites at once. |
| **`PROPAGATE`** | A message flooded in *all* directions across the hive (used for topology discovery and `INTERCOM`). |
| **`QUERY`** | A routed request that one node answers. The answer is a stream of messages that ends with `hive.query.complete`, and it travels back to whoever asked. When no node answers, the reply is `hive.query.timeout`. See [Message Types](message-types.md#query). |
| **`CASCADE`** | A scatter/gather request that travels like `PROPAGATE`. The hivemind-core that the client connects to, and each hivemind-core above it, can answer. Each answer chunk counts as one response. The Python client gives the chunks that it collects to `cascade_select_callback`. The chunk that the callback returns selects its node, and the client delivers all the chunks of that node. The default is `random.choice`. A `hivemind-bus-client` release before 1.3.17a1 delivers only the returned chunk. See [Message Types](message-types.md#cascade). |
| **`INTERCOM`** | An end-to-end encrypted message addressed to one specific node; relays along the way cannot read it. |
| **`SHARED_BUS`** | A copy of a satellite's local OVOS bus traffic, sent to hivemind-core for monitoring. |
| **`PING`** | A topology probe. It travels inside a `PROPAGATE`, and each node answers with its own `PING`. |
| **`RENDEZVOUS`** | A message that leaves or collects mail for a peer that is offline. |
| **`node_id`** | The identifier of a hivemind-core node in the protocol: its RSA public key. `hivemind-core derive-psk --node-id` takes this value. The `NODE_ID` argument of the client commands, such as `allow-msg`, `make-admin` and `delete-client`, is different. It is the number of a client, or its access key. |
| **Agent protocol** | The pluggable AI back-end hivemind-core uses to actually answer natural-language queries — OVOS skills, an LLM persona, or an A2A agent. See [Plugin Architecture](../concepts/plugins.md). |
| **A2A (Agent-to-Agent)** | The open Agent-to-Agent protocol, a Linux Foundation project; hivemind-core can use an A2A agent as its back-end via the [`hivemind-a2a-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin). See [A2A Server](../server/a2a-server.md). |
| **Network protocol / transport** | The pluggable carrier that moves HiveMind messages between nodes. WebSocket is the default. See [Transports](../server/transports.md) for each transport and its limits. |
| **Binary protocol** | The framing used to carry raw audio (and other binary payloads) over the hive for server-side STT/TTS. See [Audio Binary Protocol](../server/audio-binary-protocol.md). |
| **Permission / policy** | The rules that decide what a client may do, enforced as a policy chain. Message types are deny-by-default. A client with no granted type is **fail-closed**: the agent gets no message from it until a type is explicitly allowed. Skills and intents are a blocklist, which the OVOS agent policy applies: a client can use each one until an operator blacklists it. A new client can still send `PROPAGATE` and `ESCALATE` frames. See [Security & Permissions](../concepts/security.md). |
| **PBKDF2** | The password-stretching function (PBKDF2-HMAC-SHA256, 100 000 iterations) that turns a client's password into the shared session encryption key in the handshake of old servers. hivemind-core does not use it: protocol v3 uses argon2id, see [Handshake](#protocol). |
| **Noise** | The [Noise Protocol Framework](https://noiseprotocol.org/), which the v3 handshake and the encrypted session use. |
| **PSK (pre-shared key)** | The 32-byte key that argon2id makes from the password. Both sides need it to complete the handshake. |
| **TOFU pin** | Trust on first use: each side stores the Noise key of the other at the first connection and refuses a different key later. |
| **AES-GCM** | A symmetric authenticated-encryption cipher offered as an alternative to ChaCha20-Poly1305 in the protocol v3 Noise handshake. Exactly one suite is negotiated per session — ChaCha20-Poly1305 is preferred, AES-GCM is a fallback for Web Crypto peers. |

---

## Credentials & access control

| Term | Definition |
|---|---|
| **Access key** | The per-client identifier a satellite presents to hivemind-core when connecting — the "username" half of its credentials. Issued by `hivemind-core add-client`. |
| **Password** | The per-client secret used during the handshake to derive the encryption key with argon2id. The "password" half of a client's credentials. |
| **Identity file** | `~/.config/hivemind/<app>/_identity.json` on a satellite. It stores the access key, the password, the hivemind-core address, the `site_id`, the public RSA key, and the pinned Noise keys of servers. With it, the satellite reconnects without new credentials. The private RSA key and the Noise static key are separate files, by default in the same directory. `hivemind-client --app <app> set-identity` writes the identity file. See [Identity file](../concepts/security.md#identity-file). |
| **ACL / allowlist** | The list of OVOS message types a given client is permitted to send (`allowed_types`). Deny-by-default: anything not on the list is rejected. |
| **`allow-msg`** | The `hivemind-core` command that adds a message type to a client's allowlist (its counterpart, `blacklist-msg`, removes one). The agent gets no message from a client that has no granted type. A client needs no grant for what it receives. |
| **`blacklist-skill`** | The `hivemind-core` command that forbids a specific OVOS skill for a client; enforced by the OVOS agent policy. (`allow-skill` reverses it.) |

---

## Discovery

| Term | Definition |
|---|---|
| **HiveBeacon** | A proof of concept for UDP-broadcast discovery. It is not a package, and hivemind-core does not use it. LAN discovery is optional and needs the [`hivemind-presence`](https://github.com/JarbasHiveMind/HiveMind-presence) package. Its default transport is mDNS/Zeroconf, which also needs the `zeroconf` package. UPnP/SSDP is a legacy option that is off by default. See [Auto Discovery](../concepts/discovery.md). |
| **GGWave pairing** | An audio-based pairing mechanism that exchanges connection details over sound, from [hivemind-ggwave](https://github.com/JarbasHiveMind/hivemind-ggwave). Proof-of-concept. hivemind-core does not start it. See [Auto Discovery](../concepts/discovery.md). |

---

## OVOS & voice vocabulary

Terms from the OVOS voice stack that a HiveMind user meets. The default back-end of hivemind-core connects to that stack.

The [OpenVoiceOS technical manual glossary](https://openvoiceos.github.io/beta-technical-manual/glossary/) defines more OVOS terms. The manual also has pages on [ovos-core](https://openvoiceos.github.io/beta-technical-manual/core/), the [messagebus](https://openvoiceos.github.io/beta-technical-manual/bus-service/), [PHAL](https://openvoiceos.github.io/beta-technical-manual/phal/) and [ovos-media](https://openvoiceos.github.io/beta-technical-manual/ovos-media/).

| Term | Definition |
|---|---|
| **OVOS (OpenVoiceOS)** | The open-source voice assistant platform. With the default agent protocol, its skills answer the clients of hivemind-core. See [openvoiceos.org](https://openvoiceos.org). |
| **[ovos-core](https://github.com/OpenVoiceOS/ovos-core)** | The skills and intent engine of OVOS. The default agent protocol, [`hivemind-ovos-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin), sends client messages to the messagebus of an OVOS install (`127.0.0.1:8181` by default). `hivemind-core` does not install or start `ovos-core`. See [OVOS Skills backend](../server/ovos-server.md). |
| **messagebus / [ovos-messagebus](https://github.com/OpenVoiceOS/ovos-messagebus)** | OVOS's internal websocket event bus that skills and services communicate over locally. It is distinct from the HiveMind protocol, which is what hivemind-core and its satellites speak; a BUS message carries an OVOS `messagebus` message across the hive. |
| **Skill** | A plugin that handles a category of intents (weather, timers, etc.). |
| **Intent** | The parsed meaning of an utterance, used to route it to a skill. |
| <span id="utterance"></span>**Utterance** | A transcribed line of user speech (or typed text). |
| **Wakeword** | The trigger phrase (e.g. "hey mycroft") that starts listening. |
| **VAD (Voice Activity Detection)** | Detects when speech starts and stops in the microphone stream. |
| **STT (Speech-to-Text)** | Transcribes audio into text. |
| **TTS (Text-to-Speech)** | Synthesizes spoken audio from text. |
| **Solver** | A plugin that answers a query, for example an LLM backend. The solver plugin types are deprecated, and [agent plugins](https://openvoiceos.github.io/beta-technical-manual/agent-plugins/) replace them. A persona can use both. |
| **Persona** | An [`ovos-persona`](https://github.com/OpenVoiceOS/ovos-persona) config: a name and an ordered list of agent or solver plugins, under the `handlers` or `solvers` key. A [Persona backend](../server/persona-server.md) serves it instead of full skills. |
| <span id="ocp-ovos-common-play"></span>**OCP (OVOS Common Play)** | The OVOS media/audio playback framework. |
| **PHAL** | OVOS's Platform Hardware Abstraction Layer — plugins for volume, system control, and similar; relevant to the [Home Assistant integration's permission list](../integrations/home-assistant.md#phal). |

---

## See also

- [Protocol & Message Types](../concepts/protocol.md) — how the message verbs above route through a hive
- [Mesh Topology](../concepts/mesh.md) — how hivemind-core instances, satellites, and nested hives fit together
