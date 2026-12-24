# SIP / baresip Bridge
<!-- agent-hint
covers: SIP phone calls to HiveMind through HiveMind-baresip-bridge: install, SIP settings, permissions, run and Docker image
source: JarbasHiveMind/HiveMind-baresip-bridge:hivemind_baresip_bridge/__main__.py, JarbasHiveMind/HiveMind-baresip-bridge:hivemind_baresip_bridge/config.py, JarbasHiveMind/HiveMind-baresip-bridge:hivemind_baresip_bridge/bridge.py, JarbasHiveMind/HiveMind-baresip-bridge:Dockerfile, JarbasHiveMind/HiveMind-baresip-bridge:pyproject.toml, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

Turn your hive into something you can call on the phone. The
[HiveMind-baresip-bridge](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge)
answers ordinary SIP calls with [baresip](https://github.com/baresip/baresip), a SIP
softphone, and turns the call into a voice conversation with your hive. There's no
wakeword: an answered call is the activation signal. The caller's speech reaches the hive,
and the bridge plays the replies into the call.

!!! abstract "In a nutshell"
    - Runs the `hivemind-baresip-bridge` console command, wrapping a local `baresip` process with [baresipy](https://github.com/TigreGotico/baresipy).
    - No wakeword: an answered call *is* the activation. Local VAD segments the caller's speech.
    - The server makes the speech. The bridge asks for the audio of each reply with `speak:b64_audio`, so the client needs a grant for that type.
    - Spoken replies need release 0.1.4a1 or later of the bridge.

!!! tip "Beginner's mental model"
    A phone call to your hive works like a [voice satellite](../satellites/voice-sat.md), except the microphone is a
    phone call instead of a room. Whoever calls in gets to talk to your assistant.

---

## Getting a SIP account

You need something that can route a call to baresip:

- **Self-host [Asterisk](https://www.asterisk.org/)**, a SIP server, and register two
  extensions on it — one for the bridge, one for whatever device calls in. Asterisk
  only needs to be reachable by baresip and the calling device, so a LAN or a Tailscale
  network is enough; it doesn't need to be public. The extension number and password
  become the bridge's `sip_user` / `sip_password`, and the Asterisk host becomes
  `sip_gateway`.
- **Use a SIP trunk provider.** Any VoIP reseller selling SIP trunking gives you a
  username, password, and gateway hostname — the same three values, at the cost of a
  subscription, but with a real phone number the public can dial.

---

## Install

```bash
pip install --pre HiveMind-baresip-bridge ovos-vad-plugin-silero ovos-stt-plugin-server
```

The bridge finds the end of each sentence and makes the text itself, so it needs a VAD and an STT
plugin. It does not install them, and the first call fails without them
([issue #49](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/issues/49)). The two above
match the default OVOS configuration. `ovos-stt-plugin-server` sends the voice of the caller to a
public server.

The language of the caller comes from `lang` in `~/.config/mycroft/mycroft.conf` (default `en-US`).
Set it for a different language. A `lang` in the `stt` section overrides it. The `--lang` flag does
not change the speech-to-text language. It sets the language of a reply that names none.

For a different plugin, set `stt.module` (speech to text) or `listener.VAD.module` (voice activity
detection) in the same file. The OpenVoiceOS manual describes
[VAD plugins](https://openvoiceos.github.io/beta-technical-manual/vad-plugins/), the
[STT server](https://openvoiceos.github.io/beta-technical-manual/stt-server/) and the
[configuration](https://openvoiceos.github.io/beta-technical-manual/config/).

A working `baresip` binary and `ffmpeg` must be on `PATH` (`apt install baresip ffmpeg` on
Debian/Ubuntu), or build the Dockerfile in the
[repository](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge), which installs both:
`docker build -t hivemind-baresip-bridge .`.

!!! warning "Limit with baresip 1.0.0"
    With baresip 1.0.0, the bridge can end the call when it plays a reply. A second caller can also
    stay ringing ([issue #47](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/issues/47)).
    Debian 12, Ubuntu 22.04, Ubuntu 24.04 and the Dockerfile of the repository install 1.0.0. Use
    baresip 1.1.0 or later, for example from Debian 13.

---

## Configuration

SIP settings live in a JSON file, `~/.hivemind_baresip_bridge.json` by default:

```json
{
  "sip_user": "1000",
  "sip_password": "secret",
  "sip_gateway": "sip.example.com",
  "sip_transport": "udp",
  "auto_answer": true,
  "allowlist": []
}
```

Environment variables override the file, and command flags override both:

| Setting | Variable | Flag |
| :--- | :--- | :--- |
| File path | `HIVEMIND_BARESIP_CONFIG` | `--sip-config` |
| `sip_user` | `HIVEMIND_BARESIP_SIP_USER` | `--sip-user` |
| `sip_password` | `HIVEMIND_BARESIP_SIP_PASSWORD` | `--sip-password` |
| `sip_gateway` | `HIVEMIND_BARESIP_SIP_GATEWAY` | `--sip-gateway` |
| `sip_transport` (`udp`, `tcp`, `tls`) | `HIVEMIND_BARESIP_SIP_TRANSPORT` | `--sip-transport` |
| `auto_answer` | none | `--no-auto-answer` |

Without `sip_gateway`, the bridge does not register, and it uses SIP URIs as given. Leave
`auto_answer` set to `true`. With `false`, the console command does not answer any call.

`allowlist` restricts which callers get answered. Leave it empty to accept any caller. An entry is
one of these:

- a phone number or SIP user, on any host
- a `user@host`
- a full SIP URI
- the full caller string from baresip

When the list has entries, the bridge rejects a caller whose display name contains `:`, unless an
entry is the full caller string. The allowlist is a filter, not authentication. The bridge does not
verify the caller identity that the SIP peer reports.

The HiveMind credentials are separate. The server runs
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) (see the
[quick start](../quickstart.md)). Create the credentials there with
[`hivemind-core add-client`](../reference/cli.md#add-client), shown under
[Permissions](#permissions). It prints the access key, the password and the Node ID.

Pass the key and password as flags, or store them once on the bridge machine. The
[`set-identity`](../reference/cli.md#set-identity) command comes from
[hivemind-websocket-client](https://github.com/JarbasHiveMind/hivemind-websocket-client):

```bash
hivemind-client --app baresip-bridge set-identity --key KEY --password PASSWORD --host HOST
```

For the HiveMind connection, `hivemind-baresip-bridge` also takes `--port`, `--selfsigned` (accept a
self-signed certificate) and `--siteid`.

---

## Permissions

```bash
hivemind-core add-client --name baresip-bridge
hivemind-core allow-msg "recognizer_loop:utterance" "speak:b64_audio" "baresip.dtmf" "recognizer_loop:speech.recognition.unknown" <id>
```

`<id>` is the Node ID printed by `add-client` above. `speak:b64_audio` lets the bridge ask for
the audio of a reply. Without it the call stays silent. `baresip.dtmf` lets the bridge report
phone keypad tones (DTMF) pressed during the call, for IVR-style menus.
`recognizer_loop:speech.recognition.unknown` lets the bridge report STT failures
(unintelligible or silent audio) to hivemind-core. The caller hears no prompt for such a
failure.

The server must also have a component that answers `speak:b64_audio`, such as the
[audio binary protocol](../server/audio-binary-protocol.md) plugin with a TTS plugin.

The server also needs an agent that answers the text. With no agent, each question gets silence.

---

## Run

```bash
hivemind-baresip-bridge --host ws://core.example.com --key <access-key> --password <password>
```

Call the SIP extension you configured and speak. The bridge log shows each transcribed
utterance as `STT [<caller>]: <text>`. Then you hear the answer in the call. The bridge accepts
one call at a time and rejects a second one.

### Run the Docker image

The image does not read `~/.hivemind_baresip_bridge.json`. It writes its own SIP settings from
`SIP_USER`, `SIP_PASSWORD` and `SIP_GATEWAY`. These settings use UDP transport, auto-answer and an
empty allowlist, so the bridge answers every caller.

The bridge keeps its Noise key in `/app/config/hivemind`, so mount a volume there. Without the
volume, each new container makes a new key, and hivemind-core refuses it. The server also refuses
the container when the access key connected from another installation. To clear the refusal, run
[`hivemind-core reset-noise-pin <id>`](../reference/cli.md#reset-noise-pin) on the server.

```bash
docker run --network host \
  -v hivemind-baresip:/app/config/hivemind \
  -e HIVEMIND_HOST=ws://core.example.com -e HIVEMIND_PORT=5678 \
  -e HIVEMIND_ACCESS_KEY=<access-key> -e HIVEMIND_PASSWORD=<password> \
  -e SIP_USER=1000 -e SIP_PASSWORD=secret -e SIP_GATEWAY=sip.example.com \
  hivemind-baresip-bridge
```

To change the OVOS settings, mount a `mycroft.conf` at `/app/config/mycroft/mycroft.conf`.

---

## Source

Validated against the HiveMind source.

- [`README.md`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/blob/HEAD/README.md) — install and quickstart
- [`docs/setup.md`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/blob/HEAD/docs/setup.md) — SIP account, server, speech plugins, Docker and troubleshooting
- [`docs/reference.md`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/blob/HEAD/docs/reference.md) — options, SIP settings, allowlist, messages and limits
- [`demo/asterisk`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/tree/HEAD/demo/asterisk) — example Asterisk configuration

For the install, Docker and permission commands, use this page.
