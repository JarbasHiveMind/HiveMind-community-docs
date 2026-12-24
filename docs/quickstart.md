# Quick Start

By the end of this page you'll say "hey mycroft, what time is it?" to one device and
hear the answer come back. That proves that the whole path works. It takes about ten minutes:
stand up hivemind-core on a machine you own, hand a satellite a key, and watch it join.
Everything after that is just adding more devices.

## What you're building

One server does the thinking, and one satellite does the listening and speaking. They talk
over your LAN:

```
            ON THE SERVER                              ON THE SATELLITE
 ┌─────────────────────────────┐           ┌──────────────────────────┐
 │        hivemind-core        │  LAN      │     Voice Satellite      │
 │  (hivemind-core listen)     │◄─ ws ────►│  (hivemind-voice-sat)    │
 │                             │  :5678    │                          │
 │  • client permissions       │           │  • microphone            │
 │  • OVOS skills (ovos-core)  │           │  • wakeword              │
 │  • intents / reasoning      │           │  • VAD                   │
 │                             │           │  • STT + TTS plugins     │
 └─────────────────────────────┘           └──────────────────────────┘
```

The voice satellite captures audio and turns it into text, then sends that text to
hivemind-core. hivemind-core runs the skill and sends the text of the reply back, and the
satellite speaks it. Other satellite types push more of that work onto the server. See
[Choosing a Satellite](satellites/index.md).

!!! tip "Just want the simplest possible first run: an LLM to chat with, no OVOS?"
    This guide builds a full **voice assistant** on OpenVoiceOS. If you'd rather stand up
    a plain **LLM/chatbot**, follow the
    [Persona Server](server/persona-server.md) guide instead. It needs the
    `hivemind-persona-agent-plugin` package and one change in `server.json`. The HiveMind half (pairing
    a client, connecting a satellite) is identical. You just skip the OVOS install and
    point hivemind-core at a persona backend. Pick one path and follow it start to finish.

!!! abstract "In a nutshell"
    - Install `ovos-core` with its skills + `ovos-messagebus` (the assistant), then `hivemind-core` (the gateway), then register a client, grant it the utterance types, and connect a satellite with its access key and password.
    - `hivemind-core listen` runs with sensible defaults. A first run needs no config file.
    - Success is a full round trip: wakeword → speech → the server's skill → a spoken answer on the satellite.

**Scope:** this guide sets up **one hivemind-core server + one voice satellite on the same LAN**. To try it all on a single machine, use `127.0.0.1` everywhere. Find your server's LAN IP with `hostname -I`.

Each step below is labelled **(ON THE SERVER)** or **(ON THE SATELLITE)** so you always know where to run it.

New to the terms here? Keep the [Glossary](reference/glossary.md) open in another tab.

---

## Step 1: Install and start OVOS (ON THE SERVER)

hivemind-core is a gateway to an assistant, not the assistant itself, so the assistant
goes up first. The default backend is OpenVoiceOS, which runs as two pieces: a message
bus and the skills core. Both must be running before HiveMind can reach them.

The commands below use [uv](https://docs.astral.sh/uv/) with prereleases allowed. The
flag is required: the HiveMind and OVOS line that this guide describes ships as
prereleases. Without it you get an older `hivemind-core` that does not start on a new
install. With `pip` the same flag is `--pre`: `pip install --pre hivemind-core`.

hivemind-core and the voice satellite need Python 3.11 or later. On an older Python the
installer reports no error and selects older releases, which this guide does not describe.
If `python3 --version` shows a version before 3.11, write `uv venv --python 3.12` in place of
the first command below.

Create a virtual environment on each machine, and activate it in every terminal that you
use:

```bash
uv venv
source .venv/bin/activate
```

```bash
uv pip install --prerelease=allow "ovos-core[plugins,skills-essential]" ovos-messagebus

# start the OVOS messagebus (keep it running, e.g. in its own terminal)
ovos-messagebus

# start ovos-core (in another terminal)
ovos-core
```

The `plugins` extra installs the intent engines, and `skills-essential` installs the basic
skills, such as date and time. A plain `ovos-core` has neither.

See the [OVOS documentation](https://openvoiceos.github.io/beta-technical-manual) for a full OVOS setup.

---

## Step 2: Install hivemind-core (ON THE SERVER)

With the assistant running, add the gateway in front of it:

```bash
uv pip install --prerelease=allow hivemind-core
```

---

## Step 3: Start the server (ON THE SERVER)

```bash
hivemind-core listen
```

That's the whole command. **A first run needs no configuration.** `listen` takes
no flags. It comes up with sensible defaults and accepts satellite connections on port
5678 (WebSocket). HTTP is an [optional transport](server/transports.md).

The ports, TLS and the database backend are settings in `~/.config/hivemind-core/server.json`.
See [Server Configuration](reference/config.md), or run `hivemind-core print-config` to see
what's currently in effect. For now, leave it on defaults. Keep the server running, and use
another terminal for the next steps.

---

## Step 4: Register credentials for a satellite (ON THE SERVER)

A satellite needs its own identity before it can connect. Create one on the server:

```bash
hivemind-core add-client --name "my-satellite"
```

Output, after some log lines (you can ignore the `Can't watch` warnings):

```
Database backend: SQLiteDB
Credentials added to database!

Node ID: 1
Admin Privileges: False
Friendly Name: my-satellite
Access Key: 5a9e580a2773a262cbb23fe9759881ff
Password: 9b247ca66c7cd2b6388ad49ca504279d
Allowed Message Types: (none — the client is DENIED on every message)

NOTE: Allowed message types is empty — this client will be DENIED on every message.
      Grant access explicitly, e.g.:
      hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance 1
      (a client is admitted on the exact topic it sends: ovos.utterance.handle is
      the current name, recognizer_loop:utterance the legacy one)
      (admin status does not exempt a client from the message type whitelist)
```

Read that last note. A new client starts with an empty whitelist, and the assistant gets no
message from it until you grant a type. Step 5 does that.

Note the **Access Key** and **Password**. You'll hand them to the satellite next. In the
steps below, replace `<ACCESS_KEY>`, `<PASSWORD>` and `<NODE_ID>` with these values, and `<SERVER_IP>`
with the server's LAN IP from `hostname -I` (or `127.0.0.1` on a single machine).

> Want to choose your own key and password instead of generated ones? See the full
> `add-client` option list in [CLI Commands](reference/cli.md#add-client).

---

## Step 5: Grant the satellite a message type (ON THE SERVER)

The server denies every message type it has not been told to allow. Grant the satellite
both names of the utterance type, using the Node ID from Step 4:

```bash
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <NODE_ID>
```

The listener of the voice satellite sends `ovos.utterance.handle`. The satellite needs no
grant to *receive* the spoken answer.

Without this the satellite still connects and the connection test in Step 7 still passes,
but every utterance is denied and you get no answer. To check a grant, run
`hivemind-core policy test <ACCESS_KEY> ovos.utterance.handle`. It prints `"denied": false`
when the client may send that type.

Both sides report a denied message type. The server logs a `policy denied` line at INFO
level and sends the client a `hive.policy.denied` bus message with the denied type, a
code and a reason. A denied binary payload gets the same report.

A client that sends a HiveMind message without the permission for it, for example a
`BROADCAST`, gets no such report. The server closes its connection with code 4003.

`HiveMind-voice-sat` logs each `hive.policy.denied` message at WARNING, in a line with the word
`denied` and the type. If the denied type
is an utterance, `recognizer_loop:utterance` or `ovos.utterance.handle`, it also plays
the error sound. A denial of any other type is in the satellite log only.

The satellite plays the same error sound when you speak while it has no connection to
hivemind-core. Its log then has the line `no link to HiveMind`. Read the satellite log to
find out which of the two it is.

---

## Step 6: Install and configure the satellite (ON THE SATELLITE)

Now move to the device that will do the listening. Pick a satellite package. For a full
voice satellite, make and activate the virtual environment as in Step 1, with the same Python
check. Then install:

```bash
# Debian/Ubuntu: the ALSA microphone plugin compiles against these
sudo apt-get install -y build-essential python3-dev libasound2-dev

uv pip install --prerelease=allow "HiveMind-voice-sat[linux]" ovos-ww-plugin-precise-onnx
```

The second package runs the `hey mycroft` wake word. The `linux` extra installs the ALSA microphone plugin. On macOS, use
`"HiveMind-voice-sat[mac]"` and skip the `apt-get` line. The package without an extra has no
microphone plugin.

Not sure which satellite fits your hardware? See [Choosing a Satellite](satellites/index.md).

`HiveMind-voice-sat` also installs the `hivemind-client` CLI, used below to register the
satellite's identity. Hand it the credentials from Step 4 by writing its identity file:

```bash
hivemind-client --app voice-sat set-identity \
  --key <ACCESS_KEY> \
  --password <PASSWORD> \
  --host <SERVER_IP> \
  --port 5678 \
  --siteid living-room
```

This writes `~/.config/hivemind/voice-sat/_identity.json`. `hivemind-voice-sat` reads that file, so you only do this once. Put `--app voice-sat` before `set-identity`. Without it, the command changes the shared identity file of the device, or stops with an error when there is none.

Two different satellite programs on one device, for example `hivemind-voice-sat` and `hivemind-mic-satellite`, can each have their own identity file. The server refuses an access key that another identity already used, so repeat Steps 4 and 5 to get another key for the second program. Then run `set-identity` with that key and the `--app` name of the second program, here `mic-satellite`.

Two copies of the same program read the same file. For the names and for the shared file, see [Identity file](concepts/security.md#identity-file).

---

## Step 7: Test the connection (ON THE SATELLITE)

Before starting the microphone, confirm the satellite can actually reach the server:

```bash
hivemind-client --app voice-sat test-identity
```

Expected output:

```
== Identity successfully connected to HiveMind!
```

If that fails, fix it here. The error tells you if the server refused the key or the password,
or if the satellite did not reach the server. To correct a value, run `set-identity` again as
in Step 6. Keep `--app voice-sat` in the command, also when the error message shows
`set-identity` without it.

---

## Step 8: Start the satellite (ON THE SATELLITE)

```bash
hivemind-voice-sat
```

Or pass credentials directly instead of relying on the identity file:

```bash
hivemind-voice-sat --host <SERVER_IP> --key <ACCESS_KEY> --password <PASSWORD>
```

`hivemind-voice-sat` also accepts `--port`, `--siteid`, and `--selfsigned` (accept self-signed certificates).

---

## Step 9: Talk to it (ON THE SATELLITE)

Everything is running: hivemind-core on the server, the satellite listening. Speak to the
satellite:

> **"hey mycroft, what time is it?"**

The server answers this question without a download. The first question that Padatious and
Adapt, its first intent engines, do not match with high confidence makes the server download
another intent model, about 140 MB. Until the server has loaded that model, the satellite can
say that it did not understand. Wait a minute, and ask again.

**Success looks like:** the satellite plays a spoken reply with the current time. That round
trip (wakeword → your speech → the server's skill → a spoken answer) means the whole
path works. From here, adding a second device is just Steps 4 and 5 (register and grant)
plus Steps 6 to 8 (connect) again.

**No reply?**

- Confirm the satellite may send utterances. On the server, run
  `hivemind-core policy test <ACCESS_KEY> ovos.utterance.handle`. If it prints
  `"denied": true`, grant the type as in Step 5. Without the grant, the satellite connects but
  gives no answer. It plays the error sound and logs the denial at WARNING.
- If you hear the error sound and the satellite log has the line `no link to HiveMind`, check that
  `hivemind-core listen` still runs on the server.
- Check the satellite's terminal logs for connection or audio errors.
- Re-run `hivemind-client --app voice-sat test-identity` on the satellite to confirm it still reaches the server.
- `hivemind-voice-sat`'s **default STT and TTS are remote services** at `*.openvoiceos.pt` and `*.smartgic.io`. The satellite needs internet access whenever it listens or speaks, and your audio goes to those public servers. To keep speech on your own network, install local STT and TTS plugins on the satellite. See [Voice Satellite](satellites/voice-sat.md).
- Confirm `ovos-core` and `ovos-messagebus` are still running on the server (Step 1).

---

## Legacy and spec message type names

OVOS is renaming its bus topics to an `ovos.*` namespace, and both spellings are on the
wire during the move. A client record keeps the type exactly as you typed it, so
`allow-msg` with one spelling does not grant the other. Grant the spelling your satellite
sends, or grant both.

| Legacy name | Spec name |
| --- | --- |
| `recognizer_loop:utterance` | `ovos.utterance.handle` |
| `speak` | `ovos.utterance.speak` |
| `recognizer_loop:record_begin` | `ovos.listener.record.started` |
| `recognizer_loop:record_end` | `ovos.listener.record.ended` |
| `mycroft.mic.listen` | `ovos.mic.listen` |
| `mycroft.audio.play_sound` | `ovos.audio.play_sound` |

The full list is `MIGRATION_MAP` in `ovos_spec_tools`.

---

## Managing clients

That first satellite won't be your last. Everything you do to manage the ones that follow
happens with the same `hivemind-core` command you've already been using: listing who's
registered, removing a device, or changing what a client may do. A taste of the common
ones:

```bash
# List all registered clients
hivemind-core list-clients

# Remove a client (node id is a positional argument)
hivemind-core delete-client <NODE_ID>

# Allow a client to send another OVOS message type
hivemind-core allow-msg ovos.mic.listen <NODE_ID>

# Blacklist a skill, here alarms and timers
hivemind-core blacklist-skill "ovos-skill-alerts.openvoiceos" <NODE_ID>
```

`blacklist-skill` needs the exact skill ID. It accepts a wrong ID without an error, and then
blocks nothing. The log of `ovos-core` shows the ID of each skill that it loads.

For the full CLI reference see [CLI Reference](reference/cli.md) and [Permissions](concepts/security.md#permissions).

---

## Next steps

- [Choosing a Satellite](satellites/index.md): compare all satellite options
- [Permissions](concepts/security.md#permissions): restrict what each client can do
- [Auto Discovery](concepts/discovery.md): find hivemind-core automatically over the local network
- [Docker Deployment](server/docker.md): run hivemind-core in a container
- [Nested Hives](concepts/nested-hives.md): connect hivemind-core instances to other instances

---

**Next:** [Choosing a Satellite](satellites/index.md) to pick the right device for your hardware, or [Core Concepts](concepts/protocol.md) to understand how the protocol works.
