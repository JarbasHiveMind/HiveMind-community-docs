# Microcontrollers (ESP32)

!!! danger "Experimental — not yet tested on real hardware"
    Both clients on this page were written without a device in the loop and have not
    run on physical hardware yet. Treat them as a starting point, not a finished
    product. Test on your own hardware before relying on either, and report what
    breaks. The ESP32 client gets [no answers to text and base64 audio, and no
    speech from hivemind-core](#esp32-c-esp-idf).

A chip the size of a postage stamp, costing a few dollars, with kilobytes of memory —
and yet it can be a full front-end to your assistant. That's the trick these clients
pull off. An ESP32 (or a Raspberry Pi Pico W) can't run speech recognition or an LLM,
and it doesn't try to: it captures the microphone, ships the audio to
[hivemind-core](../reference/glossary.md), and plays back whatever comes home. All the
heavy lifting — transcription, intents, skills, speech — happens on the server. No OVOS,
no Python desktop, no operating system to speak of runs on the device. This is what lets
a satellite cost less than a cup of coffee.

!!! abstract "In a nutshell"
    - Two clients: **ESP32 (C / ESP-IDF)** for maximum control and on-device wakeword, and **MicroPython** for pure-Python hacking.
    - STT, TTS, and intents run on hivemind-core; the two HiveMind audio modes need `hivemind-audio-binary-protocol` on hivemind-core.
    - On protocol v3 the session uses a Noise handshake with a [provisioned PSK](#provisioned-psk) pre-computed on hivemind-core, since argon2id is too heavy to derive on-device.
    - Devices connect over plain `ws://` — confidentiality comes from the handshake, not TLS — so keep them on a trusted network.

There are two clients, depending on the language you want to work in:

- **[ESP32 (C / ESP-IDF)](#esp32-c-esp-idf)** — maximum control, supports on-device
  wakeword on the Voice PE board.
- **[MicroPython](#micropython)** — pure Python, simpler to hack on.

!!! tip "Which one?"
    Choose **C / ESP-IDF** for the most control, the best performance, and the only
    on-device wakeword path (ESP32-S3 Voice PE). Choose **MicroPython** if you would
    rather write Python and value quick iteration over raw efficiency. Both speak the
    same HiveMind protocol to the same hivemind-core instance, including **protocol v3 (Noise)** with a
    [provisioned PSK](#provisioned-psk).

---

## Provisioned PSK

On protocol **v3** the session is protected by a **Noise** handshake
(`Noise_XXpsk2_25519_ChaChaPoly_SHA256`), which mixes in a 32-byte pre-shared key
derived from your password as `argon2id(password, SHA-256(node_id))`. argon2id is far
too heavy to run on a microcontroller, so constrained clients never derive it
on-device — you **pre-compute** it on hivemind-core and flash the result:

```bash
NODE_ID=$(python3 -c 'import json, pathlib; print(json.loads((pathlib.Path.home() / ".config/hivemind/hivemind-core/_identity.json").read_text())["public_key"])') &&
hivemind-core derive-psk --password "your-password" --node-id "$NODE_ID"
```

The node ID here is the public key of the server, not the client number that `add-client` prints.
It is the full PEM string in `public_key` of the identity file on the server. Do not copy it from
the file by hand: the file shows each line break as `\n`, and that text gives a wrong key with no
error. Start hivemind-core one time first, and run the commands as the user that runs it. When the
server has only the [shared identity file](../concepts/security.md#identity-file), use
`.config/hivemind/_identity.json` in the command. Use the same password as in `add-client`.

The printed hex string is the same PSK a full peer would derive, so the device
interoperates with no server-side distinction — and the device never stores the
password itself. Provision it as `noise_psk_hex` (ESP32) or the `psk=` argument
(MicroPython). Without a PSK the client refuses to connect. An explicit `legacy_hub` option
turns on the older password handshake, which only an old hivemind-core accepts. Optionally pin hivemind-core's static
X25519 key to enable the lighter `Noise_KKpsk0` pattern.

---

## ESP32 (C / ESP-IDF)

[hivemind-esp32-client](https://github.com/JarbasHiveMind/hivemind-esp32-client) is an
ESP-IDF **component** (written in C) that makes an ESP32 a HiveMind satellite. It
implements the Noise handshake, AEAD encryption, bus messaging, and binary audio
transport — sized to run on the chip.

**Targets:** ESP32, ESP32-S3 (including the Home Assistant **Voice PE** board), and
ESP32-C3. Requires **ESP-IDF 5.1+** on the build host.

**What runs on the device:**

- On-device **microphone** (INMP441 I2S mic in the mic example).
- On the **ESP32-S3 Voice PE** build: on-device **VAD** and an optional **wakeword**
  (ESP-SR **WakeNet9**). On a plain ESP32 the mic example streams audio, and hivemind-core
  transcribes each frame directly.
- **STT and TTS are off-device** — hivemind-core provides them.

??? note "Advanced: audio transport modes"
    The component can ship audio three ways, and the example lets you pick per axis:

    - **HiveMind binary** — streams raw PCM as `HM_BIN_STT_HANDLE` (binary type `5`)
      inside an `HM_MSG_BINARY` frame. Only the Voice PE build in VAD-only mode sends
      `HM_BIN_RAW_AUDIO` (type `1`), as the mic satellite does. The device waits for TTS as
      `HM_BIN_TTS_AUDIO`, but [no speech arrives](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/23):
      the server sends that audio only after a `speak:synth` message, which the client never sends.
    - **HiveMind base64** — batches a WAV over the bus via `recognizer_loop:b64_transcribe`,
      with TTS via `speak:b64_audio`.
    - **OVOS HTTP** — POST/GET against a standalone OVOS STT/TTS HTTP server, bypassing
      hivemind-core for speech.

    For the two HiveMind modes hivemind-core needs
    [`hivemind-audio-binary-protocol`](../server/audio-binary-protocol.md). The
    session is encrypted with ChaCha20-Poly1305 under keys from the Noise handshake.

!!! warning "The ESP32 client gets no answers to text and base64 audio"
    The client writes the type of each bus message as `BUS`, and hivemind-core accepts only
    `bus`. hivemind-core [drops these messages](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/18),
    so text and the base64 mode do not work. A received message of more than 8 KB also
    [ends the session](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/21).
    Binary audio does reach the server, and the answer can come back as text, without speech.

### Build and flash

```bash
# from an example directory, e.g. examples/mic_satellite
idf.py set-target esp32s3        # or esp32, esp32c3
idf.py menuconfig                # set Wi-Fi SSID/password and the server host/key/password
idf.py build flash monitor
```

`menuconfig` has no field for the PSK. Set `.noise_psk_hex` in the example's `hm_config_t`
before you build.

Register the device on hivemind-core first, as with any satellite:

```bash
hivemind-core add-client --name esp32 \
  --access-key "your-access-key" --password "your-password"
```

Then grant the message types that the device sends. A client with an empty whitelist cannot
send bus messages or binary audio:

```bash
# text and binary audio modes
hivemind-core allow-msg "recognizer_loop:utterance" <node_id>
# also needed for the base64 mode
hivemind-core allow-msg "recognizer_loop:b64_transcribe" "speak:b64_audio" <node_id>
```

!!! warning "No TLS — encryption is in the handshake"
    The ESP32 client connects over **plain WebSocket (`ws://`)**; confidentiality and
    authentication come from the **Noise** session itself (with a
    [provisioned PSK](#provisioned-psk)), **not** from TLS. There is no
    server-certificate verification. Keep these devices on a trusted network.

---

## MicroPython

[hivemind-micropython-client](https://github.com/JarbasHiveMind/hivemind-micropython-client)
is a pure-Python satellite from a single shared codebase that runs on **MicroPython
1.20+** (ESP32, Raspberry Pi Pico W, …) **and** on **CPython 3.10+** for desktop
development — the runtime is auto-detected at import. It is for makers who would rather
write Python than C.

The device keeps a tiny footprint by running no OVOS on-device: it performs the full
HiveMind handshake and encrypted messaging, then streams **PCM audio over the binary
channel** (via the `machine.I2S` peripheral in the mic example) to hivemind-core, which does
the speech work. The session uses the protocol **v3 Noise** handshake with a
[provisioned PSK](#provisioned-psk) and ChaCha20-Poly1305 encryption. The server needs the
same `allow-msg` grants as for the ESP32 client.

### Install

```bash
mpremote mip install github:JarbasHiveMind/hivemind-micropython-client
```

Or from the device REPL:

```python
import mip
mip.install("github:JarbasHiveMind/hivemind-micropython-client")
```

For desktop testing on CPython, clone the repo and optionally
`pip install websockets cryptography z85base91` for faster crypto and the extra
encodings (all optional; the code falls back to pure Python).

!!! warning "The handshake is slow on-device"
    Pure-Python X25519 takes several seconds per Diffie-Hellman operation on an ESP32, and
    each connection needs three of them. Expect this delay on every connection, not only
    the first.

---

## Source

Validated against the HiveMind source.

- [`README.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/README.md) — ESP-IDF component, targets, the mandatory v3 Noise handshake and the `legacy_hub` opt-in, binary audio transport
- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/docs/getting-started.md) — ESP-IDF 5.1+, INMP441 mic, build/flash steps
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/README.md) — dual MicroPython/CPython runtime, `mip` install, binary transport, the v3 Noise handshake and its on-device cost
- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/docs/getting-started.md) — prerequisites and first satellite
