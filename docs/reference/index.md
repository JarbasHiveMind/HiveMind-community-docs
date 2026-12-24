# Reference

<!-- agent-hint
covers: the index of the reference pages for the commands, message types, server configuration and terms
source: JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/message.py, JarbasHiveMind/hivemind-websocket-client:pyproject.toml
generated: no
verify: mkdocs build --strict
see: cli.md
-->

**The reference section is look-it-up material — exhaustive tables you scan, not tutorials you read.** Look here for the exact flags of [`hivemind-core`](https://github.com/JarbasHiveMind/HiveMind-core), [`hivemind-client`](https://github.com/JarbasHiveMind/hivemind-websocket-client) and [`hivemind-presence`](https://github.com/JarbasHiveMind/HiveMind-presence). Look here also for the keys and default values of the server configuration. The `hivemind-client` command comes from the `hivemind-bus-client` package.

The flags of each satellite command are on the page of that satellite: [HiveMind CLI](../satellites/cli.md), [Voice Satellite](../satellites/voice-sat.md), [Voice Relay](../satellites/voice-relay.md) and [Microphone Satellite](../satellites/mic-satellite.md). For the wire format, see the [Protocol Specification](../developers/protocol-spec.md).

| Page | Look here for |
|---|---|
| [CLI Commands](cli.md) | Every `hivemind-core`, `hivemind-client` and `hivemind-presence` subcommand, with all of its flags. |
| [Message Types](message-types.md) | The full HiveMind message-type enum, directions, and routing semantics. |
| [Configuration](config.md) | The `server.json` blocks with their default values. |
| [Glossary](glossary.md) | Plain-language definitions of the terms in this manual. |

!!! tip "Brand new? Start at the Glossary."
    The [Glossary](glossary.md) defines the main HiveMind terms, such as *satellite,
    hivemind-core, escalate, intercom* and *ACL*. Keep it open in a second tab.

---

**Next:** [Glossary](glossary.md) for the vocabulary, or [CLI Commands](cli.md) for the command surface.
