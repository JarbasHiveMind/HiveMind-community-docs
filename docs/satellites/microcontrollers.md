# Microcontrollers (ESP32)

<!-- agent-hint
covers: The ESP32 (ESP-IDF) and MicroPython HiveMind satellite clients, their limits, and the provisioned Noise PSK and static key.
source: JarbasHiveMind/hivemind-esp32-client:components/hivemind/src/hivemind.c, JarbasHiveMind/hivemind-esp32-client:examples/voice_pe_satellite/main/main.c, JarbasHiveMind/hivemind-micropython-client:hivemind/client.py, JarbasHiveMind/hivemind-micropython-client:hivemind/noise.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

!!! danger "Experimental — not yet tested on real hardware"
    Both clients on this page were written without a device in the loop and have not
    run on physical hardware yet. Treat them as a starting point, not a finished
    product. Test on your own hardware before relying on either, and report what
    breaks. The ESP32 client gets [no answers to text and base64 audio, and no
    speech from hivemind-core](#esp32-c-esp-idf). The
    [MicroPython path does not work](#micropython).

A chip the size of a postage stamp, costing a few dollars, with kilobytes of memory —
and yet it can be a full front-end to your assistant. That's the trick these clients
pull off. An ESP32 (or a Raspberry Pi Pico W) can't run speech recognition or an LLM,
and it doesn't try to: it captures the microphone and ships the audio to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). Of the examples, only
the Voice PE firmware has speaker output. All the heavy lifting — transcription, intents,
skills, speech — happens on the server. No
[OVOS](https://openvoiceos.github.io/beta-technical-manual/), no Python desktop, no
operating system to speak of runs on the device. This is what lets a
[satellite](index.md) cost less than a cup of coffee.

!!! abstract "In a nutshell"
    - Two clients: **ESP32 (C / ESP-IDF)** for maximum control and on-device wakeword, and **MicroPython** for pure-Python hacking.
    - STT, TTS, and intents run on the server side. Binary audio needs [`hivemind-audio-binary-protocol`](../server/audio-binary-protocol.md) on hivemind-core.
    - On protocol v3 the session uses a Noise handshake with a [provisioned PSK](#provisioned-psk) pre-computed on hivemind-core, since argon2id is too heavy to derive on-device.
    - Devices connect over plain `ws://` — confidentiality comes from the handshake, not TLS — so keep them on a trusted network.

There are two clients, depending on the language you want to work in:

- **[ESP32 (C / ESP-IDF)](#esp32-c-esp-idf)** — maximum control, supports on-device
  wakeword on the Voice PE board.
- **[MicroPython](#micropython)** — pure Python, simpler to hack on.

An OVOS server sends the text of a reply as
[`ovos.utterance.speak`](../developers/client-library.md#handling-responses), and a persona or
A2A server sends it as `speak`. Accept both types in your bus message callback.

!!! tip "Which one?"
    Choose **C / ESP-IDF** for the most control, the best performance, and the only
    on-device wakeword path (ESP32-S3 Voice PE). Choose **MicroPython** if you would
    rather write Python and value quick iteration over raw efficiency. Both speak the
    same HiveMind protocol to the same hivemind-core instance, including **protocol v3 (Noise)** with a
    [provisioned PSK](#provisioned-psk). The MicroPython client runs only on CPython:
    see [MicroPython](#micropython).

---

## Provisioned PSK

On protocol **v3** the session is protected by a **Noise** handshake
(`Noise_XXpsk2_25519_ChaChaPoly_SHA256`), which mixes in a 32-byte pre-shared key
derived from your password as `argon2id(password, SHA-256(node_id))`. argon2id is far
too heavy to run on a microcontroller, so constrained clients never derive it
on-device — you **pre-compute** it on hivemind-core with
[`derive-psk`](../reference/cli.md#derive-psk) and flash the result:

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
interoperates with no server-side distinction.

The device does not need the password,
because the Noise handshake does not use it. Both clients still require the argument.
Give an empty string (`.password = ""` or `password=""`) to keep the password off the
device. Only the `legacy_hub` handshake uses the password.

Provision the PSK as `noise_psk_hex` (ESP32) or the `psk=` argument (MicroPython).
Without a PSK the client refuses to connect. An explicit `legacy_hub` option turns on the
older password handshake, which only an old hivemind-core accepts.

Optionally pin hivemind-core's static X25519 key (`noise_server_key_hex` or `server_noise_key=`).
The client then refuses a server with a different key.
It uses the `Noise_KKpsk0` pattern when hivemind-core has kept the device key.
That pattern has two messages instead of three.

!!! warning "Provision a static key too"
    hivemind-core keeps the first Noise static key of each client and refuses a different one.
    Give each device one key that does not change: `noise_static_key_hex` (ESP32) or
    `noise_static_key=` (MicroPython). Make it with `openssl rand -hex 32`. Without it, the
    ESP32 client makes a different key at each start. The MicroPython client makes a different
    key at each connection. To clear the key that the server keeps, run
    [`hivemind-core reset-noise-pin <node_id>`](../reference/cli.md#reset-noise-pin).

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
  (ESP-SR **WakeNet9**).
- On a plain ESP32 the mic example sends each 1024-byte block as `HM_BIN_STT_HANDLE`. The
  server [treats each block as a complete recording](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/23),
  so it does not recognise a sentence. The default mode of the Voice PE example does the same.

**STT and TTS are off-device**: the server side provides them.

??? note "Advanced: audio transport modes"
    The [Voice PE example](https://github.com/JarbasHiveMind/hivemind-esp32-client/tree/HEAD/examples/voice_pe_satellite)
    can send and receive audio in three ways. Its `menuconfig` menus select the listening
    mode, the STT transport and the TTS transport. The component gives the two HiveMind
    transports, and the example adds OVOS HTTP:

    - **HiveMind binary** — streams raw PCM as `HM_BIN_STT_HANDLE`
      ([binary type](../reference/message-types.md#binary-payload-types) `5`)
      inside an `HM_MSG_BINARY` frame. Only the Voice PE build in VAD-only mode sends
      `HM_BIN_RAW_AUDIO` (type `1`), as [hivemind-mic-satellite](mic-satellite.md) does. The device waits for TTS as
      `HM_BIN_TTS_AUDIO`, but [no speech arrives](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/23):
      the server sends that audio only after a `speak:synth` message, which the client never sends.
    - **HiveMind base64** — batches a WAV over the bus via `recognizer_loop:b64_transcribe`,
      with TTS via `speak:b64_audio`.
    - **OVOS HTTP** (Voice PE example only): posts audio to
      [ovos-stt-http-server](https://openvoiceos.github.io/beta-technical-manual/stt-server/)
      and gets speech from
      [ovos-tts-server](https://openvoiceos.github.io/beta-technical-manual/tts-server/).
      The transcript returns to hivemind-core as a bus message, so the server
      [drops it](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/18). The
      default TTS URL ends in `/tts`, but ovos-tts-server has no such route. Set the URL to
      end in `/v2/synthesize`. The client does not percent-encode the text, so text with
      spaces makes an invalid URL.

    The binary mode needs
    [`hivemind-audio-binary-protocol`](../server/audio-binary-protocol.md) on hivemind-core.
    The base64 mode can use the same plugin for both directions. Without the plugin,
    `ovos-dinkum-listener` behind hivemind-core can answer the transcription request. The
    session is encrypted with ChaCha20-Poly1305 under keys from the Noise handshake.

!!! warning "The ESP32 client gets no answers to text and base64 audio"
    The client writes the type of each bus message as `BUS`, and hivemind-core accepts only
    `bus`. hivemind-core [drops these messages](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/18),
    so text and the base64 mode do not work. A received message of more than 8 KB also
    [ends the session](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/21).
    Only the Voice PE build in VAD-only mode sends a stream that the server can use
    (`HM_BIN_RAW_AUDIO`). In that mode the server finds the wake word, and the answer can
    come back as text, without speech.

??? warning "Other limits of the ESP32 client"
    - The state callback gets [`HM_STATE_READY` two times](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/19).
      A message that you send on the first call closes the connection.
    - A [refused connection gives no error](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/22)
      to the application.
    - A bus message that you send can be [at most 8 KB](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/21),
      so one base64 message holds less than 0.2 s of audio.
    - [`reconnect_ms = 0` does not disable](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/17)
      the reconnect.
    - The server refuses credentials [that give a `+` in Base64](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/25).

### Build and flash

There are three examples:
[`text_satellite`](https://github.com/JarbasHiveMind/hivemind-esp32-client/tree/HEAD/examples/text_satellite),
[`mic_satellite`](https://github.com/JarbasHiveMind/hivemind-esp32-client/tree/HEAD/examples/mic_satellite)
and `voice_pe_satellite`.

Build the text and mic examples for `esp32`. Build the Voice PE
example from its directory with `idf.py set-target esp32s3`.

```bash
# from an example directory, e.g. examples/mic_satellite
idf.py set-target esp32
idf.py menuconfig                # set Wi-Fi SSID/password and the server host/key/password
idf.py build flash monitor
```

The mic example uses an INMP441 microphone on GPIO 26 (BCK), 25 (WS) and 22 (data). These
pins fit the ESP32. For an ESP32-S3 or ESP32-C3, change the pin numbers in `main.c` first.

`menuconfig` [has no field for the PSK or the static key](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/20).
Set `.noise_psk_hex` and `.noise_static_key_hex` in the example's `hm_config_t` before you
build.

Register the device on hivemind-core first, as with any satellite:

```bash
hivemind-core add-client --name esp32 \
  --access-key "your-access-key" --password "your-password"
```

Replace both values with your own. `add-client` refuses a weak password. Make one client for
each device: hivemind-core refuses a second device with the same access key, because its
[static key](#provisioned-psk) is different.

Then grant the message types that the device sends. A client with an empty whitelist cannot
send bus messages or binary audio. Here `<node_id>` is the client number that `add-client`
prints as `Node ID`, not the public key of the server:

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

!!! danger "The MicroPython path does not work"
    `mip` installs a package that [cannot be imported](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/26),
    because the file `hivemind/version.py` is not in the package list. The client also
    [uses functions that MicroPython does not have](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/27).
    To try the client, run it on CPython from a clone of the repository.

[hivemind-micropython-client](https://github.com/JarbasHiveMind/hivemind-micropython-client)
is a pure-Python satellite from a single shared codebase, written for **MicroPython
1.20+** (ESP32, Raspberry Pi Pico W, …) **and** for **CPython 3.10+** for desktop
development — the runtime is auto-detected at import. It is for makers who would rather
write Python than C.

The device keeps a tiny footprint by running no OVOS on-device: it performs the full
HiveMind handshake and encrypted messaging, and can send **PCM audio over the binary
channel** to hivemind-core, which does the speech work.

The session uses the protocol **v3 Noise** handshake with a
[provisioned PSK](#provisioned-psk) and ChaCha20-Poly1305 encryption.
The server needs the same `allow-msg` grants as for the ESP32 client.

!!! warning "The examples do not connect"
    The two examples [pass no PSK](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/29),
    so the client refuses the connection. Their `async` `on_connected` callback
    [never runs](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/28):
    set `on_connected` to a normal function that starts a task. The mic example also sends
    each 1024-byte block as `BIN_STT_HANDLE` (type `5`), which the server transcribes as a
    complete recording. Send a stream as `BIN_RAW_AUDIO` (type `1`).

### Install

```bash
mpremote mip install github:JarbasHiveMind/hivemind-micropython-client
```

Or from the device REPL:

```python
import mip
mip.install("github:JarbasHiveMind/hivemind-micropython-client")
```

For desktop testing on CPython, clone the repository and install `websockets`, which the
client needs to connect: `pip install websockets`. Only a `legacy_hub` session uses two
more packages. On CPython, its default AES-GCM cipher needs `cryptography`, which also makes
ChaCha20-Poly1305 faster. `z85base91` adds the Z85 and Base91 encodings.

!!! warning "The handshake is slow on-device"
    Pure-Python X25519 is slow on a microcontroller. The first handshake (`XXpsk2`) runs it
    five times: three Diffie-Hellman operations and two public key computations. A `KKpsk0`
    reconnect runs it six times, with four Diffie-Hellman operations. Expect this delay on
    every connection, not only the first.

??? warning "Other limits of the MicroPython client"
    - A lost or refused connection [gives no error](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/30).
      The reconnect attempts can stop, or can repeat without end.
    - A message [larger than 65518 bytes](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/31)
      ends the session.
    - The server refuses credentials [that give a `+` in Base64](https://github.com/JarbasHiveMind/hivemind-micropython-client/issues/32).

---

## Source

Validated against the HiveMind source.

- [`README.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/README.md) — ESP-IDF component, targets, the mandatory v3 Noise handshake and the `legacy_hub` opt-in, binary audio transport
- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-esp32-client/blob/HEAD/docs/getting-started.md) — ESP-IDF 5.1+, INMP441 mic, build/flash steps
- [`README.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/README.md) — dual MicroPython/CPython runtime, `mip` install, binary transport, the v3 Noise handshake and its on-device cost
- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-micropython-client/blob/HEAD/docs/getting-started.md) — prerequisites and first satellite
- [HiveMind-core](https://github.com/JarbasHiveMind/HiveMind-core): the server, `derive-psk` and the client permissions
- [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol): binary and base64 audio on the server
- [OpenVoiceOS technical manual](https://openvoiceos.github.io/beta-technical-manual/): the OVOS STT and TTS servers
