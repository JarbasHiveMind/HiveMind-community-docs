# Choosing a Satellite

A satellite is whatever you talk *to* — but not every satellite carries the same load.
At one end sits a terminal where you type and the server does absolutely everything. At
the other sits a Raspberry Pi that hears the wake word, transcribes your speech, and
speaks the reply all on its own, handing the server nothing but finished text. Every
device in between is a question of one thing: **how much of the listening happens on the
device, and how much on the server.** The thinner the satellite, the cheaper the
hardware and the more it leans on the network. The thicker it is, the more it keeps to
itself — with local speech plugins, even the audio stays home. This page helps you find your spot on that line.

!!! abstract "In a nutshell"
    - Satellites differ by **which stages run on the device** (mic, VAD, wakeword, STT, TTS) and **what actually crosses the wire** (typed text, raw audio, or audio only after the wake word fires).
    - Anything that ships audio needs a server ready to catch it: raw binary audio requires `hivemind-audio-binary-protocol` on hivemind-core. Base64 audio works with that plugin or with `ovos-dinkum-listener`. Text-only satellites work with any server.
    - The [voice satellite](voice-sat.md) sends hivemind-core only text, and keeps all speech on the device when its STT and TTS plugins are local; the [mic satellite](mic-satellite.md) is the cheapest device to build but hands STT/TTS to the server.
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
| [HiveMind-voice-sat](voice-sat.md) | local | local | local | local | local | Text utterances only |
| [WebSpeech Browser](webspeech.md) | browser | browser | browser (optional, off by default) | **server** | browser (optional; the default shows the reply as text) | Audio from browser |

[^esp]: On-device VAD and wakeword apply to the ESP32-S3 Voice PE build (ESP-SR WakeNet9). The plain ESP32 and MicroPython mic examples stream the mic. hivemind-core transcribes each frame directly, with no server-side VAD or wakeword. See [Microcontrollers](microcontrollers.md).

The **microcontroller** clients (ESP32 in C, or MicroPython) are the thinnest *hardware* tier — below the mic satellite. They turn a tiny chip into a satellite without running OVOS or Python-on-a-PC on the device. See [Microcontrollers (ESP32)](microcontrollers.md).

---

## Server requirements by satellite

| Satellite | hivemind-core must provide |
|---|---|
| HiveMind-cli | Any hivemind-core instance (OVOS skills or Persona) + `hivemind-core allow-msg "recognizer_loop:utterance"` |
| Microcontrollers (ESP32) | `hivemind-audio-binary-protocol` for the binary/base64 audio modes |
| hivemind-mic-satellite | `hivemind-audio-binary-protocol` for STT/TTS/wakeword |
| HiveMind-voice-relay | `hivemind-audio-binary-protocol` for STT/TTS, or `ovos-audio` and `ovos-dinkum-listener` in the default base64 mode |
| HiveMind-voice-sat | Any hivemind-core instance (sends text utterances) + `hivemind-core allow-msg` for `ovos.utterance.handle` and `recognizer_loop:utterance` |
| WebSpeech Browser | `base64` mode (default): `ovos-dinkum-listener >= 0.0.3a19` + `hivemind-core allow-msg "recognizer_loop:b64_audio"`. `binary` mode: `hivemind-audio-binary-protocol` |

See [Audio Binary Protocol](../server/audio-binary-protocol.md) for server-side setup.

---

!!! note "Advanced: how the audio actually travels"
    The audio satellites do not all use the same transport, which is why their server
    requirements differ:

    - **mic-satellite** sends **binary `RAW_AUDIO`** frames, and so does the ESP32 Voice PE
      build in its VAD-only mode. The other **ESP32 and MicroPython** builds send binary
      `STT_AUDIO_HANDLE` frames. `hivemind-audio-binary-protocol` handles both types.
    - **voice-relay** sends **base64 audio over the bus**
      (`recognizer_loop:b64_transcribe`, with TTS through `speak:b64_audio`) by default. The
      `stt_transport` and `tts_transport` keys in its `mycroft.conf` can each select `binary`.
    - **WebSpeech** has two audio-transport settings. Its default, `base64`, sends
      **base64 audio over the bus** as `recognizer_loop:b64_audio`, decoded by
      `ovos-dinkum-listener >= 0.0.3a19` or by `hivemind-audio-binary-protocol` once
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

A voice-sat by contrast runs its own STT and TTS plugins and sends only the transcribed text to hivemind-core. It has full control over its audio stack.

---

## See also

- **Multi-user text chatroom** — [hivemind-flask-chatroom](https://github.com/JarbasHiveMind/hivemind-flask-chatroom)
  is a text-only Flask web app (default port `8985`, no audio) where one server-side
  credential is fanned out to many browser visitors. Handy for a shared text terminal
  to a hivemind-core instance; it is not a per-device satellite.

---

## Next

Head to the satellite that fits your device: [Microcontrollers (ESP32)](microcontrollers.md), [HiveMind-voice-sat](voice-sat.md), [hivemind-mic-satellite](mic-satellite.md), [HiveMind-voice-relay](voice-relay.md), [HiveMind-cli](cli.md), or [WebSpeech Browser](webspeech.md).

---

## Source

Validated against the HiveMind source:

- [`docs/configuration.md`](https://github.com/JarbasHiveMind/hivemind-webspeech/blob/HEAD/docs/configuration.md) — WebSpeech server requirement (`ovos-dinkum-listener` + `allow-msg "recognizer_loop:b64_audio"`)
- [`hivemind_voice_relay/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/service.py) — voice-relay base64-over-bus transport (`recognizer_loop:b64_transcribe` / `speak:b64_audio`)
- [`hivemind_mic_sat/__init__.py`](https://github.com/JarbasHiveMind/hivemind-mic-satellite/blob/HEAD/hivemind_mic_sat/__init__.py) — mic-satellite binary `RAW_AUDIO` transport
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/README.md) — ESP32 satellite tier (experimental, not yet tested on real hardware)
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/README.md) — MicroPython satellite tier (experimental, not yet tested on real hardware)
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-flask-chatroom/blob/HEAD/README.md) — text-only chatroom web app
