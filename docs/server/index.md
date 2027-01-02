# hivemind-core Server
<!-- agent-hint
covers: The overview of the server section, the choice of agent plugin and the path of a request through hivemind-core.
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-ovos-agent-plugin:pyproject.toml, JarbasHiveMind/hivemind-persona-agent-plugin:pyproject.toml, JarbasHiveMind/hivemind-a2a-agent-plugin:pyproject.toml, JarbasHiveMind/hivemind-admin-panel:hivemind_admin_panel/__main__.py
generated: no
verify: mkdocs build --strict
see: ../concepts/plugins.md
-->

A HiveMind starts with one server: the machine in the closet, on the desk, in the
container. That server runs [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core).
hivemind-core accepts every satellite's connection, decides which AI actually answers,
and holds the line on who's allowed to do what. The satellites are interchangeable; this
is the piece that makes them a hive. A larger mesh has more than one server, because a
hivemind-core can also connect [upstream to another one](../concepts/nested-hives.md).
This section is for whoever **runs** a server.

!!! tip "Which server do I want?"
    A server's "personality" is set by one choice: **which agent plugin answers
    requests**. Pick by what you want the assistant to *be*:

    - **A full voice assistant with [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) skills** → [OVOS Skills Server](ovos-server.md)
    - **A chatbot / LLM** (no skills needed) → [Persona Server](persona-server.md)
    - **An external AI agent** (A2A protocol) → [A2A Server](a2a-server.md)

    You make this choice with the `agent_protocol.module` key of
    [`server.json`](../reference/config.md), in `~/.config/hivemind-core/`. The values are
    [`hivemind-ovos-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin)
    (default),
    [`hivemind-persona-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin)
    and
    [`hivemind-a2a-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin).

    Not sure, or want the easy path? The [Admin Panel](admin-panel.md)
    ([`hivemind-admin-panel`](https://github.com/JarbasHiveMind/hivemind-admin-panel)) is a web UI that
    launches a `hivemind-core` instance **and** lets you administer it from the browser — one command.

---

## What's in this section

| Page | What it covers |
|---|---|
| [Admin Panel](admin-panel.md) | A web UI that launches a `hivemind-core` instance and administers it — the easiest way to run one. |
| [OVOS Skills Server](ovos-server.md) | The default setup: sends satellite requests to OpenVoiceOS skills. For STT and TTS in hivemind-core, add the [Audio Binary Protocol](audio-binary-protocol.md) plugin. |
| [Persona Server (LLM)](persona-server.md) | Serve an LLM/chatbot persona — no `ovos-core` required. |
| [A2A Server (Agents)](a2a-server.md) | Bridge to any agent speaking the open Agent-to-Agent (A2A) protocol. |
| [Transports](transports.md) | How bytes travel: WebSocket (reference), HTTP, MQTT, Usenet, email. |
| [Audio Binary Protocol](audio-binary-protocol.md) | How raw audio (wake word, STT, TTS streams) travels to/from thin satellites. |
| [Docker Deployment](docker.md) | Run `hivemind-core` in a container, from public images. |
| [Operations](operations.md) | Day-2 concerns: TLS, reverse proxy, systemd, connection errors, satellites that return, multiple instances, health checks. |

---

## How a request flows through hivemind-core

Whichever flavour you pick, every question a satellite asks takes the same short journey
through the server. Follow one utterance left to right:

```
satellite ──▶ transport plugin ──▶ permission check ──▶ agent plugin ──▶ AI backend
 (mic, CLI)    (WebSocket/HTTP…)     (allowed? )         (OVOS/LLM/A2A)   (skills/LLM)
```

Three checkpoints, three questions: the **transport** decides *how* the bytes arrive, the
**permission check** decides *whether* the message is allowed through, and the **agent
plugin** decides *who answers* it. The transport and the agent are swappable parts, not
fixed wiring. You can add policies to the permission check, but its message type whitelist
always runs. [Plugin Architecture](../concepts/plugins.md) tells the whole story.

A [mic satellite](../satellites/mic-satellite.md) sends raw audio, not text. The
permission check refuses audio from a client that has no
[allowed message type](../concepts/security.md#permissions). The
[audio binary protocol](audio-binary-protocol.md) plugin
([`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol))
listens for the wake word and transcribes the speech. The resulting utterance then passes
the same permission check as typed text.

---

**Next:** [OVOS Skills Server](ovos-server.md) · or [Quick Start](../quickstart.md) to stand one up now.
