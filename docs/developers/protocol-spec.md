# Protocol Specification

<!-- agent-hint
covers: The HiveMind wire protocol, with the message envelope, the v3 Noise handshake, the close codes and the binary framing.
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/serialization.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/message.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/noise.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/encryption.py, JarbasHiveMind/poorman_handshake:poorman_handshake/noise/__init__.py, JarbasHiveMind/hivemind-websocket-protocol:hivemind_websocket_protocol/__init__.py
generated: no
verify: mkdocs build --strict
see: developers/client-library.md
-->

This is the page you reach for when you're writing a HiveMind client from scratch — in
Rust, in Go, on a microcontroller, in whatever the Python and JavaScript libraries don't
already cover — and you need to get every byte exactly right. It is the ground truth: the
shape of the envelope, the step-by-step handshake, how the session key is derived, and
the compact binary framing, which `BINARY` messages always use and other messages can use when
both sides agree to it. Follow it literally and an independent client will reach a fully encrypted,
session-established connection that hivemind-core accepts.

!!! warning "Test against a prerelease server"
    Protocol v3 is in the prereleases of hivemind-core 5. Install the server with `pip install --pre -U hivemind-core`. The release 4.0.0 does not run the handshake on this page. The HTTP transport is a separate package. Install it with `pip install --pre -U hivemind-http-protocol`, because its release 0.0.1 uses port 5678, not 5679, when its config block has no `port`.

!!! abstract "In a nutshell"
    - Every message is a `HiveMessage` (`msg_type`, `payload`, `metadata` and routing fields); `BUS` messages carry OVOS `Message` objects.
    - The session `ProtocolVersion` is always v3: a Noise handshake, then an encrypted session. hivemind-core refuses any other connection.
    - The [handshake state machine](#handshake-state-machine) and [negotiation defaults](#negotiation-defaults) are sufficient to bring an independent client to a fully-encrypted, session-established state.
    - `binarize` is a per-connection capability, not a version bump: it packs messages into a compact binary frame instead of JSON.

!!! note "Using the Python or JS client?"
    The library already implements everything on this page. Read it only to implement a HiveMind client from scratch in another language, or to debug the wire format; otherwise start with the [Client Library](client-library.md).

---

## Message envelope

Start with the shape of a single message, because everything else is a variation on it.
No matter its type, a `HiveMessage` is one object with these fields:

- `msg_type` — a `HiveMessageType` enum value (see [Protocol Concepts](../concepts/protocol.md))
- `payload` — the message content (an OVOS `Message` object, a nested `HiveMessage`, or raw bytes)
- `metadata` — optional dict, for example `query_id` on a `QUERY` or `file_name` on a file
- `route` — list of hops, for loop detection and for the way back
- `node`, `source_peer` — identifiers that the nodes on the route set
- `target_site_id`, `target_pubkey` — optional address of a site or of one node

A `HiveMessage` has no `context`. That dict belongs to the OVOS `Message` in the payload.

Get `msg_type` and `payload` right and you can represent any message on the wire. The rest of this
page is about the two hard parts: agreeing on encryption before you send them, and packing
them tightly once you do.

---

## Protocol version

Every connection speaks a single protocol version: **v3**, the Noise handshake. The
`ProtocolVersion` enum (`ZERO`/`ONE`/`TWO`/`THREE`, in `hivemind_core/protocol.py`) still
enumerates the historical rungs on the wire, but only `THREE` is ever accepted — there is no
negotiable floor, and no v0/v1/v2 fallback path.

A connection that cannot complete the v3
Noise handshake is refused. This occurs when the server has no Noise primitive, or when the
client record on the server holds no password. The
server closes it with WebSocket code `1008` and the reason `this node requires protocol v3
(the Noise handshake)`.

The legacy serialization-layer `PROTOCOL_VERSION` constant in `serialization.py` is `1`; that
binary-framing version is a distinct thing from this session `ProtocolVersion` and is not
bumped for v3.

| Version | Transport encoding | Key exchange |
|---|---|---|
| **v3** (the only accepted version) | Binary WebSocket messages, always encrypted. The marker byte of the plaintext tells the form: JSON text or a binary frame | **Noise** (`Noise_XXpsk2_25519_ChaChaPoly_SHA256` default — negotiated by browser/JS clients too via `@noble`; `AESGCM` suite as a fallback for minimal Web-Crypto-only peers; `KKpsk0` once the client's static key is pinned). PSK = `argon2id(password, SHA-256(node_id))`, see [Key derivation](#key-derivation-delegated-to-poorman_handshake) |

---

## Handshake state machine

This is the heart of the page — the exact choreography that takes a fresh socket to an
encrypted session. Field names below are lifted straight from the reference implementation
(`hivemind_core/protocol.py` server side; `hivemind_bus_client` client side).

### Framing rules that hold for the whole handshake

- **`HELLO` and `HANDSHAKE` messages travel in plaintext JSON only until the Noise session
  is established.** Once the handshake completes and `noise_transport` is set, every later
  message — including the client `HELLO` — is Noise-encrypted like everything
  else. Any cleartext frame outside that pre-handshake window is rejected and the connection
  closed with code `1008`.
- The transport-layer JSON for any `HiveMessage` is the object returned by `HiveMessage.as_dict`: `{"msg_type", "payload", "metadata", "route", "node", "target_site_id", "target_pubkey", "source_peer"}`. For `HELLO`/`HANDSHAKE` only `msg_type` and `payload` matter.
- `msg_type` values are the **string** enum values, not the binary integers: `HELLO = "hello"`, `HANDSHAKE = "shake"`. Two of the strings are not the lowercased enum name (`HANDSHAKE = "shake"`, `BINARY = "bin"`), so copy those two from the [Quick reference](../reference/message-types.md#quick-reference) table instead of deriving them.
- The Noise handshake itself rides inside `HANDSHAKE` messages carrying a `noise` object: `{"pattern": ..., "suite": ..., "msg": "<hex>"}`. The client is always the Noise initiator; the server is the responder.

### Malformed frames

hivemind-core closes the connection for some bad frames and drops others. The result depends on whether the Noise session exists:

| Phase | Frame | Result | Server-side code |
|---|---|---|---|
| Before the session | A frame that cannot be read, or a `HELLO` or `HANDSHAKE` whose `payload` is not an object | Closed | `malformed_frame` |
| Before the session | A cleartext frame of a type other than `HELLO` and `HANDSHAKE` | Closed | `unencrypted_frame` |
| In the session | A text frame | Closed | `non_noise_frame` |
| In the session | A binary frame that is not a valid Noise message, for example a tampered, replayed or out-of-order one | Closed | `invalid_noise_frame` |
| In the session | A JSON `HELLO` or `HANDSHAKE` with a `payload` that is not an object, or with an unknown field | Closed | `malformed_frame` |
| In the session | Bad JSON, text that is not UTF-8, or a JSON message of another type whose `payload` is a string | Dropped, the session continues | none |
| In the session | A JSON `BUS`, `SHARED_BUS`, `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY` or `CASCADE` whose `payload` is a list, a number, `null`, or an object without its type field. That field is `type` for the first two and `msg_type` for the others | Refused with a `hive.policy.denied` bus message, code `malformed_payload`. The session continues | none |

"Text frame" and "binary frame" are the WebSocket frame types. After the handshake, each message travels in binary Noise frames. The first decrypted byte is a marker, `0x00` for a JSON message that fits in one frame. The JSON text follows it. For the other markers, see [Encrypted frame shape](#encrypted-frame-shape).

A dropped frame gets no reply. These payloads get no reply either, and the session continues:

- An `INTERCOM` whose `payload` is an object but not a signed envelope.
- With the compact [binary framing](#binary-framing), a `BUS`, `SHARED_BUS`, `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY` or `CASCADE` whose `payload` is a list, a number, a string, `null` or an empty object.
- In the same framing, a `PING` or `RENDEZVOUS` whose `payload` is a list, a number, a string or `null`.

In binary framing, a `BUS`, `SHARED_BUS`, `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY` or `CASCADE` whose `payload` is a non-empty object without its type field is refused with `malformed_payload`, as in the JSON form. A `HELLO` or `HANDSHAKE` whose `payload` is a list, a number, a string or `null` closes the connection.

hivemind-core answers and logs at most 10 malformed messages from one connection in 60 seconds. It drops the next ones in silence and logs their count. The server settings `malformed_message_limit` and `malformed_message_window` set these two numbers. A limit of `0` removes the limit.

Over WebSocket, the client sees code `1008` and the reason `invalid message` for each `Closed` row of the table above. The reason does not tell the rows apart. The server-side code goes only into the rejection record of the server, and the client never receives it. For a dropped frame, the server logs the exception class and the peer, but not the frame, because a frame can contain speech or credentials.

A `HANDSHAKE` that can be read, but has a bad `noise` object, is a separate case:

| `HANDSHAKE` content | During the handshake | In the session |
|---|---|---|
| No `noise` object | Closed: `1008`, `this node requires the v3 Noise handshake` | Closed with the same code and reason |
| `noise.msg` absent or not hex | Closed: `1008`, `malformed Noise envelope` | Ignored |

Send `route` as a list. An entry that is not an object with a `source` is ignored.

A large message arrives in several Noise frames. A frame that holds only a part of a message is not an error: continue to receive until the message is complete.

### Close codes

| Code | Meaning | Client action |
|---|---|---|
| `1001` | The server stops. The reason is `server shutdown`. hivemind-core 5.4.19a1 or later sends it, with `hivemind-websocket-protocol` 1.0.14a1 or later | Connect again |
| `1008` | The server refuses the identity, the handshake or a frame. The reason text tells which | Correct the cause, then connect again |
| `1011` | A server fault, for example `client database unavailable` | Connect again |
| `1013` | `handshake not complete in time`. The limit is the server setting `handshake_timeout`, 120 seconds by default | Connect again |
| `4003` | The client sent a `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY` or `CASCADE` that it has no permission for | Connect again, and do not send that type |

The server limits failed handshakes in a window of 60 seconds. The limit is 5 failures for one access key, or 20 from one IP address. At the limit, the server refuses the next handshake with code `1008` and the reason `too many failed handshakes`. Wait before you connect again. A connection that closes between Noise message 2 and the end of the handshake counts as a failure. The [server configuration](../reference/config.md) sets these limits.

### Connection setup sequence

Create the credentials on the server first. The command prints the access key and the password:

```bash
hivemind-core add-client --name my-client --allow recognizer_loop:utterance
```

The server refuses each `BUS` message type that is not on the allow-list of the client, with a `hive.policy.denied` message. To add a type, use `hivemind-core allow-msg <type> <client id>`. See the [CLI reference](../reference/cli.md#add-client).

Authentication to the WebSocket itself happens first, before any HiveMessage — that is outside this state machine. The client puts the access key in the connect URL as an `authorization` query parameter, base64 of `useragent:access_key`, so the URL reads `ws://host:port?authorization=<b64>`. The client sends its `site_id` later, in its `HELLO` (step 6). Once the socket is open:

1. **Server → Client `HELLO`** (plaintext). Announces the server identity, bound into the Noise handshake prologue.
2. **Server → Client `HANDSHAKE`** (plaintext, **no `noise.msg`**). Advertises `max_protocol_version` (always `THREE`), `binarize`, allowed `encodings`/`ciphers`, and the Noise `patterns`/`suites` on offer.
3. **Client → Server `HANDSHAKE`** (plaintext, **Noise message 1**). Names the selected pattern/suite and starts the Noise handshake, embedding the client's `binarize`/`encodings` choice in the Noise payload.
4. **Server → Client `HANDSHAKE`** (plaintext, **Noise message 2**). Continues the handshake, embedding `encoding`: the first entry of the client's list, or `JSON-HEX` for an empty list. The value has no effect on a v3 session. For `KKpsk0` (both static keys already known) the handshake is complete here.
5. **Client → Server `HANDSHAKE`** (plaintext, **Noise message 3**, `XXpsk2` only). Authenticates the client's static key and completes the handshake.
6. **Client → Server `HELLO`** (Noise-encrypted, sent *after* the transport is established). Carries the client's session, site_id, and public key.
7. From here on, all other message types are Noise-encrypted. See [Encrypted frame shape](#encrypted-frame-shape).

```
Server                                  Client
  |  HELLO {pubkey, peer, node_id}        |   (1) plaintext
  | ------------------------------------> |
  |  HANDSHAKE {max_protocol_version,     |   (2) plaintext, advertises capabilities
  |   binarize, encodings, ciphers,       |
  |   noise: {patterns, suites}}          |
  | ------------------------------------> |
  |  HANDSHAKE {noise: {pattern, suite,   |   (3) plaintext, Noise message 1
  |   msg: <hex>}}                        |
  | <------------------------------------ |
  |  HANDSHAKE {noise: {msg: <hex>}}      |   (4) plaintext, Noise message 2
  | ------------------------------------> |
  |  HANDSHAKE {noise: {msg: <hex>}}      |   (5) plaintext, Noise message 3 (XXpsk2 only)
  | <------------------------------------ |
  |  HELLO {pubkey, session, site_id}     |   (6) Noise-encrypted
  | <------------------------------------ |
  |  <encrypted BUS / QUERY / ... >       |   (7) Noise-encrypted
  |<====================================>|
```

Both sides must use the same prologue bytes. Join these three parts in order:

1. The `payload` of the server `HELLO`, as compact JSON: sorted keys, no spaces, UTF-8, and
   non-ASCII characters not escaped.
2. The `payload` of the server `HANDSHAKE`, in the same form.
3. The full Noise protocol name in UTF-8, for example `Noise_XXpsk2_25519_ChaChaPoly_SHA256`.

The reference code for the handshake tokens, the prologue and the PSK derivation (including
the provisioned-PSK path for constrained devices) is in `hivemind_bus_client/noise.py` and `poorman_handshake/noise/`; the
[Security](../concepts/security.md) page covers the model at a higher level.

#### Keys that the client keeps

- Make one X25519 static key pair, and keep it for the life of the client. The server stores the public key for the access key at the first `XXpsk2` handshake. The server refuses a later handshake with the same access key and a different static key, with code `1008`. On `XXpsk2` the reason is `client Noise static key contradicts the pinned key`. To clear the pin, run `hivemind-core reset-noise-pin <client id>` on the server. See the [CLI reference](../reference/cli.md#reset-noise-pin). Use one access key for each client.

- Store the static key of the server from the first handshake, and compare it on each later handshake. `KKpsk0` needs this key.

- An RSA key pair is necessary only for `INTERCOM`. A client that does not use `INTERCOM` sends `"pubkey": ""` in its `HELLO`.

#### Server → Client `HELLO` — `payload` fields

| Field | Type | Meaning |
|---|---|---|
| `pubkey` | str (PEM) | Server's public key, bound into the Noise prologue. |
| `peer` | str | The server's name for this connection. It ends with the session id that the connection has at the time of the `HELLO`. The session id part changes when the client `HELLO` declares a session, so do not use this value to match `message.context`. |
| `node_id` | str (PEM) | The server's RSA public key. Becomes the client's `node_id` (how the local bus refers to the master). The PSK salt uses this exact string. |

#### Server → Client `HANDSHAKE` (capability advertisement) — `payload` fields

| Field | Type | Meaning |
|---|---|---|
| `max_protocol_version` | int | Always `THREE`. What a v3 client reads to select the Noise handshake. |
| `noise` | object | `{"patterns": [...], "suites": [...]}` in preference order (`KKpsk0`/`XXpsk2`, `25519_ChaChaPoly_SHA256`/`25519_AESGCM_SHA256`). `KKpsk0` is offered only once this client's static key has been pinned by a prior `XXpsk2` handshake. |
| `binarize` | bool | Server supports the binary framing scheme. From `cfg["binarize"]`, default `False`. |
| `encodings` | list[str] | Server-allowed `SupportedEncodings`, server preference order. Defaults to **all** encodings. |
| `ciphers` | list[str] | Server-allowed `SupportedCiphers`, server preference order. The shipped default is `["CHACHA20-POLY1305", "AES-GCM"]`. The server falls back to `["AES-GCM"]` only when `allowed_ciphers` is empty. |

The payload of Noise message 1 is a UTF-8 JSON object, for example `{"binarize": false, "encodings": ["JSON-HEX"]}`. Set `binarize` to `true` only when the server advertises `true` and the client can decode [binary frames](#binary-framing). The server obeys the value of the client and does not compare it with its own setting.

#### Client → Server `HELLO` — `payload` fields (sent Noise-encrypted, after the transport is established)

| Field | Type | Meaning |
|---|---|---|
| `pubkey` | str (PEM) | The client's own RSA public key, or an empty string when the client does not use `INTERCOM`. |
| `session` | object | Serialized OVOS `Session`, a JSON object with `session_id` and the session fields. The server deserializes this as the client's session. |
| `site_id` | str | The client's site id (used for `BROADCAST`/`PROPAGATE` `target_site_id` filtering). |

> Note: the server translates the `session_id` of a non-admin client on every inbound `BUS`
> message, not only `"default"`. The agent sees `<namespace>:<declared id>`, and the client gets
> its own id back on the reply. Admins keep the id that they declare. `DefaultSessionPolicy` is
> a backstop: it denies a bare `"default"` from a non-admin client with
> `session_id_default_forbidden`, and the connection stays open.

---

## Negotiation & defaults

The handshake exchanges an encoding and a cipher list. This section gives their values,
the frame shape and the key derivation. On a v3 session, the Noise suite sets the encryption.

### Default encoding is `JSON_HEX`, not `JSON_B64`

Several helper functions (`encrypt_as_json`, `decrypt_from_json`) carry a Python default argument of `JSON_B64`, but those defaults are **never the protocol default**. The protocol default everywhere it matters is **`JSON_HEX`**:

- The client's handshake handler falls back to `SupportedEncodings.JSON_HEX` when the server response omits `encoding`.
- The server's handshake handler falls back to `[SupportedEncodings.JSON_HEX]` when the client omits `encodings`.

The value has no effect on a v3 session. The Noise session encrypts all traffic, and its
suite sets the cipher. A client can omit `encodings`.

### Encrypted frame shape

After the handshake, each message is one or more Noise transport messages. Send each one as a
**binary** WebSocket message. The server closes the connection with code `1008` when it gets a
text frame. The first byte of the plaintext is a marker, and the body follows it:

| Marker | Body |
|---|---|
| `0x00` | A complete `HiveMessage` as UTF-8 JSON |
| `0x01` | A complete [binary frame](#binary-framing) |
| `0x02` | The first chunk of a JSON message |
| `0x03` | The first chunk of a binary frame |
| `0x04` | A middle chunk |
| `0x05` | The last chunk |

Accept both forms on every session, and read the marker to tell them apart. A `BINARY` message
is always a binary frame, with or without `binarize`. Without `binarize`, the server sends all
other messages as JSON.

With `binarize`, the server still sends JSON for `INTERCOM`. It also
sends JSON for a message whose metadata does not fit in the 255 bytes of a binary frame, for
example a `QUERY` answer.

Split a body of more than 65000 bytes into chunks of 65000 bytes or less. Send the chunks of one
message in order, with no other message between them. A receiver must accept chunks of any size.
The Python library starts a binary message on a WebSocket with a chunk of 8192 bytes, and doubles
the size up to 65000.

The server closes the connection with code `1008` when a message has more than 32 MiB.

### `SupportedEncodings` (from `encryption.py`)

The `Wire value` column gives the string on the wire.

| Enum | Wire value | Codec |
|---|---|---|
| `JSON_B91` | `JSON-B91` | Base91 |
| `JSON_Z85B` | `JSON-Z85B` | Z85B |
| `JSON_Z85P` | `JSON-Z85P` | Z85P |
| `JSON_B64` | `JSON-B64` | Base64 |
| `JSON_URLSAFE_B64` | `JSON-URLSAFE-B64` | URL-safe Base64 |
| `JSON_B32` | `JSON-B32` | Base32 |
| `JSON_HEX` | `JSON-HEX` | Base16/hex (default value) |

### `SupportedCiphers` (from `encryption.py`)

The server advertises these names in `ciphers`. On a v3 session the Noise suite sets the
cipher, not this list.

| Enum | Wire value | Notes |
|---|---|---|
| `AES_GCM` | `AES-GCM` | 16/24/32-byte key, 16-byte nonce, 16-byte tag |
| `CHACHA20_POLY1305` | `CHACHA20-POLY1305` | RFC 7539; 32-byte key, 12-byte nonce, 16-byte tag |

`optimal_ciphers()` orders these by CPU AES-NI support: `[AES-GCM, CHACHA20-POLY1305]` when AES-NI is present, `[CHACHA20-POLY1305, AES-GCM]` otherwise.

### Key derivation (delegated to `poorman_handshake`)

The session key math lives in the external [**`poorman_handshake`**](https://github.com/JarbasHiveMind/poorman_handshake) package, not in `hivemind-bus-client`. A non-Python client must reimplement it.

The Noise transport key comes from the handshake itself (`XXpsk2`/`KKpsk0` over X25519). The
pre-shared key mixed into that handshake is `PSK = argon2id(password, salt = SHA-256(node_id))`
— salting with the server's `node_id` makes the PSK server-specific. A pre-provisioned
32-byte `psk` is an option for constrained devices that cannot run argon2id on-device
(`hivemind-core derive-psk`, see [Provisioned PSK](../satellites/microcontrollers.md#provisioned-psk)). The argon2id parameters are: time cost 3, memory 64 MiB,
parallelism 1, output 32 bytes. The salt is the raw 32-byte digest, not its hex form. See [Security → Handshake and encryption](../concepts/security.md#handshake-and-encryption)
for the full model, including forward secrecy and static-key pinning.

---

## Binary framing

Everything so far assumed JSON on the wire — readable, but chatty. When both sides agree
to `binarize`, the same messages get packed into a tight bitstream instead. A `BINARY` message, which
carries raw audio, always uses this format, with or without `binarize`. (Remember: `binarize` is a per-connection flag,
not a version bump: the session `ProtocolVersion` is `THREE`, and the frame-format version in
the header is `1`.) The format is a small header
followed by the payload, and the header is bit-packed, so read the widths carefully:

### Header layout

```
<uint:1=start_marker> <uint:1=versioned_bit> [<uint:8=protocol_version>] <uint:5=msg_type> <uint:1=compression_bit> <uint:8=metadata_len>
```

| Field | Bits | Description |
|---|---|---|
| Start marker | 1 | Always `1`; used for alignment |
| Versioned flag | 1 | `1` if protocol version follows |
| Protocol version | 8 | Present only if versioned flag is `1` |
| Message type | 5 | `HiveMessageType` encoded as 5-bit uint (up to 32 types) |
| Compression flag | 1 | `1` if payload is zlib-compressed |
| Metadata length | 8 | Length of metadata block in bytes |

Followed by: metadata bytes, then payload bytes. To pad to a byte boundary, zero bits are **prepended** to the left of the start marker; the decoder skips these leading zeros until it reads the first `1`. The metadata length is a `uint:8` (max 255 bytes).

For every type except `BINARY`, the payload bytes are the UTF-8 JSON text of the `payload` field only, not of the whole envelope. When the compression flag is set, zlib compresses this text.

| Type | Payload bytes |
|---|---|
| `BUS`, `SHARED_BUS` | The OVOS message object `{"type", "data", "context"}` |
| `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY`, `CASCADE` | The nested `HiveMessage` object |
| `HELLO`, `HANDSHAKE`, `PING`, `RENDEZVOUS` | A JSON object |
| `BINARY` | The raw bytes, after the 4-bit binary type |

The frame has no field for `target_site_id`, `target_pubkey`, `node` or `source_peer`, so the receiver gets a message without them. The decoder takes `route` from the nested message. A `BROADCAST` for one site then [reaches no satellite](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/380). Send a message with `target_site_id` as JSON, with the marker `0x00`.

The metadata block holds a JSON object, `{}` when there is no metadata. When the compression flag is set, the block is compressed. A metadata length of 0 is also valid, and the decoder reads it as `{}`.

### Message type encoding

| Value | Type |
|---|---|
| 0 | HANDSHAKE |
| 1 | BUS |
| 2 | SHARED_BUS |
| 3 | BROADCAST |
| 4 | PROPAGATE |
| 5 | ESCALATE |
| 6 | HELLO |
| 7 | QUERY |
| 8 | CASCADE |
| 9 | PING |
| 10 | RENDEZVOUS |
| 12 | BINARY |

The type field is a 5-bit unsigned integer. Codes `0`-`10` and `12` are assigned. Code `11` is reserved and must not be given to another type. Code `11` and codes `13`-`31` are unassigned: a sender must not emit them, and a receiver rejects such a frame as malformed instead of mapping it to a type.

`INTERCOM` has no code of its own, so it cannot be binary-framed. The encoder raises rather than relabelling it. Send an `INTERCOM` that is not inside another message as a JSON message.

### Binary payload type

For `BINARY` (`msg_type = 12`) messages, a 4-bit unsigned integer immediately after the metadata block indicates the binary content type:

| Value | Name | Description |
|---|---|---|
| 0 | UNDEFINED | Opaque binary content |
| 1 | RAW_AUDIO | Continuous microphone stream |
| 2 | NUMPY_IMAGE | Numpy array image (e.g., webcam frame) |
| 3 | FILE | File transfer. The metadata key `file_name` is required |
| 4 | STT_AUDIO_TRANSCRIBE | Full audio utterance — return transcript only |
| 5 | STT_AUDIO_HANDLE | Full audio utterance — transcribe and handle intent |
| 6 | TTS_AUDIO | Synthesized speech audio (hivemind-core → satellite) |

Audio that a client sends is uncompressed PCM, by default signed 16-bit little-endian, 16000 Hz, mono. The `TTS_AUDIO` payload holds the bytes of the audio file that the text-to-speech plugin made. The metadata keys of each type are:

| Type | Metadata keys |
|---|---|
| `RAW_AUDIO` | `sample_rate` (default 16000), `sample_width` (default 2, in bytes) |
| `STT_AUDIO_TRANSCRIBE`, `STT_AUDIO_HANDLE` | `lang`, `sample_rate`, `sample_width` |
| `TTS_AUDIO` | `lang`, `utterance`, `file_name` |
| `FILE` | `file_name` (required) |
| `NUMPY_IMAGE` | `camera_id` |

The [Audio Binary Protocol](../server/audio-binary-protocol.md) plugin accepts only a `sample_rate` of 16000 and a `sample_width` of 2.

### Versioned vs unversioned framing

The `versioned` bit is **0** by default in the reference encoder (`get_bitstring(..., versioned=False)`). When `0`, the 8-bit protocol-version field is **omitted** and the decoder assumes `PROTOCOL_VERSION` (= 1). Only set the versioned bit to `1` if you also emit the `uint:8` version byte. The two examples below show the versioned form for clarity.

### Example: BUS message (uncompressed, versioned)

```
1 | 1 | 00000001 | 00001 | 0 | 00000010 | <metadata> | <payload>
```

- `1` — start marker
- `1` — versioned flag
- `00000001` — protocol version 1
- `00001` — BUS (type 1)
- `0` — not compressed
- `00000010` — metadata length 2
- `<metadata>` — `{}`, the empty JSON object
- `<payload>` — UTF-8 JSON string

### Example: BINARY message (raw audio)

```
0000 | 1 | 1 | 00000001 | 01100 | 0 | 00000010 | <metadata> | 0001 | <audio_bytes>
```

- `0000` — padding to a byte boundary
- `01100` — BINARY (type 12)
- `00000010` — metadata length 2, followed by `{}`
- `0001` — RAW_AUDIO binary payload type
- `<audio_bytes>` — PCM audio data

---

## Compression

When the compression flag is set, zlib compresses the metadata block, and also the payload of every type except `BINARY`. The gain depends on the data, and a small block can grow. hivemind-core builds both forms and sends the shorter one. By default, the Python client sends the compressed form, also when it is longer. Set `compress` to `False` to send the uncompressed form, or to `None` to send the shorter form.

`BINARY` payload bytes are an exception. The encoder appends them raw and the decoder returns them raw, whatever the compression flag says. If you zlib-compress raw audio yourself and set the flag, the receiver passes the compressed blob to the audio plugin as PCM. The plugin then processes noise instead of speech.

---

## Session context

See [Protocol Concepts — Session and context keys](../concepts/protocol.md#session-and-context-keys) for the full reference of keys injected into `Message.context` by hivemind-core.

---

## OVOS messages (payload format)

OVOS `Message` objects are the standard payload for `BUS` messages. The structure:

```json
{
  "type": "recognizer_loop:utterance",
  "data": {
    "utterances": ["what time is it?"],
    "lang": "en-us"
  },
  "context": {
    "session": {...},
    "source": "hive",
    "destination": "hivemind"
  }
}
```

[OVOS-MSG-1](https://github.com/OpenVoiceOS/architecture/blob/dev/msg-1.md) specifies this envelope, and [OpenVoiceOS/message_spec](https://github.com/OpenVoiceOS/message_spec) lists the messages of OVOS components. The OVOS technical manual describes the [messagebus](https://openvoiceos.github.io/beta-technical-manual/bus-service/).

hivemind-core sets `context.source`, `context.destination` and `context.peer` on each `BUS` message that it receives from a client, so the client does not need to set them.

---

## Transports

The protocol runs over any transport that can carry byte streams:

| Transport | Plugin | Default port |
|---|---|---|
| WebSocket | `hivemind-websocket-plugin` | 5678 |
| HTTP (polling) | `hivemind-http-plugin` | 5679 |
| MQTT (broker) | `hivemind-mqtt-plugin` | 1883 |
| Usenet wormhole | `hivemind-usenet-wormhole` | — |

hivemind-core installs the WebSocket transport. HTTP is an optional package
(`hivemind-http-protocol`). MQTT (package `hivemind-mqtt-protocol`)
is a published alpha providing a complete hivemind-core transport without a satellite client.
The Usenet wormhole (package `hivemind-usenet`) is experimental, with high latency, and is not a real-time transport.
The wormhole does not work with hivemind-core: it cannot complete the handshake ([hivemind-usenet#19](https://github.com/JarbasHiveMind/hivemind-usenet/issues/19)).

See [Transports](../server/transports.md) for the setup of the transports. The source repositories are
[hivemind-websocket-protocol](https://github.com/JarbasHiveMind/hivemind-websocket-protocol),
[hivemind-http-protocol](https://github.com/JarbasHiveMind/hivemind-http-protocol),
[hivemind-mqtt-protocol](https://github.com/JarbasHiveMind/hivemind-mqtt-protocol) and
[hivemind-usenet](https://github.com/JarbasHiveMind/hivemind-usenet).

---

## Source

Validated against the HiveMind source:

- [`hivemind_bus_client/serialization.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/serialization.py) — `PROTOCOL_VERSION`, the binary framing encoder/decoder, the `_INT2TYPE` message-type table
- [`hivemind_bus_client/message.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/message.py) — `HiveMessageType`, `HiveMessage.as_dict`
- [`hivemind_core/protocol.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/protocol.py) — `ProtocolVersion`, `max_protocol_version`, the server-side handshake state machine and capability defaults
- [`hivemind_bus_client/noise.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/noise.py): the prologue and the frame markers
- [`hivemind_bus_client/encryption.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/encryption.py): `SupportedEncodings` and `SupportedCiphers`
- [`poorman_handshake/noise/__init__.py`](https://github.com/JarbasHiveMind/poorman_handshake/blob/HEAD/poorman_handshake/noise/__init__.py): the PSK derivation
- [`hivemind_websocket_protocol/__init__.py`](https://github.com/JarbasHiveMind/hivemind-websocket-protocol/blob/HEAD/hivemind_websocket_protocol/__init__.py): the connect URL and the WebSocket close codes
