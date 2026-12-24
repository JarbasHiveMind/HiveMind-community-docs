# Microphone Satellite
<!-- agent-hint
covers: install, quickstart, configuration and audio flow of hivemind-mic-satellite
source: JarbasHiveMind/hivemind-mic-satellite:hivemind_mic_sat/__init__.py, JarbasHiveMind/hivemind-mic-satellite:pyproject.toml, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf, OpenVoiceOS/ovos-utils:ovos_utils/sound.py, OpenVoiceOS/ovos-PHAL:ovos_PHAL/service.py
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

Take an old Raspberry Pi Zero, plug in a microphone, and let it do almost nothing but
listen. The [mic satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite) runs just enough to notice *when* someone is speaking — a
microphone and voice-activity detection — and streams that audio straight to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). It doesn't even wait for a wake word; the server handles that too, along
with the transcription, the skills, and the spoken reply. That makes it the simplest
software satellite to run and the least demanding on the device. The trade-off is candid:
because it forwards every scrap of detected speech, it's chatty on the network and leans
hard on the server, so it's happiest on a small, fast home LAN.

!!! abstract "In a nutshell"
    - **On the device:** a microphone and VAD to listen. A speaker and an audio player program play the replies.
    - **On hivemind-core:** wakeword, STT, intents, and TTS — which means the server needs [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) installed.
    - It streams every VAD-gated segment of speech as binary `RAW_AUDIO`, so it's bandwidth-heavy — a good fit for a handful of devices on a homelab LAN.
    - Serving many users or running at scale? Reach for [voice-relay](voice-relay.md) instead — it holds audio back until a local wake word fires.

---

## When to use it

- Devices with very limited CPU/RAM (Raspberry Pi Zero, recycled phones)
- Scenarios where you want zero local model downloads
- Personal homelab with a handful of devices on a fast LAN

---

## When not to use it

mic-satellite streams every detected voice segment to hivemind-core continuously (VAD-gated but not wakeword-gated). This is bandwidth-intensive and puts the full STT load on the server for all speech activity. It is appropriate for a small homelab. For a deployment serving multiple users, prefer [voice-relay](voice-relay.md) — local wakeword means audio only leaves the device after activation.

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
pip install --pre hivemind-mic-satellite ovos-microphone-plugin-alsa ovos-vad-plugin-silero
```

The package itself depends on no microphone or VAD plugin. Install the ones that your
`mycroft.conf` names. The two above match the [example](#configuration).

The satellite plays sounds and replies through an audio player program. For WAV audio,
install one of `play` (SoX), `pw-play`, `paplay` or `aplay`. For MP3 audio, install one of
`play`, `pw-play` or `mpg123`.

Requires Python 3.11 or later.

!!! warning "32-bit ARM, which includes the first Pi Zero"
    `ovos-vad-plugin-silero` does not install on 32-bit ARM. It needs `onnxruntime`, and
    PyPI has no `onnxruntime` package for that platform. Use the WebRTC VAD plugin:

    ```bash
    pip install --pre hivemind-mic-satellite ovos-microphone-plugin-alsa ovos-vad-plugin-webrtcvad
    ```

    Set `listener.VAD.module` to `ovos-vad-plugin-webrtcvad` in `mycroft.conf`. PyPI has no
    32-bit ARM wheel of `webrtcvad-wheels`, which the plugin needs. When your package index
    has no wheel, `pip` compiles it with the build tools above.

---

## Server requirements

hivemind-core must have `hivemind-audio-binary-protocol` installed and configured. On its own, hivemind-core does not handle audio.

hivemind-core also needs an agent behind it. Without an agent, each question gets silence.
The [Quick Start](../quickstart.md) sets up OpenVoiceOS as the agent.

See [Audio Binary Protocol](../server/audio-binary-protocol.md).

---

## Quickstart

> **Pre-flight:** this satellite sends audio to hivemind-core. **hivemind-core MUST have the [Audio Binary Protocol](../server/audio-binary-protocol.md) configured**. The protocol provides VAD-gated STT, TTS and wakeword detection. Without it, the satellite connects, but hivemind-core ignores the audio and only logs a warning on the server. The satellite gets no error, so it looks silent.

**1. On hivemind-core** — register a client:

```bash
hivemind-core add-client --name my-mic-sat
# note the Node ID, access_key and password printed
```

Make one client for each device. hivemind-core binds an access key to the Noise key of the
first device that connects with it, and refuses a second device with the same access key.
After you reinstall or replace a device, run
[`hivemind-core reset-noise-pin <node_id>`](../reference/cli.md#reset-noise-pin) on the server.

**2. On hivemind-core** — grant the client the message types it needs:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" "speak:synth" <node_id>
```

A client with an empty whitelist cannot send bus messages or the binary audio this
satellite streams. Any granted type admits the audio. The first type admits the transcript
that the server injects for this client.

The second type admits the request for the reply audio. The satellite sends `speak:synth`
to get it. Without this grant, the server policy drops the request, and you hear no spoken
reply.

hivemind-core answers with `hive.policy.denied`. hivemind-mic-satellite 0.10.11a1 or later
logs each kind of denial one time, in a line that starts with `hivemind-core denied`. An older
release logs nothing.

**3. On the satellite** — write the identity file:

```bash
hivemind-client --app mic-satellite set-identity \
  --key <access_key> \
  --password <password> \
  --host <server_host_or_ip>
```

**4. Run:**

```bash
hivemind-mic-sat
```

Or pass credentials directly without storing them:

```bash
hivemind-mic-sat --key <key> --password <password> --host <host> --port 5678 --siteid kitchen
```

The full flag set is `--key --password --host --port --siteid`. Each falls back to the
identity file written by `hivemind-client --app mic-satellite set-identity`.

**5. Check it.** The log shows `== connected to HiveMind` and `Listener Loop Started`.

Say the wake word of the server, then a command. The satellite plays a sound when the
server detects the wake word. The log then shows `UTTERANCE:` and `SPEAK:`, and you hear
the reply.

The server selects the wake word. It is `wake_word` in the plugin block under
`binary_protocol` (`hey_mycroft` in the
[example](../server/audio-binary-protocol.md#configuration)). When the block does not set
it, the server uses `listener.wake_word` from its `mycroft.conf`.

!!! note
    mic-satellite has no `--selfsigned` flag and does not need one. It accepts a
    self-signed certificate, and it does not check the server certificate. For a server
    with TLS, give a `wss://` URL and the port, for example
    `--host wss://server.local --port 5678`. The
    [Noise handshake](../concepts/security.md) authenticates both ends with the password.

---

## Configuration

mic-satellite reads the standard OVOS configuration at `~/.config/mycroft/mycroft.conf`.

| Plugin type | Config key | Default | Use |
|---|---|---|---|
| Microphone | `listener.microphone.module` | `ovos-microphone-plugin-alsa` | Captures audio |
| VAD | `listener.VAD.module` | `ovos-vad-plugin-silero` | Detects speech |
| PHAL | `PHAL.<plugin entry point name>` | none | Optional platform support (LEDs, buttons) |
| Audio transformers | `audio_transformers` | none | Optional, changes each microphone chunk before it is sent |
| TTS transformers | `tts_transformers` | none | Optional, changes the reply audio before playback |

The server does not run its audio transformers on the microphone stream of this satellite.
To change the microphone audio, enable the audio transformer plugin on the satellite.

Enable each TTS transformer plugin on the server or on the satellite, not on both.
hivemind-mic-satellite 0.10.11a1 or later applies its `tts_transformers` one time to each reply.
An older release applies them two times, so enable the plugin on the server.

PHAL runs only when `ovos-PHAL` is installed. Without it, the satellite logs
`PHAL is not available` and runs. Install the prerelease, because the stable release does
not accept the bus client of the satellite:

```bash
pip install --pre ovos-PHAL
```

`lang` sets the language of the satellite's session. The satellite sends no language with
the microphone audio, so the server transcribes the audio in the language of its own STT
plugin. Set the STT language on the server.

The OpenVoiceOS manual describes
[the configuration file](https://openvoiceos.github.io/beta-technical-manual/config/),
[microphone plugins](https://openvoiceos.github.io/beta-technical-manual/mic-plugins/),
[VAD plugins](https://openvoiceos.github.io/beta-technical-manual/vad-plugins/),
[transformer plugins](https://openvoiceos.github.io/beta-technical-manual/transformer-plugins/)
and [PHAL](https://openvoiceos.github.io/beta-technical-manual/phal/).

Example `mycroft.conf` excerpt:

```json
{
  "listener": {
    "microphone": {
      "module": "ovos-microphone-plugin-alsa"
    },
    "VAD": {
      "module": "ovos-vad-plugin-silero"
    }
  }
}
```

---

## How audio flows

It helps to trace one spoken sentence end to end. The device detects speech and sends the
audio. The server does the processing and sends the reply text. The satellite then asks
for the reply audio and plays it:

```
[Microphone] → [VAD] → raw audio chunks → [hivemind-core]
                                              ↓
                                    [hivemind-audio-binary-protocol]
                                              ↓
                                    WakeWord → STT → IntentService
                                              ↓
                                    `speak` (reply text) → satellite
                                              ↓
                                    satellite sends `speak:synth`
                                              ↓
                                    TTS synthesis → audio back to satellite
                                              ↓
                                    [Satellite plays TTS audio]
```

Audio is sent as `BINARY` messages with payload type `RAW_AUDIO` (type 1). hivemind-core
passes each chunk to `AudioBinaryProtocol.handle_microphone_input()`. This method belongs
to the `hivemind-audio-binary-protocol` plugin.

---

## Next

Set up the server side: [Audio Binary Protocol](../server/audio-binary-protocol.md).

Compare the other devices in [Choosing a Satellite](index.md), or read about the
[voice satellite](voice-sat.md). Read [Security](../concepts/security.md) for TLS and
access control.

---

## Source

Validated against the HiveMind source:

- [`hivemind_mic_sat/__init__.py`](https://github.com/JarbasHiveMind/hivemind-mic-satellite/blob/HEAD/hivemind_mic_sat/__init__.py) — CLI flags (`--key --password --host --port --siteid`) and the binary `RAW_AUDIO` transport
- [`docs/architecture.md`](https://github.com/JarbasHiveMind/hivemind-mic-satellite/blob/HEAD/docs/architecture.md) — audio flow and server-side processing
