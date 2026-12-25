# Writing Plugins

<!-- agent-hint
covers: How to write the five HiveMind plugin families and enable them in server.json.
source: JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/protocols.py, JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/database.py, JarbasHiveMind/hivemind-plugin-manager:hivemind_plugin_manager/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py
generated: no
verify: mkdocs build --strict
see: ../concepts/plugins.md
-->

Every part of [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) that you might want to change is a plugin, and writing one is
smaller than you'd expect. Want a new way for bytes to arrive, a new brain to answer
questions, a new place to keep the guest list, a new rule about who may do what? You
don't fork the server — you subclass one base class, implement a handful of methods, and
register it under an entry point. The plugin manager finds it at startup and snaps it
into place. This is the builder's-side companion to the operator view in
[Plugin Architecture](../concepts/plugins.md).

!!! abstract "In a nutshell"
    - Five plugin families cover the HiveMind extension points: network protocol, agent protocol, binary data handler, database, and policy.
    - To rewrite utterances or answers, hivemind-core also loads OpenVoiceOS [transformer plugins](https://openvoiceos.github.io/beta-technical-manual/transformer-plugins/) from `server.json`. `utterance_transformers` and `metadata_transformers` change what a client sends. `dialog_transformers` rewrite the answers to `QUERY` and `CASCADE`.
    - Authoring a plugin is two steps: subclass the family's base class and implement its contract, then register the class under the family's entry-point group.
    - The network, agent, binary and policy bases derive from a shared `_SubProtocol` dataclass, so those plugins receive `config`, `hm_protocol`, `identity`, `database`, `clients`, and `callbacks` for free. A database plugin derives from `AbstractDB` and gets only the settings of its `database` block.

!!! note "Only configuring existing plugins?"
    To select and configure installed plugins rather than author a new one, see [Plugin Architecture](../concepts/plugins.md).

---

## The plugin-manager model

The whole system rides on one Python mechanism you may already know: entry points. Each
family gets a dedicated **entry-point group** to register under and a matching **factory**
that instantiates it. Learn this table and you've learned the shape of every plugin you'll
ever write — the group name on the left is the string you'll put in your `pyproject.toml`,
the base class on the right is what you'll subclass:

| Family | Entry-point group | Factory | Base class |
|---|---|---|---|
| Network protocol | `hivemind.network.protocol` | `NetworkProtocolFactory` | `NetworkProtocol` |
| Agent protocol | `hivemind.agent.protocol` | `AgentProtocolFactory` | `AgentProtocol` |
| Binary data handler | `hivemind.binary.protocol` | `BinaryDataHandlerProtocolFactory` | `BinaryDataHandlerProtocol` |
| Database | `hivemind.database` | `DatabaseFactory` | `AbstractDB` / `AbstractRemoteDB` |
| Policy | `hivemind.policy` | `PolicyPluginFactory` | `PolicyPlugin` |

Discovery is uniform: `find_plugins(plug_type)` scans the entry-point group and
returns a `dict` mapping each entry-point **name** (the string in your
`[project.entry-points]` declaration) to the loaded class. The factory's
`get_class(name)` looks the class up, and `create(...)` instantiates it with the
runtime keyword arguments (`config`, `hm_protocol`, and family-specific extras).
`DatabaseFactory.create(...)` differs: it takes `name`, `subfolder`, `password`, `host` and
`port`.

```python
from hivemind_plugin_manager import find_plugins, HiveMindPluginTypes

# {'hivemind-websocket-plugin': <class '...HiveMindWebsocketProtocol'>}
print(find_plugins(HiveMindPluginTypes.NETWORK_PROTOCOL))
```

So authoring a plugin is two steps: (1) subclass the right base class and implement
its contract, (2) register the class under the right entry-point group so
`find_plugins` can see it. Each section below gives both.

The contracts on this page need
[hivemind-plugin-manager](https://github.com/JarbasHiveMind/hivemind-plugin-manager)
`0.11.0a1` or later. That version is a prerelease, so name it in the floor. hivemind-core needs
Python 3.11 or later.

```toml
# pyproject.toml
[project]
requires-python = ">=3.11"
dependencies = ["hivemind-plugin-manager>=0.11.0a1,<1.0.0"]
```

### Enable the plugin

An installed plugin does nothing until `~/.config/hivemind-core/server.json` names its entry
point. Install your package in the environment of hivemind-core, for example with
`pip install --pre -e .`. Then add the setting and restart hivemind-core.

If the file does not exist, `hivemind-core listen` writes it with the default values. With
hivemind-core `5.4.16a1` or later, a start does not change a file that exists, so add your setting
by hand. A `network_protocol` block sets which transports start: keep the key of each transport
that you want.

| Family | Setting in `server.json` | Arguments that hivemind-core gives the constructor |
|---|---|---|
| Network protocol | a key `<name>` in `network_protocol` | `hm_protocol`, `config` (the block of that key) |
| Agent protocol | `agent_protocol.module`, settings in `agent_protocol.<name>` | `config` |
| Binary data handler | `binary_protocol.module`, settings in `binary_protocol.<name>` | `agent_protocol`, `config` |
| Database | `database.module`, settings in `database.<name>` | each key of the settings block |
| Policy | an entry `{"module": "<name>", "config": {}, "optional": false}` in `policy.chain` | `config`, `hm_protocol` |

The agent and binary plugins get `hm_protocol` after construction, so it is `None` in
`__post_init__`. The agent gets no bus: `self.bus` is a `FakeBus` until the plugin replaces it.
If the agent constructor raises `ConnectionError`, hivemind-core tries again. If a policy in the
chain does not load, hivemind-core rejects every message for the agent and every binary payload.

### What each plugin receives

One convenience before the walkthrough: you're never handed an empty object. Every base
except `AbstractDB` derives from a shared `_SubProtocol` dataclass
(`hivemind_plugin_manager/protocols.py`), so for those four families these come
wired up for free:

- `self.config`: the plugin's config dict
- `self.hm_protocol`: the `HiveMindListenerProtocol` (hivemind-core) once wired up
- `self.identity`: the node `NodeIdentity`
- `self.database`: the `ClientDatabase` of hivemind-core, which wraps the `AbstractDB`
  backend. It is `None` until `hm_protocol` is set
- `self.plugin_id`: the entry-point name that a factory `create()` loaded the plugin under.
  It is empty on a plugin that is built directly. hivemind-core builds the network, agent and
  binary plugins directly, so in hivemind-core only a policy plugin from `policy.chain` has a
  `plugin_id`
- `self.clients`: the connected `HiveMindClientConnection` map, via hivemind-core
- `self.callbacks`: `ClientCallbacks` (`on_connect` / `on_disconnect` /
  `on_invalid_key` / `on_invalid_protocol`). The defaults write a debug log line.
  hivemind-core calls the callbacks of the agent and binary plugins only. To receive the
  events, set `self.callbacks` in `__post_init__`

The base classes are dataclasses. Put `@dataclass` on your class when it adds a field or a
`__post_init__`. Without the decorator, Python does not call a `__post_init__` that you add to
a subclass of `NetworkProtocol`, `AgentProtocol`, `PolicyPlugin` or `AbstractDB`.
`BinaryDataHandlerProtocol` has its own `__post_init__`, so call `super().__post_init__()` when
you override it.

The five families follow. Each follows the identical rhythm — a base class, a small
contract to implement, and an entry point to register — so once you've read one, the other
four are quick.

---

## 1. Network protocol

A network protocol is the transport: it accepts satellite connections and feeds
their `HiveMessage` traffic into hivemind-core.

- **Entry-point group:** `hivemind.network.protocol`
- **Base class:** `NetworkProtocol` (`hivemind_plugin_manager/protocols.py`)
- **Contract:** implement `run()`. Override `stop()` so that hivemind-core, or a program that
  embeds the transport, can end it:

  ```python
  @abc.abstractmethod
  def run(self):
      ...

  def stop(self) -> None:
      ...
  ```

  `run()` starts the transport (bind a socket / start a server loop) and keeps it
  running, accepting client connections and dispatching their messages to hivemind-core.
  hivemind-core gets the class with `NetworkProtocolFactory.get_class(...)`, builds it with
  `hm_protocol=` and `config=`, and calls `run()` on its own thread. Python does not enforce
  the abstract method here: a class with no `run()` can be built, and it does nothing.

  `stop()` asks `run()` to return. The default does nothing. hivemind-core starts each
  `run()` on a daemon thread. At shutdown, hivemind-core `5.4.19a1` or later calls the
  `stop()` of each transport that overrides it, and waits at most 5 seconds for all of them
  together. Earlier versions do not call `stop()`. A transport that does not override `stop()`
  runs until the process ends. In addition to the shared
  `_SubProtocol` members, a network protocol exposes `self.agent_protocol` (the active
  `AgentProtocol`, via hivemind-core).

Real implementation:
[hivemind-websocket-protocol](https://github.com/JarbasHiveMind/hivemind-websocket-protocol)
(`HiveMindWebsocketProtocol`, a Tornado WebSocket server).

### What a transport does for each connection

A transport uses classes of hivemind-core, so add `hivemind-core` to its dependencies.

1. Build a `hivemind_core.protocol.HiveMindClientConnection` with `key`, `name`, `hm_protocol`,
   `send_msg(payload, is_bin)` and `disconnect(code=1000, reason="")`. Set `client.ip` to the
   source address. The limit of failed handshakes for each address uses it.
2. Read the client row with `self.hm_protocol.db.get_client_by_api_key(key)`. If there is no
   row, call `self.hm_protocol.db.sync()` and read again. If there is still no row, call
   `self.hm_protocol.handle_invalid_key_connected(client)` and close with code 1008. If the read
   raises, close with code 1011, because the key can be valid.
3. Copy `allowed_types`, `is_admin`, `can_broadcast`, `can_escalate` and `can_propagate` from
   the row to the connection. Set `client.pswd_handshake` to
   `poorman_handshake.PasswordHandShake(row.password, min_bits=runtime_password_min_bits())`, with `runtime_password_min_bits` from `hivemind_core.config`. hivemind-core refuses a connection
   without `pswd_handshake`. A weak password raises `WeakPasswordError`: close the connection.
4. Call `self.hm_protocol.handle_new_client(client)`. It sends the first frames with `send_msg`.
5. For each frame, call `message = client.decode(frame)`. If `decode` raises, close the
   connection. If the result is not `None`, call
   `self.hm_protocol.handle_message(message, client)`. After the handshake, give `decode` the
   frame as `bytes`.
6. When the connection closes, call `self.hm_protocol.handle_client_disconnected(client)`.

hivemind-core calls `send_msg` and `disconnect` from more than one thread. Hand the work to the
thread that owns the socket, and keep the frames in order. After hivemind-core calls
`disconnect`, ignore the frames that arrive. If you decode one and it fails, that close can
replace the code and the reason of the first one.

### Minimal skeleton

```python
# my_network_protocol/__init__.py
from hivemind_plugin_manager.protocols import NetworkProtocol


class MyNetworkProtocol(NetworkProtocol):
    def run(self):
        host = self.config.get("host", "0.0.0.0")
        port = self.config.get("port", 5678)
        # bind your transport here, accept client connections,
        # and feed received HiveMessages into self.hm_protocol
        ...

    def stop(self) -> None:
        # close the listener and its connections here
        ...
```

```toml
# pyproject.toml
[project.entry-points."hivemind.network.protocol"]
"my-network-plugin" = "my_network_protocol:MyNetworkProtocol"
```

---

## 2. Agent protocol

An agent protocol is the AI back-end: it answers natural-language queries arriving
from the mesh.

- **Entry-point group:** `hivemind.agent.protocol`
- **Base class:** `AgentProtocol` (`hivemind_plugin_manager/protocols.py`)
- **Contract:** implement the single abstract method:

  ```python
  @abc.abstractmethod
  def natural_language_query(self, utterance: str,
                             lang: str) -> Iterator[Optional[str]]:
      ...
  ```

  This is a **generator**. `yield` each answer chunk (the text of one `speak`) as
  it is produced, then `yield None` once to signal end-of-query. Yielding `None`
  immediately with no chunks means the agent has no answer — the node then
  escalates the query upstream instead of stalling. Streaming lets a satellite
  start speaking the first sentence while the rest is still being generated. This
  is the mandatory seam that `hivemind-core`'s QUERY/CASCADE handlers consume. An
  `AgentProtocol` also carries `self.bus` (a `FakeBus`/`MessageBusClient`) in
  addition to the shared `_SubProtocol` members.

An agent protocol receives requests on two paths:

| Request | How it reaches the agent |
|---|---|
| `QUERY`, `CASCADE` | hivemind-core calls `answer_query()` and sends the chunks back |
| `BUS` message, such as an utterance (`recognizer_loop:utterance` or `ovos.utterance.handle`) | hivemind-core emits it on `get_bus(client)`, unless the [binary data handler](#3-binary-data-handler) takes it |

hivemind-core does not listen for replies on the agent bus. For a `BUS` utterance, the agent subscribes to
the bus and produces the answer. It sends each reply to the client that
`message.context["source"]` names. With the default `FakeBus`, the handler runs on the thread
that received the frame, so move slow work to another thread. Both paths pass the policy chain.
The client must have the message type on its allow list
(`hivemind-core allow-msg <type> <client id>`).

Real implementations:

- [hivemind-ovos-agent-plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin):
  `OVOSAgentProtocol` (bridges to an OpenVoiceOS
  [message bus](https://openvoiceos.github.io/beta-technical-manual/bus-service/); yields each
  `speak` and `None` when the utterance is handled).
- [hivemind-persona-agent-plugin](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin):
  `PersonaAgentProtocol` (an
  [ovos-persona](https://openvoiceos.github.io/beta-technical-manual/personas/)
  LLM/solver agent; yields sentences as the model produces them).
- [hivemind-a2a-agent-plugin](https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin):
  `A2AAgentProtocol` (bridges the hive to A2A agents).

??? note "Advanced: per-key routing — `answer_query` and `get_bus`"
    `natural_language_query(utterance, lang)` is the backend *primitive* — it
    knows nothing about who asked. Two non-abstract seams sit above it so a
    **multiplexing** agent (e.g. one isolated brain per access key) can route by
    caller without the rest of `hivemind-core` having to sniff peers:

    ```python
    def answer_query(self, utterance: str, lang: str,
                     client=None) -> Iterator[Optional[str]]:
        # default: ignores client, delegates to natural_language_query
        yield from self.natural_language_query(utterance, lang)

    def get_bus(self, client=None):
        # default: the single shared agent bus
        return self.bus
    ```

    `answer_query` is what the QUERY/CASCADE handlers actually call, passing the
    originating `client`; override it to dispatch to the right per-key sub-agent.
    `get_bus(client)` is called for every injected message, so returning a
    per-client bus keeps the inject path isolated too. Subscribe the agent on each
    bus that it returns. Both default to the single-agent behaviour, so a
    single-agent plugin does not override them.

### Minimal skeleton

```python
# my_agent_plugin/__init__.py
from dataclasses import dataclass
from typing import Iterator, Optional

from hivemind_bus_client.message import HiveMessage, HiveMessageType
from hivemind_plugin_manager.protocols import AgentProtocol
from ovos_bus_client.message import Message


@dataclass
class MyAgentProtocol(AgentProtocol):
    def __post_init__(self):
        # BUS utterances arrive here
        self.bus.on("recognizer_loop:utterance", self.handle_utterance)
        self.bus.on("ovos.utterance.handle", self.handle_utterance)

    def natural_language_query(self, utterance: str,
                               lang: str) -> Iterator[Optional[str]]:
        # produce one or more text chunks...
        yield f"You said: {utterance}"
        # ...then terminate the stream
        yield None

    def handle_utterance(self, message: Message):
        utterance = message.data["utterances"][0]
        lang = message.data.get("lang") or "en-US"
        for chunk in self.natural_language_query(utterance, lang):
            if chunk is None:
                break
            self._send(message, message.reply("speak", {"utterance": chunk, "lang": lang}))
        self._send(message, message.reply("ovos.utterance.handled", {}))

    def _send(self, request: Message, reply: Message):
        client = self.clients.get(request.context.get("source"))
        if client:
            client.send(HiveMessage(HiveMessageType.BUS, payload=reply))
```

```toml
# pyproject.toml
[project.entry-points."hivemind.agent.protocol"]
"my-agent-plugin" = "my_agent_plugin:MyAgentProtocol"
```

---

## 3. Binary data handler

A binary data handler processes binary `HiveMessage` payloads — raw audio, images,
files — on hivemind-core (server-side wakeword/STT/VAD/TTS, camera frames, etc.).

- **Entry-point group:** `hivemind.binary.protocol`
- **Base class:** `BinaryDataHandlerProtocol` (`hivemind_plugin_manager/protocols.py`)
- **Contract:** unlike the others, the methods are **not abstract**. The default of each
  method for a binary payload logs a warning and ignores the payload. Override only the ones
  you handle. The overridable methods are:

  ```python
  def handle_microphone_input(self, bin_data: bytes, sample_rate: int,
                              sample_width: int, client): ...

  def handle_stt_transcribe_request(self, bin_data: bytes, sample_rate: int,
                                    sample_width: int, lang: str, client): ...

  def handle_stt_handle_request(self, bin_data: bytes, sample_rate: int,
                                sample_width: int, lang: str, client): ...

  def handle_numpy_image(self, bin_data: bytes, camera_id: str, client): ...

  def handle_receive_tts(self, bin_data: bytes, utterance: str, lang: str,
                         file_name: str, client): ...

  def handle_receive_file(self, bin_data: bytes, file_name: str, client): ...

  def handle_agent_message(self, message, client) -> bool: ...
  ```

  `handle_agent_message` gets no binary payload. hivemind-core `5.4.22a1` or later calls it
  with a copy of each `BUS` message that the policies admit. Return `True` to take the
  message: your plugin then answers the client, and hivemind-core does not emit the message on
  the agent bus. The default returns `False` and logs nothing. The base class has this method from
  hivemind-plugin-manager `0.12.0a1`.

  `client` is the originating `HiveMindClientConnection`. A binary handler also
  carries `self.agent_protocol` (so it can hand a transcription off to the agent)
  in addition to the shared `_SubProtocol` members.

hivemind-core calls a handler on the thread that received the frame. With the WebSocket
transport, this is the loop that serves all clients. Put slow work, such as speech
recognition, on a worker thread, and return.

Real implementation:
[hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol)
(`AudioBinaryProtocol`, server-side wakeword / STT / VAD / TTS).

### Minimal skeleton

```python
# my_binary_protocol/protocol.py
from hivemind_plugin_manager.protocols import BinaryDataHandlerProtocol


class MyBinaryProtocol(BinaryDataHandlerProtocol):
    def handle_microphone_input(self, bin_data, sample_rate,
                                sample_width, client):
        # e.g. run STT, then forward to self.agent_protocol
        ...
```

Both a legacy `setup.py` entry-points block and a `pyproject.toml`
`[project.entry-points]` table work identically. The `setup.py` form:

```python
# setup.py
from setuptools import setup

setup(
    name="my-binary-protocol",
    packages=["my_binary_protocol"],
    entry_points={
        'hivemind.binary.protocol':
            'my-binary-plugin=my_binary_protocol.protocol:MyBinaryProtocol'
    }
)
```

The equivalent `pyproject.toml` form (used by `hivemind-audio-binary-protocol` itself):

```toml
[project.entry-points."hivemind.binary.protocol"]
"my-binary-plugin" = "my_binary_protocol.protocol:MyBinaryProtocol"
```

---

## 4. Database

A database plugin stores `Client` credential records (the client whitelist).

- **Entry-point group:** `hivemind.database`
- **Base class:** `AbstractDB` — or `AbstractRemoteDB` if your backend is a network
  service that needs `host` / `port` (`hivemind_plugin_manager/database.py`).
- **Contract:** implement these four abstract methods:

  ```python
  @abc.abstractmethod
  def add_item(self, client: Client) -> bool: ...

  @abc.abstractmethod
  def search_by_value(self, key: str,
                      val: Union[str, bool, int, float]) -> List[Client]: ...

  @abc.abstractmethod
  def __len__(self) -> int: ...

  @abc.abstractmethod
  def __iter__(self) -> Iterable['Client']: ...
  ```

  `add_item` stores a `Client` and returns success. It must replace the record that has the
  same `client_id`. The default `update_item` calls `add_item`, and `delete_item` calls
  `update_item`. If `add_item` appends a second record, the old access key stays valid after a
  change or a revoke. `search_by_value` returns all
  `Client` rows whose `key` equals `val`. `__len__` returns the record count and
  `__iter__` iterates all `Client` rows. The base class derives `delete_item`,
  `update_item`, `replace_item`, `get_client_by_id` and `get_client_by_api_key` from these, so
  you do not override them unless you have a faster path. The derived `delete_item` keeps the
  row with the access key `"revoked"`, so that no other client gets its `client_id`. `__len__`
  must count those rows. `AbstractRemoteDB` re-declares the
  same four abstract methods and adds `host` (default `"127.0.0.1"`) and `port`
  fields. `DatabaseFactory.create` passes `host` / `port` only to `AbstractRemoteDB`
  subclasses.

hivemind-core does not call `create`. It gets the class and passes each key of the
`database.<name>` block of `server.json` as a keyword argument. A setting of your backend must
be a dataclass field with a default. An unknown key in that block makes the constructor fail.

Two more rules apply:

- hivemind-core calls `commit()` to save changes. If your backend buffers writes, override
  `commit()` and return `False` when the save fails.
- When a read fails, raise. An empty result means "no such client", and the transport then
  refuses a valid access key.

Real implementation:
[hivemind-sqlite-database](https://github.com/JarbasHiveMind/hivemind-sqlite-database)
(`SQLiteDB`, subclasses `AbstractDB`). Others:
[hivemind-json-db-plugin](https://github.com/JarbasHiveMind/hivemind-json-db-plugin), and
[hivemind-redis-database](https://github.com/JarbasHiveMind/hivemind-redis-database) (entry
point `hivemind-redis-db-plugin`).

??? note "Advanced: schema migration — `SCHEMA_VERSION`, `migrate()`, `refresh()`"
    `AbstractDB` carries a class-level `SCHEMA_VERSION` (`2`) describing
    the on-disk `Client` shape this code expects. A backend persists its own
    version sentinel (SQLite `PRAGMA user_version`, a `<name>.schema_version` file
    next to the JSON store, a key in Redis) and, when
    the stored value is **lower** than `SCHEMA_VERSION`, calls `migrate()` once
    during init:

    ```python
    SCHEMA_VERSION: ClassVar[int] = 2

    def migrate(self, from_version: int) -> None:
        # v1 -> v2: legacy OVOS blacklist fields move into Client.metadata
        ...  # must be idempotent and crash-safe
    ```

    The default `migrate()` is a no-op, so third-party backends keep working
    unchanged; override it only if you store legacy top-level fields
    (`skill_blacklist`, `intent_blacklist`, `message_blacklist`) that need moving
    into `Client.metadata`. A backend whose stored version is *newer* than
    `SCHEMA_VERSION` must fail loudly rather than silently downgrade
    (`_check_forward_compat` does this).

    `refresh(client_id)` re-reads a single client from the backing store on the
    hot admission path. hivemind-core keeps the row for up to 5 seconds per connection
    and calls `refresh()` when the row is older, so a permission change can take up to
    5 seconds to apply. The default delegates to
    `get_client_by_id`; override for targeted cache invalidation, but it MUST NOT
    trigger a full keyspace scan or index rebuild. `sync()` is the coarse "reload
    from disk if changed" counterpart.

    With hivemind-core `5.4.17a1` or later, a separate thread also calls `refresh()` for each
    connected client every `revoke_check_interval` seconds (default 30, 0 turns the check off).
    Make `refresh()` safe for calls from more than one thread. hivemind-core closes a client when
    its row has a different access key, also when the client is idle. A missing row does not close
    the client. Thus an override of `delete_item` must keep the row, with the access key
    `"revoked"`.

### Minimal skeleton

```python
# my_database/__init__.py
from typing import Iterable, List, Union
from hivemind_plugin_manager.database import AbstractDB, Client


class MyDB(AbstractDB):
    def add_item(self, client: Client) -> bool:
        # replace the record that has client.client_id
        ...
        return True

    def search_by_value(self, key: str,
                        val: Union[str, bool, int, float]) -> List[Client]:
        return [c for c in self if c[key] == val]

    def __len__(self) -> int:
        ...

    def __iter__(self) -> Iterable['Client']:
        ...
```

```toml
# pyproject.toml
[project.entry-points."hivemind.database"]
"my-db-plugin" = "my_database:MyDB"
```

---

## 5. Policy

A policy plugin is HiveMind's admission-control point: it sees each Mycroft
`Message` that a client sends for the agent, and each binary payload, and
can allow, deny, or mutate it.

- **Entry-point group:** `hivemind.policy`
- **Base class:** `PolicyPlugin` (`hivemind_plugin_manager/policy.py`)
- **Contract:** override one or more of these hooks (all synchronous; none is
  abstract — the defaults allow everything):

  ```python
  def review(self, message, client) -> Verdict: ...
  def review_binary(self, payload: bytes, client) -> Verdict: ...
  def observe(self, message, client) -> None: ...
  ```

  - `review`: inspect a Mycroft `Message` before `bus.emit()`, or the utterance of a
    `QUERY` or `CASCADE` before the agent answers it. Return a `Verdict`.
  - `review_binary`: same for a binary payload. The default returns `Verdict.allow()`.
  - `observe`: called after hivemind-core emits a message to the agent bus, after the binary
    data handler takes a message, and after hivemind-core admits the utterance of a `QUERY` or
    `CASCADE`. It is not called for binary payloads.
    Use it for counters / audit logs / telemetry. Must not raise.

  A `Verdict` (`hivemind_plugin_manager/policy.py`) is constructed via the two
  classmethods:

  - `Verdict.allow(*mutations)`: allow, optionally carrying `Mutation` objects to
    be applied before the message proceeds.
  - `Verdict.deny(code, reason="", **data)`: deny, where `code` is a stable
    machine-readable string (use the `DenyCodes` enum, e.g.
    `DenyCodes.ACL_DISALLOWED_TYPE`, or any string).

  A `Mutation` is an abstract base; concrete mutation kinds are agent-specific and
  ship with the consuming agent plugin (the OVOS plugin ships `AddBlacklistedSkill`,
  `RewriteUtterance`, etc.). A `Mutation` subclass implements `apply(message, client)`.
  Change the message in place and return `None`. With hivemind-core `5.4.21a1` or later, a
  replacement `Message` that `apply` returns goes to the later policies and to the agent. Copy the
  session into the replacement: without it, the restrictions that an earlier policy wrote into the
  session are lost. Earlier versions give the replacement to the later policies only, and the agent
  receives the original object. If `apply` raises, the chain denies the message with
  `policy_error`, also when the policy is optional. With `5.4.21a1` or later, the same applies
  when `apply` returns an object that is not a `Message` and not `None`. The chain ignores mutations on a
  `review_binary` verdict.

  The chain runner in `hivemind-core` treats any unhandled
  exception in `review` / `review_binary` as a fail-closed
  `Verdict.deny("policy_error", ...)`. If the chain entry has `"optional": true`, it logs the
  exception and continues instead. `observe` exceptions are logged and swallowed.

  Policies run in the order set by the operator's `policy.chain` config, but
  `MessageTypeACLPolicy` and `DefaultSessionPolicy` are **always force-prepended**
  to the chain and cannot be removed by configuration — they enforce each client's
  `allowed_types` whitelist and deny the reserved `"default"` session to a non-admin client
  before any configured plugin runs. hivemind-core rewrites the session before the chain.

Real implementation:
[hivemind-ovos-agent-plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin)
ships a policy alongside its agent, registering `OVOSAgentPolicy` under `hivemind.policy` (see its `pyproject.toml`).

### Minimal skeleton

```python
# my_policy/__init__.py
from hivemind_plugin_manager.policy import PolicyPlugin, Verdict, DenyCodes


class MyPolicy(PolicyPlugin):
    def review(self, message, client) -> Verdict:
        if message.msg_type == "some.forbidden.type":
            return Verdict.deny(DenyCodes.ACL_DISALLOWED_TYPE,
                                reason="not allowed here")
        return Verdict.allow()
```

```toml
# pyproject.toml — note: a single package may register entry points in
# multiple groups (the OVOS plugin registers both an agent and a policy)
[project.entry-points."hivemind.policy"]
"my-policy" = "my_policy:MyPolicy"
```

---

## Next

- [Plugin Architecture](../concepts/plugins.md): how operators select and configure
  installed plugins in `server.json`.
- [Testing Guide](testing.md): test HiveMind code in an in-process mesh.
- [Database Backends](../concepts/databases.md): the database plugins that exist.
- [Transports](../server/transports.md): the network protocols that exist.
- [Audio Binary Protocol](../server/audio-binary-protocol.md): server-side audio.
- [How the policy chain works](../concepts/security.md#how-the-policy-chain-works)

---

## Source

Validated against the HiveMind source:

- [`hivemind_plugin_manager/protocols.py`](https://github.com/JarbasHiveMind/hivemind-plugin-manager/blob/HEAD/hivemind_plugin_manager/protocols.py): `_SubProtocol`, `NetworkProtocol`, `AgentProtocol` (`natural_language_query`, `answer_query`, `get_bus`), `BinaryDataHandlerProtocol` handler methods
- [`hivemind_plugin_manager/policy.py`](https://github.com/JarbasHiveMind/hivemind-plugin-manager/blob/HEAD/hivemind_plugin_manager/policy.py): `PolicyPlugin`, `Verdict`, `Mutation`, `DenyCodes`
- [`hivemind_plugin_manager/database.py`](https://github.com/JarbasHiveMind/hivemind-plugin-manager/blob/HEAD/hivemind_plugin_manager/database.py): `AbstractDB` / `AbstractRemoteDB`, the four abstract methods, `SCHEMA_VERSION`, `migrate`, `refresh`
- [`hivemind_core/service.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/service.py): how hivemind-core builds each plugin
- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py): `HiveMindClientConnection`, message dispatch, callbacks
- [`hivemind_core/policy.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/policy.py): `PolicyChain`, the built-in policies
- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py): the reference transport
