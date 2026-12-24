# Matrix Bridge
<!-- agent-hint
covers: the HiveMind Matrix bridge: access token, install, run options, identity, answer behaviour and permissions
source: JarbasHiveMind/HiveMind-matrix-bridge:hm_matrix_bridge/__main__.py, JarbasHiveMind/HiveMind-matrix-bridge:hm_matrix_bridge/__init__.py, JarbasHiveMind/HiveMind-matrix-bridge:hm_matrix_bridge/matrixapi.py, JarbasHiveMind/ovos-solver-hivemind-plugin:ovos_hivemind_solver/__init__.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/policy.py
generated: no
verify: mkdocs build --strict
see: ../concepts/security.md
-->

Drop your assistant into a group chat and let anyone in the room talk to it. The
[Matrix bridge](https://github.com/JarbasHiveMind/HiveMind-matrix-bridge)
logs into a [Matrix](https://matrix.org/) room as a bot, listens to what's said,
and relays it to your hive. The reply lands back in the room as an ordinary message. To
everyone chatting, it's just another member who happens to know the weather and can set
timers. Behind the scenes it's a HiveMind satellite like any other, holding an access
key and forwarding utterances to hivemind-core. [Integrations](index.md) lists the other bridges.

!!! abstract "In a nutshell"
    - Logs into Matrix as a bot with an access token and relays room messages to `hivemind-core`.
    - HiveMind credentials come from flags of the `run` command, or from the stored identity of the bridge (`hivemind-client --app matrix-bridge set-identity`).
    - The bridge client needs `allow-msg "recognizer_loop:utterance"`.

Matrix is a federated chat protocol with optional end-to-end encryption per room. You register a bot account at any Matrix provider and the bridge logs in as that bot. The bridge reads only unencrypted messages, so use a room without encryption.

To get the access token, log in to the bot account in Element. Copy the token from *Settings → Help & About → Advanced → Access Token*. If the room is private, invite the bot account to it. To get the token without Element, see the [operator setup](https://github.com/JarbasHiveMind/HiveMind-matrix-bridge/blob/HEAD/docs/operator-setup.md#1-get-the-bot-a-matrix-account-and-access-token) of the bridge.

!!! tip "Beginner's mental model"
    The bridge logs into Matrix as a bot using an access token, joins a room, and
    relays whatever is said there to `hivemind-core`. Its HiveMind credentials come from the
    [identity](../concepts/security.md#identity-file) you set once with `hivemind-client --app matrix-bridge set-identity`.

Before this page, register a client with [`hivemind-core add-client`](../reference/cli.md)
(Quick Start Step 4). Then [install the bridge](#install), and store the credentials of the client on
the machine that runs the bridge:

```bash
hivemind-client --app matrix-bridge set-identity --key KEY --password PASSWORD --host HOST
```

The bridge has its own identity, `matrix-bridge`, from release 0.3.2a1. If the bridge has no identity
file of its own, it reads the shared identity file.
`set-identity` from `hivemind-bus-client` 1.3.20a1 or later copies the Noise key of the shared
file when you give the access key of that file. `hivemind-core` then accepts the bridge. In other
cases the new identity can have a different Noise key for an access key that the server knows, and
`hivemind-core` refuses it. Then do one of these:

- If another application still uses this access key, add a new client for the bridge,
  [allow its message type](#permissions-required), store its credentials, and restart the bridge.
- If not, run `hivemind-core reset-noise-pin <id>` on the server, wait one minute, and restart
  the bridge.

See [Identity file](../concepts/security.md#identity-file).

---

## Install

```bash
pip install --pre HiveMind-matrix-bridge
```

---

## Usage

```
Usage: HiveMind-matrix run [OPTIONS]

  Connect a Matrix chatroom to HiveMind

Options:
  --botname TEXT      Bot username (default: none — respond-to-every-message mode; set it
                      to switch to mention-only mode)
  --matrixtoken TEXT  Matrix access token (or the variable MATRIX_TOKEN)
  --matrixhost TEXT   Matrix homeserver URL (default: https://matrix.org)
  --room TEXT         Matrix room alias (default: #hivemind-bots:matrix.org)
  --key TEXT          HiveMind access key (default: from the identity file)
  --password TEXT     HiveMind password (default: from the identity file)
  --host TEXT         HiveMind host, e.g. ws://127.0.0.1 (default: from the identity file)
  --port INTEGER      HiveMind port (default: the port in the identity file)
  --self-signed       Accept a self-signed TLS certificate of the HiveMind server
  --lang TEXT         Language of the messages in the room (default: en-us)
```

Always pass `--room`. Without it, the bot joins the public default room.

To keep the secrets out of the process list, set the variables `MATRIX_TOKEN`,
`HIVEMIND_ACCESS_KEY` and `HIVEMIND_PASSWORD` in place of the flags.
The variables `HIVEMIND_HOST`, `HIVEMIND_PORT` and `HIVEMIND_LANG` set `--host`, `--port` and `--lang` in the same way.

If no identity file stores a port, add `--port 5678`. Without a port, the bridge uses the `websocket.port` value of the [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) configuration (default 8181). The connection to `hivemind-core` then fails. `hivemind-client set-identity` stores port 5678 when you give no `--port` and the file has no port.

Example:

```bash
HiveMind-matrix run \
  --botname thehivebot \
  --matrixtoken syt_dGhl..... \
  --matrixhost https://matrix.org \
  --room "#your-room:matrix.org"
```

---

## How it works

The bridge runs as a HiveMind client. It handles the text messages (`m.text`) of the other room members. With `--botname`, it handles only a message that contains the bot name, and it removes the name from the text. Each such message is wrapped in a `recognizer_loop:utterance` OpenVoiceOS message and sent to `hivemind-core` in a `BUS` message. `hivemind-core` processes the utterance and returns a `speak` response; the bridge posts the spoken text back to the Matrix room.

The bridge waits 5 seconds for the answer. If no `speak` arrives in that time, the bridge posts `Error` in the room. A slow skill or language model can cause this. The bridge also posts `Error` if the utterance ends (`ovos.utterance.handled`) with no `speak`.

After a `speak`, the bridge waits for the end of the utterance. It stops waiting when a further period of 5 seconds brings no `speak`. Then it posts all the replies as one message, with one reply on each line.

---

## Permissions required

The bridge client needs one grant:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

Without this grant, the bridge joins the room but posts `Error` in reply to each message that it handles. The bridge receives `speak` without a grant.

The bridge sends no other message type, so it needs no other grant. Everyone in the room can use the skills and intents that this client can reach. With the OpenVoiceOS agent, you can block a skill or an intent for the room. Run one of these commands on the server:

```bash
hivemind-core blacklist-skill <skill_id> <id>
hivemind-core blacklist-intent <intent_id> <id>
```

See [CLI Commands](../reference/cli.md#blacklist-skill-allow-skill).

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-matrix-bridge/blob/HEAD/pyproject.toml) — package name and the `HiveMind-matrix` console script
- [`hm_matrix_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-matrix-bridge/blob/HEAD/hm_matrix_bridge/__main__.py) — the `run` subcommand and its options
