# Nested Hives

<!-- agent-hint
covers: How separate assistants connect to a shared hivemind-core, and which permissions apply to each connection.
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/ovos-hivemind-pipeline-plugin:ovos_hivemind_pipeline/__init__.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/policy.py
generated: no
verify: mkdocs build --strict
see: mesh.md
-->

Two people share a house. Each wants their own assistant — their own music, their
own calendar, their own alarms — but they also share the lights, the thermostat, and
the front door. Neither wants their private data leaking into the other's assistant,
and neither wants to manage two separate copies of the smart home.

A single assistant can't do this. Nested hives can: you let assistants connect to
*other* assistants, and hand each connection exactly the permissions it should have.

!!! abstract "In a nutshell"
    - A **hive** is one [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) and everything connected under it. A hive can connect to another hive as if it were an ordinary satellite — that's **nesting**.
    - Messages between nested hives pass *through* the parent. The parent relays a `PROPAGATE` or `CASCADE` from one child to its siblings unless you turn that off for the child. It relays a `CASCADE` that carries an utterance only when the message type of the utterance is also on the list of the child.
    - Each connection carries its own permissions. A message list controls what reaches the parent's assistant, and separate flags control what the parent relays.
    - Unplug a nested hive and it's a fully independent assistant again.

## A house with two minds

Meet Mom and Dad. Dad's assistant is **John**; Mom's is **Jane**. Each runs its own
hivemind-core, tied to personal things — John knows Dad's phone, his calendar, his
favourite songs; Jane keeps Mom's playlists and alarms. Kept apart, they never mix.

But the *house* has shared devices, so they stand up one more hivemind-core for the
home and name it **George**. George owns the lights, the thermostat, the shared
speakers. John and Jane each connect to George the same way a microphone satellite
would — as clients.

![Mom and Dad each with their own assistant](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/486d97a1-484c-42e0-a556-193cf70fe6c6)

Now the shape matters. John and Jane talk **to** George, not to each other. When Dad
says "turn on the lights," John passes the request up to George, who owns the
lights and acts. This needs a component in John that sends the request on, such as
[ovos-hivemind-pipeline-plugin](https://github.com/JarbasHiveMind/ovos-hivemind-pipeline-plugin)
([Connect John to George](#connect-john-to-george)). When Mom sets the temperature, the same thing happens through
George. George is the shared point of control; John and Jane stay private islands
hanging off it.

![John and Jane both connect to George](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/1da8c4f5-243b-4b58-9465-e59612d5d74e)

Personal data stays where it is stored. Dad's calendar lives on John, and Mom's alarms live
on Jane. A request that John handles itself stays at John. With
ovos-hivemind-pipeline-plugin, John sends George each request that no earlier stage of its
pipeline matches, personal requests too. The moment
Mom and Dad decouple their hives — say they move apart — John and Jane are simply two
independent assistants again, no untangling required.

![Shared control flows through George](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/e0634651-ab97-475a-bf7e-5cef68235c40)

### Connect John to George

The plugin runs in the [OVOS](https://openvoiceos.github.io/beta-technical-manual/) that
answers for John.

1. On George, add a client for John. `add-client` prints the access key, the password and
   the node ID. Then allow the request type for that node ID:

    ```bash
    hivemind-core add-client --name john
    hivemind-core allow-msg recognizer_loop:utterance <node_id>
    ```

2. On John, install the plugin in the environment of OVOS:

    ```bash
    uv pip install --prerelease=allow "ovos-hivemind-pipeline-plugin>=0.1.2a1"
    ```

3. On John, store the credentials of the client. Run the command as the user that runs OVOS:

    ```bash
    hivemind-client --app ovos-hivemind-pipeline-plugin set-identity \
      --key <access_key> \
      --password <password> \
      --host <george_host> \
      --port 5678 \
      --siteid john
    ```

4. In John's `mycroft.conf`, add `ovos-hivemind-pipeline-plugin` to the `intents.pipeline`
   list, before `ovos-fallback-pipeline-plugin-low`. A fallback skill in that stage can
   otherwise answer before George gets the request. Your list replaces the default list, so
   keep the other stages in it. Then restart OVOS. The manual explains the
   [OVOS pipeline](https://openvoiceos.github.io/beta-technical-manual/pipelines-overview/).

## Guests, on your terms

A friend, **Bob**, comes to stay, and he brings his own assistant. You want him to
work the lights like everyone else — but not to place orders on your accounts or read
anything personal.

So you connect Bob's assistant to George as a client, as you
[connected John](#connect-john-to-george), and give *that connection* a
narrow permission set. George gives Bob's messages to its own assistant only when their
type is on the [list](security.md) that you set. Relayed traffic is separate: a new
client can send `PROPAGATE` and `ESCALATE` through George, and the list does not filter it.
A new client has an empty list, so George refuses each request from Bob. Allow the request
type, and turn both relay flags off:

```bash
hivemind-core allow-msg recognizer_loop:utterance <node_id>
hivemind-core blacklist-propagate <node_id>
hivemind-core blacklist-escalate <node_id>
```

Bob then gets a useful assistant in your home, and he can send no relayed messages. He still
[receives those of other clients](security.md#per-client-defaults). An ordinary request to George
is not relayed.

George disconnects Bob's connection when that connection sends a relayed message. The
connection answers the first `PING` of each flood that reaches it, and the answer is a
`PROPAGATE`. So a `PING` from another node of the mesh also ends the connection. If Bob's
hivemind-core uses the
[`upstream` block](../reference/config.md#upstream), a relayed message from one of his
satellites ends it too. Not every client library
[connects again](../developers/client-library.md#reconnection).

The message list selects message types, not skills. Bob can use each skill of George that
you do not block. Block the skill that places orders on your accounts:

```bash
hivemind-core blacklist-skill <skill_id> <node_id>
```

This command has an effect when the agent of George is OVOS.

![A guest assistant with limited permissions](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/ae8530d6-a465-4ae6-b556-b3f50562d810)

The same trick makes a safe assistant for kids: a nested hive with a tailored,
limited permission set. The skills that you install on the kids' assistant set what it can do
itself. On George, block each skill that the kids must not use, as for Bob. This is a deny
list: each skill that you do not block stays available. See
[Managing permissions](security.md#managing-permissions-via-cli).

Every participant gets an experience shaped to them. George enforces the boundary for
messages to its assistant, and `blacklist-propagate` and `blacklist-escalate` stop the relayed
messages that a guest sends.

![A tailored nested assistant for children](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/217b4185-7e1b-46f0-af83-b3c097ff2b5f)

## Why it scales

Nesting turns HiveMind from a star into a tree. A hivemind-core can be a parent to
some hives and a child to another, so you compose small, private clusters into larger
shared ones without any of them losing independence:

- A **query** that a hive can't answer locally goes up to a bigger parent.
- A message meant for many devices can **broadcast** down to the children.
- Each edge in the tree is authenticated and permissioned on its own.

To make a hivemind-core a child of another one, set `enabled`, `host`, `port`, `key` and
`password` in the [`upstream` block of `server.json`](../reference/config.md#upstream). The
parent issues the key and the password with `add-client`. Allow on the parent the message
types that the child forwards, as [Forwarding between tiers](mesh.md#forwarding-between-tiers) shows.

That's how one household grows into a street, or one department into a company: not by
building a bigger single brain, but by connecting many small ones and letting the
parents decide what flows where. The routing that carries these messages up and down
the tree is the [mesh](mesh.md); the boundaries that keep each hive private are its
[permissions](security.md).

**Next:** [Security & Permissions](security.md) — the access keys and per-connection allowlists that make the firewall real.
