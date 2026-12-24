# WebSpeech Browser Satellite
<!-- agent-hint
covers: install, server requirements, audio transports, settings and limits of the hivemind-webspeech browser satellite
source: JarbasHiveMind/hivemind-webspeech:src/index.html, JarbasHiveMind/hivemind-webspeech:src/index.js, JarbasHiveMind/hivemind-webspeech:src/config.js, JarbasHiveMind/hivemind-webspeech:src/audio.js, JarbasHiveMind/HiveMind-js:static/js/hivemind.js, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/asr_handler.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py
generated: no
verify: mkdocs build --strict
see: ../server/audio-binary-protocol.md
-->

No install, no hardware, no app store — just open a web page. The WebSpeech satellite is
a satellite that lives entirely in a browser tab: it grabs the microphone right there in
the page and streams what it hears to
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). Anyone who has the URL
and the credentials of a client made for their browser can talk to your hive. A phone, a laptop or a borrowed computer
with a browser is enough. And it's no toy in the security department: the browser runs the
same modern Noise handshake as a native client. It derives its key from the password
in-page, so you set up no separate encryption key.

!!! abstract "In a nutshell"
    - **On the device (the browser):** microphone capture and VAD (JavaScript — Silero via onnxruntime-web), with three independently configurable options: wake word, audio transport, and text-to-speech.
    - **On hivemind-core:** STT, skills, and intents. TTS synthesis never happens server-side for
      this satellite: the default `server-text` setting renders the reply as text only. The
      `phoonnx-js` setting selects in-browser synthesis, which does not speak (see
      [Limitations](#limitations)).
    - By default it ships audio as base64 over the bus (`recognizer_loop:b64_audio`). To decode it, the server needs [`ovos-dinkum-listener`](https://openvoiceos.github.io/beta-technical-manual/speech-service/) `>= 0.5.1a9` (a prerelease), `hivemind-audio-binary-protocol` or `hivemind-wyoming-binary-protocol`. Each client needs the grant `hivemind-core allow-msg "recognizer_loop:b64_audio"`. The `binary` audio transport sends a WIRE-1 `STT_AUDIO_HANDLE` frame instead. That frame needs `hivemind-audio-binary-protocol` or `hivemind-wyoming-binary-protocol`, and a grant for `recognizer_loop:utterance`.
    - Encryption uses the Noise v3 handshake with full parity to hivemind-core. The browser derives the key from the password, so there is no other key to provision.

    | Setting | Options | Default |
    |---|---|---|
    | Wake word | `off`, `precise-onnx-js` | `off` — every VAD-segmented utterance streams; `precise-onnx-js` loads a Precise `.onnx` model in-browser and gates capture until the wake word fires |
    | Audio transport | `base64`, `binary` | `base64` |
    | Text to speech | `server-text`, `phoonnx-js` | `server-text` — the reply is only rendered as text; `phoonnx-js` selects in-browser synthesis, which does not speak (see [Limitations](#limitations)) |

---

## When to use it

- Web applications or chat interfaces
- Temporary client access from any device with a browser
- Users already in a browser context

---

## Requirements

By default this browser client ships its captured audio as **base64 over the bus** (the
`recognizer_loop:b64_audio` message). hivemind-core must:

1. Run a listener new enough to decode that message:
   [`ovos-dinkum-listener`](https://openvoiceos.github.io/beta-technical-manual/speech-service/)
   `>= 0.5.1a9`, a prerelease (`pip install --pre ovos-dinkum-listener`). The stable release 0.5.0
   cannot read the raw PCM audio that the page sends. As an alternative,
   [`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol)
   or [`hivemind-wyoming-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-wyoming-binary-protocol)
   decodes it, when the `binary_protocol` block of `server.json` selects that plugin (see
   [Audio Binary Protocol](../server/audio-binary-protocol.md)).
2. Be told to accept the message from this client. Each client needs its own grant.
   `add-client --allow` in [Installation](#installation) gives the grant to a new client.
   For a client that exists, use the command below. When the server has more than one
   client, the command asks which client gets the grant:

    ```bash
    hivemind-core allow-msg "recognizer_loop:b64_audio"
    ```

Without these two items, the WebSocket connects but the page gets no answer. When the
grant is missing, hivemind-core sends an explicit `hive.policy.denied` error, but the page
doesn't show that error, so it looks silent.

Switching the page's **Audio transport** setting to `binary` instead sends each utterance
as a WIRE-1 `STT_AUDIO_HANDLE` raw-PCM binary frame, smaller on the wire with no base64
inflation. That path needs
[`hivemind-audio-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol)
or [`hivemind-wyoming-binary-protocol`](https://github.com/JarbasHiveMind/hivemind-wyoming-binary-protocol)
on hivemind-core, installed and selected in the `binary_protocol` block of `server.json`
(see [Audio Binary Protocol](../server/audio-binary-protocol.md)). Without that block,
hivemind-core drops the audio. A client with an empty whitelist cannot send binary audio,
and the transcript is checked against the whitelist too, so grant the utterance type:

```bash
hivemind-core allow-msg "recognizer_loop:utterance"
```

!!! warning "The TLS / mixed-content rule (read this first)"
    Browsers refuse to open an insecure WebSocket from an `https://` page. In practice:

    - A page served over **`https://`** must use a **`wss://`** (TLS) WebSocket to reach
      another computer — a plain `ws://` target there is blocked.
    - A page served over **`http://localhost`** is not under this rule. It can open a plain
      **`ws://`** WebSocket, also to a hivemind-core on another computer.

    So for **local** testing, serve the page on `http://localhost` and connect to a
    hivemind-core instance on `ws://127.0.0.1`. To reach a **remote** hivemind-core from
    an `https://` page, its WebSocket must use TLS (`wss://`). Microphone access
    (`getUserMedia`) also requires a secure context (`https://` or `http://localhost`).

    To connect with TLS, type the scheme in the **IP** field, for example
    `wss://hivemind.example.org`. Without the prefix the page uses `ws://`. On the server,
    set `ssl`, `cert_dir` and `cert_name` for the WebSocket transport (see
    [Operations → TLS](../server/operations.md#tls)). The browser must trust the
    certificate.

    Do not use the hosted page at `jarbashivemind.github.io/hivemind-webspeech`. That build
    cannot connect to hivemind-core
    ([hivemind-webspeech#37](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/37)).
    Serve your own copy, as [Installation](#installation) shows.

??? note "Advanced: crypto and VAD details"
    - **Encryption** uses the **Protocol v3 Noise handshake** with full parity
      to hivemind-core: the browser negotiates the default
      `Noise_XXpsk2_25519_ChaChaPoly_SHA256` suite and derives the PSK as
      `argon2id(password, SHA-256(node_id))` **in-browser**, pairing the native
      **Web Crypto** API with the pure-JS `@noble/ciphers` + `@noble/hashes` bundle.
      The **Password** field in the form is the password from
      `hivemind-core add-client` — a password alone is enough, with no server-side
      configuration and no provisioned key. The page refuses to connect
      to a server that cannot complete the Noise handshake.
    - **Wake word is off by default,** so every detected utterance is sent. The microphone
      starts when the connection opens, and the **Start VAD** / **Stop VAD** button controls it. Setting **Wake word** to `precise-onnx-js` loads a
      Precise `.onnx` model in-browser and gates capture on it instead — nothing streams
      until the wake word fires. The default model is `hey_mycroft`. The utterance that
      contains the wake word is not sent. Say the wake word, pause, and then say the
      command: only that next utterance is sent. Select **SAVE SETTINGS** to apply a change
      in the **Settings** panel. Voice activity detection uses the **Silero VAD** model
      run in the browser via **onnxruntime-web** (`@ricky0123/vad-web`), loaded from a
      CDN — so the page needs network access on first load.

---

## Installation

The browser needs no installation. You serve the ready-made page from
[hivemind-webspeech](https://github.com/JarbasHiveMind/hivemind-webspeech). First, meet the
server [requirements](#requirements). The server must run a prerelease of hivemind-core
(`pip install --pre hivemind-core`). The stable release has no Noise handshake and no
`add-client --allow` option.

1. On the server, create a client that is allowed to send audio. The command prints the
   **Access Key** and the **Password**. For the `binary` transport, give
   `recognizer_loop:utterance` to `--allow` instead.

    ```bash
    hivemind-core add-client --allow "recognizer_loop:b64_audio"
    ```

2. Get the page and serve it. These commands need git and Python.

    ```bash
    git clone https://github.com/JarbasHiveMind/hivemind-webspeech
    cd hivemind-webspeech
    python3 -m http.server 8000 --bind 127.0.0.1 --directory src
    ```

3. Open `http://localhost:8000`. Enter **IP**, **Port** (the server default is `5678`),
   **Access Key** and **Password**, then select **CONNECT**. The status line shows
   `Listening.`

This server answers only the computer that runs it. To give the page to other devices, put
the `src/` folder on an HTTPS web server, and connect with `wss://`.

Make one client with `add-client` for each browser. hivemind-core binds an access key to the
Noise key of the first browser that connects with it, and refuses another browser that uses the
same access key. The browser makes a different Noise key when its site data is deleted, when
you serve the page from another address or port, or when you change the **IP** or **Port** value.
Then run
[`hivemind-core reset-noise-pin <node_id>`](../reference/cli.md#reset-noise-pin) on the
server, and connect again.

To build your own web client instead, use
[HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js). Its readme shows how to load
the client and the two cryptography libraries that the Noise handshake needs in a browser.

---

## Resources

- [hivemind-webspeech](https://github.com/JarbasHiveMind/hivemind-webspeech) — reference implementation
- [HiveMind-core](https://github.com/JarbasHiveMind/HiveMind-core) — the server
- [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js) — JavaScript client library
- [hivemind-flask-chatroom](https://github.com/JarbasHiveMind/hivemind-flask-chatroom) — Flask template for a browser-based chatroom

---

## Limitations

- Requires a browser that supports X25519 in the Web Crypto API, for the Noise handshake
- Requires JavaScript support
- Microphone access requires user permission (browser security model)
- Wake word off by default. The page then sends every utterance that VAD detects. The `precise-onnx-js` setting turns the wake word on.
- An utterance with more than about 1.4 seconds of audio (`base64`) or 2 seconds (`binary`) closes the connection, and the status line shows `HiveMind connection lost.` The audio includes about 0.9 seconds that the page adds around your words, so only about half a second of speech fits in the `base64` limit, and about one second in the `binary` limit ([hivemind-webspeech#36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36), [HiveMind-js#53](https://github.com/JarbasHiveMind/HiveMind-js/issues/53)).
- The page shows nothing when the server cannot transcribe the speech ([hivemind-webspeech#40](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/40)).
- The `phoonnx-js` text-to-speech option does not speak. The speech library does not load, and only the browser console shows the error ([hivemind-webspeech#38](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/38)).

---

## See also

For a text-only browser experience, [hivemind-flask-chatroom](https://github.com/JarbasHiveMind/hivemind-flask-chatroom)
is a Flask web app (default port `8985`, no audio) that fans one server-side credential
out to many browser visitors as a shared chatroom.

Compare the other [satellites](index.md). The [mic satellite](mic-satellite.md) is the
native counterpart: it has the microphone and VAD on the device, and the server does the
rest. [Security](../concepts/security.md) describes the Noise handshake.

---

## Next

New to HiveMind? Start with the [Quick Start](../quickstart.md), then prepare the server
side per the requirements above.

---

## Source

Validated against the HiveMind source:

- [`docs/configuration.md`](https://github.com/JarbasHiveMind/hivemind-webspeech/blob/HEAD/docs/configuration.md) — server requirements, the TLS/mixed-content rule, the credential form
- [`docs/architecture.md`](https://github.com/JarbasHiveMind/hivemind-webspeech/blob/HEAD/docs/architecture.md) — v3 Noise handshake and ChaCha20-Poly1305 encryption, Silero VAD via onnxruntime-web, `recognizer_loop:b64_audio` transport
- [`readme.md`](https://github.com/JarbasHiveMind/HiveMind-js/blob/HEAD/readme.md) — the JavaScript client library this page is built on, with the mandatory Noise handshake
