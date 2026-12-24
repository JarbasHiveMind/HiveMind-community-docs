# HackChat
<!-- agent-hint
covers: the hivemind-hackchat-bridge command, its flags, identity, permissions and channel behaviour
source: JarbasHiveMind/HiveMind-HackChatBridge:hackchat_bridge/__main__.py, JarbasHiveMind/HiveMind-HackChatBridge:hackchat_bridge/__init__.py, JarbasHiveMind/HiveMind-HackChatBridge:hackchat_bridge/hackchat.py, JarbasHiveMind/HiveMind-HackChatBridge:pyproject.toml, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py
generated: no
verify: mkdocs build --strict
see: index.md
-->

This is the fastest bridge to try, because there's nothing to sign up for. [hack.chat](https://hack.chat/)
is a bare-bones anonymous chat where you join a channel just by naming it — no account,
no token, no API key. Point the bridge at a channel and a nickname, and it relays
whatever's said there to your hive, posting the answer right back into the room. If you
just want to *see a bridge work* in under a minute, start here: the only credentials it
needs are your HiveMind identity. The
[HiveMind-HackChatBridge](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge) bridge
relays [utterances](../reference/glossary.md#utterance) to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) like every other bridge.

!!! abstract "In a nutshell"
    - Runs as the `hivemind-hackchat-bridge` console command; pick any channel name and a bot nickname.
    - Needs no platform credentials, only your HiveMind identity (stored, or passed via `--access-key` / `--password`). Pass `--host` for a remote server, and `--port` for a port other than `5678`.
    - The bridge client needs `allow-msg "recognizer_loop:utterance"`.

hack.chat is a minimal, **anonymous** public chat — you join a channel just by naming
it, with no sign-up. That makes this the simplest bridge to try: there are **no
platform credentials to obtain**, only your HiveMind identity.

!!! tip "Beginner's mental model"
    Pick any channel name, pick a nickname for the bot, point it at `hivemind-core`. The bot
    joins that hack.chat channel and relays messages to your hive. No account, no
    token, no API key on the chat side.

!!! warning "The channel is public"
    The bridge relays the messages of every person in the channel. It has no trigger tag and
    no user list. Each person who knows the channel name can send utterances to your hive with
    the permissions of the bridge client. Use a channel name that is hard to guess, and limit
    the client with [permissions](../concepts/security.md#permissions).

---

## Install

```bash
pip install --pre HiveMind-HackChatBridge
```

This installs the `hivemind-hackchat-bridge` console command.

---

## Set your HiveMind identity

The bridge connects to `hivemind-core` with your stored
[node identity](../reference/glossary.md#node). First register the bridge on the machine
that runs `hivemind-core`, with [`add-client`](../reference/cli.md#add-client):

```bash
hivemind-core add-client --name hackchat-bridge
```

The command prints an access key, a password and a Node ID. Use the access key for `KEY`
and the password for `PASSWORD`. Use the Node ID for `<id>` in [Permissions](#permissions).

Then set the identity once on the machine that runs the bridge, with
[`set-identity`](../reference/cli.md#set-identity):

```bash
hivemind-client --app hackchat-bridge set-identity --key KEY --password PASSWORD
```

You can also pass `--access-key` and `--password` directly.
Both fall back to the stored identity when you omit them.
`--host` and `--port` do not: they default to `ws://127.0.0.1` and `5678`, even if the identity stores other values.
For a remote server, pass `--host` on every run.
For a different port, pass `--port` too.

The bridge has its own identity, `hackchat-bridge`, from release 0.1.6a1.
If the bridge has no identity file of its own, it reads the shared identity file.
`set-identity` from `hivemind-bus-client` 1.3.20a1 or later copies the Noise key of the shared
file when you give the access key of that file. `hivemind-core` then accepts the bridge. In other
cases the new identity can have a different Noise key for an access key that the server knows, and
`hivemind-core` refuses it. Run `hivemind-core reset-noise-pin <id>` on the server, wait one minute, and restart
the bridge.
See [`reset-noise-pin`](../reference/cli.md#reset-noise-pin) and [Identity file](../concepts/security.md#identity-file).

---

## Usage

```
Usage: hivemind-hackchat-bridge [OPTIONS]

Options:
  --channel TEXT      hack.chat channel name to join  [required]
  --username TEXT     Bot nickname shown in the channel (default: Jarbas_BOT)
  --access-key TEXT   HiveMind access key
  --password TEXT     HiveMind password
  --host TEXT         HiveMind host, ws:// or wss:// (default: ws://127.0.0.1)
  --port INTEGER      HiveMind port (default: 5678)
  --self-signed       Accept self-signed SSL certificates
  --lang TEXT         Utterance language (default: en-us)
```

Example:

```bash
hivemind-hackchat-bridge \
  --channel my-hive-channel \
  --username Jarbas_BOT \
  --access-key <access_key> \
  --password <password> \
  --host ws://127.0.0.1
```

Once running, open `https://hack.chat/?my-hive-channel` in a browser, type into the
channel, and the bot's replies appear inline.

??? note "Advanced: anonymity and addressing"
    Because hack.chat has no accounts, every participant is identified only by the
    nickname they choose for that session. The bridge sends the sender's nickname in the
    message context (`user.hackchat_username`). The reply carries the same context, so the
    bridge can address it to the right person.

---

## How it works

The bridge runs as a HiveMind client. Each channel message becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message) sent
to `hivemind-core`; the `speak` response is posted back into the channel.

- The bridge forwards every channel message except its own.
  It changes the text to lower case and removes `@<bot nickname>`.
- Each nickname has its own session (`hackchat-<nickname>`).
- A reply appears as `@<nickname> , <answer>`.
- The bot also posts messages of its own: a greeting when it joins, `Hello @<nickname>` when a person joins, and `@<nickname> vanished from cyberspace` when a person leaves.
  No option turns these messages off.

!!! warning "A lost hack.chat connection needs a restart"
    The bridge does not reconnect to hack.chat. If that connection closes, the bridge stops
    relaying but the process stays alive, so a service manager does not restart it. Restart
    the bridge. See
    [HiveMind-HackChatBridge#50](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/issues/50).

---

## Permissions

The bridge client needs one message type:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

See [`allow-msg`](../reference/cli.md#allow-msg-blacklist-msg) and
[permissions](../concepts/security.md#permissions).

Skipping this grant is the most common reason the bridge joins the channel fine but
never posts a reply. The bridge receives `speak` without a grant.

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/blob/HEAD/pyproject.toml) — package name and the `hivemind-hackchat-bridge` console script
- [`hackchat_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/blob/HEAD/hackchat_bridge/__main__.py) — CLI options and defaults
