# Core Concepts

<!-- agent-hint
covers: The index of the Core Concepts pages and a one-paragraph model of hivemind-core, satellites, transports and the mesh.
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-websocket-protocol:pyproject.toml, JarbasHiveMind/hivemind-http-protocol:pyproject.toml, JarbasHiveMind/hivemind-mqtt-protocol:pyproject.toml
generated: no
verify: mkdocs build --strict
see: mesh.md
-->

You can run HiveMind without ever reading this section — the [Quick Start](../quickstart.md)
gets you talking to a satellite in ten minutes flat. But at some point you'll wonder
*why* your agent ignores a new device until you allow it, or *how* a question finds its
way to the right server, or *what* actually crosses the wire. This is where those
answers live: the ideas behind the mesh, not the commands to run it. Skim it once and
every other page clicks into place.

!!! tip "New here? Read these two first"
    Start with **[Mesh Topology](mesh.md)** (what the pieces are) and
    **[Security & Permissions](security.md)** (how devices trust each other). The rest
    you can read on demand.

## What's in this section

| Page | What it answers | For |
|---|---|---|
| [Mesh Topology](mesh.md) | What are [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) instances and satellites? How do messages travel up and down the mesh? | Everyone |
| [Nested Hives](nested-hives.md) | How does one hivemind-core connect to another, and what may each connection do? | Multi-server setups |
| [Protocol & Message Types](protocol.md) | What does HiveMind actually send over the wire, and in which direction? | Curious users · developers |
| [Security & Permissions](security.md) | How are connections encrypted, and how do you control what each device may do? | Everyone running hivemind-core |
| [Database Backends](databases.md) | Where are client credentials stored? SQLite, JSON, or Redis? | Operators |
| [Auto Discovery](discovery.md) | How do satellites find hivemind-core automatically on a local network? | Everyone |
| [Plugin Architecture](plugins.md) | The five plugin families that make every layer swappable. | Developers · advanced operators |

---

## The one-paragraph version

**hivemind-core** is the server. It connects devices to an agent, which is a set of
[OVOS](https://openvoiceos.github.io/beta-technical-manual/) skills, an LLM, or another AI backend.
[**Satellites**](../satellites/index.md) are the lightweight devices you talk to — a microphone, a browser tab, a terminal.
They connect to hivemind-core over an **encrypted, permissioned protocol** that is agnostic
to both the transport (WebSocket, HTTP, MQTT…) and the payload (OVOS messages by
default). hivemind-core instances can connect to other instances, forming a [**mesh** of nested hives](nested-hives.md).
A **query** that one instance cannot answer goes up to its parent. Announcements **broadcast** downward.
Every other page in this manual is a detail of this paragraph.

---

**Next:** [Mesh Topology](mesh.md)
