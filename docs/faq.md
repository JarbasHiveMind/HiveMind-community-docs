# Frequently Asked Questions
<!-- agent-hint
covers: short answers on HiveMind concepts, setup, security, satellites, integration, troubleshooting and the docs build
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/__init__.py, JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__main__.py
generated: no
verify: mkdocs build --strict
see: quickstart.md
-->

**This page gives short answers with links to the full pages.** New to the vocabulary? Keep the
[Glossary](reference/glossary.md) open in another tab.

!!! abstract "In a nutshell"
    - Quick answers grouped by topic: general concepts, setup, security, satellites, integration, and troubleshooting.
    - Each answer links to the page that covers it in depth.
    - Start with the [Quick Start](quickstart.md) or [Admin Panel](server/admin-panel.md) to get hivemind-core running.

## General

??? question "What is HiveMind?"
    HiveMind is an open-source protocol and platform that connects lightweight
    **[satellite](reference/glossary.md#roles)** devices (a microphone, a browser tab, a
    terminal) to a central AI server — **[hivemind-core](reference/glossary.md#roles)**
    ([repository](https://github.com/JarbasHiveMind/HiveMind-core)) — over an encrypted
    network. hivemind-core passes each request to an assistant that does the heavy lifting, so the
    satellites can be cheap and simple. With an
    [audio plugin](server/audio-binary-protocol.md), the server also does speech-to-text. See [About](about.md).

??? question "How is it different from a single-device voice assistant?"
    The work is **distributed**. One capable hivemind-core server serves many lightweight satellites, each
    with its own session and permissions. Speech processing can happen on the satellite or
    on the server, depending on which satellite you choose ([comparison](satellites/index.md)).

??? question "Which AI backend does it use?"
    HiveMind is **backend-agnostic**. By default hivemind-core sends each request to
    [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) over the OVOS messagebus
    (`127.0.0.1:8181`). hivemind-core does not run skills itself. With this default, install and
    start `ovos-messagebus` and `ovos-core` on the same machine
    ([OVOS Skills Server](server/ovos-server.md)). You can instead point hivemind-core at an
    LLM/chatbot ([Persona Server](server/persona-server.md)) or an external agent
    ([A2A Server](server/a2a-server.md)). The choice is *which
    [agent plugin](concepts/plugins.md)* hivemind-core loads.

??? question "Do satellites talk directly to each other?"
    No. Satellites connect to **hivemind-core**, which routes everything. Two clients *can*
    exchange end-to-end-encrypted **[INTERCOM](concepts/security.md)** messages, but those
    are still relayed through hivemind-core — there is no satellite-to-satellite peer link.
    hivemind-core instances, on the other hand, can connect to *other instances* to form a
    [mesh](concepts/mesh.md).

---

## Setup

??? question "What's the easiest way to get started?"
    Two options:

    - **Web UI:** the [Admin Panel](server/admin-panel.md) starts hivemind-core *and* gives you a
      browser to manage it — one command.
    - **Command line:** the [Quick Start](quickstart.md) takes you from zero to a working
      hivemind-core + voice satellite in about ten minutes.

    No hardware? Try the [WebSpeech browser satellite](satellites/webspeech.md).

??? question "Do I need a dedicated machine for hivemind-core?"
    No. hivemind-core is a Python program that needs Python 3.11 or later. It can share a machine
    with other work, or run in a [Docker container](server/docker.md).

??? question "Can I run it over the internet?"
    Yes. HiveMind encrypts each connection itself, with or without TLS. Use a strong password, on
    a LAN too. On the internet, also use a firewall. We recommend a reverse proxy (Caddy, nginx,
    Traefik) with TLS. TLS is optional: it hides only metadata, such as the access key and the
    handshake. See
    [Operations](server/operations.md) and [Security](concepts/security.md).

---

## Security

??? question "Is HiveMind secure?"
    Yes. Connections use authenticated encryption (AES-256-GCM or ChaCha20-Poly1305,
    negotiated), established by the Noise handshake (`Noise_XXpsk2_25519_ChaChaPoly_SHA256`)
    by default, which is forward-secret. hivemind-core refuses a client that cannot do this
    handshake. The encryption key is never sent over the wire. Permissions are
    **fail-closed**: the assistant gets no message from a new client until you grant specific
    message types. A new client can still relay `PROPAGATE` and `ESCALATE` frames until you run
    `blacklist-propagate` and `blacklist-escalate` ([CLI reference](reference/cli.md)). Full detail
    in [Security & Permissions](concepts/security.md).

??? question "WebSocket vs HTTP — what's the difference?"
    **WebSocket** (default, port 5678) is a persistent, low-latency, bidirectional
    connection — ideal for real-time voice. **HTTP** is request/response, simpler for
    polling/REST-style clients. Both carry the exact same encrypted messages. See
    [Transports](server/transports.md).

---

## Satellites & devices

??? question "Which satellite should I choose?"
    Quick guide (full table in [Choosing a Satellite](satellites/index.md)):

    - **Text only / no audio** → [HiveMind CLI](satellites/cli.md)
    - **Cheapest mic device** → [Mic Satellite](satellites/mic-satellite.md)
    - **Raspberry Pi voice** → [Voice Relay](satellites/voice-relay.md) or [Voice Satellite](satellites/voice-sat.md)
    - **Any browser** → [WebSpeech](satellites/webspeech.md)
    - **Microcontroller (ESP32)** → [Microcontrollers](satellites/microcontrollers.md)

    Repositories: [HiveMind CLI](https://github.com/JarbasHiveMind/HiveMind-cli),
    [Mic Satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite),
    [Voice Relay](https://github.com/JarbasHiveMind/HiveMind-voice-relay),
    [Voice Satellite](https://github.com/JarbasHiveMind/HiveMind-voice-sat).

??? question "Can I have multiple satellites?"
    Yes. Each connects independently with its own access key and permissions. Each one has its own OVOS session, even when two
    satellites declare the same session id. Only an admin client keeps the id that it declares.

---

## Integration & development

??? question "Can I run OVOS skills?"
    Yes. `ovos-core` runs the skills, and hivemind-core sends it the requests of the satellites
    over the OVOS messagebus. See [OVOS Skills Server](server/ovos-server.md).

??? question "How do I connect a chat platform or smart home?"
    Use a [bridge](integrations/index.md): [Home Assistant](integrations/home-assistant.md),
    [Matrix](integrations/matrix.md), [Twitch](integrations/twitch.md),
    [Mattermost](integrations/mattermost.md), [DeltaChat](integrations/deltachat.md),
    [HackChat](integrations/hackchat.md), [Telegram](integrations/telegram.md),
    [SIP phone calls](integrations/sip.md). Or write your own with the
    [Client Library](developers/client-library.md)
    ([repository](https://github.com/JarbasHiveMind/hivemind-websocket-client)). The repository
    also provides the `hivemind-client` command.

    For text chat between nodes, see [Chatroom](integrations/chatroom.md). For a network player
    without a voice assistant, see [Media Player](integrations/media-player.md).

??? question "How do I write a custom satellite?"
    Use the [Client Library](developers/client-library.md) (`HiveMessageBusClient` in
    Python) or [HiveMind-js](satellites/webspeech.md)
    ([repository](https://github.com/JarbasHiveMind/HiveMind-js)) for the browser. To implement the
    protocol from scratch, follow the [Protocol Specification](developers/protocol-spec.md).

---

## Troubleshooting

??? question "A satellite can't connect to hivemind-core"
    1. Confirm hivemind-core is running and reachable (`ping <server-ip>`).
    2. From the satellite, test the credentials:
       `hivemind-client --app voice-sat test-identity`. Use the identity name of your satellite:
       `voice-sat`, `voice-relay`, `mic-satellite` or `hivemind-cli`.
       HiveMind CLI does not store its access key and host. If the test reports
       `NodeIdentity not set` or `host not set`, store them first:
       `hivemind-client --app hivemind-cli set-identity --key KEY --password PASSWORD --host HOST`.
       With a wrong password, `hivemind-bus-client` 1.3.16a1 or later reports
       `the password is wrong`. An earlier release reports `could not reach HiveMind`. The message
       `too many failed handshakes` can also mean a wrong password. If the log shows
       `wrong password or tampered negotiation`, see
       [Connection errors](server/operations.md#connection-errors-and-observability).
       By default, after 5 failed handshakes of one access key in 60 seconds, hivemind-core
       refuses the next one. Correct the password, wait 60 seconds, then restart the satellite.
    3. Check the firewall allows port 5678 (WebSocket), or 5679 if you installed the HTTP
       transport.
    4. If you reinstalled the server, its key changed. Run
       `hivemind-client --app voice-sat forget-server` on the satellite, and restart the satellite.
    5. If you reinstalled the satellite, its credentials are gone and its Noise key changed. The
       access key and the password stay the same. On the satellite, run
       `hivemind-client --app voice-sat set-identity --key KEY --password PASSWORD --host HOST`.
       On the server, run `hivemind-core reset-noise-pin <id>`. Then wait one minute and restart the
       satellite. `hivemind-core export-clients` shows the ID, the access key and the password.
       Without the reset, the server refuses the satellite. See
       [`test-identity`](reference/cli.md#test-identity).

??? question "A satellite connects but gives no answer"
    Make sure the client is **allowed**. A new client connects, but the assistant gets none of
    its messages until you grant them:
    `hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <node_id>`
    (see [Security](concepts/security.md#permissions)).

    With the OVOS backend, also confirm that `ovos-messagebus` and `ovos-core` run on the server
    machine. If the server log has `Could not connect to the OVOS messagebus`, start
    `ovos-messagebus`. See [OVOS Skills Server](server/ovos-server.md).

    A satellite that sends audio needs more grants, and the audio plugin on the server. See the
    quickstart of the [Voice Relay](satellites/voice-relay.md#quickstart) or the
    [Mic Satellite](satellites/mic-satellite.md#quickstart).

??? question "INTERCOM messages do not arrive"
    A node drops an `INTERCOM` it cannot attribute to a sender. Check three things.
    First, the payload must be a signed, encrypted envelope — every session is encrypted, so
    a plaintext `INTERCOM` is always dropped, with no opt-out. Second, the receiver must hold
    the sender's public key. A satellite takes the key of its own hivemind-core from the `HELLO`
    that the server sends. For each other sender, add the key to `trusted_keys` out of band.
    hivemind-core pins the key from the first `HELLO` of a client that connects directly. Third,
    the signature must verify against that key. See
    [Bootstrapping satellite-to-satellite trust](concepts/security.md#bootstrapping-satellite-to-satellite-trust).

??? question "The answer to a QUERY or CASCADE does not arrive"
    A node sends a `QUERY` or `CASCADE` answer only along the path on which the request arrived.
    It delivers to the originator when the originator is directly connected. Otherwise it walks
    the recorded route back. It does not send the answer to other nodes. When there is no return
    path, the node drops the answer and logs a warning with the `query_id` and the
    `originator_peer`.

??? question "Cascade answers arrive split into several chunks"
    Each responder streams its answer in chunks. By default, hivemind-core forwards each chunk to
    the originator and does not group them. A program that embeds hivemind-core can set
    `cascade_select_callback` on `HiveMindListenerProtocol`. For a `CASCADE` that one of its
    direct clients started, the callback then gets one entry for each responder, in order of first
    arrival. That hivemind-core emits the message that the callback returns on its own agent bus,
    and does not forward the chunks to the originator. On every other hivemind-core of the path,
    the callback does not run, and the chunks go on to the originator.

    In the Python client, the `cascade_select_callback` of `HiveMindSlaveProtocol` gets one entry
    for each chunk. The `responder_peer` key of the message metadata names the node that sent the
    chunk.

    For each `query_id`, the client collects chunks for `cascade_timeout` seconds, counted from the
    first chunk. The chunk that the callback returns selects its node. With no callback, the client
    selects a chunk at random. The client then emits all the chunks of the selected node in order,
    also those that arrive later, and ignores the other nodes. This needs `hivemind-bus-client`
    1.3.17a1 or later. An earlier release does not group the chunks by node: it emits one chunk of
    each collection.

    After the client receives a `PING` flood, it has a node map, which it does not fill itself. The
    collection then also stops when as many nodes have answered as the map holds. With an empty
    map, the first chunk selects its node at once, and a callback gets only that chunk.

??? question "How do I find the server's address automatically?"
    On the server, run `pip install --pre "hivemind-core[presence]" zeroconf`. hivemind-core
    announces itself from its next start. On the machine that scans, run
    `pip install --pre hivemind-presence zeroconf`, then `hivemind-presence scan` on the same
    network. Both machines need `zeroconf`, and the presence packages do not install it.
    Without it, and with UPnP off (the default), the server announces nothing and the scan
    finds nothing. The `hivemind-presence` command comes from the
    [hivemind-presence repository](https://github.com/JarbasHiveMind/HiveMind-presence).

    Most satellites fall back to `default_master` in the stored
    identity file when `--host` is omitted, and error out if that's also unset —
    `hivemind-cli` is the exception. It offers to scan the network with mDNS and UPnP. If you
    accept, it tries the nodes that it finds, one after the other, without another question. It
    stops at the first node that connects. Each node that it tries gets your access key. See [Auto Discovery](concepts/discovery.md).

??? question "Audio is choppy or delayed"
    Prefer wired Ethernet or 5 GHz Wi-Fi; move wakeword detection onto the satellite
    ([Voice Relay](satellites/voice-relay.md) or [Voice Satellite](satellites/voice-sat.md)
    rather than [Mic Satellite](satellites/mic-satellite.md)); and check hivemind-core isn't
    CPU-bound.

---

## Documentation

??? question "How do I build these docs locally?"
    ```bash
    pip install -r requirements.txt
    mkdocs serve
    ```
    Then open <http://localhost:8000>. Contributions welcome — everything is Markdown under
    `docs/` in the [repository](https://github.com/JarbasHiveMind/HiveMind-community-docs). A push
    to its `dev` branch publishes the site to
    [GitHub Pages](https://jarbashivemind.github.io/HiveMind-community-docs/).
