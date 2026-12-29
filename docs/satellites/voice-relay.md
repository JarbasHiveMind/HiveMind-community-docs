# Voice Relay
<!-- agent-hint
covers: Install, pairing, permissions, configuration and audio flow of the HiveMind voice relay.
source: JarbasHiveMind/HiveMind-voice-relay:hivemind_voice_relay/__main__.py, JarbasHiveMind/HiveMind-voice-relay:hivemind_voice_relay/service.py, JarbasHiveMind/HiveMind-voice-relay:pyproject.toml, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, OpenVoiceOS/ovos-audio:ovos_audio/service.py, OpenVoiceOS/ovos-dinkum-listener:ovos_dinkum_listener/service.py
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

The mic satellite forwards all the speech that it detects; the voice relay waits to be spoken to.
It listens for the wake word right there on the device, and only once you say it does
any audio leave the room. Silence stays silent. That one change — a wake word on the
device — buys you two things at once: far less traffic on the network, and the quiet
comfort of knowing the microphone isn't shipping your kitchen conversations upstream
between commands. Transcription and speech still happen on the server, so the relay
needs a capable-enough board to run a wake-word engine (a Pi 3 or 4 is plenty) but
nothing heavier.

!!! abstract "In a nutshell"
    - **On the device:** microphone, VAD, and the wake word.
    - **On hivemind-core:** STT and TTS — see the [server requirements](#server-requirements).
    - Audio only leaves the device after the wake word fires, saving bandwidth and keeping more to yourself than the [mic satellite](mic-satellite.md) does.
    - The server operator owns the STT and TTS engines and voice — the "HiveMind as a service" model — so a relay can't swap in speech engines of its own.

---

## When to use it

- Devices with enough CPU for a wakeword engine (Raspberry Pi 3/4, similar)
- Deployments where you want STT/TTS to be centrally governed (HiveMind as a service)
- Scenarios where audio should not leave the device until activation (latency + privacy)
- Multi-user or at-scale service deployments

---

## The service model

Voice-relay's architecture has a specific meaning: STT and TTS run inside the hive (the [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) plugin on [`hivemind-core`](https://github.com/JarbasHiveMind/HiveMind-core)) and are gated by the same access-key authentication as all other HiveMind messages. The hivemind-core operator chooses the STT engine, TTS engine, and voice. A relay satellite cannot override them.

This is the difference from [voice-sat](voice-sat.md): a voice-sat can point at any STT/TTS plugin it likes. A relay cannot.

---

## Install

The ALSA microphone plugin needs `pyalsaaudio`. PyPI has it as source only, so `pip`
compiles it when your package index has no wheel. On Debian or Ubuntu, install the build
tools first:

```bash
sudo apt-get install -y build-essential python3-dev libasound2-dev
```

Then install the satellite:

```bash
pip install --pre HiveMind-voice-relay
```

The [HiveMind-voice-relay](https://github.com/JarbasHiveMind/HiveMind-voice-relay) package
installs a microphone plugin, a VAD plugin, and the plugin of the default `hey_mycroft`
wake word. It needs Python 3.11 or later.

!!! warning "32-bit ARM"
    The VAD plugin and the wake word plugin need `onnxruntime`, and PyPI has no
    `onnxruntime` package for 32-bit ARM. On a Raspberry Pi, use a 64-bit operating system.

---

## Server requirements

The relay needs STT and TTS on the server, usually from an audio plugin of hivemind-core.
This page uses `hivemind-audio-binary-protocol`. For STT and TTS on Wyoming servers, use
[hivemind-wyoming-binary-protocol](https://github.com/JarbasHiveMind/hivemind-wyoming-binary-protocol)
instead.
With `ovos-audio` 2.1.0a1 or later, `ovos-audio` and `ovos-dinkum-listener` next to
hivemind-core do not replace the audio plugin. Without the plugin, `ovos-dinkum-listener`
answers the STT request, but the TTS audio of `ovos-audio` does not reach the satellite.
With an older `ovos-audio` release and `ovos-dinkum-listener` 0.5.1a9 or later (a prerelease),
the two services answer both requests of a relay in base64 mode. The stable `ovos-dinkum-listener`
0.5.0 cannot read the audio of HiveMind-voice-relay 1.4.2a1 or later.

When an audio plugin runs together with these services, only the plugin answers the requests.
This needs hivemind-core 5.4.22a1 or later, and one of these plugins:

- `hivemind-audio-binary-protocol` 2.3.2a1 or later
- `hivemind-wyoming-binary-protocol` 0.2.1a1 or later, for the servers in its configuration

With an older release, a service can answer the same request a second time.

hivemind-core also needs an agent behind it. Without an agent, each question gets silence.
The [Quick Start](../quickstart.md) sets up OpenVoiceOS as the agent.

See [Audio Binary Protocol](../server/audio-binary-protocol.md).

---

## Quickstart

> **Pre-flight:** wakeword runs locally, but after activation this satellite sends audio to hivemind-core, so **hivemind-core MUST provide STT and TTS**, for example with the [Audio Binary Protocol](../server/audio-binary-protocol.md) plugin. See the [server requirements](#server-requirements).
Without a speech service the satellite connects, but nothing answers its audio. The satellite logs `Timeout waiting for STT transcriptions` and looks silent.

**1. On hivemind-core** — register a client:

```bash
hivemind-core add-client --name my-voice-relay
```

Make one client for each device. hivemind-core binds an access key to the Noise key of the
first device that connects with it, and refuses a second device with the same access key.
After you reinstall or replace a device, run
[`hivemind-core reset-noise-pin <node_id>`](../reference/cli.md#reset-noise-pin) on the server.

**2. On hivemind-core** — grant the client the message types it needs. A new client
starts with an empty whitelist and cannot send bus messages or binary audio until you grant a type.
One `allow-msg` call takes several message types, with the node ID last. This form needs
`hivemind-core` 5.2.4a2 or later, which is a prerelease (`pip install --pre -U hivemind-core`):

```bash
hivemind-core allow-msg "recognizer_loop:utterance" "recognizer_loop:b64_transcribe" "speak:b64_audio" <node_id>
```

Leaving out `speak:b64_audio` is the most common reason a relay hears fine but never speaks a
reply. hivemind-core sends a `hive.policy.denied` response. HiveMind-voice-relay 1.4.7a1 or
later logs each kind of denial one time, in a line with the text `hivemind-core denied`. An
older release logs nothing.

**3. On the satellite** — write the identity file:

```bash
hivemind-client --app voice-relay set-identity \
  --key <access_key> \
  --password <password> \
  --host <server_host>
```

**4. Run:**

```bash
hivemind-voice-relay
```

**5. Say your wake word.** Default is `hey mycroft`. To change it, see [Wake word](#wake-word).

The relay does not start to listen on its own after a reply. When a skill asks a question,
say the wake word again before you answer.

---

## CLI flags

```
Usage: hivemind-voice-relay [OPTIONS]

  connect to HiveMind Sound Server

Options:
  --host TEXT      hivemind host
  --key TEXT       Access Key
  --password TEXT  Password for key derivation
  --port INTEGER   HiveMind port number
  --selfsigned     accept self signed certificates
  --siteid TEXT    location identifier for message.context
  --help           Show this message and exit.
```

When you omit `--host`, `--key`, `--password`, `--port` or `--siteid`, the relay reads the
value from the `voice-relay` identity file. If neither gives a port, the port is 5678. A
host with no scheme gets `ws://`.

---

## Configuration

voice-relay reads `~/.config/mycroft/mycroft.conf`.

| Plugin type | Config key | Required |
|---|---|---|
| Microphone | `listener.microphone.module` | Yes |
| VAD | `listener.VAD.module` | Yes |
| Wakeword | `listener.wake_word` | Yes |
| G2P | `g2p.module` | No |
| Media playback | various | No |
| PHAL | `PHAL.ovos-phal-...` | No |
| Audio transformers | `audio_transformers` | No |
| Utterance transformers | `utterance_transformers` | No |
| Dialog transformers | `dialog_transformers` | No |
| TTS transformers | `tts_transformers` | No |
| STT transport | `stt_transport` (`b64` or `binary`) | No |
| TTS transport | `tts_transport` (`b64` or `binary`) | No |

The transformer plugins run on this device. A plugin loads when it is installed here and
its section names it. Enable each plugin on the satellite or on the server, not on both.
HiveMind-voice-relay 1.4.7a1 or later runs a TTS transformer plugin one time on each reply. An
older release runs it two times.

The OpenVoiceOS manual describes each plugin type:
[microphone](https://openvoiceos.github.io/beta-technical-manual/mic-plugins/),
[VAD](https://openvoiceos.github.io/beta-technical-manual/vad-plugins/),
[wake word](https://openvoiceos.github.io/beta-technical-manual/wake-word-plugins/),
[G2P](https://openvoiceos.github.io/beta-technical-manual/g2p-plugins/),
[transformers](https://openvoiceos.github.io/beta-technical-manual/transformer-plugins/) and
[PHAL](https://openvoiceos.github.io/beta-technical-manual/phal/). PHAL is optional, and
the relay package does not install it: `pip install --pre ovos-PHAL`.

### Wake word

`listener.wake_word` is the name of an entry in the `hotwords` section, not a plugin name.
The entry sets the plugin in `module`. To use a different wake word, install its plugin and
set both keys. This example uses the Vosk plugin:

```bash
pip install --pre ovos-ww-plugin-vosk
```

```json
{
  "listener": {"wake_word": "hey_computer"},
  "hotwords": {
    "hey_computer": {
      "module": "ovos-ww-plugin-vosk",
      "samples": ["hey computer"],
      "rule": "fuzzy",
      "lang": "en-US"
    }
  }
}
```

---

## How audio flows

Unlike the [mic satellite](mic-satellite.md), the relay detects the wake word on the
device, and the transcript comes back to the relay. No audio leaves the device until the
wake word fires:

```
[Microphone] → [Wakeword detector] → [record until VAD hears silence, 8 s at most]   (on the satellite)
    → recognizer_loop:b64_transcribe → [hivemind-audio-binary-protocol: STT]
    → transcript back to the satellite
    → recognizer_loop:utterance → [hivemind-core → agent: intents and skills]
    → speak → satellite
    → speak:b64_audio → [hivemind-audio-binary-protocol: TTS]
    → speak:b64_audio.response → [the satellite plays the audio]
```

After the wakeword triggers, the relay sends base64 audio in `recognizer_loop:b64_transcribe`. It requests TTS with `speak:b64_audio`, and the audio comes back in `speak:b64_audio.response`.

This is the default. The top-level `stt_transport` and `tts_transport` keys in `mycroft.conf` can each be set to `binary`. Binary mode needs a binary protocol plugin on hivemind-core, for example `hivemind-audio-binary-protocol`. Binary TTS needs a grant for `speak:synth` instead of `speak:b64_audio`.

---

## Next

Set up the server side: [Audio Binary Protocol](../server/audio-binary-protocol.md).
Compare the other devices: [Satellites](index.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_voice_relay/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/service.py) — default base64-over-bus transport and the `stt_transport` / `tts_transport` options: STT via `recognizer_loop:b64_transcribe`, TTS via `speak:b64_audio`
- [`hivemind_voice_relay/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/__main__.py) — CLI flags (`--host --key --password --port --selfsigned --siteid`)
- [`docs/architecture.md`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/docs/architecture.md) — local mic + VAD + wakeword, server-owned STT/TTS
