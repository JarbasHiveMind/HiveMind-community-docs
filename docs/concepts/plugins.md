# Plugin Architecture

<!-- agent-hint
covers: The five plugin families of hivemind-core, the plugins of each family, their selection in server.json and plugin discovery.
source: JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/__init__.py, JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/tui.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py
generated: no
verify: mkdocs build --strict
see: ../developers/writing-plugins.md
-->

hivemind-core is less a monolith than a socket board. Almost nothing about it is
welded in place: the way it talks to devices, which AI actually answers a question, how
it deals with raw audio, where it files the guest list, and how it decides what each
device may do — every one of those is a part you can pull out and replace. Want the LLM
brain instead of the skills brain? Swap one part; the satellites never notice. Want to
store credentials in Redis instead of a file? Swap another. Five families of parts,
one board they all plug into, and a manager that snaps the right ones in at startup.

!!! abstract "In a nutshell"
    - Five families of swappable parts: **network protocol** (how bytes arrive), **agent protocol** (who answers), **binary data handler** (raw audio), **database** (the guest list), and **policy** (who may do what).
    - Out of the box you get the WebSocket transport, the OVOS brain, a SQLite guest list, and the OVOS permission policy. No audio handler loads until you ask for one.
    - You wire the parts together in `~/.config/hivemind-core/server.json`. Heads-up: the name you `pip install` isn't always the name you write in config — the package and the plugin can differ.

```mermaid
flowchart LR
    S[Satellite] <--> N["Network protocol<br/>carries the messages"]
    N --> C{hivemind-core}
    C --> D["Database<br/>stores clients and permissions"]
    C -->|bus messages| P["Policy chain<br/>admits or denies"]
    C -->|binary data| P
    P -->|bus messages| A["Agent protocol<br/>answers"]
    P -->|binary data| B["Binary data handler<br/>processes audio and files"]
```

## Plugin categories

Five families, five jobs. The tables below list what's available in each — but as you read
them, the useful question isn't "what are all these?" so much as "which one would I swap to
change *this*?" Each family answers exactly one such question.

Details for each family are in [Transports](../server/transports.md), [OVOS server](../server/ovos-server.md),
[Persona server](../server/persona-server.md), [A2A server](../server/a2a-server.md),
[Audio binary protocol](../server/audio-binary-protocol.md), [Database backends](databases.md)
and [How the policy chain works](security.md#how-the-policy-chain-works).

### Network protocol plugins

**The question they answer: how do bytes get in and out?** These control how HiveMind
listens for and connects to satellites.

| Plugin | Transport | Default port | Status |
|---|---|---|---|
| [`hivemind-websocket-plugin`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol) | WebSocket (ws:// / wss://) | 5678 | default (PyPI `hivemind-websocket-protocol`) |
| [`hivemind-http-plugin`](https://github.com/JarbasHiveMind/hivemind-http-protocol) | HTTP (polling) | 5679 | optional (PyPI `hivemind-http-protocol`) |
| [`hivemind-mqtt-plugin`](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol) | MQTT (broker) | 1883 | alpha (PyPI `hivemind-mqtt-protocol`) |
| [`hivemind-usenet-wormhole`](https://github.com/JarbasHiveMind/hivemind-usenet) | Usenet store-and-forward | none | experimental |
| [`hivemind-email-wormhole`](https://github.com/JarbasHiveMind/hivemind-email) | Email (SMTP/IMAP) store-and-forward | none | alpha (PyPI `hivemind-email`, Python 3.12 or older) |

hivemind-core installs only the WebSocket transport. When `server.json` does not exist,
`hivemind-core listen` writes it, with a block for the WebSocket transport and for the HTTP
transport if each is installed. For any other transport, add its block yourself. To add HTTP
later, run `pip install --pre hivemind-http-protocol` and add the `hivemind-http-plugin`
block. Without `--pre`, pip installs a release that does not work with hivemind-core.

The MQTT plugin (package `hivemind-mqtt-protocol`) is published as an alpha and ships the
server-side transport only. No HiveMind client library connects over MQTT: a satellite must
implement the
[MQTT topic layout](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol#satellite-side)
itself.

The Usenet wormhole (package `hivemind-usenet`, Python 3.12 or older) is an experimental
transport, not a real-time channel. The Usenet and email wormholes do not work with
hivemind-core: they cannot complete the handshake
([hivemind-usenet#19](https://github.com/JarbasHiveMind/hivemind-usenet/issues/19),
[hivemind-email#23](https://github.com/JarbasHiveMind/hivemind-email/issues/23)).

### Agent protocol plugins

**The question they answer: who actually thinks?** This is the one swap that changes what
your assistant *is* — skills, an LLM, or someone else's agent — while the satellites never
notice.

| Plugin | Back-end |
|---|---|
| [`hivemind-ovos-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin) | OpenVoiceOS (default) |
| [`hivemind-persona-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin) | ovos-persona / LLM solvers |
| [`hivemind-a2a-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin) | Google A2A agents (bridges the hive to A2A) |

The OpenVoiceOS manual describes
[HiveMind with OpenVoiceOS agents](https://openvoiceos.github.io/beta-technical-manual/hivemind-agents/)
and [personas](https://openvoiceos.github.io/beta-technical-manual/personas/).

### Binary data handler plugins

**The question they answer: what happens to raw audio?** This is the ear on the server —
the piece a thin satellite leans on to have its speech transcribed.

| Plugin | Function |
|---|---|
| [`hivemind-audio-binary-protocol-plugin`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) | Server-side wakeword, STT, VAD, TTS for mic-satellite and voice-relay |
| [`hivemind-wyoming-binary-protocol-plugin`](https://github.com/JarbasHiveMind/hivemind-wyoming-binary-protocol) | STT and TTS on Wyoming servers, for example those of Home Assistant. No server-side wake word and no VAD model (PyPI `hivemind-wyoming-binary-protocol`) |

No binary plugin is loaded by default. Install and configure one when you need server-side audio processing.
hivemind-core loads one binary protocol plugin. To install the Wyoming plugin, run
`pip install --pre hivemind-wyoming-binary-protocol`.

### Database plugins

**The question they answer: where does the guest list live?** A file for one server, Redis
when several share it.

| Plugin | Backend |
|---|---|
| [`hivemind-sqlite-db-plugin`](https://github.com/JarbasHiveMind/hivemind-sqlite-database) | SQLite (default for new installs) |
| [`hivemind-json-db-plugin`](https://github.com/JarbasHiveMind/hivemind-json-db-plugin) | JSON file |
| [`hivemind-redis-db-plugin`](https://github.com/JarbasHiveMind/hivemind-redis-database) | Redis (from the `hivemind-redis-database` package) |

### Policy plugins

**The question they answer: who's allowed to do what?** Admission control — the gate every
message passes before it reaches the agent. Policy plugins are loaded as an ordered **chain** (group `hivemind.policy`). The chain is consulted for every message that goes to the agent of this node: `BUS`, binary, and the utterance in a `QUERY` or `CASCADE`. Relayed `PROPAGATE`, `ESCALATE` and `BROADCAST` frames do not pass the chain. Flags on the client record control those.

Configure policies only in the `policy.chain` list. The `policy` block has no single `module` selector. Each entry of the chain names one plugin in its `module` key. An entry can also have a `config` key and an `optional` flag.

| Plugin | Function |
|---|---|
| [`hivemind-ovos-agent-policy`](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin) | Per-client skill/intent blacklists for the OVOS agent (default) |

The built-in `allowed_types` ACL (`MessageTypeACLPolicy`) and `DefaultSessionPolicy` are always force-prepended to the chain and cannot be removed. See [Security — How the policy chain works](security.md#how-the-policy-chain-works) and [Writing Plugins — Policy plugins](../developers/writing-plugins.md#5-policy).

---

## Configuration

All five families meet in one place: `server.json`. Reading the default file is the
fastest way to see how the parts name each other — every `module` key is one part snapping
into its socket, except `network_protocol`: since more than one transport can be active at
once, it has no single `module` selector, and each enabled plugin instead appears directly
as a key of the block:

```json
{
  "agent_protocol": {
    "module": "hivemind-ovos-agent-plugin",
    "hivemind-ovos-agent-plugin": {
      "host": "127.0.0.1",
      "port": 8181
    }
  },
  "binary_protocol": {
    "module": null
  },
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "0.0.0.0",
      "port": 5678
    }
  },
  "policy": {
    "chain": [
      {"module": "hivemind-ovos-agent-policy"}
    ]
  },
  "database": {
    "module": "hivemind-sqlite-db-plugin",
    "hivemind-sqlite-db-plugin": {
      "name": "clients",
      "subfolder": "hivemind-core"
    }
  }
}
```

For each `server.json` key, see [Configuration](../reference/config.md).

---

## Installing plugins

Plugins are installed as Python packages via pip:

```bash
pip install --pre hivemind-audio-binary-protocol
pip install --pre hivemind-redis-database
```

After installation, update `server.json` to reference the new plugin (entry-point) name — note that the installed package name may differ from the plugin name used in config (e.g. the `hivemind-redis-database` package provides the `hivemind-redis-db-plugin` plugin, and `hivemind-audio-binary-protocol` provides `hivemind-audio-binary-protocol-plugin`).

---

## Developing plugins

To list the installed plugins of one family from a shell, run `hpm list database`. The family is
`network`, `agent`, `binary` or `database`.

Use the [`hivemind-plugin-manager`](https://github.com/JarbasHiveMind/hivemind-plugin-manager) package to discover and instantiate plugins programmatically:

```python
from hivemind_plugin_manager import find_plugins, HiveMindPluginTypes

# Discover all installed database plugins
print(find_plugins(HiveMindPluginTypes.DATABASE))

# Discover all installed agent protocol plugins
print(find_plugins(HiveMindPluginTypes.AGENT_PROTOCOL))
```

Factory classes handle instantiation:

```python
from hivemind_plugin_manager import DatabaseFactory, AgentProtocolFactory

db = DatabaseFactory.create("hivemind-redis-db-plugin",
                            password="secret", host="localhost", port=6379)

agent = AgentProtocolFactory.create("hivemind-ovos-agent-plugin")
```

To author your own plugin, see [Writing Plugins](../developers/writing-plugins.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_plugin_manager/__init__.py`](https://github.com/JarbasHiveMind/hivemind-plugin-manager/blob/HEAD/hivemind_plugin_manager/__init__.py) — `HiveMindPluginTypes` (the five families: database, network, agent, binary, policy)
- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — default `server.json` wiring, including the `policy.chain` block
