# Voice Relay

The mic satellite forwards everything it hears; the voice relay waits to be spoken to.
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

Voice-relay's architecture has a specific meaning: STT and TTS run inside the hive (the `hivemind-audio-binary-protocol` plugin on `hivemind-core`) and are gated by the same access-key authentication as all other HiveMind messages. The hivemind-core operator chooses the STT engine, TTS engine, and voice. A relay satellite cannot override them.

This is the difference from voice-sat: a voice-sat can point at any STT/TTS plugin it likes. A relay cannot.

---

## Install

```bash
pip install --pre HiveMind-voice-relay ovos-ww-plugin-precise-onnx
```

The package installs a microphone and a VAD plugin, but no wake word plugin. The second
package above runs the default `hey_mycroft` wake word.

---

## Server requirements

hivemind-core must have `hivemind-audio-binary-protocol` installed and configured. Alternatively, run `hivemind-core` together with `ovos-audio` and `ovos-dinkum-listener` to provide equivalent capabilities.

See [Audio Binary Protocol](../server/audio-binary-protocol.md).

---

## Quickstart

> **Pre-flight:** wakeword runs locally, but after activation this satellite sends audio to hivemind-core, so **hivemind-core MUST have the [Audio Binary Protocol](../server/audio-binary-protocol.md) configured** — it provides STT and TTS. The [server requirements](#server-requirements) name an alternative.
Without a speech service the satellite connects, but nothing answers its audio. The satellite logs `Timeout waiting for STT transcriptions` and looks silent.

**1. On hivemind-core** — register a client:

```bash
hivemind-core add-client --name my-voice-relay
```

**2. On hivemind-core** — grant the client the message types it needs. A new client
starts with an empty whitelist and cannot send bus messages or binary audio until you grant a type:

```bash
hivemind-core allow-msg "recognizer_loop:utterance" "recognizer_loop:b64_transcribe" "speak:b64_audio" <node_id>
```

Leaving out `speak:b64_audio` is the most common reason a relay hears fine but never speaks a
reply — hivemind-core does send a `hive.policy.denied` response, but this satellite does
not currently surface it, so it looks silent.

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

**5. Say your wake word.** Default is `hey mycroft` (configured in `~/.config/mycroft/mycroft.conf`).

---

## CLI flags

```
Usage: hivemind-voice-relay [OPTIONS]

Options:
  --host TEXT      HiveMind host (ws:// or wss://)
  --key TEXT       Access key
  --password TEXT  Password for key derivation
  --port INTEGER   HiveMind port number (default: 5678)
  --selfsigned     Accept self-signed TLS certificates
  --siteid TEXT    Location identifier for message context
```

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

---

## How audio flows

The same end-to-end trace as the mic satellite, with one decisive difference: the wake
word sits on the device, so nothing leaves the room until it fires. Everything to the left
of that arrow is silent and local:

```
[Microphone] → [VAD] → [Wakeword detector]
                              ↓ (after activation)
                    audio chunk → [hivemind-core]
                                       ↓
                             [hivemind-audio-binary-protocol]
                                       ↓
                               STT → IntentService
                                       ↓
                               TTS synthesis → audio
                                       ↓
                              [Satellite plays TTS audio]
```

After the wakeword triggers, the relay sends base64 audio in `recognizer_loop:b64_transcribe`. It requests TTS with `speak:b64_audio`, and the audio comes back in `speak:b64_audio.response`.

This is the default. The top-level `stt_transport` and `tts_transport` keys in `mycroft.conf` can each be set to `binary`. Binary mode needs `hivemind-audio-binary-protocol` on hivemind-core. Binary TTS needs a grant for `speak:synth` instead of `speak:b64_audio`.

---

## Next

Set up the server side: [Audio Binary Protocol](../server/audio-binary-protocol.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_voice_relay/service.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/service.py) — default base64-over-bus transport and the `stt_transport` / `tts_transport` options: STT via `recognizer_loop:b64_transcribe`, TTS via `speak:b64_audio`
- [`hivemind_voice_relay/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/hivemind_voice_relay/__main__.py) — CLI flags (`--host --key --password --port --selfsigned --siteid`)
- [`docs/architecture.md`](https://github.com/JarbasHiveMind/HiveMind-voice-relay/blob/HEAD/docs/architecture.md) — local mic + VAD + wakeword, server-owned STT/TTS
