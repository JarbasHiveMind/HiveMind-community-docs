# Security

<!-- agent-hint
covers: the credentials, Noise v3 handshake, password strength check, INTERCOM keys, identity file, client permissions, policy chain and TLS of HiveMind
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/poorman_handshake:poorman_handshake/noise/__init__.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py, JarbasHiveMind/hivemind-ovos-agent-plugin:hivemind_ovos_agent_plugin/policy.py
generated: no
verify: mkdocs build --strict
see: ../server/operations.md
-->

Think of adding a device to your hive like handing someone a key to the house. Before
they get in, they have to prove they hold the right key — without ever sliding it under
the door where someone could copy it. Once they're inside, they still can't touch
everything: the assistant refuses every message from a new device, and you decide, one
permission at a time, what it's allowed to say. And everything spoken between the device
and the server is scrambled the moment the door closes, whether or not you ever bother
with TLS. Those three ideas are the whole security model: prove the key, refuse by default,
and encrypt every connection.

!!! abstract "In a nutshell"
    - The `access_key` is a non-secret identifier sent in the clear; the `password` is the only secret and is never transmitted — both sides derive the session key from it.
    - Protocol v3 runs a Noise handshake (`Noise_XXpsk2_25519_ChaChaPoly_SHA256`) for an always-encrypted, forward-secret session. hivemind-core accepts no other handshake.
    - Permissions are fail-closed: the agent gets no message from a new client until you grant its type, and the admin flag never bypasses the `allowed_types` ACL.
    - A new client can still send `PROPAGATE` and `ESCALATE` frames, which hivemind-core relays. Turn them off with `blacklist-propagate` and `blacklist-escalate`.
    - TLS is optional defence-in-depth; HiveMind's own handshake already encrypts every payload.

!!! tip "Three layers protect a HiveMind"
    1. **Handshake + encryption** — a connecting device proves it knows the password and the two sides agree on a session key without ever sending it over the wire. On protocol **v3** this is a **Noise** handshake and the whole session is encrypted. The session covers one hop, between a client and its hivemind-core. Each hivemind-core on a route reads the message, except the content of an `INTERCOM`.
    2. **Permissions** — hivemind-core checks every message for its agent against a per-device allowlist and drops a type that is not on it. Flags on the client record control relayed frames.
    3. **Transport (TLS)** — an *optional* outer layer of standard WebSocket encryption. HiveMind's own handshake already encrypts every payload, so **TLS is not required** — it is defence-in-depth, useful mainly to hide metadata from a network observer.

---

Those three layers are the map. The rest of this page walks them in order — starting with
the credentials a device carries, then the handshake that proves them, then the
permissions that fence in what it can do once it's in.

## Credentials: access key vs. password

When you run `add-client`, the device walks away with two things — and the difference
between them is the whole game. One is a name it can shout across the room; the other is a
secret it must never say out loud:

- **`access_key`** — a **non-secret identifier**, like a username. It is sent in the clear as an `authorization` **URL query parameter** (base64 of `useragent:access_key`) so hivemind-core knows *which* client is connecting. Leaking it does not compromise the hive: it names a client, it does not authenticate one.
- **`password`** — the **only secret**, and it is **never transmitted**. Both sides derive the session key from it; a connecting peer that does not know the password simply fails the handshake and is disconnected. There is no password-recovery path over the wire — knowledge of the password is proven, never revealed.

Because the password is the sole secret, its strength is the security of the whole hive (see [Weak-password refusal](#weak-password-refusal)).

---

## Handshake and encryption

So the password is the one secret, and it's never sent. That raises the obvious question:
how do two machines agree on an encryption key from a password *without* one of them
transmitting it? That's the handshake's whole job — a short back-and-forth at the start of
every connection that leaves both sides holding the same key, while an eavesdropper who
watched every byte learns nothing.

### Protocol v3 — the Noise handshake (current default)

Protocol **v3** uses the **[Noise Protocol Framework](https://noiseprotocol.org/)**, giving a session that's encrypted from the first real
message and stays secret even if the password later leaks (forward secrecy). Here's what a
v3-capable client (Noise primitive available, password configured) actually negotiates:

- **Default suite:** `Noise_XXpsk2_25519_ChaChaPoly_SHA256` — mutual static-key authentication over X25519, per-handshake ephemeral Diffie-Hellman (forward secrecy), ChaCha20-Poly1305 AEAD, SHA-256. This is the suite browser and JavaScript clients ([HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js)) negotiate too: they pair the native Web Crypto API with the pure-JS [`@noble/ciphers`](https://github.com/paulmillr/noble-ciphers) + [`@noble/hashes`](https://github.com/paulmillr/noble-hashes) for the two primitives Web Crypto lacks (ChaCha20-Poly1305 and argon2id), giving **full cipher parity with hivemind-core** — no server-side configuration required. A `Noise_XXpsk2_25519_AESGCM_SHA256` suite is also registered as an AES-GCM alternative for minimal Web-Crypto-only peers (see the browser caveat below).
- **PSK derivation:** the shared secret mixed into the handshake is `PSK = argon2id(password, salt = SHA-256(node_id))`. Salting with the server's `node_id` makes the PSK server-specific, so the same password on two servers yields two different PSKs. A full browser client derives this **in-browser** with `@noble/hashes` argon2id (same parameters as the server), so a password alone is enough — no provisioning and no server-side KDF change. A pre-provisioned 32-byte `psk` is also an option.
- **Pinned-key case:** once a client's static key has been pinned by a prior `XXpsk2` handshake, both ends may use `Noise_KKpsk0_25519_ChaChaPoly_SHA256` (both static keys known in advance).
- **The client pins the server too.** On the first completed `XXpsk2` handshake the client stores the server's Noise static key. It goes in the client identity file, under `pinned_noise_keys`, keyed by the `host:port` that the client connects to. A client on the HTTP transport uses the server `node_id` as the key. Every later handshake compares against that pin, and a changed key aborts the session with a man-in-the-middle warning. If you regenerate a server identity or restore a node from backup, run `hivemind-client --app <app> forget-server` on each satellite. `<app>` is the identity name of the satellite, for example `voice-sat`. For a pin under a `node_id`, the command prints a `--pinned-key` option. Run the command again with that option. Then restart the satellite. A satellite that keeps the old pin refuses to connect.
- **There is no cleartext v3 session.** Only the initial `HANDSHAKE`/`HELLO` exchange, sent
  before the Noise session is established, travels as plaintext JSON — inherent to Noise's own
  handshake messages, not a permanent exemption. Once `noise_transport` is set, every later
  message, including any subsequent `HELLO`, is Noise-encrypted like everything else. Any
  cleartext frame outside that pre-handshake window is rejected and the connection closed with
  code `1008`.

!!! info "Constrained devices use a provisioned PSK"
    Microcontrollers (ESP32, MicroPython) cannot run argon2id on-device. Instead you **pre-compute** the 32-byte PSK on the server with `hivemind-core derive-psk`, and flash it onto the device. [Provisioned PSK](../satellites/microcontrollers.md#provisioned-psk) gives the commands.

    The result is the hex PSK, which equals `argon2id(password, SHA-256(node_id))` — identical to what a capable peer derives at connect time, so a provisioned device and a password-deriving device interoperate with no server-side distinction. The device never sees the password itself.

!!! note "Browser caveat"
    Browsers are **not** constrained: with `@noble` loaded (a five-line ESM shim exposing `chacha20poly1305` + `argon2id` on `globalThis.HiveMindNoble`) a HiveMind-js client negotiates the default ChaChaPoly suite and derives the argon2id PSK on-device, exactly like a Python client. Only a **minimal** browser bundle shipped *without* `@noble` degrades to the AES-GCM suite, and then needs a provisioned `psk`.

### There is no legacy path

There is no crypto-key, and there is no plaintext or legacy v1/v2 handshake to fall back to.
A client either completes the v3 Noise handshake with an access key and a password, or its
connection closes. When hivemind-core refuses a client, the close code is `1008`, or `1011` if it
cannot read the client database. With a wrong password, the client can close the connection
itself. A client that does not complete the handshake in time (by default, 120 seconds) gets
`1013`.
[Operations](../server/operations.md#connection-errors-and-observability) tells more about these
codes. A client that sends a legacy handshake gets the reason
`this node requires the v3 Noise handshake`. Some connections cannot use protocol v3, for
example the connection of a client record with no password. Such a connection gets the reason
`this node requires protocol v3 (the Noise handshake)`. The `ProtocolVersion` enum has the values
`ZERO`/`ONE`/`TWO`/`THREE`, but hivemind-core accepts only `THREE` (Noise). A v3 client reads
`max_protocol_version` in the `HANDSHAKE` payload to select the Noise handshake. The Python
client also contains the older PBKDF2 password handshake, which it uses only with an old
server.

The cipher used inside the Noise session is **negotiated, not fixed**. The server offers its
list of Noise suites, and the client takes the first suite of its own preference list that
the server offers. ChaCha20-Poly1305 comes first, and AES-GCM is the alternative. The
`allowed_ciphers` setting does not limit the Noise suites. Each message has an authentication
tag and uses a unique nonce. The nonce is a counter that each side keeps, so a replayed or
reordered message does not decrypt.

### Weak-password refusal

Because the password is the only secret and its verifier is offline-crackable, the server **refuses guessable passwords**. The check comes from `poorman_handshake` and raises `WeakPasswordError`. The Noise handshake itself does not check the strength of the password. The check estimates guess-resistance with [zxcvbn](https://github.com/dropbox/zxcvbn) and rejects anything below `min_password_bits` (default **40 bits** — enough to reject `Password123!`, `correct_password`, or the xkcd `Tr0ub4dour&3`, while real passphrases pass).

The check runs in **two places**:

1. **At `add-client` (ingestion)**: a weak `--password` is rejected before the credential is ever stored. The option `--allow-weak-password` skips only this check.
2. **When a client connects (runtime backstop)**: the transport plugin checks the password again, in case the credential database was edited by hand. Disable this backstop with config [`runtime_password_strength_check: false`](../reference/config.md#min_password_bits-runtime_password_strength_check) or the env var `HIVEMIND_DISABLE_PASSWORD_STRENGTH_CHECK=1`.

The second check also refuses a weak password that `--allow-weak-password` let in. A WebSocket connection then closes with code `1008` and the reason `password below strength policy`. To use such a password, you must also disable the second check.

??? note "Advanced: exact handshake parameters"
    - The pre-shared key is `argon2id(password, salt)` with a **32-byte** output.
    - The salt is `SHA-256(node_id)`.
    - The argon2id cost is 3 iterations, 64 MiB of memory and a parallelism of 1.

    These are defined in `derive_psk` in `poorman_handshake/noise/__init__.py`.

### RSA identity (asymmetric)

Each node maintains an **RSA 2048-bit** key pair, PEM-encoded and stored as `HiveMindComs.pem` in the directory of its [identity file](#identity-file), for example `~/.config/hivemind/voice-sat/HiveMindComs.pem`. Encryption uses PKCS#1 OAEP; signatures use PSS with SHA-256. The server sends its public key in its first `HELLO`, which is cleartext. The client sends its public key in the encrypted `HELLO` after the handshake. The RSA keys are used for:

- **INTERCOM** — encrypting point-to-point messages so intermediate nodes cannot read them
- **Node authentication** — verifying sender identity on INTERCOM messages via signature

Reset the RSA key at any time with `hivemind-client --app <app> reset-pgp`. The command recreates the RSA key pair of that application. Use `--shared` in place of `--app <app>` for the shared identity.

An application can have no identity file of its own and read the shared file. In `hivemind-bus-client` 1.3.20a1 or later, `reset-pgp` with `--app` then makes its file with the new key and the values of the shared file. In an older version, that file holds only the new key, and the application then reads that file and not the shared file. With an older version, use `--shared` in place of `--app <app>`. The [CLI Reference](../reference/cli.md#reset-pgp) gives the details.

A new key has these effects:

- hivemind-core keeps the old public key of a satellite pinned, and drops the `INTERCOM` messages that this satellite sends to it. To correct this, restart the satellite first, so that it uses the new key. Then remove the pin with `hivemind-core set-metadata <node_id> --unset intercom_pubkey`, and restart hivemind-core. If hivemind-core restarts before the satellite, it can pin the old key again.
- A peer that holds the old key in `trusted_keys` needs the new one.
- The public key of the server is its `node_id`, which salts every PSK. A server that reads the shared file also gets a new key when `hivemind-client --app hivemind-core set-identity` makes its own file. After a change of the server key, restart hivemind-core. Then derive each provisioned PSK again with `hivemind-core derive-psk`.

??? note "Advanced: how INTERCOM actually encrypts arbitrary-length payloads"
    Bare RSA-OAEP can only encrypt a few hundred bytes, so INTERCOM uses a **hybrid RSA + AES-256-GCM** scheme (`hybrid_encrypt` in `hivemind_bus_client/encryption.py`): a fresh random 256-bit AES key encrypts the payload with AES-GCM, and only that 32-byte AES key is wrapped with the recipient's RSA public key (PKCS#1 OAEP). This removes the RSA size limit while keeping end-to-end confidentiality.

#### Bootstrapping satellite-to-satellite trust

A node accepts an INTERCOM only from a peer whose public key it holds. There are three ways a key gets there.

**Out of band, on the client.** Each node keeps a `trusted_keys` mapping (alias → public-key string) in its identity file. Add a peer's key with `NodeIdentity.add_trusted_key(alias, pubkey)`, then call `NodeIdentity.save()` to write the file. Use `trusted_keys` and `remove_trusted_key` to read or revoke. After PING discovery has mapped the network, `HiveMapper.mark_trusted_nodes(trusted_keys)` flips each discovered node's `trusted` flag based on that mapping, so later source-trust checks resolve quickly. Exchange these keys through a channel you already trust.

**From its own server, on the client.** A client also accepts an INTERCOM that its own hivemind-core signed. It takes the key from the `HELLO` that the server sends at connection time. This applies to INTERCOM only, and the key is not added to `trusted_keys`.

**Trust on first use, on the server.** hivemind-core reads the public key a client sends in its `HELLO`. It pins that key against the client's access key, in `trusted_pubkeys` (`hivemind_core/protocol.py`). INTERCOM signature checks use the pin. A later `HELLO` presenting a different key does not move an existing pin, and the server logs the mismatch.

A `HELLO` only asserts a public key. It does not prove the sender holds the matching private key. So the first party that completes the handshake with an access key and its password owns the pin. Keep the password secret, and pin keys out of band when you cannot control who connects first.

**Verification is fail-closed.** The target node checks the origin signature on an INTERCOM before it delivers the message. For a frame from a client, hivemind-core makes this check before it decrypts. The Python client decrypts first, then checks. hivemind-core does the same for a frame from its own upstream. The node rejects the message when the signature does not verify, when the payload carries no signature, and when it holds no key for the sender. For its clients, hivemind-core checks against the key of the connection that delivered the frame. That is the originator only when the originator connects directly. An INTERCOM for the root that comes through a child fails the check. hivemind-core does not relay or escalate a message that it rejected from a client. A frame from its upstream is different: hivemind-core relays it to its own clients even when it rejected the INTERCOM inside.

On a client, a valid signature proves that the holder of one trusted key signed the message. It does not prove a sender name in the message text, so one trusted peer can write the name of another. The client puts the key that verified in `context["hivemind_verified_source_peer"]` of the delivered message. Use that value to identify the sender.

**The target always drops a plaintext INTERCOM.** An INTERCOM payload that is not a signed, encrypted envelope carries no origin proof at all, so the target node drops it. There is no opt-out. hivemind-core also drops such a frame from a client when it has no `target_pubkey`. A node that is not the target relays the frame without a check, because only the target verifies it. This applies, for example, to an INTERCOM inside an `ESCALATE`, a `PROPAGATE`, or a `BROADCAST` from an admin client. hivemind-core does not relay a bare INTERCOM for another node.

**A `BUS` message inside a `PROPAGATE` does not prove its sender.** By default, a satellite drops such a message from another client. It accepts one for its site only when two points are true: its application fills the hive map from `PING` messages, and that map links the `route` to a trusted key. The map is no proof, because [any client can claim that key](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/407) in a `PING`. Use an INTERCOM when the sender matters.

---

## Identity file

A satellite shouldn't have to be handed its password every time it starts up, so it keeps
everything it needs to reconnect in one small file on disk. That file is why a device can
reboot and rejoin the hive on its own.

A node is one application acting as a peer. Each application keeps its own identity, so two applications run by the same user on the same host are separate nodes. An application that passes `app_name` to `NodeIdentity` stores its identity at `~/.config/hivemind/<app_name>/_identity.json`. Without an application name, the client uses the shared file `~/.config/hivemind/_identity.json`.

A node uses one identity in both directions: to serve its own clients, and to connect to a hivemind-core above it. The keys of the node are its identity. The file also stores the access key and the password, but they do not identify the node: they only say how to reach one server. The library reads them from the file when the application passes none, and it does not write passed credentials back.

hivemind-core uses the application name `hivemind-core`, and it makes its RSA key pair the first time it starts. It writes its keys in `~/.config/hivemind/hivemind-core/`. When only the shared file exists and has a `public_key`, hivemind-core uses the shared file and the keys in `~/.config/hivemind/`. When the shared file has no `public_key`, hivemind-core with `hivemind-bus-client` 1.3.24a1 or later makes its own file, and its Noise key stays in `~/.config/hivemind/`. If a key is missing and hivemind-core cannot write it there, hivemind-core starts, but no client can connect.

If an application has no file of its own and the shared file exists, the library reads the shared file. A server key that the application pins goes into the shared file, and a Noise key that it makes goes into the shared folder. Two applications in this state present one identity.

In `hivemind-bus-client` 1.3.24a1 or later, the first `save()` of such an application makes its own file with the shared values, and does not change the shared file. This needs an `app_name`: without one, `save()` changes the shared file. The new file names the Noise key file of the shared identity, because hivemind-core accepts one Noise key for each access key. With another access key, the application gets another Noise key. After that, `hivemind-client --shared set-identity` does not reach the application: use `--app`. In an older release, `save()` changes the shared file.

The satellites, HiveMind-cli and the bridges do not call `save()`. They read the shared file until you give them their own file.

To give an application its own file, run `set-identity` with `--app` and all the values:

```bash
hivemind-client --app voice-sat set-identity \
  --key <access_key> \
  --password <password> \
  --host <server_host> \
  --port 5678 \
  --siteid living-room
```

- Use an access key that no other identity uses: make one with `hivemind-core add-client`, and grant its message types with `hivemind-core allow-msg`. The server pins one Noise key for each access key, and refuses an identity with a different one.
- Give all the values. The application reads only its own file when that file exists, so a value that is absent there is not taken from the shared file.
- The option goes before `set-identity`. To test this identity, run `hivemind-client --app voice-sat test-identity`.

A satellite can get a new Noise key and keep its access key, for example after a reinstall or with a new identity file. The server still holds the old key. It closes the connection with the reason `client Noise static key contradicts the pinned key`. Run `hivemind-core reset-noise-pin <node_id>` on the server, wait one minute, then restart the satellite. Run it only when you know why the key changed. [Operations](../server/operations.md) tells how to find the cause.

The application name is fixed in the code of the application. These are examples:

| Application | `--app` name |
|---|---|
| [HiveMind-voice-sat](../satellites/voice-sat.md) | `voice-sat` |
| [HiveMind-voice-relay](../satellites/voice-relay.md) | `voice-relay` |
| [hivemind-mic-satellite](../satellites/mic-satellite.md) | `mic-satellite` |
| [HiveMind-cli](../satellites/cli.md) | `hivemind-cli` |
| [HiveMind-matrix-bridge](../integrations/matrix.md) | `matrix-bridge` |
| [hivemind-telegram-bridge](../integrations/telegram.md) | `telegram-bridge` |

The [page of each bridge](../integrations/index.md) gives its name.

With a wrong name, the command reports success but writes a file that no application reads. The satellite continues with the shared file, or has no identity when there is no shared file.

`hivemind-client --shared set-identity` writes the shared file, and creates it when it is absent. The `--shared` option requires `hivemind-bus-client` 1.3.0a1 or later. Without `--app` or `--shared`, `set-identity` changes the shared file when it exists, and refuses to create it when it does not.

Here's what lives in the identity file:

| Field | Description |
|---|---|
| `access_key` | Non-secret client identifier assigned by hivemind-core (sent in the clear, like a username) |
| `password` | The only secret; used to derive the v3 Noise PSK. Never transmitted |
| `default_master` | Server host address |
| `default_port` | Server port (default 5678 for WebSocket) |
| `site_id` | Physical location identifier injected into [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) context |
| `public_key` | RSA public key string |
| `secret_key` | Path to the RSA private key (PEM) file |
| `noise_key` | Path to the protocol v3 Noise handshake's X25519 static private key |
| `pinned_noise_keys` | TOFU-pinned Noise static keys for known servers, keyed by `host:port`. The HTTP client uses the server `node_id` |
| `trusted_keys` | Alias → public-key mapping for INTERCOM origin verification |

Write the shared identity file:

```bash
uv pip install --prerelease=allow "hivemind-bus-client>=1.3.0a1"
hivemind-client --shared set-identity \
  --key <access_key> \
  --password <password> \
  --host <server_host> \
  --port 5678 \
  --siteid living-room
```

---

## Permissions

The handshake proved *who* a device is. Now comes the second question: what is it allowed
to *do*? This is the layer people underestimate, and it's the one that makes leaked
credentials far less scary than they sound.

HiveMind has no role hierarchy beyond a single `is_admin` flag. That flag is real: an
admin client is exempt from the reserved-`"default"`-session guard, and `BROADCAST`
requires it. Everything else — the `allowed_types` whitelist, skill/intent blacklists —
is per client regardless of admin status; admin does not exempt a client from those. And
the default posture is refusal: the agent gets no message from a new device until you say
otherwise. Relayed `PROPAGATE` and `ESCALATE` frames are separate, and both are on for a new
client.

Routing permissions are separate from `allowed_types`: `can_escalate` gates `QUERY` and `ESCALATE`, and `can_propagate` gates `CASCADE` and `PROPAGATE`. [Protocol](protocol.md) describes these message types. `BROADCAST` requires both `is_admin` and `can_broadcast`. The same client record applies over HTTP and WebSocket, including `can_broadcast`, `intent_blacklist`, and `skill_blacklist`.

For `QUERY` and `CASCADE`, the permission check runs before a frame marked `is_response` is routed. A response goes only to the connection that the request with the same `query_id` came from. A client-supplied `originator_peer` does not change that.

### How the policy chain works

Every message for the agent runs a little gauntlet first. This covers a `BUS` message, a
binary payload, and the utterance in a `QUERY` or `CASCADE`. Three gates, always in this
order:

1. **`allowed_types` check** (`MessageTypeACLPolicy`) — the client's per-client whitelist is checked first. If the OVOS message type is not in the allowed list, the message is dropped immediately. The same gate covers binary payloads: a client with an empty whitelist can send neither `BUS` messages nor audio. `PROPAGATE` and `ESCALATE` frames do not pass this gate when hivemind-core relays them.

2. **Reserved-session guard** (`DefaultSessionPolicy`) — a backstop that denies the bare `"default"` session to a non-admin client with `SESSION_ID_DEFAULT_FORBIDDEN`. A client may declare `"default"`: hivemind-core renames it to `<namespace>:default` before this gate, so the message passes.

3. **Policy plugins**: configured policies run in order. The default policy is `OVOSAgentPolicy` from [hivemind-ovos-agent-plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin), which reads `Client.metadata` to build per-client session blacklists (skills and intents).

`MessageTypeACLPolicy` and `DefaultSessionPolicy` are both always force-prepended to the
chain and cannot be removed by configuration — see [CLI Reference](../reference/cli.md),
whose `policy list` output shows both first, always.

Admin flag (`make-admin`) does **not** bypass the `allowed_types` check. It signals to policy plugins that extra-privileged operations are permitted, but the hard ACL is always enforced first.

### Writing a custom policy

Admission control beyond the `allowed_types` ACL is an extension point. A custom policy is a plugin that subclasses `PolicyPlugin` (from `hivemind_plugin_manager.policy`, in [hivemind-plugin-manager](https://github.com/JarbasHiveMind/hivemind-plugin-manager)) and is registered under the `hivemind.policy` entry-point group. hivemind-core loads it into an ordered **policy chain** and calls it for every message that goes to the agent. Relayed `PROPAGATE`, `ESCALATE`, `BROADCAST`, `SHARED_BUS` and `RENDEZVOUS` frames do not pass the chain.

**The contract.** Override any of three hooks:

- `review(message, client)` — inspect a Mycroft `Message` before it is emitted onto the agent bus. Return a `Verdict`.
- `review_binary(payload, client)` — same, for binary payloads (e.g. raw audio). The built-in ACL policy implements this too: a client whose `allowed_types` whitelist is empty is denied binary payloads, exactly as it is denied bus messages. Your policy adds to that gate rather than replacing it.
- `observe(message, client)`: fire-and-forget hook. hivemind-core calls it after it emits a message to the agent bus, and after it admits the utterance of a `QUERY` or `CASCADE`. In hivemind-core 5.4.22a1 or later, it also calls it for a message that the binary plugin takes. Such a message does not reach the agent bus. It is not called for binary payloads. Use it for counters, audit logs and telemetry. It must not raise.

A `Verdict` is either an allow or a deny:

- `Verdict.allow(*mutations)` — let the message proceed. Optionally carries one or more `Mutation` objects describing changes to apply before the next policy runs. (Concrete mutation types are agent-specific and ship with the agent plugin, e.g. the OVOS bridge's skill/intent blacklist mutations — they are not part of the base primitives.) A mutation can change the message in place or return a replacement `Message`. The agent gets the replacement with hivemind-core 5.4.21a1 or later. Copy the session into a replacement. A replacement without it drops the restrictions that an earlier policy wrote into the session, for example skill blacklists.
- `Verdict.deny(code, reason="", **data)` — drop the message and short-circuit the chain. `code` is a stable machine-readable string; the `DenyCodes` enum provides the built-in codes (`POLICY_ERROR`, `POLICY_CHAIN_UNAVAILABLE`, `ACL_DISALLOWED_TYPE`, `SESSION_ID_DEFAULT_FORBIDDEN`), but custom policies may emit their own string codes.

The chain is **fail-closed**: an exception raised inside `review` / `review_binary` (or a mutation's `apply`) is converted to `Verdict.deny("policy_error", ...)`. The only exception is an error in the `review` or `review_binary` of a policy that the operator marks `optional: true` (see *The chain* below). The same rule covers the client database. If the ACL cannot read a client's `allowed_types` row, it denies with `POLICY_ERROR` rather than trust the permissions snapshot taken at connect time. A database outage therefore denies every client. That is deliberate: a revocation issued while the database was down would otherwise never take effect. `Client.is_admin` is informational only — the chain runner never skips a policy based on it; a policy that wants to treat admins specially checks `client.is_admin` itself.

When a policy denies a message, the originating client is notified on the bus with a `hive.policy.denied` message carrying the `denied_type`, `code`, `reason`, and `data` from the verdict.

**The chain.** Operators configure the chain as an ordered list under `policy.chain` in `~/.config/hivemind-core/server.json`.

Your list replaces the default chain. With an OVOS agent, keep `hivemind-ovos-agent-policy` in it. Without this entry, the skill and intent blacklists of your clients have no effect, and no message tells you.

In this example, `my-custom-policy` stands for your own plugin. If a plugin in the list is not installed, the chain does not build, also when the entry has `optional: true`. hivemind-core then denies every message to the agent.

```json
{
  "policy": {
    "chain": [
      {"module": "hivemind-ovos-agent-policy"},
      {"module": "my-custom-policy", "config": {}, "optional": true}
    ]
  }
}
```

Each entry names a `module` (the entry-point name), an optional `config` dict passed to the plugin, and an optional `optional` flag. When the hook of an `optional: true` policy raises, hivemind-core logs the error, skips that policy and continues the chain. An error in the `apply` of a mutation denies the message, also for an optional policy. A mandatory policy that raises fails the chain closed. The built-in `MessageTypeACLPolicy` (the `allowed_types` ACL) is **always force-prepended** to the chain and is mandatory — it cannot be removed, made optional, or reordered, even if you list it explicitly. If the chain fails to build at startup, hivemind-core installs a `DenyAllPolicy` fallback that rejects everything until the config is fixed.

**Minimal skeleton.** A policy plugin and its entry point:

```python
# my_policy/__init__.py
from hivemind_plugin_manager.policy import PolicyPlugin, Verdict


class MyPolicy(PolicyPlugin):
    def review(self, message, client):
        if message.msg_type == "some.forbidden.type":
            return Verdict.deny("forbidden_type",
                                "this type is never allowed here")
        return Verdict.allow()
```

```toml
# pyproject.toml
[project.entry-points."hivemind.policy"]
"my-custom-policy" = "my_policy:MyPolicy"
```

See [Writing Plugins — Policy plugins](../developers/writing-plugins.md#5-policy) for the full plugin-authoring walkthrough.

### Managing permissions via CLI

In practice you'll do all of this from the command line, one grant at a time. The pattern
is always the same — a verb, what you're granting, and which client — so once you've seen
a few they all read the same way. (The node ID is a **positional** argument, not a
`--node-id` option. If you leave it off, the command lets you pick a client from a list.
With only one client, it selects that client without a question. With two or more message
types, `allow-msg` reads the last argument as the node ID, so you cannot leave it off.)

```bash
# Allow one or more message types that the client sends
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance 2

# Remove an allowed message type
hivemind-core blacklist-msg recognizer_loop:utterance 2

# Allow/deny ESCALATE and QUERY from a client
hivemind-core allow-escalate 2
hivemind-core blacklist-escalate 2

# Allow/deny PROPAGATE and CASCADE from a client
hivemind-core allow-propagate 2
hivemind-core blacklist-propagate 2

# Allow/deny BROADCAST from a client. The client must also be an admin
hivemind-core allow-broadcast 2
hivemind-core blacklist-broadcast 2

# Blacklist a skill (OVOS-policy)
hivemind-core blacklist-skill "skill-homeassistant.oscillatelabsllc" 2

# Un-blacklist a skill
hivemind-core allow-skill "skill-homeassistant.oscillatelabsllc" 2

# Blacklist an intent (OVOS-policy). The name is <skill_id>:<intent_name>
# With ovos-workshop older than 9.3.11a2, also blacklist the name with .intent: turn.on.intent
hivemind-core blacklist-intent "skill-homeassistant.oscillatelabsllc:turn.on" 2

# Un-blacklist an intent
hivemind-core allow-intent "skill-homeassistant.oscillatelabsllc:turn.on" 2

# Grant admin flag
hivemind-core make-admin 2

# Revoke admin flag
hivemind-core revoke-admin 2

# Set arbitrary metadata (read by policy plugins)
hivemind-core set-metadata 2 --key role --value guest
```

`allow-msg` controls only the types that a client *sends*. A client receives `speak` and
other replies with no grant.

To revoke a device, for example a lost or stolen satellite, remove its credentials:

```bash
hivemind-core delete-client 2
```

The command asks for confirmation, and the credentials do not work again. hivemind-core can
accept messages on an open connection of that client for up to 5 seconds more. It closes the
connection at the first message after that time, or at its next check of the connected clients.
hivemind-core 5.4.17a1 and later make this check every 30 seconds by default, on every
transport, also when the client is idle. The key `revoke_check_interval` in `server.json` sets the
interval, and `0` turns the check off.

### Per-client defaults

When a client is added via `add-client`, its `allowed_types` whitelist is **empty**, unless you name types with `--allow <type>` (you can repeat the option). hivemind-core refuses every message to the agent if you did not grant its type. Grant more types with `allow-msg`. This applies to admin clients too: the admin flag does **not** exempt a client from the `allowed_types` ACL (see *How the policy chain works* above).

`can_propagate` and `can_escalate` are **on** for a new client, so stolen credentials still let an attacker relay frames to other nodes.

A satellite, or a server with an [`upstream` block](../reference/config.md#upstream), with `hivemind-bus-client` older than 1.3.18a1 also [takes the message of a `CASCADE` request](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/406), as if its own server sent it. Any client with `can_propagate` can send one, also when its own `allowed_types` list is empty. The command `uv pip show hivemind-bus-client` shows the version. Update in the Python environment of each program, then restart the program:

```bash
# on each satellite
uv pip install --prerelease=allow "hivemind-bus-client>=1.3.19a1"

# on each server
uv pip install --prerelease=allow "hivemind-core>=4.13.13a1" "hivemind-bus-client>=1.3.19a1"
```

After the update, the satellite or server does not take that message. A server still relays the request to its own clients. The `hivemind-core` update stops answers to a satellite that did not ask.

When a satellite sends a `CASCADE` question, any client with `can_propagate` can still answer it with almost any message type. That answer can reach the bus of the satellite, and can make the satellite send messages to the server above it. The answer can also reach a server with an `upstream` block that the question went through. From `hivemind-bus-client` 1.3.19a1, the client drops an answer of the type `hive.send.upstream` or `hive.send.downstream`. In an older version, these two types make the satellite or that server send messages with its own permissions.

You can also turn both permissions off for a client that must not send to other nodes. hivemind-core then disconnects the client when it answers a `PING`, because the answer is a `PROPAGATE`. Not every client library [connects again](../developers/client-library.md#reconnection).

```bash
hivemind-core blacklist-propagate <node_id>
hivemind-core blacklist-escalate <node_id>
```

This stops only what the client sends. The client still receives the relayed messages of other clients, for example each `PROPAGATE` and `BROADCAST`, and the text of a `CASCADE` question.

---

## Transport security (TLS)

Here's the thing that surprises people coming from the web world: you do **not** need
`https://` for a HiveMind to be secure. TLS is optional. HiveMind's own handshake already
encrypts and authenticates every payload with Noise, so an observer on the network cannot
read a hive over plain WebSocket. Add TLS only as defence-in-depth — chiefly to hide connection metadata from a passive network observer, or to satisfy an external requirement. `hivemind-core listen` takes no flags — TLS is configured in `~/.config/hivemind-core/server.json` under `network_protocol.hivemind-websocket-plugin`:

```json
{
  "network_protocol": {
    "hivemind-websocket-plugin": {
      "host": "0.0.0.0",
      "port": 5678,
      "ssl": true,
      "cert_dir": "/path/to/certs",
      "cert_name": "mycert"
    }
  }
}
```

When neither `<cert_name>.crt` nor `<cert_name>.key` is in `cert_dir`, the server makes a
self-signed pair. When only one of the two files is there, the listener does not start, and the
server writes nothing. A link counts as your file: a link to a missing file also stops the
listener. This treatment of links needs `hivemind-websocket-protocol` 1.0.15a1 or later and, for
the HTTP plugin, `hivemind-http-protocol` 0.0.25a1 or later. [Operations](../server/operations.md#tls)
tells more.

**For local networks**: a self-signed certificate is sufficient. Start the satellite with a `wss://` host and pass `--selfsigned` to `hivemind-voice-sat` or `hivemind-voice-relay`. For `hivemind-cli` the option is `--self-signed`. `hivemind-mic-satellite` and the `hivemind-client` commands have no such option, because they do not check the server certificate. On these clients the Noise handshake, not TLS, authenticates the server.

**For internet-facing deployments**: we recommend a reverse proxy (nginx, Caddy, Traefik) with valid certificates from Let's Encrypt. Keep HiveMind on an internal port and expose only the proxy externally, not port 5678.

hivemind-core limits failed handshakes. By default, it refuses new handshakes after 5 failures of one access key, or 20 from one IP address, in 60 seconds. The [rate limit keys](../reference/config.md#handshake_failures_per_key-handshake_failures_per_ip-handshake_failure_window) set these limits, and [Operations](../server/operations.md) shows the signs of a refusal.

Behind a reverse proxy, every client has the address of the proxy. Set `trusted_proxy_cidrs` in the `hivemind-websocket-plugin` block to the network of the proxy. The server then reads the client address from the `X-Forwarded-For` or `X-Real-IP` header that the proxy sends.

---

## Security checklist

Enough theory — here's what actually matters when you set one up. The list splits by where
your hive lives, because a homelab on your own LAN and a server reachable from the open
internet call for very different care.

**Local/private networks:**

- [ ] Use the password that `add-client` generates, or a long passphrase
- [ ] Restrict the permissions of the satellite identity file, which stores the password in clear text
- [ ] Restrict access to the server [client database](databases.md) and its backups. It holds the passwords in clear text and the derived keys. The SQLite and JSON databases are in `~/.local/share/hivemind-core/`
- [ ] Firewall port 5678 to trusted subnets only
- [ ] Monitor logs for repeated failed handshakes

**Internet-facing deployments.** The proxy and TLS are recommendations, see [Transport security](#transport-security-tls):

- [ ] Deploy a reverse proxy (nginx proxy manager, Caddy, Traefik)
- [ ] Obtain valid TLS certificates (Let's Encrypt)
- [ ] Enable automatic certificate renewal
- [ ] Keep port 5678 unexposed to the public internet (behind the proxy only)
- [ ] Apply rate limiting and firewall rules at the proxy

---

## Limitations

- Security is proportional to password entropy. Weak passwords are the primary attack surface — which is why the server refuses guessable ones (see [Weak-password refusal](#weak-password-refusal)).
- Without TLS, a network observer can see the encrypted ciphertext and connection metadata but not payload content. TLS adds metadata-hiding defence-in-depth; it is not required for confidentiality.
- INTERCOM authentication needs the receiver to hold the sender's public key, either exchanged through a trusted channel or pinned from the sender's first `HELLO`. A message it cannot verify is dropped, not delivered.
- A pin taken from a `HELLO` is only as good as the password of that client. The first party that completes the handshake with the access key and the password owns the pin.

---

**Next:** [Mesh Topology](mesh.md) for how permissions compose across nested hives, or [Writing Plugins](../developers/writing-plugins.md#5-policy) to ship a custom admission policy.

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/policy.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/policy.py) — `MessageTypeACLPolicy` and the fail-closed policy chain; admins are bound by `allowed_types`
- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — `ProtocolVersion` enum, `max_protocol_version` in the `HANDSHAKE` payload, the `close(1008, ...)` refusal for a non-v3 client, and the unconditional plaintext-INTERCOM drop
- [`poorman_handshake/noise/__init__.py`](https://github.com/JarbasHiveMind/poorman_handshake/blob/HEAD/poorman_handshake/noise/__init__.py) — v3 Noise suites (`XXpsk2`/`KKpsk0`, ChaChaPoly/AES-GCM), `derive_psk = argon2id(password, SHA-256(node_id))`
- [`poorman_handshake/symmetric/strength.py`](https://github.com/JarbasHiveMind/poorman_handshake/blob/HEAD/poorman_handshake/symmetric/strength.py) — `WeakPasswordError`, zxcvbn-based 40-bit floor
- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — `min_password_bits`, `runtime_password_strength_check`
- [`hivemind_bus_client/encryption.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/encryption.py) — hybrid RSA + AES-256-GCM INTERCOM encryption
- [`hivemind_bus_client/identity.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/identity.py) — identity file fields and `trusted_keys`
