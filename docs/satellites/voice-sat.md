# Voice Satellite

At the thick end of the spectrum, the device does the listening *and* the hearing. The
voice satellite runs the whole speech stack itself — microphone, wake word,
transcription, and speech synthesis — and hands hivemind-core nothing but the finished
sentence: plain text, never audio. The reply comes back as text and the device speaks it
aloud on its own. Point it at local speech plugins and your voice never leaves the
room; the connection to the server carries only words. It's the most private and the
most connection-tolerant option — a flaky network can't garble audio that was never
sent — in exchange for needing a board with real CPU behind it (a Pi 4, a laptop, a
mini PC).

!!! abstract "In a nutshell"
    - **On the device:** microphone, VAD, wake word, *and* STT + TTS.
    - **On hivemind-core:** skills, intents, reasoning — and no `hivemind-audio-binary-protocol` required.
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
- Low-latency interaction (no round-trip for audio)
- Fully offline operation after initial model downloads — again, only with local
  STT/TTS plugins in place of the remote-server defaults

---

## Install

```bash
pip install --pre HiveMind-voice-sat ovos-ww-plugin-precise-onnx

# Linux (with the ALSA microphone plugin)
pip install --pre "HiveMind-voice-sat[linux]>=2.1.0a1" ovos-ww-plugin-precise-onnx

# macOS (with the SoundDevice microphone plugin)
pip install --pre "HiveMind-voice-sat[mac]>=2.1.0a1" ovos-ww-plugin-precise-onnx
```

The second package runs the default `hey_mycroft` wake word. The satellite package does not
install it. Without it, the satellite uses a fallback whose model does not know the word `mycroft`.

---

## Quickstart

**1. On hivemind-core** — register a client:

```bash
hivemind-core add-client --name my-voice-sat
# note the Node ID, access_key and password printed
```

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

Say your wakeword. The satellite transcribes locally and sends the utterance text to hivemind-core.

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

Options:
  --host TEXT      HiveMind host (ws:// or wss://)
  --key TEXT       Access key
  --password TEXT  Password for key derivation
  --port INTEGER   HiveMind port number (default: 5678)
  --selfsigned     Accept self-signed TLS certificates
  --siteid TEXT    Location identifier for message context
```

All flags except `--selfsigned` fall back to the identity file. Write that file with
`hivemind-client --app voice-sat set-identity --key KEY --password PASSWORD --host HOST`.

---

## Configuration

Because the whole speech stack runs here, this is where you get to choose every piece of
it — which recogniser, which voice, which wake word. It's standard OVOS configuration in
`~/.config/mycroft/mycroft.conf`. The example below shows the shipped remote STT/TTS; to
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

All plugin slots are swappable via [ovos-plugin-manager](https://github.com/OpenVoiceOS/ovos-plugin-manager).

| Plugin type | Config key | Required |
|---|---|---|
| Microphone | `listener.microphone.module` | Yes |
| VAD | `listener.VAD.module` | Yes |
| Wakeword | `listener.wake_word` | Yes (can skip with continuous listening) |
| STT | `stt.module` | Yes |
| TTS | `tts.module` | Yes |
| G2P | `g2p.module` | No |
| Media playback | various | No |
| Audio/Dialog transformers | various | No |
| PHAL | `PHAL.ovos-phal-...` | No |

---

## How it differs from other satellites

Unlike mic-satellite and voice-relay, voice-sat sends **text utterances** to hivemind-core — no audio reaches hivemind-core. hivemind-core only needs to run skills and return text responses. It does not need `hivemind-audio-binary-protocol`. (With the default remote STT/TTS plugins, audio is still sent to the configured speech server for transcription; use local plugins to keep all audio on-device.)

You also choose your own STT and TTS plugins, independent of any hivemind-core configuration.

---

## Next

Give hivemind-core something to answer with: set up an [OVOS Skills backend](../server/ovos-server.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_voice_satellite/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/hivemind_voice_satellite/__main__.py) — CLI flags (`--host --key --password --port --selfsigned --siteid`) and the ggwave audio-password pairing path
- [`hivemind_voice_satellite/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/hivemind_voice_satellite/service.py) — the local STT/TTS voice client
- [`pyproject.toml`](https://github.com/JarbasHiveMind/HiveMind-voice-sat/blob/HEAD/pyproject.toml) — shipped default plugins (`ovos-stt-plugin-server` / `ovos-tts-plugin-server`, remote HTTP) and `hivemind-ggwave`
