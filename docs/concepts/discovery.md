# Auto Discovery

<!-- agent-hint
covers: LAN discovery over mDNS and UPnP, the hivemind-presence commands, GGWave audio pairing, and rendezvous mailboxes
source: JarbasHiveMind/HiveMind-presence:hivemind_presence/scripts.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/presence.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/discovery.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/zero.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/upnp_server.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/ssdp.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/hivemind-ggwave:hivemind_ggwave/__init__.py, JarbasHiveMind/hivemind-rendezvous:hivemind_rendezvous/mailbox.py, JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/__main__.py, JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__main__.py
generated: no
verify: mkdocs build --strict
see: ../reference/cli.md
-->

Typing a server's IP address into a phone is tedious. Typing it into a five-dollar
microcontroller that has no keyboard is impossible. Discovery is how a satellite finds
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) without you reciting its address — the server calls out "I'm over here" on
the local network, and a scan hears it. And for that very
first pairing on a device with no screen and no keys, there's a trick worthy of a
sci-fi film: an experiment in handing over credentials *through
sound*, a short chirp played across the room. None of this is required — a hive works
fine with an address typed in by hand — but when you want it, it's here.

!!! abstract "In a nutshell"
    - Discovery is optional and provided by the separate [HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) package; `hivemind-core` runs without it, and a satellite can take its address by hand.
    - mDNS/Zeroconf is the default network transport; UPnP/SSDP is supported but off by default.
    - GGWave audio pairing, which exchanges credentials through sound, is experimental. hivemind-core [does not start it](#audio-pairing-ggwave): you run a short script on the server.

> **Auto-discovery is optional.** A satellite can connect to a known address. You give it with `--host`. Most satellites can also read it as `default_master` from their identity file. [HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) on the server makes the server announce itself. It does not make each satellite look for it.
>
> `hivemind-cli`, from [HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli), can scan. When you start it without `--host`, it asks, and then scans with mDNS and UPnP. It tries the nodes that it finds, one after the other, and stops at the first node that connects. Each node that it tries gets your access key. Use `HiveMind-cli` 1.0.4a1 or later: an earlier release cannot use your password on a node that it finds. For mDNS, install `zeroconf` on that device too.
>
> [`hivemind-voice-sat`](../satellites/voice-sat.md), [`hivemind-voice-relay`](../satellites/voice-relay.md) and [`hivemind-mic-sat`](../satellites/mic-satellite.md) do not scan. Run `hivemind-presence scan` and give them the address.

[HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) announces HiveMind nodes on the local network, and scans for them. It is an optional extra package — `hivemind-core` runs without it.

---

## Discovery transports

"Calling out on the network" isn't one fixed technique — there are a couple of ways a
server can announce itself, and which one works depends on your network. The default
covers almost everyone; the others are fallbacks for when it doesn't.

**mDNS / Zeroconf (default)**: Standard multicast DNS service discovery. Enabled by default (`--zeroconf` defaults to `True`). Requires the optional `zeroconf` package (LGPL, imported lazily). There is no automatic fallback: without `zeroconf`, and with UPnP off, announce advertises nothing and scan finds nothing. With `hivemind-presence` 0.0.8a1 or later, each of the two logs a warning.

**UPnP / SSDP (legacy, off by default)**: An SSDP server advertises a UPnP device descriptor; a scan looks for it. Supported but disabled by default (`--upnp` defaults to `False`). Useful where mDNS is unavailable.

To use UPnP, set `presence.upnp` to `true` on the server, and run `hivemind-presence scan --upnp true`. SSDP uses UDP port 1900. The server serves the device description on TCP port 8088. mDNS uses UDP port 5353.

**HiveBeacon**: A proof of concept for UDP-broadcast discovery. It is not a package, and hivemind-core does not use it. mDNS/Zeroconf and UPnP/SSDP are the available transports.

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

Run `hivemind-presence announce` only when you want an announcer that hivemind-core does not manage, for example for a node whose `presence` block is disabled. `announce` advertises the address of the machine that runs it, and it has no option for a different address. Run it on the machine of the server.

Give each announcer on the network its own name, with `presence.name` in `server.json` or with `--name`. hivemind-core and `announce` both use the name `HiveMind-Node` by default. Two announcers with one name conflict in mDNS: the second one fails with `NonUniqueNameException` and is not announced. An `announce` with a different name, next to a `hivemind-core listen` that announces, gives two records for one server.

On the machine of the server, start advertising:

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

On a satellite (or any device on the same network), install the package and `zeroconf`:

```bash
pip install --pre hivemind-presence zeroconf
```

Then run the scan:

```bash
hivemind-presence scan
```

The command scans until you press Ctrl+C. It prints the table again each time it finds a node. It prints nothing while it finds none.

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

Give the address that the table shows to the satellite, with `--host ws://<host>` and `--port <port>`. The table does not show if a node uses TLS. For a server with TLS, use `wss://<host>`.

`hivemind-cli` reads the TLS flag of each node that it finds, and connects with `wss://` to a node with TLS. For a self-signed certificate, add `--self-signed`. With mDNS, this needs `hivemind-presence` 0.0.8a1 or later on the device that scans. An earlier release loses the flag, and `hivemind-cli` connects with `ws://`. In that case, give it `--host wss://<host>`.

---

## Audio pairing (GGWave)

> **Note**: This feature is a proof-of-concept. It needs [`hivemind-ggwave`](https://github.com/JarbasHiveMind/hivemind-ggwave) 0.0.6a1 or later on the server and on the satellite, and [`HiveMind-voice-sat`](https://github.com/JarbasHiveMind/HiveMind-voice-sat) 2.3.2a1 or later. Check a device that is already installed with `uv pip show hivemind-ggwave`, or `pip show hivemind-ggwave` in an environment that has `pip`: when `ggwave-cli` is missing, an earlier `hivemind-ggwave` sends the pairing password and the access key to a public web service. For a dependable setup, use `hivemind-core add-client` and `hivemind-client --app NAME set-identity`, as in the [Quick Start](../quickstart.md).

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
4. The satellite decodes the acknowledgement and stores the credentials in the [shared identity file](security.md#identity-file). A satellite with an identity file of its own does not read them

**Start the pairing on the server.** hivemind-core does not start it. Install the package in the Python environment of hivemind-core:

```bash
pip install --pre "hivemind-ggwave>=0.0.6a1"
```

On the satellite, install or update both packages. On Linux:

```bash
pip install --pre "HiveMind-voice-sat[linux]>=2.3.2a1" "hivemind-ggwave>=0.0.6a1"
```

On macOS, use the `[mac]` extra. The package without an extra installs no microphone plugin. See [Voice satellite: install](../satellites/voice-sat.md#install) for the system packages and the wake word plugin.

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

**Stop the script after the pairing.** `pair.py` does not stop by itself. While it runs, it registers each access key that it hears. When the satellite connects, press Ctrl+C.

**Start the satellite.** `hivemind-voice-sat` listens for the password when you start it without `--password` and no identity is stored.

**Grant access after the pairing.** The new client can send no message until you grant message types. The script logs the command with the id of the client:

```bash
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <id>
```

Pairing sends no port. When the server does not use port 5678, give the port to the satellite, for example `hivemind-voice-sat --port <port>`.

By default, pairing sends a bare IP address, and the satellite adds `ws://` to it. When the server uses TLS, create the master with `GGWaveMaster(host="wss://<server-ip>")`. With a self-signed certificate, also give `--selfsigned` each time you start the satellite.

---

## See also: hivemind-rendezvous

!!! note "Optional"
    [hivemind-rendezvous](https://github.com/JarbasHiveMind/hivemind-rendezvous) is an optional package. It is not part of normal discovery and is not required to run a hive.

Discovery above assumes nodes are online at the same time. **hivemind-rendezvous** solves the opposite case: a **store-and-forward dead drop** that lets two hives which are *never* online simultaneously still exchange [`INTERCOM`](protocol.md#intercom-end-to-end-encrypted-peer-to-peer) messages. A sender encrypts a message to the **recipient's public key** and deposits it, addressed to that node's **access key** on the relay. The recipient collects it the next time it connects, and acknowledges it so the relay can drop it. The relay checks only that the message type is `INTERCOM`. It does not verify that the sender encrypted the content.

Install it on the node that holds mail, in the Python environment of hivemind-core:

```bash
pip install --pre "hivemind-rendezvous>=2.0.0a1"
```

It is off by default. Enable it in `~/.config/hivemind-core/server.json`, and restart `hivemind-core listen`:

```json
{
  "rendezvous": {
    "enabled": true,
    "max_pending_per_mailbox": 256
  }
}
```

See [rendezvous](../reference/config.md#rendezvous) in the config reference. That node then serves [`RENDEZVOUS`](../reference/message-types.md#rendezvous) over the listener it already runs — no second service, no second port, and no credentials of its own.

A sender names the recipient's mailbox with `target_key` when it deposits. For `collect` and `ack`, a caller cannot name a mailbox: it gets the one that belongs to the access key of its connection.

---

**Related:** [`hivemind-presence` commands](../reference/cli.md#hivemind-presence) · [Voice satellite](../satellites/voice-sat.md) · [Terminal client](../satellites/cli.md)

**Next:** [Security](security.md) for the handshake, credentials, and admission control, or [Mesh Topology](mesh.md) for how discovered nodes route messages.

---

## Source

Validated against the HiveMind source:

- [`hivemind_presence/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-presence/blob/HEAD/hivemind_presence/scripts.py) — `announce` / `scan` commands and their mDNS/UPnP defaults
- [`hivemind_ggwave/__init__.py`](https://github.com/JarbasHiveMind/hivemind-ggwave/blob/HEAD/hivemind_ggwave/__init__.py) — `HMPSWD` / `HMKEY` / `HMHOST` opcodes and the `ggwave-cli` / `ggwave-rx` binaries
- [`hivemind_rendezvous/mailbox.py`](https://github.com/JarbasHiveMind/hivemind-rendezvous/blob/HEAD/hivemind_rendezvous/mailbox.py) — the `RENDEZVOUS` handler: deposit, collect and ack against a mailbox keyed by the recipient's access key
