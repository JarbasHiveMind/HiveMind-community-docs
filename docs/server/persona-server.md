# Persona Server
<!-- agent-hint
covers: a hivemind-core server that answers from an ovos-persona through hivemind-persona-agent-plugin
source: JarbasHiveMind/hivemind-persona-agent-plugin:hivemind_persona_agent_plugin/__init__.py, OpenVoiceOS/ovos-persona:ovos_persona/__init__.py, OpenVoiceOS/ovos-persona:ovos_persona/solvers.py, OpenVoiceOS/ovos-persona:ovos_persona/memory.py, OpenVoiceOS/ovos-openai-plugin:ovos_openai_plugin/api.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py
generated: no
verify: mkdocs build --strict
see: ovos-server.md
-->

Sometimes you don't want timers and weather skills — you just want to *talk to
something*. A persona server is the simplest hive there is: swap the skills brain for an
LLM with a personality, and every satellite becomes a way to chat with it. No
`ovos-core`, no messagebus, no skill stack to stand up — just hivemind-core, a persona,
and whatever language model you point it at (OpenAI, a local Ollama, anything
OpenAI-shaped). Answers stream back sentence by sentence, so the satellite can start
speaking before the model has finished thinking.

!!! abstract "In a nutshell"
    - Swaps the `agent_protocol` for `hivemind-persona-agent-plugin`, so `hivemind-core` answers from an LLM / solver chain instead of skills.
    - A persona is just a JSON document naming the solver plugins (e.g. `ovos-chat-openai-plugin`) and their config.
    - Text satellites and bridges work against it. A persona serves words, and on its own it processes no audio.

Satellites that send text work against a persona server, for example
[HiveMind-cli](../satellites/cli.md), the [Voice Satellite](../satellites/voice-sat.md) and the
[bridges](../integrations/index.md).

The persona plugin is a text/query agent and does no audio processing of its own. For a
satellite that sends audio, see [Audio Binary Protocol](audio-binary-protocol.md).

---

## Install

The server needs Python 3.11 or later.

```bash
pip install --pre hivemind-core "hivemind-persona-agent-plugin>=0.0.6a1" ovos-persona
```

The `--pre` flag is required, because the releases that this page describes are prereleases.

A persona needs at least one solver plugin to call. `ovos-persona` installs two of them:

- [`ovos-openai-plugin`](https://github.com/OpenVoiceOS/ovos-openai-plugin) provides the
  `ovos-chat-openai-plugin` solver for OpenAI-compatible backends (OpenAI, LocalAI, Ollama,
  vLLM, …).
- [`ovos-solver-failure-plugin`](https://github.com/OpenVoiceOS/ovos-solver-failure-plugin)
  answers each question with a fixed sentence that reports a missing brain, for example
  "404 brain not found". When the plugin has no sentences for the language of the question
  or for a close match, the answer is "404".

Install any other solver plugin yourself.

To test the server without a model, use this persona file:

```json
{"name": "MyAssistant", "solvers": ["ovos-solver-failure-plugin"]}
```

---

## Configure the persona

A persona is just a small JSON file — a name and a list of "solvers," where a solver is
whatever actually produces the answer (usually an LLM). Here's the whole thing for an
OpenAI-compatible backend; save it somewhere like `~/.config/ovos_persona/persona.json`:

```json
{
  "name": "MyAssistant",
  "solvers": ["ovos-chat-openai-plugin"],
  "ovos-chat-openai-plugin": {
    "api_url": "http://localhost:8000/v1",
    "key": "your-api-key",
    "model": "local-model",
    "system_prompt": "You are a helpful, concise assistant."
  }
}
```

`solvers` is a flat list of plugin names (entry point names). The persona tries the plugins in
list order, and the first one that returns an answer wins. `ovos-persona` also accepts this
list under the key `handlers`. If the file has both keys, it uses `handlers`.

Each named plugin's own config is a sibling key at the top level of the document, not nested inside the
list. A solver entry written as a nested object instead of a plain string crashes on load.

The OpenVoiceOS technical manual describes the persona format and engines in
[AI Agents & Personas](https://openvoiceos.github.io/beta-technical-manual/personas/). It
describes the HiveMind agent choices in
[HiveMind agents](https://openvoiceos.github.io/beta-technical-manual/hivemind-agents/). Its
[OVOS Persona Server](https://openvoiceos.github.io/beta-technical-manual/persona-server/) is
a different program, which serves a persona over HTTP APIs.

### Conversation memory

The persona keeps the history of each satellite session, so a follow-up question sees the
earlier turns. This applies to the utterances that text clients and voice satellites send. A
`QUERY` or a `CASCADE` carries no session to the persona, which answers each one on its own.

The default memory plugin is `ovos-agents-short-term-memory-plugin`, which
`ovos-persona` includes. It keeps the last 5 messages of a session in RAM, and questions and
answers both count. A restart of `hivemind-core` clears them.

To keep more messages, add this top-level key to the persona file:

```json
{
  "ovos-agents-short-term-memory-plugin": {"max_history": 10}
}
```

To turn memory off, set `"memory_module": null` in the persona file.

---

## Configure hivemind-core

Point the `agent_protocol` block in `~/.config/hivemind-core/server.json` (see
[Configuration](../reference/config.md)) at the persona plugin, and give it the persona to run.
If the file does not exist, create it with this content. The server uses its default for each
key that the file does not have:

```json
{
  "agent_protocol": {
    "module": "hivemind-persona-agent-plugin",
    "hivemind-persona-agent-plugin": {
      "persona": "~/.config/ovos_persona/persona.json"
    }
  },
  "policy": {
    "chain": []
  }
}
```

The empty `policy.chain` drops the OVOS policy plugin, which is only for an OVOS agent. The
built-in message type whitelist still applies.

`persona` may be either a path to a persona JSON file (`~` is expanded) or an inline
persona config dict. The file is read once at startup; restart `hivemind-core` to pick
up edits.

---

## Start the server

```bash
hivemind-core listen
```

Before a satellite gets an answer, add it and grant it the utterance types. `add-client`
creates a client with an empty whitelist, and `hivemind-core` denies each message that the
client sends to the agent:

```bash
hivemind-core add-client --name "my-client"
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance 1
```

Replace `1` with the Node ID that `add-client` prints. Give the satellite the access key and
the password that `add-client` prints.

With `ovos-chat-openai-plugin`, the persona streams its answer sentence by sentence, as one
`speak` message for each sentence. A solver plugin that does not stream sentences can send a
longer text in one `speak` message. After the answer, the server sends
`ovos.utterance.handled`.

If the satellite answers "The persona could not answer.", no solver returned text. Look for
the error in the `hivemind-core` log, for example `Persona handler ... failed`. Then check
`api_url`, `key` and `model` in the persona file.

---

## Managing clients

Client management is the normal `hivemind-core` CLI — there is no separate persona
command. Node IDs are **positional**:

```bash
# Add a client (then grant it the utterance types, as shown above)
hivemind-core add-client --name "my-client"

# List clients
hivemind-core list-clients

# Remove client with node ID 2
hivemind-core delete-client 2
```

See the [CLI Reference](../reference/cli.md#add-client) for `add-client` and the permission
commands.

---

## Solver plugins

Any question solver, chat or retrieval plugin that `ovos-persona` finds can back the persona, whatever its name. Common ones:

- `ovos-chat-openai-plugin` — OpenAI or any OpenAI-compatible API (LocalAI, Ollama,
  vLLM, …), from the `ovos-openai-plugin` package that `ovos-persona` installs.
- `ovos-solver-failure-plugin` — always returns a fallback response (useful for
  testing).

---

## Example personas

The persona file is where you decide *who* your assistant talks to. To change from a cloud
model to one running on your own machine, change `api_url` and `model`, and set the `key`
that the server expects. Two ends of that spectrum:

**Local LLM via LocalAI / Ollama** (same OpenAI solver, pointed at a local `api_url`):

```json
{
  "name": "LocalAssistant",
  "solvers": ["ovos-chat-openai-plugin"],
  "ovos-chat-openai-plugin": {
    "api_url": "http://127.0.0.1:11434/v1",
    "key": "ollama",
    "model": "llama3",
    "system_prompt": "You are a concise and accurate assistant."
  }
}
```

**OpenAI / ChatGPT:**

```json
{
  "name": "ChatGPT",
  "solvers": ["ovos-chat-openai-plugin"],
  "ovos-chat-openai-plugin": {
    "api_url": "https://api.openai.com/v1",
    "key": "<your_openai_key>",
    "model": "gpt-4o-mini",
    "system_prompt": "You are helpful, creative, clever, and very friendly."
  }
}
```

---

## Source

Validated against the HiveMind source:

- [`hivemind_persona_agent_plugin/__init__.py`](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin/blob/HEAD/hivemind_persona_agent_plugin/__init__.py) — the `persona` config key (path or inline dict, read once at startup) and sentence-by-sentence streaming
- [`ovos-persona`](https://github.com/OpenVoiceOS/ovos-persona) — the persona document format and the solver chain it runs
- [`hivemind-core`](https://github.com/JarbasHiveMind/HiveMind-core): the server and its client commands
- [`ovos-openai-plugin`](https://github.com/OpenVoiceOS/ovos-openai-plugin): the `ovos-chat-openai-plugin` solver and its other config keys
- [`ovos-solver-failure-plugin`](https://github.com/OpenVoiceOS/ovos-solver-failure-plugin): the test solver
