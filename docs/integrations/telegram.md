# Telegram Bridge

<!-- agent-hint
covers: the HiveMind Telegram bridge: bot token, install, permissions, run flags, identity and failure cases
source: JarbasHiveMind/hivemind-telegram-bridge:hivemind_telegram_bridge/__init__.py, JarbasHiveMind/hivemind-telegram-bridge:hivemind_telegram_bridge/__main__.py, JarbasHiveMind/hivemind-telegram-bridge:Dockerfile, JarbasHiveMind/hivemind-telegram-bridge:docker-compose.yml, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py
generated: no
verify: mkdocs build --strict
see: integrations/index.md
-->

Give your hive a Telegram bot. The
[hivemind-telegram-bridge](https://github.com/JarbasHiveMind/hivemind-telegram-bridge)
turns each text message sent to the bot into a HiveMind
[utterance](../reference/glossary.md#utterance), and posts the hive's spoken reply back as a
text message in the same chat. The bridge ignores bot commands such as `/start`.

You need a running hivemind-core with an agent behind it: see the
[Quick Start](../quickstart.md). [Integrations](index.md) lists the other bridges.

!!! abstract "In a nutshell"
    - Runs the `hivemind-telegram-bridge` console command, using `python-telegram-bot`'s async, long-polling `Application`.
    - Forwards each text message that is not a bot command as `recognizer_loop:utterance`, and posts `speak` replies back into the originating chat.
    - Waits for the HiveMind handshake to complete before forwarding anything, so an early message can't get the connection killed.

!!! tip "Beginner's mental model"
    Message the bot like you'd message a friend. The bridge forwards your plain text to your
    hive, and the hive's answer comes back as the bot's reply.

---

## Get a bot token

1. Open Telegram and start a chat with [@BotFather](https://t.me/BotFather).
2. Send `/newbot` and follow the prompts: pick a display name, then a username ending
   in `bot` (it must be unique across Telegram).
3. BotFather replies with a token, e.g.
   `123456789:AAExampleTokenDoNotShareThisInAnyForm`.

!!! warning "Treat the token like a password"
    Anyone who has it can send messages as your bot and read what's sent to it. Don't
    commit it to a repo, or paste it into a public issue. The bridge takes the token only from
    `--token`, so other users of the same machine can see it in the process list.

---

## Install

```bash
pip install --pre hivemind-telegram-bridge
```

Or with Docker. The
[setup page](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/blob/dev/docs/setup.md#run-with-docker) gives
the build and run commands. The bridge keeps its Noise key in `/root/.config/hivemind`, so that
directory needs a volume:

- The `docker run` command of the setup page has the volume
  `-v hivemind-telegram-bridge:/root/.config/hivemind`. Keep it.
- `docker-compose.yml` has no volume. Add `hivemind-telegram-bridge:/root/.config/hivemind` to the
  service, and declare the volume in a top-level `volumes:` block.

Without the volume, each new container makes a new key. hivemind-core then refuses the
container until you run `hivemind-core reset-noise-pin <id>` on the server.

---

## Permissions

Run these commands on the [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core)
server:

```bash
hivemind-core add-client --name telegram-bridge
hivemind-core allow-msg "recognizer_loop:utterance" <id>
```

`add-client` prints the access key, the password and the Node ID (`<id>`). See the
[CLI reference](../reference/cli.md#add-client) and
[Permissions](../concepts/security.md#permissions).

A freshly added client cannot send any bus message by default. Skipping this step is
the classic failure mode: the bot receives your message fine, but nothing ever comes
back. hivemind-core sends a `hive.policy.denied` error over the connection, but the bridge
does not show that error in the chat, so the bot looks silent.

---

## Run

Start the bridge with the credentials as flags:

```bash
hivemind-telegram-bridge \
  --token <your-botfather-token> \
  --access-key <key> --password <password> \
  --host ws://core.example.com --port 5678 \
  --site-id telegram-bridge
```

To keep the HiveMind credentials out of the command, store them once on the machine that runs the
bridge, and omit `--access-key`, `--password` and `--host`:

```bash
hivemind-client --app telegram-bridge set-identity --key KEY --password PASSWORD --host HOST
```

From release 0.1.1a1, the bridge uses the identity of the application `telegram-bridge`, in
`~/.config/hivemind/telegram-bridge/`. When that directory has no identity file and the shared
`~/.config/hivemind/_identity.json` exists, the bridge uses the shared file.

`set-identity` from `hivemind-bus-client` 1.3.20a1 or later copies the Noise key of the shared
file when you give the access key of that file. `hivemind-core` then accepts the bridge. In other
cases the new identity can have a different Noise key for an access key that the server knows, and
`hivemind-core` refuses it. Then do one of these:

- If another application still uses this access key, add a new client for the bridge,
  [allow its message type](#permissions), store its credentials, and restart the bridge.
- If not, run `hivemind-core reset-noise-pin <id>` on the server, wait one minute, and restart
  the bridge.

See [Identity file](../concepts/security.md#identity-file).

The port does not come from the
identity, so pass `--port` when it is not `5678`. `--site-id` only labels the location of the
bridge.

For a server with a self-signed certificate, add `--self-signed`. `--lang` sets the language of
the messages (default: `en-us`).

By default the bridge answers in any chat it's part of. Restrict it to specific chats
with repeated `--allowed-chat <chat_id>` flags.

Send your bot a plain text message to try it. The hivemind-core log shows
`Forwarding message 'recognizer_loop:utterance' to agent bus from client: <client>`. When the
reply arrives, the bridge log shows `BUS: speak`, and the bot posts that reply into the chat.
If the grant is missing, the hivemind-core log shows `policy denied 'recognizer_loop:utterance'`
instead.

When no skill answers a message, the bot sends no reply: see
[issue #18](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/18).

If the server was reinstalled, the bridge can refuse its new key. Run this command on the
bridge machine, with the host and port that the bridge uses, then start the bridge again:

```bash
hivemind-client --app telegram-bridge forget-server --host HOST --port 5678
```

With Docker, the pinned key is in the volume, so run the command in a container that mounts it:

```bash
docker run --rm --entrypoint hivemind-client \
  -v hivemind-telegram-bridge:/root/.config/hivemind hivemind-telegram-bridge \
  --app telegram-bridge forget-server --host HOST --port 5678
```

With Docker Compose, use
`docker compose run --rm --entrypoint hivemind-client hivemind-telegram-bridge --app telegram-bridge forget-server --host HOST --port 5678`.

See [forget-server](../reference/cli.md#forget-server).

---

## Source

Validated against the HiveMind source:

- [`readme.md`](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/blob/HEAD/readme.md) — install and quickstart
- [`docs/setup.md`](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/blob/HEAD/docs/setup.md) — bot token, registration, identity, chat limits, Docker and troubleshooting
- [`docs/reference.md`](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/blob/HEAD/docs/reference.md) — options, message flow and limits
