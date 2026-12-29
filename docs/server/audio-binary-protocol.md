# Audio Binary Protocol

<!-- agent-hint
covers: The hivemind.binary.protocol audio plugin: install, server.json block, transformers, binary payload types, base64 bus messages and client permissions.
source: JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/asr_handler.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/agent_requests.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/tts_handler.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/transformers.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/hivemind-mic-satellite:hivemind_mic_sat/__init__.py, JarbasHiveMind/HiveMind-voice-relay:hivemind_voice_relay/service.py, OpenVoiceOS/ovos-audio:ovos_audio/service.py, OpenVoiceOS/ovos-dinkum-listener:ovos_dinkum_listener/service.py
generated: no
verify: mkdocs build --strict
see: ../satellites/mic-satellite.md
-->

A thin satellite can capture sound but can't make sense of it. Examples are a
[bare microcontroller](../satellites/microcontrollers.md), a
[mic satellite](../satellites/mic-satellite.md) and a
[voice relay](../satellites/voice-relay.md).
So it ships the raw audio to the server and asks the server to listen *for* it.

[This plugin](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) is the ear on
the server side: install it and
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) can take an incoming audio
stream, spot the wake word, transcribe the speech, run the skill, synthesize the reply, and
send the finished audio back for the device to play. Without an audio plugin, hivemind-core itself has no
way to touch audio, and the mic satellite does not work. For STT and TTS on Wyoming servers, with no
wake word on the server, use
[hivemind-wyoming-binary-protocol](https://github.com/JarbasHiveMind/hivemind-wyoming-binary-protocol)
instead.

A voice relay in its default base64 mode can also use
[`ovos-dinkum-listener`](https://openvoiceos.github.io/beta-technical-manual/speech-service/)
and [`ovos-audio`](https://openvoiceos.github.io/beta-technical-manual/audio-service/) behind
hivemind-core.

This path needs two versions:

- `ovos-dinkum-listener` `0.5.1a9` or later, which is a prerelease. The stable release `0.5.0`
  cannot read the audio of HiveMind-voice-relay 1.4.2a1 or later, so the relay gets no transcript.
- An `ovos-audio` release older than `2.1.0a1`, for example the stable release `1.2.0`. With a
  later release, the speech audio does not reach the relay, so the relay hears you but does not
  speak.

!!! abstract "In a nutshell"
    - A `hivemind.binary.protocol` plugin that gives hivemind-core ears. The mic satellite needs an audio plugin on the server, and this one also detects the wake word there. It is the usual choice for the voice relay.
    - The server owns the STT and TTS engines, so a satellite can't choose the engine or the voice. For a mic satellite the server also owns the wake word. A voice relay runs its own wake word and VAD.
    - There's no open audio endpoint: a client needs a valid access key, and hivemind-core drops the binary audio of a client with no granted message type. See the [security note](#security-note).

---

## Install

```bash
pip install --pre hivemind-audio-binary-protocol
```

---

## Configuration

Turning the ear on means naming, in one place, every piece of the speech pipeline the
server owns: what listens for the wake word, what transcribes, what speaks, and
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

Put this block in `~/.config/hivemind-core/server.json`, then restart `hivemind-core listen`.
The default `module` of `binary_protocol` is `null`, so without this setting hivemind-core
loads no audio plugin. The [configuration reference](../reference/config.md#binary_protocol)
describes the key.

A plugin block with content must contain `stt`, `tts` and `vad`. If `wake_word` or `hotwords`
is absent, the plugin reads it from `mycroft.conf`. The server does not start when the wake
word has no entry in `hotwords`.

If the plugin block is absent or empty, the plugin reads
`stt`, `tts`, `listener.VAD`, `listener.wake_word` and `hotwords` from `mycroft.conf`.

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

The OpenVoiceOS manual lists the plugins that you can use:
[STT](https://openvoiceos.github.io/beta-technical-manual/stt-plugins/),
[TTS](https://openvoiceos.github.io/beta-technical-manual/tts-plugins/),
[VAD](https://openvoiceos.github.io/beta-technical-manual/vad-plugins/) and
[wake word](https://openvoiceos.github.io/beta-technical-manual/wake-word-plugins/).

The optional key `tts_prefetch` (default `false`) starts the synthesis of a reply when the server
sends the reply text, for a client that has a grant for `speak:synth`. The audio then arrives
earlier. The TTS engine runs one synthesis at a time for all satellites. A request for a
different sentence that is not in the TTS cache waits until the running synthesis ends. With
plugin 2.3.2a1 or later and hivemind-core 5.4.22a1 or later, other bus messages do not wait. With
an older release of either, bus messages for all satellites wait too.

The plugin prefetches nothing
while it has a dialog transformer loaded, or with `enable_cache: false` in the TTS settings.

### Transformer plugins

Optional keys in the plugin block select transformer plugins. Each key is a list of plugin
names. If a list is absent or empty, the plugin uses the section of the same name in
`mycroft.conf`. The settings of each plugin also come from that section.

| Key | Applies to |
|---|---|
| `audio_transformers` | `STT_AUDIO_TRANSCRIBE`, `STT_AUDIO_HANDLE`, `recognizer_loop:b64_audio`, `recognizer_loop:b64_transcribe` |
| `utterance_transformers`, `metadata_transformers` | `STT_AUDIO_HANDLE`, `recognizer_loop:b64_audio` |
| `dialog_transformers` | `speak:synth` |
| `tts_transformers` | `speak:synth`, `speak:b64_audio`, `ovos.utterance.speak.b64` |

The microphone stream (`RAW_AUDIO`) does not use the audio, utterance or metadata chains of
this plugin.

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
     │                               OVOS intents and skills
     │                                    │
     │←── BUS (speak) ────────────────────┤
     │── BUS (speak:synth) ──────────────→│
     │                               TTS synthesis
     │                                    │
     │←── BINARY (TTS_AUDIO) ─────────────┤
  Playback
```

**Audio format.** Send PCM with no file header: 16 kHz, 16-bit, one channel. The plugin does not
convert audio. A request can state a `sample_rate` in Hz and a `sample_width` in bytes for each
sample. The plugin refuses any values but 16000 and 2, and uses these values when the request
states none. A mic satellite and a voice relay state the values of their microphone, so set the
microphone to 16 kHz and 16-bit.

The plugin does not look at the audio itself. It reads a WAV file as bare samples, and it cannot
see that audio has two channels. A WAV file at another rate, or audio with two channels, can give
[a wrong or empty transcript](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/issues/85)
in place of a format error.

**STT language.** For a single request, the plugin uses the `lang` of the request. Without it,
the plugin uses the language that an audio transformer detects. Without both, it uses the
language of the STT plugin.

The microphone stream carries no language, so for that stream the
server uses the language of its STT plugin. Set `lang` in the `stt` block on the server.
Without that key, the plugin uses the `lang` of the server's `mycroft.conf`.

---

## Binary payload types

Audio doesn't all arrive the same way. A continuous mic stream is a different thing from
a single finished sentence, and a satellite signals which it's sending with a small type
number on the [binary frame](../reference/message-types.md#binary). These are the ones this
plugin recognises:

| Value | Name | Description |
|---|---|---|
| 1 | `RAW_AUDIO` | Continuous microphone stream (VAD-gated) |
| 4 | `STT_AUDIO_TRANSCRIBE` | Full audio sentence: return transcript only |
| 5 | `STT_AUDIO_HANDLE` | Full audio sentence: transcribe and handle intent |
| 6 | `TTS_AUDIO` | Synthesized speech audio (server → satellite) |

The plugin also answers requests for base64 audio in bus messages: `recognizer_loop:b64_audio`,
`recognizer_loop:b64_transcribe`, `speak:b64_audio` and `ovos.utterance.speak.b64`. The last two
ask for the same speech, but each one gets its own answer type. `ovos.utterance.speak.b64` is the
name in the OpenVoiceOS specification. By default the voice relay uses
`recognizer_loop:b64_transcribe` and `speak:b64_audio`.

### Requests and answers

| Request | Answer | On failure |
|---|---|---|
| `STT_AUDIO_TRANSCRIBE` | `recognizer_loop:transcribe.response` | the same type, empty `transcriptions`, `error: stt_failed` |
| `STT_AUDIO_HANDLE`, `RAW_AUDIO`, `recognizer_loop:b64_audio` | the utterance goes to the agent | `recognizer_loop:speech.recognition.unknown` |
| `recognizer_loop:b64_transcribe` | `recognizer_loop:b64_transcribe.response` | the same type with `error` |
| `speak:synth` | `TTS_AUDIO` frame | `speak:synth.error` |
| `speak:b64_audio` | `speak:b64_audio.response` | the same type, `audio: null` |
| `ovos.utterance.speak.b64` | `ovos.audio.speech`, then `ovos.mic.listen` if the request has `listen: true` | `ovos.audio.speech`, `audio: null`, and no `ovos.mic.listen` |

The answers to `ovos.utterance.speak.b64` need plugin 2.3.3a1 or later and hivemind-core 5.4.22a1
or later.

An unsupported audio format gets `error: unsupported_audio_format` with the supported
`sample_rate` and `sample_width`. These fields arrive in
`recognizer_loop:speech.recognition.unknown`, also for `STT_AUDIO_TRANSCRIBE`. For
`recognizer_loop:b64_transcribe`, they arrive in its `.response`.

The server answers a refused microphone stream one time, not for each chunk.

---

## The service model

STT and TTS running on `hivemind-core` via this plugin are authenticated by the same access-key mechanism as all other HiveMind messages. A satellite cannot choose the engine or voice — the server operator configures them centrally. This is intentional: the hive owns its speech services, just as it owns its skills.

---

## Security note

Running STT/TTS through the audio binary protocol requires the satellite to have valid HiveMind credentials. There is no open audio endpoint. The client's access key and permission settings control access. See [how the policy chain works](../concepts/security.md#how-the-policy-chain-works).

hivemind-core has no separate grant for binary audio. Any granted message type lets the binary
audio of a client reach this plugin. The transcript of a microphone stream or of
`STT_AUDIO_HANDLE` reaches the agent only if the client may send `recognizer_loop:utterance`.

`hivemind-core add-client` without `--allow` makes a client with an empty list of allowed
message types. hivemind-core drops all bus messages and all audio from that client. Grant the types
that the client uses with
[`hivemind-core allow-msg`](../reference/cli.md#allow-msg-blacklist-msg):

```bash
# mic satellite
hivemind-core allow-msg "recognizer_loop:utterance" "speak:synth" <node_id>
# voice relay, default base64 mode
hivemind-core allow-msg "recognizer_loop:utterance" "recognizer_loop:b64_transcribe" "speak:b64_audio" <node_id>
```

A voice relay with `tts_transport` set to `binary` needs `speak:synth` instead of
`speak:b64_audio`. A client that sends `recognizer_loop:b64_audio` or `ovos.utterance.speak.b64`
needs a grant for that type.

---

## Source

Validated against the HiveMind source:

- [`pyproject.toml`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/pyproject.toml): the `hivemind-audio-binary-protocol-plugin` entry point in the `hivemind.binary.protocol` group
- [`hivemind_audio_binary_protocol/protocol.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/protocol.py): the binary payload types and the wakeword/STT/TTS/VAD audio flow
- [`hivemind_audio_binary_protocol/asr_handler.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/asr_handler.py): the binary STT requests and their answers
- [`hivemind_audio_binary_protocol/agent_requests.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/agent_requests.py): the audio requests in bus messages
- [`hivemind_audio_binary_protocol/tts_handler.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/tts_handler.py): TTS prefetch
- [`hivemind_audio_binary_protocol/transformers.py`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol/blob/HEAD/hivemind_audio_binary_protocol/transformers.py): transformer plugin selection
