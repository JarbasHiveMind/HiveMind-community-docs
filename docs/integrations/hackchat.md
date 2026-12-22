# HackChat

This is the fastest bridge to try, because there's nothing to sign up for. [hack.chat](https://hack.chat/)
is a bare-bones anonymous chat where you join a channel just by naming it — no account,
no token, no API key. Point the bridge at a channel and a nickname, and it relays
whatever's said there to your hive, posting the answer right back into the room. If you
just want to *see a bridge work* in under a minute, start here: the only credentials it
needs are your HiveMind identity. It relays [utterances](../reference/glossary.md#utterance)
to hivemind-core like every other bridge.

!!! abstract "In a nutshell"
    - Runs as the `hivemind-hackchat-bridge` console command; pick any channel name and a bot nickname.
    - Needs no platform credentials — only your HiveMind identity (stored, or passed via `--access-key` / `--password`). `--host` always needs passing explicitly for a remote server.
    - The bridge client needs `allow-msg "recognizer_loop:utterance"`.

hack.chat is a minimal, **anonymous** public chat — you join a channel just by naming
it, with no sign-up. That makes this the simplest bridge to try: there are **no
platform credentials to obtain**, only your HiveMind identity.

!!! tip "Beginner's mental model"
    Pick any channel name, pick a nickname for the bot, point it at `hivemind-core`. The bot
    joins that hack.chat channel and relays messages to your hive. No account, no
    token, no API key on the chat side.

---

## Install

```bash
pip install --pre HiveMind-HackChatBridge
```

This installs the `hivemind-hackchat-bridge` console command.

---

## Set your HiveMind identity

The bridge connects to `hivemind-core` with your stored
[node identity](../reference/glossary.md#node). Set it once on the machine that runs
the bridge:

```bash
hivemind-client --app hackchat-bridge set-identity --key KEY --password PASSWORD
```

You can also pass `--access-key` and `--password` directly instead, and both fall back
to the stored identity when omitted. `--host` does not: it defaults to
`ws://127.0.0.1` regardless of the stored identity, so a remote server needs `--host`
passed explicitly every time.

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
    nickname they choose for that session. The bridge forwards each message with the
    sender's nickname so `hivemind-core` can address its reply back to the right person.

---

## How it works

The bridge runs as a HiveMind client. Each channel message becomes a
`recognizer_loop:utterance` [BUS message](../reference/glossary.md#bus-message) sent
to `hivemind-core`; the `speak` response is posted back into the channel.

---

## Permissions

The bridge client needs one message type:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

Skipping this grant is the most common reason the bridge joins the channel fine but
never posts a reply. The bridge receives `speak` without a grant.

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/blob/HEAD/pyproject.toml) — package name and the `hivemind-hackchat-bridge` console script
- [`hackchat_bridge/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/blob/HEAD/hackchat_bridge/__main__.py) — CLI options and defaults
