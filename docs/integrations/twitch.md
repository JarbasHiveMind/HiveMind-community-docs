# Twitch Bridge
<!-- agent-hint
covers: the hivemind-twitch-bridge command, its flags, identity, permissions and chat behaviour
source: JarbasHiveMind/HiveMind-twitch-bridge:twitch_bridge/__main__.py, JarbasHiveMind/HiveMind-twitch-bridge:twitch_bridge/__init__.py, JarbasHiveMind/HiveMind-twitch-bridge:twitch_bridge/twitch.py, JarbasHiveMind/HiveMind-twitch-bridge:pyproject.toml, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py
generated: no
verify: mkdocs build --strict
see: index.md
-->

Give your stream a co-host that answers viewers. The Twitch bridge sits in your
[Twitch](https://www.twitch.tv/) chat as a bot: when a viewer tags it, their message goes
to your hive and the answer is posted straight back into chat, addressed to them by name.
It only speaks when spoken to — a trigger tag keeps it quiet the rest of the time — so it
rides along with your stream without talking over it. Under the hood it's a HiveMind
satellite relaying [utterances](../reference/glossary.md#utterance) to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core).

!!! abstract "In a nutshell"
    - Runs as the `hivemind-twitch-bridge` console command, joining chat over IRC with a channel name and a Twitch chat OAuth token.
    - Only messages containing a trigger tag are relayed; the tag is stripped before forwarding.
    - HiveMind credentials come from flags or from the stored identity. The bridge client needs `allow-msg "recognizer_loop:utterance"`.

!!! tip "Beginner's mental model"
    The bridge joins your Twitch chat as a bot (using a chat OAuth token) and connects
    to `hivemind-core`. Only messages that contain a trigger tag are relayed, so it stays
    quiet until someone calls on it.

---

## Install

```bash
pip install --pre HiveMind-twitch-bridge
```

This installs the `hivemind-twitch-bridge` console command.

The bridge needs a running `hivemind-core` with an agent behind it. The
[Quick Start](../quickstart.md) sets one up.

---

## Get a Twitch chat token

The bridge logs in to Twitch with a **chat OAuth token** (of the
form `oauth:...`) and a nickname. Give the lowercase login name of the account that you
used to get the token to `--nickname`. The channel name only selects the chat to join. The
token must be a user access token with the `chat:read` and `chat:edit`
scopes ([Twitch IRC guide](https://dev.twitch.tv/docs/chat/irc/)). Twitch documents
[how to get one](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/). The bridge
itself takes only the token, not a client ID.

---

## Usage

```
Usage: hivemind-twitch-bridge [OPTIONS]

Twitch (required):
  --channel TEXT      Twitch channel name to join
  --oauth TEXT        Twitch chat OAuth token (oauth:...)

Twitch (optional):
  --tag TEXT          Trigger tag, repeatable (default: @bot)
  --nickname TEXT     Twitch bot nickname (default: bot)
  --lang TEXT         Utterance language (default: en-us)

HiveMind:
  --access-key TEXT   HiveMind access key
  --password TEXT     HiveMind password
  --host TEXT         HiveMind host, ws:// or wss:// (default: wss://127.0.0.1)
  --port INTEGER      HiveMind port (default: 5678)
  --self-signed       Accept self-signed SSL certificates
```

Give `--channel` without the `#`. The bridge adds it.

Example:

```bash
hivemind-twitch-bridge \
  --channel my_channel \
  --nickname my_bot_login \
  --oauth "oauth:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
  --access-key <access_key> \
  --password <password> \
  --host ws://127.0.0.1
```

!!! warning "Give the scheme that the server uses"
    `--host` defaults to `wss://127.0.0.1`. A `hivemind-core` with the default
    configuration serves `ws://`, because
    [`ssl`](../reference/config.md#network_protocol) is `false`. For such a server,
    give `--host ws://<server>`. With the wrong scheme, the bridge does not connect
    and stops with `timed out waiting for handshake`. For a `wss://` server with a
    self-signed certificate, add `--self-signed`.

Without `--access-key` and `--password`, the bridge uses the identity that this command
stores. The bridge does not read a stored host or port. Give `--host`, and give `--port`
when the port is not `5678`:

```bash
hivemind-client --app twitch-bridge set-identity --key KEY --password PASSWORD
```

If the bridge has no identity file of its own, it reads the shared identity file.
`set-identity` from `hivemind-bus-client` 1.3.20a1 or later copies the Noise key of the shared
file when you give the access key of that file. `hivemind-core` then accepts the bridge. In other
cases the new identity can have a different Noise key for an access key that the server knows, and
`hivemind-core` refuses it. Run `hivemind-core reset-noise-pin <id>` on the server, wait one minute,
and restart the bridge. See
[Identity file](../concepts/security.md#identity-file).

You can also run it as a module:

```bash
python -m twitch_bridge --channel my_channel --nickname my_bot_login --oauth "oauth:..." --host ws://127.0.0.1
```

A chat message is relayed only if it contains one of the trigger tags; the tag is
stripped before forwarding.

A tag matches as a part of the text, in any letter case: `@bot` also matches `@botfan`.
The bridge sends the whole message in lowercase. The reply is posted back to the channel
addressed to the viewer as `@user , <answer>`:

```
Viewer: @bot weather for seattle
Bot: @viewer , The weather in Seattle is...
```

!!! warning "A colon cuts the message"
    The bridge reads a chat message only up to its first `:`, and removes one more
    character. A message with a time such as `3:00`, or with a URL, arrives cut. The
    bridge does not see a tag after the colon. See
    [HiveMind-twitch-bridge issue 50](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/issues/50).

!!! warning "Host must include a scheme"
    `--host` must start with `ws://` or `wss://`. The command checks only that the value
    starts with `ws`. There is no rate limiting and the reply prefix is fixed.

If Twitch refuses the token, the command does not stop. It logs an error. The text of the error
starts with `Twitch:`. When the chat connection closes, the bridge connects again. The delay
doubles from 1 second up to 60 seconds.

---

## How it works

The bridge reads Twitch chat over IRC. A message containing a trigger tag becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message) sent
to `hivemind-core`; the `speak` response is sent back to the channel as
`@user , <answer>`.

---

## Permissions

Register the bridge as a HiveMind client first, with
[`add-client`](../reference/cli.md#add-client). Then grant the message type with
[`allow-msg`](../reference/cli.md#allow-msg-blacklist-msg).

```bash
hivemind-core add-client --name twitch-bridge
```

This prints an access key, password, and a client/Node ID. A freshly added client is
denied every bus message by default — grant what the bridge sends before running it:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

Skipping this is the most common reason the bridge joins chat fine but never posts a
reply. The bridge receives `speak` without a grant.

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/pyproject.toml): package name and the `hivemind-twitch-bridge` console script
- [`twitch_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/twitch_bridge/__main__.py): CLI arguments and host validation
- [`twitch_bridge/__init__.py`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/twitch_bridge/__init__.py): tag match, relayed messages and reply format
- [`twitch_bridge/twitch.py`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/twitch_bridge/twitch.py): the Twitch chat connection
