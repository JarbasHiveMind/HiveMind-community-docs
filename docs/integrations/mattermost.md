# Mattermost Bridge
<!-- agent-hint
covers: The HiveMind Mattermost bridge: install, client registration, identity, CLI flags, channel triggers, access, limits and permissions.
source: JarbasHiveMind/HiveMind_mattermost_bridge:mattermost_bridge/__main__.py, JarbasHiveMind/HiveMind_mattermost_bridge:mattermost_bridge/__init__.py, JarbasHiveMind/HiveMind_mattermost_bridge:mattermost_bridge/mmost.py, JarbasHiveMind/HiveMind_mattermost_bridge:pyproject.toml, JarbasHiveMind/HiveMind_mattermost_bridge:requirements.txt, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py
generated: no
verify: mkdocs build --strict
see: index.md
-->

Put the assistant where your team already works. The Mattermost bridge joins your
[Mattermost](https://mattermost.com/) server as a bot user: message it directly, or
write its trigger tag in a channel, and the answer from your hive comes back in the same channel.
It's the same idea as a Slack bot, but pointed at your own private assistant instead of
someone's cloud. Like every [bridge](index.md), it's a HiveMind
[satellite](../satellites/index.md) forwarding what it hears to
[hivemind-core](../server/index.md).

!!! abstract "In a nutshell"
    - Runs as the `hivemind-mattermost-bridge` console command, logging into Mattermost as a bot user account (email/login and password).
    - The HiveMind access key, password and host default to the stored node identity. The port defaults to `5678`. Pass the Mattermost flags each run.
    - The bridge client needs `allow-msg "recognizer_loop:utterance"`.

!!! tip "Beginner's mental model"
    The bridge logs into Mattermost as a normal **bot user account** (an email/login
    and password, not an API token), and connects to `hivemind-core` using your stored
    HiveMind identity. It relays messages between the two.

---

## Install

```bash
pip install --pre HiveMind-mattermost-bridge
```

This installs the `hivemind-mattermost-bridge` console command.

---

## Set your HiveMind identity

On the server, register a client for the bridge with
[`hivemind-core add-client`](../reference/cli.md#add-client):

```bash
hivemind-core add-client --name mattermost-bridge
```

The command prints the access key, the password and the node ID. Use the node ID in the
[permission grant](#permissions). On your Mattermost server, make a user account for the bot.
Add the bot to each channel where it must answer.

The access key, password and host default to the values in the identity of the bridge.
[`hivemind-client --app mattermost-bridge set-identity`](../reference/cli.md#set-identity)
writes that [identity file](../concepts/security.md#identity-file). If that file does not
exist, the bridge reads the shared identity file.

Pass `--port` if `hivemind-core` does not listen on `5678`, because the bridge ignores a
stored port. Set the identity one time on the machine that runs the bridge. Then pass only the
Mattermost flags:

```bash
hivemind-client --app mattermost-bridge set-identity --key KEY --password PASSWORD --host HOST
```

---

## Usage

```
Usage: hivemind-mattermost-bridge [OPTIONS]

Mattermost (required):
  --mail TEXT      Mattermost bot account email / login id
  --pswd TEXT      Mattermost bot account password
  --url TEXT       Mattermost server: a host name (https on port 443), or a URL
                   such as https://chat.example.com:8443

Mattermost (optional):
  --tag TEXT       Tag that triggers the bot in a channel (repeatable,
                   default: @bot)

HiveMind:
  --key TEXT       HiveMind access key (default: from identity file)
  --password TEXT  HiveMind password (default: from identity file)
  --host TEXT      HiveMind host, e.g. ws://127.0.0.1 (default: from identity file)
  --port INTEGER   HiveMind port (default: 5678)
  --self-signed    Accept self-signed SSL certificates
  --lang TEXT      Utterance language (default: en-us)
```

Example:

```bash
hivemind-mattermost-bridge \
  --mail bot@example.com \
  --pswd "bot-password" \
  --url chat.example.com
```

In a channel, the bridge forwards only a post that contains a trigger tag. The bridge compares
the tag as plain text, so `@bot` also matches `@botanist`. The default tag is `@bot`. If the
username of the bot is not `bot`, pass `--tag @<username>`.

You can also run it as a module:

```bash
python -m mattermost_bridge --mail bot@example.com --pswd "bot-password" --url chat.example.com
```

If Mattermost refuses the login, the command stops with exit code 77. Do not restart the bridge
on this code, because Mattermost locks an account after repeated failures. In a systemd unit,
set `RestartPreventExitStatus=77`.

**Direct-message the bot:**

```
User: hello
Bot: @user , Hello! How can I help?
```

**Mention the bot in a channel** (using a trigger tag):

```
User: @bot what's the weather?
Bot: @user , The weather is...
```

??? note "Advanced: triggers, transport, and threading"
    `--tag` is repeatable, so you can give the bot several trigger mentions; it
    defaults to `@bot`. The bridge logs in with `mattermostdriver` and opens an outbound
    websocket to Mattermost. It runs **no** HTTP server, so no incoming webhook or listener
    port is needed on the Mattermost side.

    After a lost connection or an ended session, the bridge logs in again. The wait starts at
    1 second and doubles to a maximum of 60 seconds. The Mattermost listen loop runs in a
    daemon thread alongside the HiveMind bus client.

---

## Who can talk to the bot

- The bridge forwards each direct message from each Mattermost user. It has no list of permitted users.
- In a channel of the bot, each member can reach the assistant with a trigger tag.
- All users share the permissions of the one bridge client.
- The bot posts `hello @<username>` when a user joins its channel, and `Blip Blop, I am a Bot!` when it joins a channel.
- The bridge writes the text of direct messages and channel messages to its log, with and without a tag.

---

## How it works

The bridge runs as a HiveMind client. A direct message or mention becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message)
tagged with the sender and channel. The `speak` response from `hivemind-core` is posted back to that
channel, addressed to the sender as `@user , <answer>`.

Two limits are open in [issue 60](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge/issues/60):

- While `hivemind-core` is away, a message gets no reply. The bridge also logs in to Mattermost again, and it loses the events of that interval.
- An IPv6 address in `--url` does not work.

---

## Permissions

The bridge client needs one message type. Grant it with
[`hivemind-core allow-msg`](../reference/cli.md#allow-msg-blacklist-msg). The client receives
`speak` replies without a grant:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge/blob/HEAD/pyproject.toml): package name and the `hivemind-mattermost-bridge` console script
- [`mattermost_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge/blob/HEAD/mattermost_bridge/__main__.py): CLI arguments and exit codes
- [`mattermost_bridge/__init__.py`](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge/blob/HEAD/mattermost_bridge/__init__.py): HiveMind connection, identity and replies
- [`mattermost_bridge/mmost.py`](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge/blob/HEAD/mattermost_bridge/mmost.py): Mattermost login, events and triggers
- [HiveMind_mattermost_bridge](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge): the bridge repository
- [HiveMind-core](https://github.com/JarbasHiveMind/HiveMind-core): the server repository
