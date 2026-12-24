# Developer Guide

<!-- agent-hint
covers: The index of the developer pages and the plugin family to extend for each hivemind-core extension point.
source: JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/__init__.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/async_client.py, JarbasHiveMind/hivescope:hivescope/topology.py
generated: no
verify: mkdocs build --strict
see: writing-plugins.md
-->

Off-the-shelf satellites cover a lot of ground — but sooner or later you'll want to
build something that isn't in the box. A satellite of your own. A client tucked inside an
app you're writing. A transport of your own, a different brain, a policy that enforces your
own rules. Maybe a clean-room implementation of the protocol in another language
entirely. This is the section for that: writing code *against* HiveMind rather than just
running it.

!!! tip "Not a developer? You can skip this whole section."
    Running [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) and connecting
    off-the-shelf satellites needs no code — see [Quick Start](../quickstart.md) and
    [Satellites](../satellites/index.md). Come back here when you want to build your own
    component.

---

## What's in this section

| Page | Use it when you want to… |
|---|---|
| [Client Library](client-library.md) | Connect to a hive from Python — send/receive messages with encryption. The sync WebSocket client reconnects by itself. |
| [Protocol Specification](protocol-spec.md) | Implement HiveMind in another language, or understand the wire format: the message envelope, the Noise handshake, the frame markers and the binary framing. |
| [Writing Plugins](writing-plugins.md) | Add a transport, agent backend, binary data handler, database, or permission policy. |
| [Testing](testing.md) | Write end-to-end tests for satellites, hivemind-core, or whole mesh topologies. |
| [Testing Mesh](testing-mesh.md) | Run a three-tier mesh and probe routing, delivery, and relay loss. |

---

## Which layer are you extending?

HiveMind is plugins all the way down. Match what you're building to its plugin family:

| You want to add… | Plugin family | Start at |
|---|---|---|
| Another way bytes travel (e.g. a custom socket) | Network protocol | [Writing Plugins](writing-plugins.md) |
| Another AI backend that answers requests | Agent protocol | [Writing Plugins](writing-plugins.md) · [Plugin Architecture](../concepts/plugins.md) |
| Another place to store client credentials | Database | [Writing Plugins](writing-plugins.md) |
| Another rule for who may do what | Policy | [Security & Permissions](../concepts/security.md) |
| A handler for raw audio/binary streams | Binary protocol | [Writing Plugins](writing-plugins.md#3-binary-data-handler) · [Audio Binary Protocol](../server/audio-binary-protocol.md) (a ready-made audio plugin) |

For the concepts behind these families, read [Plugin Architecture](../concepts/plugins.md) first.

[`hivemind-plugin-manager`](https://github.com/JarbasHiveMind/hivemind-plugin-manager)
defines the base classes and factories of the five families. The Python client library is in
the [`hivemind-websocket-client`](https://github.com/JarbasHiveMind/hivemind-websocket-client)
repository. The test library is [`hivescope`](https://github.com/JarbasHiveMind/hivescope).
[Message Types](../reference/message-types.md) lists the types that clients and plugins handle.

---

**Next:** [Client Library](client-library.md) — the fastest way to talk to a hive from code.
