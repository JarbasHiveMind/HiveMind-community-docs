# Persona Server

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

Satellites built for `hivemind-core` (text-based ones like HiveMind-cli, voice-sat, or
bridges) work against a persona server. The persona plugin is a text/query agent and does no
audio processing of its own.

---

## Install

```bash
pip install --pre hivemind-core "hivemind-persona-agent-plugin>=0.0.6a1" ovos-persona
```

A persona needs at least one solver plugin to call. `ovos-persona` already installs
`ovos-openai-plugin`, which provides the `ovos-chat-openai-plugin` solver for
OpenAI-compatible backends (OpenAI, LocalAI, Ollama, vLLM, …). Install any other solver
plugin yourself.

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

`solvers` is a flat list of plugin module names, in load order. Each named plugin's own
config is a sibling key at the top level of the document, not nested inside the list — a
solver entry written as a nested object instead of a plain string crashes on load.

---

## Configure hivemind-core

Point the `agent_protocol` block in `~/.config/hivemind-core/server.json` at the
persona plugin, and give it the persona to run:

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

Satellites connecting to this server now receive answers streamed from the persona,
sentence by sentence.

---

## Managing clients

Client management is the normal `hivemind-core` CLI — there is no separate persona
command. Node IDs are **positional**:

```bash
# Add a new client
hivemind-core add-client --name "my-client"

# List clients
hivemind-core list-clients

# Remove client with node ID 2
hivemind-core delete-client 2
```

See [OVOS Skills Server](ovos-server.md#managing-clients) for the full client workflow.

---

## Solver plugins

Any question solver, chat or retrieval plugin that `ovos-persona` finds can back the persona, whatever its name. Common ones:

- `ovos-chat-openai-plugin` — OpenAI or any OpenAI-compatible API (LocalAI, Ollama,
  vLLM, …), from the `ovos-openai-plugin` package that `ovos-persona` installs.
- `ovos-solver-failure-plugin` — always returns a fallback response (useful for
  testing).

---

## Example personas

The persona file is where you decide *who* your assistant talks to. Swapping from a cloud
model to one running on your own machine is a one-line change — the `api_url`. Two ends of
that spectrum:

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
