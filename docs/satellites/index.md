# Choosing a Satellite
<!-- agent-hint
covers: Which HiveMind satellite runs which speech stage, what it sends, and what hivemind-core must provide.
source: JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/asr_handler.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__init__.py, JarbasHiveMind/HiveMind-voice-sat:pyproject.toml, JarbasHiveMind/HiveMind-voice-relay:hivemind_voice_relay/service.py, JarbasHiveMind/hivemind-mic-satellite:hivemind_mic_sat/__init__.py, JarbasHiveMind/hivemind-webspeech:src/index.js, JarbasHiveMind/HiveMind-js:static/js/hivemind.js, JarbasHiveMind/hivemind-esp32-client:examples/mic_satellite/main/main.c, JarbasHiveMind/hivemind-esp32-client:examples/voice_pe_satellite/main/main.c, JarbasHiveMind/hivemind-micropython-client:hivemind/client.py, OpenVoiceOS/ovos-audio:ovos_audio/service.py, OpenVoiceOS/ovos-dinkum-listener:ovos_dinkum_listener/service.py, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

A satellite is whatever you talk *to* — but not every satellite carries the same load.
At one end sits a terminal where you type and the server does absolutely everything. At
the other sits a Raspberry Pi that hears the wake word, transcribes your speech, and
speaks the reply with its own speech plugins, handing the server finished text and no audio. Every
device in between is a question of one thing: **how much of the listening happens on the
device, and how much on the server.** The thinner the satellite, the cheaper the
hardware and the more it leans on the network. The thicker it is, the more it keeps to
itself — with local speech plugins, even the audio stays home. This page helps you find your spot on that line.

!!! abstract "In a nutshell"
    - Satellites differ by **which stages run on the device** (mic, VAD, wakeword, STT, TTS) and **what actually crosses the wire** (typed text, raw audio, or audio only after the wake word fires).
    - Anything that ships audio needs a server ready to catch it: raw binary audio requires a binary protocol plugin on [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). This page uses [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol), which also runs the wake word on the server. For the alternative that uses Wyoming servers and has no wake word, see [Binary data handler plugins](../concepts/plugins.md#binary-data-handler-plugins). Base64 speech input works with a binary protocol plugin or with [`ovos-dinkum-listener`](https://openvoiceos.github.io/beta-technical-manual/speech-service/). Use a binary protocol plugin for base64 speech output. Text-only satellites work with any server.
    - The [voice satellite](voice-sat.md) sends hivemind-core text and bus events but no audio, and keeps all speech on the device when its STT and TTS plugins are local. The [mic satellite](mic-satellite.md) is the cheapest device to build but hands STT/TTS to the server.
    - Not sure? The [decision guide](#decision-guide) maps a device to its satellite in a few questions.

---

## Comparison

**Most people start with the voice satellite** or the **mic satellite**. The voice satellite runs its own speech stack and works with any hivemind-core instance. The mic satellite is the cheapest device, but hivemind-core must do STT/TTS. Pick from the table below, or read the decision guide.

| Satellite | Mic | VAD | Wakeword | STT | TTS | What crosses the wire |
|---|:---:|:---:|:---:|:---:|:---:|---|
| [HiveMind-cli](cli.md) | — | — | — | — | — | Text in / text out |
| [Microcontrollers (ESP32)](microcontrollers.md) | local | local[^esp] | local[^esp] | **server** | **server** | Raw PCM audio |
| [hivemind-mic-satellite](mic-satellite.md) | local | local | **server** | **server** | **server** | Raw audio stream |
| [HiveMind-voice-relay](voice-relay.md) | local | local | local | **server** | **server** | Audio after wakeword |
| [HiveMind-voice-sat](voice-sat.md) | local | local | local | local[^vs] | local[^vs] | Text utterances and bus events, no audio |
| [WebSpeech Browser](webspeech.md) | browser | browser | browser (optional, off by default) | **server** | browser (optional; the default shows the reply as text) | Audio from browser |

[^esp]: On-device VAD and wakeword apply to the ESP32-S3 Voice PE build (ESP-SR WakeNet9). The plain ESP32 and MicroPython mic examples stream the mic with no server-side VAD or wakeword. They send each 1024-byte block as `STT_AUDIO_HANDLE`. The server transcribes each block as one complete utterance, so it does not recognise a sentence. The default mode of the Voice PE build also sends each audio chunk as `STT_AUDIO_HANDLE`. For details, see [ESP32 issue 23](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/23), [MicroPython issue 29](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/29) and [Microcontrollers](microcontrollers.md).

[^vs]: The default plugins, `ovos-stt-plugin-server` and `ovos-tts-plugin-server`, call remote public servers. With the defaults, audio and reply text leave the device. Set local plugins to keep them on the device. See [Voice Satellite configuration](voice-sat.md#configuration).

The **microcontroller** clients (ESP32 in C, or MicroPython) are the thinnest *hardware* tier — below the mic satellite. They turn a tiny chip into a satellite without running OVOS or Python-on-a-PC on the device. See [Microcontrollers (ESP32)](microcontrollers.md).

!!! warning "The microcontroller clients are experimental"
    Neither client has run on physical hardware. The examples pass no PSK (pre-shared key),
    so the client refuses the connection until you
    [provision one](microcontrollers.md#provisioned-psk)
    ([ESP32 issue 20](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/20),
    [MicroPython issue 29](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/29)).
    hivemind-core drops each bus message of the ESP32 client
    ([ESP32 issue 18](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/18)).
    The MicroPython client cannot be imported after a `mip` install
    ([MicroPython issue 26](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/26)).
    It also uses functions that MicroPython does not have
    ([MicroPython issue 27](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/27)).

!!! warning "WebSpeech limits"
    In the default `base64` mode, an utterance with more than about 1.4 seconds of audio closes the
    connection. In the `binary` mode, the limit is about 2 seconds. The page adds about 0.9 seconds
    of audio around your words, so only about half a second of speech fits in `base64` mode, and
    about one second in `binary` mode
    ([hivemind-webspeech issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)).
    The `phoonnx-js` text-to-speech option does not speak, because the speech library does
    not load
    ([hivemind-webspeech issue 38](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/38)).
    See [WebSpeech limitations](webspeech.md#limitations).

---

## Server requirements by satellite

| Satellite | hivemind-core must provide |
|---|---|
| HiveMind-cli | Any hivemind-core instance (OVOS skills or Persona) + `hivemind-core allow-msg "recognizer_loop:utterance"` |
| Microcontrollers (ESP32) | `hivemind-audio-binary-protocol` for the binary/base64 audio modes + `hivemind-core allow-msg` for `recognizer_loop:utterance`. The base64 mode also needs `recognizer_loop:b64_transcribe` and `speak:b64_audio` |
| hivemind-mic-satellite | `hivemind-audio-binary-protocol` for STT/TTS/wakeword + `hivemind-core allow-msg` for `recognizer_loop:utterance` and `speak:synth` |
| HiveMind-voice-relay | `hivemind-audio-binary-protocol` for STT/TTS + `hivemind-core allow-msg` for `recognizer_loop:utterance`, `recognizer_loop:b64_transcribe` and `speak:b64_audio`. When `tts_transport` is `binary`, grant `speak:synth` instead of `speak:b64_audio` |
| HiveMind-voice-sat | Any hivemind-core instance (sends text utterances) + `hivemind-core allow-msg` for `ovos.utterance.handle` and `recognizer_loop:utterance` |
| WebSpeech Browser | `base64` mode (default): `ovos-dinkum-listener >= 0.5.1a9` (a prerelease) or `hivemind-audio-binary-protocol`, + `hivemind-core allow-msg "recognizer_loop:b64_audio"`. `binary` mode: `hivemind-audio-binary-protocol` + `hivemind-core allow-msg "recognizer_loop:utterance"` |

A client that you add without `--allow` has an empty whitelist. hivemind-core refuses each
message type that you did not grant, and it refuses binary audio while the whitelist is
empty. To grant types, run `hivemind-core allow-msg <type> <node_id>`.

Each satellite also needs an agent behind hivemind-core. Without an agent, no question
gets an answer.

`ovos-dinkum-listener` 0.5.1a9 or later (a prerelease), next to hivemind-core, can answer a base64
transcription request.
The speech of [`ovos-audio`](https://openvoiceos.github.io/beta-technical-manual/audio-service/)
2.1.0a1 or later does not reach a satellite that asks with `speak:b64_audio`.

See [Audio Binary Protocol](../server/audio-binary-protocol.md) for server-side setup.

---

!!! note "Advanced: how the audio actually travels"
    The audio satellites do not all use the same transport, which is why their server
    requirements differ:

    - **mic-satellite** sends **binary `RAW_AUDIO`** frames, and so does the ESP32 Voice PE
      build in its VAD-only mode. The **ESP32 and MicroPython** mic examples, and the
      default mode of the Voice PE build, send binary `STT_AUDIO_HANDLE` frames.
      `hivemind-audio-binary-protocol` handles both types.
    - **voice-relay** sends **base64 audio over the bus**
      (`recognizer_loop:b64_transcribe`, with TTS through `speak:b64_audio`) by default. The
      `stt_transport` and `tts_transport` keys in its `mycroft.conf` can each select `binary`.
    - **WebSpeech** has two audio-transport settings. Its default, `base64`, sends
      **base64 audio over the bus** as `recognizer_loop:b64_audio`, decoded by
      `ovos-dinkum-listener >= 0.5.1a9` or by `hivemind-audio-binary-protocol` once
      hivemind-core allows that message. This mode sends no binary frames. Its optional `binary` mode instead uses
      `hivemind-audio-binary-protocol`'s `STT_AUDIO_HANDLE` frame type — not the same
      frame type as mic-satellite's `RAW_AUDIO`, but the same plugin.

---

## Decision guide

Answer a handful of questions about your device and this points you at the right
satellite. Follow the arrows:

```mermaid
flowchart TD
    A([What are you<br/>putting it on?]) --> B{A web browser<br/>or web app?}
    B -->|Yes| WS[WebSpeech Browser]
    B -->|No| C{Do you need<br/>voice input?}
    C -->|No, text only| CLI[HiveMind-cli]
    C -->|Yes| D{A bare microcontroller?<br/>ESP32 · Pico W}
    D -->|Yes| MC[Microcontrollers<br/>ESP32 / MicroPython]
    D -->|No| E{Can it run local<br/>STT + TTS models?}
    E -->|"Yes, capable CPU/GPU"| VS[HiveMind-voice-sat<br/>private and offline<br/>with local STT + TTS]
    E -->|No| F{Wakeword on<br/>the device?}
    F -->|"Yes, saves bandwidth"| VR[HiveMind-voice-relay]
    F -->|No| MS[hivemind-mic-satellite<br/>cheapest hardware]

    classDef pick fill:#e3f2fd,stroke:#1976d2,color:#0d47a1;
    class WS,CLI,MC,VS,VR,MS pick;
```

Each blue box links to its full setup page in the [comparison table](#comparison) above:
[WebSpeech](webspeech.md) · [CLI](cli.md) · [Microcontrollers](microcontrollers.md) ·
[voice-sat](voice-sat.md) · [voice-relay](voice-relay.md) · [mic-satellite](mic-satellite.md).

---

## About server-owned STT/TTS

When a satellite uses server-side audio processing (mic-satellite or voice-relay), the hivemind-core operator decides the STT engine, TTS engine, and voice — the satellite cannot override them. This is the "HiveMind as a service" model: speech services are authenticated and centrally governed, like any other message on the protocol.

A voice-sat by contrast runs its own STT and TTS plugins. It sends the transcribed text and bus events to hivemind-core, and no audio. It has full control over its audio stack.

---

## See also

- **Multi-user text chatroom**: [hivemind-flask-chatroom](https://github.com/JarbasHiveMind/hivemind-flask-chatroom)
  is a text-only Flask web app (default port `8985`, no audio) where one server-side
  credential is fanned out to many browser visitors. Handy for a shared text terminal
  to a hivemind-core instance. It is not a per-device satellite.
- **Node-to-node chat**: [Chatroom and Universal Translator](../integrations/chatroom.md)
  describes [hivemind-chatroom](https://github.com/JarbasHiveMind/hivemind-chatroom), a
  different project.

---

## Next

Head to the satellite that fits your device: [Microcontrollers (ESP32)](microcontrollers.md), [HiveMind-voice-sat](voice-sat.md), [hivemind-mic-satellite](mic-satellite.md), [HiveMind-voice-relay](voice-relay.md), [HiveMind-cli](cli.md), or [WebSpeech Browser](webspeech.md).

---

## Source

Validated against the HiveMind source:

- [`docs/configuration.md`](https://github.com/JarbasHiveMind/hivemind-webspeech/blob/HEAD/docs/configuration.md): WebSpeech server requirement (`ovos-dinkum-listener` + `allow-msg "recognizer_loop:b64_audio"`)
- [`hivemind_voice_relay/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/service.py): voice-relay base64-over-bus transport (`recognizer_loop:b64_transcribe` / `speak:b64_audio`)
- [`hivemind_mic_sat/__init__.py`](https://github.com/JarbasHiveMind/hivemind-mic-satellite/blob/HEAD/hivemind_mic_sat/__init__.py): mic-satellite binary `RAW_AUDIO` transport
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/README.md): ESP32 satellite tier (experimental, not yet tested on real hardware)
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/README.md): MicroPython satellite tier (experimental, not yet tested on real hardware)
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-flask-chatroom/blob/HEAD/README.md): text-only chatroom web app
- [HiveMind-core](https://github.com/JarbasHiveMind/HiveMind-core): the server and its message whitelist
- [HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli): text satellite
- [HiveMind-voice-sat](https://github.com/JarbasHiveMind/HiveMind-voice-sat): voice satellite
- [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol): server-side audio
