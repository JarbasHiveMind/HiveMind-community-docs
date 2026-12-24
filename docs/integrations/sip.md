# SIP / baresip Bridge

Turn your hive into something you can call on the phone. The
[HiveMind-baresip-bridge](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge)
answers ordinary SIP calls with [baresip](https://github.com/baresip/baresip), a SIP
softphone, and turns the call into a voice conversation with your hive. There's no
wakeword: an answered call is the activation signal. The caller's speech reaches the hive,
and the bridge plays the replies into the call.

!!! abstract "In a nutshell"
    - Runs the `hivemind-baresip-bridge` console command, wrapping a local `baresip` process.
    - No wakeword: an answered call *is* the activation. Local VAD segments the caller's speech.
    - The server makes the speech. The bridge asks for the audio of each reply with `speak:b64_audio`, so the client needs a grant for that type.
    - Spoken replies need release 0.1.4a1 or later of the bridge.

!!! tip "Beginner's mental model"
    A phone call to your hive works like a voice satellite, except the microphone is a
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
plugin. It does not install them, and the first call fails without them. The two above match the
default OVOS configuration. `ovos-stt-plugin-server` sends the voice of the caller to a public
server. For a different plugin, set `stt.module` in `~/.config/mycroft/mycroft.conf`.

A working `baresip` binary must be on `PATH` (`apt install baresip` on
Debian/Ubuntu), or build the Dockerfile in the
[repository](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge), which installs one:
`docker build -t hivemind-baresip-bridge .`.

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

`allowlist` restricts which caller numbers get answered; leave it empty to accept any
caller. The HiveMind credentials are separate. Pass them as flags, or store them once:

```bash
hivemind-client --app baresip-bridge set-identity --key KEY --password PASSWORD --host HOST
```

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

---

## Run

```bash
hivemind-baresip-bridge --host ws://core.example.com --key <access-key> --password <password>
```

Call the SIP extension you configured and speak. The bridge log shows each transcribed
utterance as `STT [<caller>]: <text>`. Then you hear the answer in the call. The bridge accepts
one call at a time and rejects a second one.

---

## Source

Validated against the HiveMind source.

- [`README.md`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/blob/HEAD/README.md) — architecture, install, configuration
- [`docs/setup.md`](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge/blob/HEAD/docs/setup.md) — full Asterisk walkthrough and troubleshooting
