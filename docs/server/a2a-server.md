# A2A Server
<!-- agent-hint
covers: hivemind-a2a-agent-plugin as the agent of hivemind-core, with install, settings, question paths, conversation memory and client permissions.
source: JarbasHiveMind/hivemind-a2a-agent-plugin:hivemind_a2a_agent_plugin/__init__.py, JarbasHiveMind/hivemind-a2a-agent-plugin:hivemind_a2a_agent_plugin/_client.py, JarbasHiveMind/hivemind-a2a-agent-plugin:pyproject.toml, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py
generated: no
verify: mkdocs build --strict
see: persona-server.md
-->

Maybe you've already built an agent — a LangChain pipeline, a Google ADK bot, a CrewAI
crew, a hand-rolled FastAPI service — and you'd rather your satellites talk to *that*
than to OVOS skills. The A2A server is the bridge.
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) forwards each question
to your external agent over the open **Agent-to-Agent** protocol and streams the
answer back to whoever asked. Your agent stays where it lives and keeps its own memory;
the hive just becomes a spread of microphones and screens in front of it.

!!! abstract "In a nutshell"
    - Swaps the `agent_protocol` for [`hivemind-a2a-agent-plugin`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin), forwarding every query to any A2A-compliant server.
    - Only `agent_url` is required; `auth_header`, `timeout`, and `streaming` are optional.
    - The `BUS` utterances of one session share the A2A `contextId` that the agent assigns, so the agent remembers the conversation. Each `QUERY` or `CASCADE` starts a separate conversation.

[A2A](https://a2a-protocol.org/latest/specification/) is an open protocol for agent
interoperability. It is a Linux Foundation project that Google contributed. An A2A server
publishes an **agent card** at `GET /.well-known/agent-card.json` that describes its skills and
service URL. It accepts
messages through a blocking `SendMessage` or a streaming `SendStreamingMessage` call. The
plugin uses A2A 1.0 and also reaches A2A 0.3 servers. Any compliant A2A backend (LangChain agents, Google ADK,
CrewAI, a custom FastAPI service, …) works behind this plugin.

Text clients and satellites such as [HiveMind-cli](../satellites/cli.md) and
[HiveMind-voice-sat](../satellites/voice-sat.md), and the [bridges](../integrations/index.md),
work against an A2A server. The A2A plugin is a text/query agent and does no audio processing
of its own. A [voice relay](../satellites/voice-relay.md) or a
[mic satellite](../satellites/mic-satellite.md) sends audio. It also needs the
[audio binary protocol](audio-binary-protocol.md) on this server.

---

## Install

```bash
pip install --pre hivemind-core "hivemind-a2a-agent-plugin>=0.1.6a1"
```

The plugin registers itself under the `hivemind.agent.protocol` entry-point group, so
`hivemind-core` discovers it automatically once installed.

You also need a running A2A server to point it at. Any compliant A2A server works; the
plugin only owns the outbound HTTP connection to it.

To use an [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) persona as that
agent, see
[Talk to an OVOS Persona over A2A](https://openvoiceos.github.io/beta-technical-manual/ai-agent-a2a-server/).

---

## Configure hivemind-core

Point the `agent_protocol` block in `~/.config/hivemind-core/server.json` at the A2A
plugin and give it the URL of your A2A server. If the file does not exist, create it with this
content. The server uses its default for each key that the file does not have:

```json
{
  "agent_protocol": {
    "module": "hivemind-a2a-agent-plugin",
    "hivemind-a2a-agent-plugin": {
      "agent_url": "http://localhost:9999",
      "auth_header": "Bearer secret",
      "timeout": 60,
      "streaming": false
    }
  },
  "policy": {
    "chain": []
  }
}
```

The empty `policy.chain` drops the OVOS policy plugin, which is only for an OVOS agent. The
built-in message type whitelist still applies.

In practice you set one plugin key and ignore the rest: point `agent_url` at your agent and
you're done. The others are there for when you need auth, a longer timeout, or streaming:

| Key           | Default | Description                                              |
|---------------|---------|----------------------------------------------------------|
| `agent_url`   | —       | **Required.** Root URL of the A2A server.                |
| `auth_header` | —       | Optional `Authorization` header value (e.g. `Bearer …`). |
| `timeout`     | `60.0`  | HTTP timeout in seconds.                                 |
| `streaming`   | `false` | Use `SendStreamingMessage` when `true`.                  |

With `streaming` left at `false`, the plugin sends a blocking `SendMessage` and returns the
final text. Set it to `true` to use `SendStreamingMessage` and stream chunks back to the
satellite as the agent produces them, provided the A2A server advertises streaming.

If `agent_url` is missing, the plugin logs a warning at startup and answers every query
with an error string instead of contacting a server. The plugin never silences errors:
if the A2A server is unreachable, returns an empty response, or returns a JSON-RPC error
object, a human-readable error string is sent back so the satellite always gets a reply.

The plugin answers two kinds of question:

- A `BUS` utterance (`recognizer_loop:utterance` or `ovos.utterance.handle`), which text
  clients and voice satellites send. The answer goes back to the same client as `speak`
  messages, then `ovos.utterance.handled`. The utterances of one session share one A2A
  conversation. The agent assigns a `contextId` to the first one, and the plugin sends it
  with each later one. When the agent asks a question back, the next utterance of the
  session continues that task.
- A `QUERY` or a `CASCADE`. `hivemind-core` passes no session id to the plugin, so each one
  starts a separate A2A conversation. When the agent asks a question back, the next `QUERY`
  does not continue that task.

The conversation text stays on the A2A server. The plugin keeps the session-to-`contextId`
map in memory, for up to 1024 sessions, and a restart clears it.

??? note "Advanced: configuring from the OVOS global config"
    The same four keys can also be supplied through the OVOS global configuration
    under `hivemind` → `a2a_agent` in `mycroft.conf`, instead of the plugin settings
    block in `server.json`. `agent_protocol.module` in `server.json` must still be
    `hivemind-a2a-agent-plugin`. Without it, `hivemind-core` runs its default agent,
    `hivemind-ovos-agent-plugin`. `auth_header`, `timeout` and `streaming` are optional:

    ```json
    {
      "hivemind": {
        "a2a_agent": {
          "agent_url": "http://localhost:9999",
          "auth_header": "Bearer secret",
          "timeout": 60,
          "streaming": false
        }
      }
    }
    ```

    When both are present, explicit values passed in the `agent_protocol` block win
    over the OVOS-config fallback.

---

## Start the server

```bash
hivemind-core listen
```

Satellites connecting to this server receive answers from the A2A agent. The answer streams
chunk by chunk when `streaming` is enabled, or arrives as a single response otherwise.

---

## Managing clients

A client that you add has an empty message type whitelist. The server denies each of its
questions until you allow the types that it sends. An audio satellite needs more types,
which its page lists. See the [CLI reference](../reference/cli.md).

Client management is the normal `hivemind-core` CLI. There is no separate A2A command.
Node IDs are **positional**:

```bash
# Add a client. The command prints the Node ID, the access key and the password.
hivemind-core add-client --name "my-client"

# Allow the utterance types that the client sends (here for Node ID 1)
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance 1

# List clients
hivemind-core list-clients

# Remove client with node ID 2
hivemind-core delete-client 2
```

See [OVOS Skills Server](ovos-server.md#managing-clients) for the full client workflow.

---

## Next

- [Operations](operations.md) — TLS, reverse proxy, systemd, observability, and scaling.
- [Persona Server](persona-server.md) — answer queries from a local LLM / solver chain instead
  of an external A2A server.
- [Database Backends](../concepts/databases.md) — where client and permission state lives.

---

## Source

Validated against the HiveMind source:

- [`hivemind_a2a_agent_plugin/__init__.py`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin/blob/HEAD/hivemind_a2a_agent_plugin/__init__.py): the `agent_url` / `auth_header` / `timeout` / `streaming` keys, the OVOS-config fallback, and the `BUS` and `QUERY` answer paths
- [`hivemind_a2a_agent_plugin/_client.py`](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin/blob/HEAD/hivemind_a2a_agent_plugin/_client.py): the `a2a-sdk` client, the session id → A2A `contextId` mapping, its `SendMessage` / `SendStreamingMessage` calls and error handling
