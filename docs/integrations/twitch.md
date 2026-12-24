# Twitch Bridge

Give your stream a co-host that answers viewers. The Twitch bridge sits in your
[Twitch](https://www.twitch.tv/) chat as a bot: when a viewer tags it, their message goes
to your hive and the answer is posted straight back into chat, addressed to them by name.
It only speaks when spoken to — a trigger tag keeps it quiet the rest of the time — so it
rides along with your stream without talking over it. Under the hood it's a HiveMind
satellite relaying [utterances](../reference/glossary.md#utterance) to hivemind-core.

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

---

## Get a Twitch chat token

Authentication is just the channel name plus a Twitch **chat OAuth token** (of the
form `oauth:...`). It must be a user access token with the `chat:read` and `chat:edit`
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

Example:

```bash
hivemind-twitch-bridge \
  --channel my_channel \
  --oauth "oauth:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
  --access-key <access_key> \
  --password <password> \
  --host wss://127.0.0.1
```

Without `--access-key` and `--password`, the bridge uses the identity that this command
stores. `--host` still defaults to `wss://127.0.0.1`:

```bash
hivemind-client --app twitch-bridge set-identity --key KEY --password PASSWORD
```

You can also run it as a module:

```bash
python -m twitch_bridge --channel my_channel --oauth "oauth:..."
```

A chat message is relayed only if it contains one of the trigger tags; the tag is
stripped before forwarding. The reply is posted back to the channel addressed to the
viewer as `@user , <answer>`:

```
Viewer: @bot weather for seattle
Bot: @viewer , The weather in Seattle is...
```

!!! warning "Host must include a scheme"
    `--host` must start with `ws://` or `wss://`, otherwise the command exits with an
    error. There is no rate limiting and the reply prefix is fixed.

---

## How it works

The bridge reads Twitch chat over IRC. A message containing a trigger tag becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message) sent
to `hivemind-core`; the `speak` response is sent back to the channel as
`@user , <answer>`.

---

## Permissions

Register the bridge as a HiveMind client first:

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

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/pyproject.toml) — package name and the `hivemind-twitch-bridge` console script
- [`twitch_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge/blob/HEAD/twitch_bridge/__main__.py) — CLI arguments, reply format, and host validation
