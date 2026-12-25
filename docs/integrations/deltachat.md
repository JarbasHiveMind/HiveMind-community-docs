# DeltaChat Bridge
<!-- agent-hint
covers: the DeltaChat bridge: install, identity, command options, message flow, limits and permissions
source: JarbasHiveMind/HiveMind-deltachat-bridge:pyproject.toml, JarbasHiveMind/HiveMind-deltachat-bridge:hm_deltachat_bridge/__main__.py, JarbasHiveMind/HiveMind-deltachat-bridge:hm_deltachat_bridge/__init__.py, JarbasHiveMind/HiveMind-deltachat-bridge:hm_deltachat_bridge/deltabot.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/async_client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py
generated: no
verify: mkdocs build --strict
see: ../reference/cli.md
-->

Here's a quietly clever one: talk to your assistant over email. [DeltaChat](https://delta.chat/)
is an encrypted messenger that rides on ordinary email accounts, and this bridge gives it
a bot on the other end. Write to the bot, and your message goes to the hive. The reply
arrives as a chat message in the same conversation. You run no chat server, and you write
from a DeltaChat app. It's a HiveMind satellite that happens to speak email
([HiveMind-deltachat-bridge](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge)),
relaying [utterances](../reference/glossary.md#utterance) to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core).

!!! abstract "In a nutshell"
    - Runs as the `hm-deltachat-bridge` console command, relaying between an email account and `hivemind-core`.
    - Needs two credential sets: an email account for DeltaChat and the stored HiveMind node identity.
    - The bridge client needs `allow-msg "recognizer_loop:utterance"`.

DeltaChat is an end-to-end encrypted messenger that rides on ordinary **email** — a
mailbox is its transport, so there is no separate chat server to run. To people
chatting with it, the bot looks like a normal DeltaChat contact.

A user needs the invite link or the QR code of the bot account, because the address alone
does not give an encrypted chat. The bridge does not print the link or the code
([issue 70](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/issues/70)). Before you
start the bridge, read the link as shown in
[Invite link](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/blob/HEAD/docs/account.md#invite-link).
Then give it to each user.

!!! tip "Beginner's mental model"
    You give the bridge two sets of credentials: an **email account** (so it can send
    and receive DeltaChat messages) and your **HiveMind identity** (so it can talk to
    `hivemind-core`). It sits in the middle and relays between the two.

---

## Install

```bash
pip install --pre HiveMind-deltachat-bridge
```

This installs the `hm-deltachat-bridge` console command.

The bridge needs Python 3.11, 3.12 or 3.13 on Linux (x86_64 or aarch64). The `deltachat`
package 2.x has wheels for these platforms only and no source package. The install fails
on other systems.

---

## Set your HiveMind identity

Register the bridge with [`add-client`](../reference/cli.md#add-client) on the machine that
runs `hivemind-core`. The [Quick Start](../quickstart.md) shows how to install and start
the server.

```bash
hivemind-core add-client --name deltachat-bridge
```

The command prints the **Node ID**, the **Access Key** and the **Password**. Use the access
key as `KEY` and the password as `PASSWORD` below. Use the node ID as `<id>` in
[Permissions](#permissions). `allow-msg` accepts the node ID or the access key, not the
client name.

The bridge reads its HiveMind connection (access key, password, host) from the stored
[node identity](../reference/glossary.md#node). Set it once on the machine that will
run the bridge:

```bash
hivemind-client --app deltachat-bridge set-identity --key KEY --password PASSWORD --host HOST
```

The [`hivemind-client`](../reference/cli.md#set-identity) command comes with
[hivemind-bus-client](https://github.com/JarbasHiveMind/hivemind-websocket-client), which
the bridge installs.

If no identity is stored and you don't pass the connection flags manually, the bridge
exits with `NodeIdentity not set`.

---

## Usage

```
Usage: hm-deltachat-bridge [OPTIONS]

Options:
  --email TEXT           DeltaChat email address for the bot
  --email-password TEXT  Password for that email account
  --key TEXT             HiveMind access key (default: from identity file)
  --password TEXT        HiveMind password (default: from identity file)
  --host TEXT            HiveMind host (default: from identity file)
  --port INTEGER         HiveMind port (default: 5678)
```

Example:

```bash
hm-deltachat-bridge \
  --email bot@example.com \
  --email-password "s3cr3t"
```

Start `hivemind-core` before the bridge. The bridge does not try the first connection
again. When the first connection fails, the command prints the error and does not exit
([issue 68](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/issues/68)).

!!! note "HiveMind flags are optional"
    `--key`, `--password`, and `--host` only override what's already stored by
    `hivemind-client --app deltachat-bridge set-identity`. In the common case you set the identity once and
    pass just the two email flags.

    The bridge does not read the port from the stored identity. When `hivemind-core` listens
    on a port other than 5678, give `--port` on each run
    ([issue 66](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/issues/66)).

??? note "Advanced: host normalization, reconnection and shutdown"
    If `--host` is given without a scheme it is rewritten to `ws://<host>`. The command
    runs until it receives `SIGINT` (Ctrl-C) or `SIGTERM`, and then stops the bridge.

    If the connection to `hivemind-core` drops, the bridge connects again. The delay between
    attempts increases to a maximum of 60 seconds. After a normal WebSocket close (code 1000
    or 1001), the bridge does not connect again. The command continues to run, so restart it.

    If `hivemind-core` refuses the access key on a later connection, the command exits with
    status 1. On a later connection, it also exits with status 1 when the server key differs from the key that the
    bridge saved.

    A changed password does not stop the command at the first attempt. The bridge tries again.
    By default, after 5 failed handshakes for one access key in 60 seconds, `hivemind-core`
    refuses the next attempt with `too many failed handshakes`. Then the command exits with
    status 1.

    With a `hivemind-bus-client` release older than 1.3.25a1, the bridge can try again and
    again after a change of the server key or of the password.

---

## How it works

The bridge runs as a HiveMind client. An incoming DeltaChat message becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message) sent
to `hivemind-core`. The `speak` response is delivered back to the originating DeltaChat
conversation.

All senders use one session, the session of the bridge connection. Conversation state, such
as a follow-up question from a skill, is therefore common to all senders.

The bridge keeps the DeltaChat account database in the system temporary directory, as
`HiveMindDeltaChatBridge_<email>`. A system can empty that directory at a restart. The
bridge then loses the account state, which includes the chats and the encryption keys. Set
the `TMPDIR` environment variable to an existing private directory that persists.

---

## Permissions

The bridge client needs one message type. Run this command on the machine that runs
`hivemind-core`:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

The bridge receives `speak` replies without a grant, because `allow-msg` controls only what
a client sends.

!!! warning "The bridge accepts every sender"
    The bridge sends a message from any sender to `hivemind-core`. The command has no option
    to limit the senders. A program that embeds the bridge can set `bridge.bot.allowed_emails`
    to a list of addresses before it calls `start()`. Grant the bridge client only the message
    types that you accept from an unknown person. See
    [Security & Permissions](../concepts/security.md).

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/blob/HEAD/pyproject.toml) — package name and the `hm-deltachat-bridge` console script
- [`hm_deltachat_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/blob/HEAD/hm_deltachat_bridge/__main__.py) — CLI options and identity handling
- [`hm_deltachat_bridge/__init__.py`](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/blob/HEAD/hm_deltachat_bridge/__init__.py) — message relay and reconnection
- [`hm_deltachat_bridge/deltabot.py`](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge/blob/HEAD/hm_deltachat_bridge/deltabot.py) — DeltaChat account, database and sender filter
