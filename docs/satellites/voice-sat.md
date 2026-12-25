# Voice Satellite
<!-- agent-hint
covers: install, quickstart, CLI flags, plugin configuration and failure behaviour of HiveMind-voice-sat
source: JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/__main__.py, JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/service.py, JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/gui.py, JarbasHiveMind/HiveMind-voice-sat:pyproject.toml, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf, OpenVoiceOS/ovos-dinkum-listener:ovos_dinkum_listener/service.py, OpenVoiceOS/ovos-stt-plugin-onnx-asr:pyproject.toml, TigreGotico/phoonnx:docs/ovos_plugin.md
generated: no
verify: mkdocs build --strict
see: mic-satellite.md
-->

At the thick end of the spectrum, the device does the listening *and* the hearing. The
[voice satellite](https://github.com/JarbasHiveMind/HiveMind-voice-sat) runs the whole speech
stack itself: microphone, wake word, transcription, and speech synthesis. It sends
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) text, never audio. The reply
comes back as text and the device speaks it aloud on its own.

To get an answer, you must grant only the utterance message types (see
[Quickstart](#quickstart)). The listener and the audio service also send their own bus events.
hivemind-core refuses each message type that you did not grant, and the satellite logs a
warning for it.

Point it at local speech plugins and your voice never leaves the room. The connection to the
server carries only text. It's the most private and the most connection-tolerant option. A
flaky network can't garble audio that was never sent. In exchange, it needs a board with real
CPU behind it (a Pi 4, a laptop, a mini PC).

!!! abstract "In a nutshell"
    - **On the device:** microphone, VAD, wake word, *and* STT + TTS.
    - **On hivemind-core:** skills, intents, reasoning. No [`hivemind-audio-binary-protocol`](../server/audio-binary-protocol.md) is required.
    - It sends only text, so audio never reaches the server and you pick your own STT/TTS regardless of what the server runs.
    - Heads-up: the *shipped defaults* (`ovos-stt-plugin-server` / `ovos-tts-plugin-server`) are remote HTTP services, so out of the box audio still leaves the device for transcription. Swap in local plugins for a fully on-device, offline satellite.

> **Note**: STT and TTS are chosen on the satellite, but the *shipped defaults*
> (`ovos-stt-plugin-server` / `ovos-tts-plugin-server`) are remote HTTP services
> that use public community servers. Audio stays off hivemind-core, but with the defaults it
> still leaves the device for transcription. For true on-device/offline operation,
> swap in local STT/TTS plugins (see [Configuration](#configuration)).

**What runs locally**: Microphone + VAD + Wakeword (+ STT + TTS if local plugins are configured)

**What hivemind-core provides**: Skills, intents, reasoning

---

## When to use it

- Devices with sufficient CPU/GPU (laptop, desktop, Raspberry Pi 4B or better)
- Maximum audio privacy — **only if** you swap in local STT/TTS plugins. The shipped
  defaults (`ovos-stt-plugin-server` / `ovos-tts-plugin-server`) send audio and
  reply text to public community servers.
- Low-latency interaction with local STT/TTS plugins (no audio round trip)
- Fully offline operation after initial model downloads — again, only with local
  STT/TTS plugins in place of the remote-server defaults

---

## Install

HiveMind-voice-sat needs Python 3.11 or later. On an older Python, the install fails.

On a Raspberry Pi, use a 64-bit operating system. The satellite installs
`ovos-vad-plugin-silero`, which needs `onnxruntime`, and PyPI has no `onnxruntime` package for
32-bit ARM.

```bash
# Linux (with the ALSA microphone plugin)
# Debian/Ubuntu: pip can compile the ALSA binding, which needs these packages
sudo apt-get install -y build-essential python3-dev libasound2-dev
pip install --pre "HiveMind-voice-sat[linux]>=2.3.2a2" ovos-ww-plugin-precise-onnx

# macOS (with the SoundDevice microphone plugin)
pip install --pre "HiveMind-voice-sat[mac]>=2.3.2a2" ovos-ww-plugin-precise-onnx
```

Use the commands for your platform. The package without an extra installs no microphone
plugin, and without one the listener does not start.

The second package runs the default `hey_mycroft` wake word. The satellite package does not
install it. Without it, the satellite uses a fallback whose model does not know the word
`mycroft` ([HiveMind-voice-sat#111](https://github.com/JarbasHiveMind/HiveMind-voice-sat/issues/111)).

---

## Quickstart

**1. On hivemind-core** — register a client:

```bash
hivemind-core add-client --name my-voice-sat
# note the Node ID, access_key and password printed
```

Make one client for each device. hivemind-core binds an access key to the Noise key of the
first device that connects with it, and refuses a second device with the same access key.
After you reinstall or replace a device, run
[`hivemind-core reset-noise-pin <node_id>`](../reference/cli.md#reset-noise-pin) on the server.

**2. On hivemind-core** — grant the client the utterance types:

```bash
hivemind-core allow-msg "ovos.utterance.handle" "recognizer_loop:utterance" <node_id>
```

The listener sends one of these two types, and hivemind-core admits a client only on the
exact type that it sends. Without the grant the satellite connects, but hivemind-core
refuses each utterance. The satellite then plays an error sound and logs a warning.

**3. On the satellite** — run it:

```bash
hivemind-voice-sat --host <server_host> --key <access_key> --password <password>
```

Say your wakeword. The STT plugin of the satellite gives the text, and the satellite sends the
utterance text to hivemind-core. With the default STT plugin, a remote server makes the
transcription.

!!! tip "Pairing by sound (no `--password`)"
    If you start voice-sat **without** a `--password` (and none is stored in the
    identity file), it waits for the credentials to arrive over sound through
    [hivemind-ggwave](https://github.com/JarbasHiveMind/hivemind-ggwave). hivemind-core does
    not start the pairing: you run a script on the server, and then grant the message types.
    See [Audio pairing](../concepts/discovery.md#audio-pairing-ggwave) for the steps and the
    minimum releases. An older release can send the credentials to a public web service. This
    feature is a proof-of-concept.

---

## CLI reference

```
Usage: hivemind-voice-sat [OPTIONS]

  connect to HiveMind

Options:
  --host TEXT      hivemind host
  --key TEXT       Access Key
  --password TEXT  Password for key derivation
  --port INTEGER   HiveMind port number
  --selfsigned     accept self signed certificates
  --siteid TEXT    location identifier for message.context
  --help           Show this message and exit.
```

All flags except `--selfsigned` fall back to the identity file. The satellite adds `ws://` to a
host that has no `ws://` or `wss://` prefix. The port is 5678 when the flag and the identity
file give none. Write that file with
`hivemind-client --app voice-sat set-identity --key KEY --password PASSWORD --host HOST`.

---

## Configuration

Because the whole speech stack runs here, this is where you get to choose every piece of
it — which recogniser, which voice, which wake word. It's standard OVOS configuration in
`~/.config/mycroft/mycroft.conf`. The example below shows the shipped remote STT/TTS. To
go fully offline, this is the block where you swap in local plugins.

Example:

```json
{
  "listener": {
    "VAD": {
      "module": "ovos-vad-plugin-silero"
    },
    "wake_word": "hey_mycroft"
  },
  "hotwords": {
    "hey_mycroft": {
      "module": "ovos-ww-plugin-precise-onnx"
    }
  },
  "stt": {
    "module": "ovos-stt-plugin-server"
  },
  "tts": {
    "module": "ovos-tts-plugin-server"
  }
}
```

### Local STT and TTS

For a local setup, install a local STT plugin and a local TTS plugin:

```bash
pip install --pre "ovos-stt-plugin-onnx-asr[cpu]" "phoonnx[espeak]"
```

Then replace the `stt` and `tts` blocks. This example has an English voice:

```json
{
  "stt": {
    "module": "ovos-stt-plugin-onnx-asr"
  },
  "tts": {
    "module": "ovos-tts-plugin-phoonnx",
    "ovos-tts-plugin-phoonnx": {
      "voice": "OpenVoiceOS/pipertts_en-US_miro"
    }
  }
}
```

Each plugin downloads its model the first time it needs it. See
[ovos-stt-plugin-onnx-asr](https://github.com/OpenVoiceOS/ovos-stt-plugin-onnx-asr) and
[phoonnx](https://github.com/TigreGotico/phoonnx).

### Plugin slots

All plugin slots are swappable via [ovos-plugin-manager](https://github.com/OpenVoiceOS/ovos-plugin-manager).
The OpenVoiceOS manual describes the
[listener](https://openvoiceos.github.io/beta-technical-manual/speech-service/),
[STT plugins](https://openvoiceos.github.io/beta-technical-manual/stt-plugins/),
[TTS plugins](https://openvoiceos.github.io/beta-technical-manual/tts-plugins/),
[wake word plugins](https://openvoiceos.github.io/beta-technical-manual/wake-word-plugins/) and
[PHAL](https://openvoiceos.github.io/beta-technical-manual/phal/).

| Plugin type | Config key | Required |
|---|---|---|
| Microphone | `listener.microphone.module` | Yes |
| VAD | `listener.VAD.module` | Yes |
| Wakeword | `hotwords.<name>.module` (`listener.wake_word` selects `<name>`) | Yes (can skip with continuous listening) |
| STT | `stt.module` | Yes |
| TTS | `tts.module` | Yes |
| G2P | `g2p.module` | No |
| Media playback | various | No |
| Audio/Dialog transformers | various | No |
| PHAL | `PHAL.ovos-phal-...` | No |

The satellite starts PHAL only when `ovos-PHAL` is installed (`pip install --pre ovos-PHAL`).

---

## Display

The satellite can show the GUI of the skills on its own display. It needs these items:

- The `gui` extra (`HiveMind-voice-sat[gui]`), which installs ovos-gui.
- The `tornado` package. The `gui` extra does not install it, and the display host does not
  start without it.
- A GUI adapter plugin for your display.
- `gui.satellite.enabled` set to `true` in `mycroft.conf`.

On Linux, use `ovos-microphone-plugin-sounddevice>=0.0.4a1` with the `gui` extra, in place of the
`linux` extra. The `gui` extra needs ovos-plugin-manager 3, and `ovos-microphone-plugin-alsa` does
not accept that version. The SoundDevice plugin needs the PortAudio library (`libportaudio2` on
Debian and Ubuntu).

The [GUI host guide](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/docs/gui.md)
gives the configuration. It names the
[ovos-legacy-mycroft-gui-plugin](https://github.com/OpenVoiceOS/ovos-legacy-mycroft-gui-plugin)
adapter, which has no release on PyPI.

---

## When something fails

While the link to hivemind-core is down, the satellite drops the messages for the server. For
a lost question it plays the error sound.

The satellite exits with status 1 when the listener fails or when hivemind-core refuses the
client, for example for an access key that hivemind-core does not know. A wrong password does
not stop the satellite at the first attempt. The satellite logs the handshake failure and tries
the connection again. By default, after 5 failed handshakes for one access key in 60 seconds,
hivemind-core refuses the next attempt, and the satellite exits with status 1.

Run the satellite under a service manager that restarts it on failure. See the
[deployment guide](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/docs/deployment.md).

---

## How it differs from other satellites

Unlike the [mic satellite](mic-satellite.md) and the [voice relay](voice-relay.md), voice-sat
sends **text utterances** to hivemind-core. No audio reaches hivemind-core. hivemind-core only
needs to run skills and return text responses. It does not need the
[audio binary protocol](../server/audio-binary-protocol.md).

With the default remote STT/TTS plugins, audio still goes to the configured speech server for
transcription. Use local plugins to keep all audio on-device.

You also choose your own STT and TTS plugins, independent of any hivemind-core configuration.
[Choosing a Satellite](index.md) compares the satellites.

---

## Next

Give hivemind-core something to answer with: set up an [OVOS Skills backend](../server/ovos-server.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_voice_satellite/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/hivemind_voice_satellite/__main__.py) — CLI flags (`--host --key --password --port --selfsigned --siteid`) and the ggwave audio-password pairing path
- [`hivemind_voice_satellite/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/hivemind_voice_satellite/service.py) — the listener (microphone, VAD, wake word and STT), and the behaviour when the link fails or hivemind-core refuses a message. `__main__.py` starts the TTS service of ovos-audio
- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/pyproject.toml) — shipped default plugins (`ovos-stt-plugin-server` / `ovos-tts-plugin-server`, remote HTTP) and `hivemind-ggwave`
