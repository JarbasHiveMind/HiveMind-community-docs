# Audio Binary Protocol

A thin satellite — a bare microcontroller, a mic satellite, a voice relay — can capture
sound but can't make sense of it. So it ships the raw audio to the server and asks the
server to listen *for* it. This plugin is the ear on the server side: install it and
hivemind-core can take an incoming audio stream, spot the wake word, transcribe the
speech, run the skill, synthesize the reply, and send the finished audio back for the
device to play. Without it, hivemind-core itself has no way to touch audio, and the mic
satellite won't work until it's in place. A voice relay in its default base64 mode can also
use `ovos-audio` and `ovos-dinkum-listener` behind hivemind-core.

!!! abstract "In a nutshell"
    - A `hivemind.binary.protocol` plugin that gives hivemind-core ears — required for the mic satellite, and the usual choice for the voice relay.
    - The server owns the wakeword/STT/TTS/VAD engines centrally, so a satellite can't choose the engine or the voice.
    - There's no open audio endpoint: a client still needs a valid access key and the right permissions before a single byte is processed.

---

## Install

```bash
pip install --pre hivemind-audio-binary-protocol
```

---

## Configuration

Turning the ear on means naming, in one place, every piece of the speech pipeline the
server will now own: what listens for the wake word, what transcribes, what speaks, and
what detects silence. That's the `binary_protocol` block. Each sub-key is one of those
jobs:

```json
{
  "binary_protocol": {
    "module": "hivemind-audio-binary-protocol-plugin",
    "hivemind-audio-binary-protocol-plugin": {
      "stt": {
        "module": "ovos-stt-plugin-server"
      },
      "tts": {
        "module": "ovos-tts-plugin-server"
      },
      "vad": {
        "module": "ovos-vad-plugin-silero"
      },
      "wake_word": "hey_mycroft",
      "hotwords": {
        "hey_mycroft": {
          "module": "ovos-ww-plugin-precise-onnx",
          "model": "https://github.com/OpenVoiceOS/precise-lite-models/raw/master/wakewords/en/hey_mycroft.onnx"
        }
      }
    }
  }
}
```

In this form the two `*-plugin-server` modules send audio and reply text to public community
servers. To use your own server, set `url` (STT) and `host` (TTS) in a block named after the
plugin. For private or offline operation, name local STT and TTS plugins instead.

The plugin and its wakeword/STT/TTS/VAD plugins must all be installed:

```bash
pip install ovos-vad-plugin-silero
pip install ovos-ww-plugin-precise-onnx
pip install ovos-stt-plugin-server     # or any other STT plugin
pip install ovos-tts-plugin-server     # or any other TTS plugin
```

The optional key `tts_prefetch` (default `false`) starts the synthesis of a reply when the server
sends the reply text, for a client that has a grant for `speak:synth`. The audio then arrives
earlier. A request for a different sentence that is not in the TTS cache waits until the running
synthesis ends, and bus messages for all satellites wait with it.

---

## Audio flow

```
[mic-satellite]                     [hivemind-core]
  Mic + VAD                         AudioBinaryProtocol
     │                                    │
     │── BINARY (RAW_AUDIO) ─────────────→│
     │                               WakeWord detection
     │                                    │ (after wakeword)
     │                               STT transcription
     │                                    │
     │                               OVOS IntentService
     │                                    │
     │                               TTS synthesis
     │                                    │
     │←── BINARY (TTS_AUDIO) ────────────┤
  Playback
```

The plugin accepts only 16 kHz, 16-bit PCM and rejects any other format.

---

## Binary payload types

Audio doesn't all arrive the same way — a continuous mic stream is a different thing from
a single finished sentence, and a satellite signals which it's sending with a small type
number on the binary frame. These are the ones this plugin recognises:

| Value | Name | Description |
|---|---|---|
| 1 | `RAW_AUDIO` | Continuous microphone stream (VAD-gated) |
| 4 | `STT_AUDIO_TRANSCRIBE` | Full audio sentence — return transcript only |
| 5 | `STT_AUDIO_HANDLE` | Full audio sentence — transcribe and handle intent |
| 6 | `TTS_AUDIO` | Synthesized speech audio (server → satellite) |

The plugin also answers base64 audio in bus messages: `recognizer_loop:b64_audio`,
`recognizer_loop:b64_transcribe` and `speak:b64_audio`. The voice relay uses these by default.

---

## The service model

STT and TTS running on `hivemind-core` via this plugin are authenticated by the same access-key mechanism as all other HiveMind messages. A satellite cannot choose the engine or voice — the server operator configures them centrally. This is intentional: the hive owns its speech services, just as it owns its skills.

---

## Security note

Running STT/TTS through the audio binary protocol requires the satellite to have valid HiveMind credentials. There is no open audio endpoint — access is gated by the client's access key and permission settings.

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/pyproject.toml) — the `hivemind-audio-binary-protocol-plugin` entry point in the `hivemind.binary.protocol` group
- [`hivemind_audio_binary_protocol/protocol.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/protocol.py) — the binary payload types and the wakeword/STT/TTS/VAD audio flow
