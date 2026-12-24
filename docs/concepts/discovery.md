# Auto Discovery

Typing a server's IP address into a phone is tedious. Typing it into a five-dollar
microcontroller that has no keyboard is impossible. Discovery is how a satellite finds
hivemind-core without you reciting its address — the server calls out "I'm over here" on
the local network, and satellites that are listening simply hear it. And for that very
first pairing on a device with no screen and no keys, there's a trick worthy of a
sci-fi film: an experiment in handing over credentials *through
sound*, a short chirp played across the room. None of this is required — a hive works
fine with an address typed in by hand — but when you want it, it's here.

!!! abstract "In a nutshell"
    - Discovery is optional and provided by the separate [HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) package; `hivemind-core` runs fine with a manually configured host.
    - mDNS/Zeroconf is the default network transport; UPnP/SSDP is supported but off by default.
    - GGWave audio pairing, which exchanges credentials through sound, is experimental. hivemind-core [does not start it](#audio-pairing-ggwave): you run a short script on the server.

> **Auto-discovery is optional.** `hivemind-core` works fine with a manually configured `--host` (or a `default_master` in the identity file) — satellites connect straight to a known address with no discovery layer. Install [HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) only if you want satellites to find hivemind-core automatically.

[HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) enables automatic discovery of HiveMind nodes on the local network without manual address configuration. It is an optional extra package — `hivemind-core` runs without it.

---

## Discovery transports

"Calling out on the network" isn't one fixed technique — there are a couple of ways a
server can announce itself, and which one works depends on your network. The default
covers almost everyone; the others are fallbacks for when it doesn't.

**mDNS / Zeroconf (default)**: Standard multicast DNS service discovery. Enabled by default (`--zeroconf` defaults to `True`). Requires the optional `zeroconf` package (LGPL, imported lazily). There is no automatic fallback: without `zeroconf`, and with UPnP off, announce advertises nothing and scan finds nothing, with no warning.

**UPnP / SSDP (legacy, off by default)**: An SSDP server advertises a UPnP device descriptor; satellites scan for it. Supported but disabled by default (`--upnp` defaults to `False`). Useful where mDNS is unavailable.

**HiveBeacon (planned)**: A zero-dependency UDP-broadcast transport, intended to become the default with mDNS kept as an optional transport. It is **not implemented** — mDNS/Zeroconf and UPnP/SSDP are the available transports.

---

## Integration with hivemind-core

You do not have to start anything. Install the package together with `zeroconf`, which the default transport needs:

```bash
pip install --pre hivemind-presence zeroconf
```

`hivemind-core listen` then starts the announcer itself and stops it on shutdown.

The `presence` block in `~/.config/hivemind-core/server.json` controls it:

```json
{
  "presence": {
    "enabled": true,
    "name": "HiveMind-Node",
    "zeroconf": true,
    "upnp": false
  }
}
```

Set `enabled` to `false` to stop announcing. Set `name` to rename the node. The announced port and TLS flag are not in this block: hivemind-core takes them from the first entry in `network_protocol`. See [presence](../reference/config.md#presence) in the config reference.

---

## Running the announcer by hand

Run `hivemind-presence announce` only when you want an announcer that hivemind-core does not manage, for example on a different machine or for a node whose `presence` block is disabled. Running it next to a `hivemind-core listen` that already announces gives you duplicate records.

On the announcing machine, start advertising:

```bash
hivemind-presence announce --port 5678 --name "living-room-server"
```

Options:

```
Options:
  --port INTEGER       HiveMind port number (default: 5678)
  --name TEXT          Friendly device name (default: HiveMind-Node)
  --service-type TEXT  HiveMind service type (default: HiveMind-websocket)
  --zeroconf BOOLEAN   Advertise via mDNS/Zeroconf (default: True)
  --upnp BOOLEAN       Advertise via UPnP/SSDP (default: False)
  --ssl BOOLEAN        Report SSL support (default: False)
```

---

## Scanning for hivemind-core instances

On a satellite (or any device on the same network):

```bash
hivemind-presence scan
```

Example output:

```
            HiveMind Nodes            
┏━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━┓
┃ Friendly Name ┃ Host         ┃ Port ┃
┡━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━┩
│   living_room │ 192.168.1.9  │ 5678 │
│       kitchen │ 192.168.1.13 │ 5678 │
└───────────────┴──────────────┴──────┘
```

Scan options:

```
Options:
  --zeroconf BOOLEAN   Scan via mDNS/Zeroconf (default: True)
  --upnp BOOLEAN       Scan via UPnP/SSDP (default: False)
  --service-type TEXT  HiveMind service type (default: HiveMind-websocket)
```

---

## Audio pairing (GGWave)

> **Note**: This feature is a proof-of-concept. It needs `hivemind-ggwave` 0.0.6a1 or later on the server and on the satellite, and `HiveMind-voice-sat` 2.3.2a1 or later. Check a device that is already installed with `uv pip show hivemind-ggwave`, or `pip show hivemind-ggwave` in an environment that has `pip`: when `ggwave-cli` is missing, an earlier `hivemind-ggwave` sends the pairing password and the access key to a public web service. For a dependable setup, use `hivemind-core add-client` and `hivemind-client --app NAME set-identity`, as in the [Quick Start](../quickstart.md).

GGWave encodes data as audio tones. The design lets hivemind-core and a satellite exchange pairing credentials when they are in audible range of each other.

**Prerequisites:**

- hivemind-core device with microphone and speaker
- Satellite device with microphone and speaker
- The native `ggwave-rx` and `ggwave-cli` programs of [GGWave](https://github.com/ggerganov/ggwave) on the `PATH` of each device. Without one of them, `hivemind-ggwave` 0.0.6a1 does not start the pairing. Do not set `remote` in its `config`: that setting sends the credentials to the public web service
- Optional: the [browser GGWave tool](https://jarbashivemind.github.io/hivemind-ggwave/), which plays the password in place of the server
- All devices within audible range of each other

**Workflow:** The exchange uses three opcodes — `HMPSWD` (password), `HMKEY` (access key), and `HMHOST` (host address):

1. A password is broadcast as audio (`HMPSWD`), e.g. via the [browser GGWave tool](https://jarbashivemind.github.io/hivemind-ggwave/)
2. The satellite decodes the password, generates an access key, and sends it back as audio (`HMKEY`)
3. hivemind-core receives the key, adds the client, and sends an acknowledgement containing the host address as audio (`HMHOST`)
4. The satellite decodes the acknowledgement and stores the credentials in its identity file

**Start the pairing on the server.** hivemind-core does not start it. Install the package in the Python environment of hivemind-core:

```bash
pip install --pre "hivemind-ggwave>=0.0.6a1"
```

On the satellite, install or update both packages:

```bash
pip install --pre "HiveMind-voice-sat>=2.3.2a1" "hivemind-ggwave>=0.0.6a1"
```

On the server, save this script as `pair.py`. Run it as the user that runs hivemind-core, so that both use the same client database:

```python
from ovos_utils import wait_for_exit_signal
from hivemind_ggwave import GGWaveMaster

master = GGWaveMaster()  # plays the password again and again
master.start()
wait_for_exit_signal()
master.stop()
```

With `GGWaveMaster(silent_mode=True)`, the server plays no password. It logs a code that starts with `HMPSWD:`, and you play that code with the browser tool.

**Start the satellite.** `hivemind-voice-sat` listens for the password when you start it without `--password` and no identity is stored.

**Grant access after the pairing.** The new client can send no message until you grant message types. The script logs the command with the id of the client:

```bash
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <id>
```

Pairing sends no port. When the server does not use port 5678, give the port to the satellite, for example `hivemind-voice-sat --port <port>`.

---

## See also: hivemind-rendezvous

!!! note "Optional"
    [hivemind-rendezvous](https://github.com/JarbasHiveMind/hivemind-rendezvous) is an optional package. It is not part of normal discovery and is not required to run a hive.

Discovery above assumes nodes are online at the same time. **hivemind-rendezvous** solves the opposite case: a **store-and-forward dead drop** that lets two hives which are *never* online simultaneously still exchange [`INTERCOM`](protocol.md#intercom-end-to-end-encrypted-peer-to-peer) messages. A sender encrypts a message to the **recipient's public key** and deposits it, addressed to that node's **access key** on the relay. The recipient collects it the next time it connects, and acknowledges it so the relay can drop it. The relay checks only that the message type is `INTERCOM`. It does not verify that the sender encrypted the content.

Install it on the node that should hold mail and set `rendezvous.enabled` in its config, the way [hivemind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) is enabled. That node then serves [`RENDEZVOUS`](../reference/message-types.md#rendezvous) over the listener it already runs — no second service, no second port, and no credentials of its own. A caller cannot name a mailbox: it gets the one belonging to the access key its connection authenticated with.

---

**Next:** [Security](security.md) for the handshake, credentials, and admission control, or [Mesh Topology](mesh.md) for how discovered nodes route messages.

---

## Source

Validated against the HiveMind source:

- [`hivemind_presence/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-presence/blob/HEAD/hivemind_presence/scripts.py) — `announce` / `scan` commands and their mDNS/UPnP defaults
- [`hivemind_ggwave/__init__.py`](https://github.com/JarbasHiveMind/hivemind-ggwave/blob/HEAD/hivemind_ggwave/__init__.py) — `HMPSWD` / `HMKEY` / `HMHOST` opcodes and the `ggwave-cli` / `ggwave-rx` binaries
- [`hivemind_rendezvous/mailbox.py`](https://github.com/JarbasHiveMind/hivemind-rendezvous/blob/HEAD/hivemind_rendezvous/mailbox.py) — the `RENDEZVOUS` handler: deposit, collect and ack against a mailbox keyed by the recipient's access key
