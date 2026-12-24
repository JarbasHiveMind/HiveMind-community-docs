# HiveMind CLI
<!-- agent-hint
covers: the hivemind-cli text client, its install, connection, credentials, network scan, flags and limits
source: JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__main__.py, JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__init__.py, JarbasHiveMind/HiveMind-cli:pyproject.toml, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/discovery.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py
generated: no
verify: mkdocs build --strict
see: ../concepts/discovery.md
-->

No microphone, no speaker, no models — just a cursor blinking in a terminal. You type a
question, hit enter, and the answer prints back. That's the whole satellite. It's the
thinnest possible way to reach your hive: the device does nothing but shuttle text, and
[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) carries every bit of the thinking. Which makes it perfect for the moments
audio would only get in the way — poking at a new server over SSH, or wiring up a
headless box that has a network cable and nothing else.

!!! abstract "In a nutshell"
    - **On the device:** a terminal, and not one ounce of audio processing.
    - **On hivemind-core:** intents and skills. A text session uses no speech-to-text and no text-to-speech. The CLI sends the typed text and prints the text of each reply.
    - Installs as the `hivemind-cli` console script (`pip install --pre "HiveMind-cli>=1.0.5a1"`).
    - The natural choice for testing servers and skills, and for audio-less IoT boxes.

---

## When to use it

- Testing and debugging a hivemind-core instance or a skill
- Interactive sessions on a server, over SSH for example
- IoT devices with network connectivity but no audio hardware
- Any scenario where you want to type to the assistant

---

## Install

```bash
pip install --pre "HiveMind-cli>=1.0.5a1"
```

The tool needs Python 3.11 or later.

`pip install HiveMind-cli`, with no `--pre` and no version floor, installs the stable
release 0.4.1. That release is an older, incompatible program. It has different
distribution internals (`cli_satellite`), a different console script casing
(`HiveMind-cli`, not `hivemind-cli`), and a different flag set.

The command above installs the tool that this page documents, from
[HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli). It provides the
`hivemind-cli` console script — a terminal client with no subcommands, just flags.

---

## Usage

The server needs an agent behind it to answer. The default agent connects to
[OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) on the same machine.
With no agent, a question gets no answer. The [Quick Start](../quickstart.md) shows the
setup.

On hivemind-core, register a client and let it send utterances. A client with an empty
whitelist cannot send bus messages, so the CLI prints no answers without this grant:

```bash
hivemind-core add-client --name my-cli
hivemind-core allow-msg "recognizer_loop:utterance" <node_id>
```

Make one client for each app on each device. hivemind-core binds an access key to the first
Noise key that uses it, and refuses a different app or device with the same access key.

Interactive mode — type utterances and see responses:

```bash
hivemind-cli --access-key <key> --password <password> --host ws://192.168.1.10 --port 5678
```

A default server does not use TLS: `ssl` is `false` in the `network_protocol` block of
`server.json`. Use `ws://` for that server.

Use `wss://` only when the server has TLS on, and add `--self-signed` for a self-signed
certificate. With `wss://` against a server without TLS, the CLI stops after about 10
seconds with `no TLS connection to wss://...` and exit code 1.

When the server refuses the access key or the password, the CLI prints
`HiveMind refused this client:` with the reason, and stops with exit code 1. When the server
is down, the CLI continues to try. Press Ctrl+C to stop it.

The host **must** include the protocol prefix (`ws://` or `wss://`). If `--host` is
omitted, the CLI asks before it scans the local network for a HiveMind node. The scan uses
UPnP/SSDP, and also mDNS when the `zeroconf` package is installed.

Plain output (no curses UI) for SSH sessions:

```bash
hivemind-cli --access-key <key> --password <password> --host ws://192.168.1.10 --no-curses
```

---

## Network scan

The scan finds only a server that announces itself. `hivemind-core` does that when the
[HiveMind-presence](https://github.com/JarbasHiveMind/HiveMind-presence) package is
installed with it. By default, the server announces only over mDNS (`presence.upnp` is
`false`).

mDNS needs the `zeroconf` package on both machines. HiveMind-cli, hivemind-core and
hivemind-presence do not install it:

```bash
# on the server, then restart hivemind-core
pip install --pre hivemind-presence zeroconf
# on the client
pip install --pre "hivemind-presence>=0.0.8a1" zeroconf
```

The CLI scans for 25 seconds. After you answer `y`, it tries the nodes that it finds, one
after the other, with no more questions. Each node that it tries gets your access key.

The CLI keeps the first node that connects. When no node connects, it exits with code 2.
The CLI connects with `wss://` to a node that announces TLS, and with `ws://` to other
nodes. For a self-signed certificate, add `--self-signed`.

The client needs `hivemind-presence` 0.0.8a1 or later. With an earlier release, the CLI
connects with `ws://` to each node that it finds over mDNS, also to a server with TLS. In
that case, give `--host wss://...`. An earlier release also prints an `AttributeError`
traceback for each node that it finds. The error ends the search on that transport, so the
scan can miss a second server
([HiveMind-presence#33](https://github.com/JarbasHiveMind/HiveMind-presence/issues/33)).
See [Auto Discovery](../concepts/discovery.md).

---

## CLI flags

| Flag | Default | Description |
|---|---|---|
| `--access-key` | *(required)* | Client access key issued by `hivemind-core add-client`. |
| `--password` | *(from the identity file)* | Client password, as `add-client` prints it. The connection needs one. |
| `--host` | *(scan)* | HiveMind host URI, including protocol: `ws://…` or `wss://…`. |
| `--port` | `5678` | WebSocket port. |
| `--no-curses` | off | Disable the curses UI; use plain stdout/stdin instead. |
| `--self-signed` | off | Accept self-signed SSL certificates. |

The CLI sends each utterance with `"lang": "en-us"`. It has no flag for the language.

---

## Identity file

The CLI uses the identity name `hivemind-cli`. Its identity file is
`~/.config/hivemind/hivemind-cli/_identity.json`. If that file does not exist and the
shared file `~/.config/hivemind/_identity.json` does, the CLI uses the shared file.

The CLI does not read the access key or the host from these files, so give `--access-key`
on the command line. With `--host`, no `--password` and no stored password, the CLI stops
with `Error: NodeIdentity not set` and exit code 1. In a network scan, it prints that message as
`failed to connect: ...` for each node and exits with code 2. To store the password, run:

```bash
hivemind-client --app hivemind-cli set-identity --password <password>
```

If the CLI used the shared file before, this command makes a separate file. In
hivemind-bus-client 1.3.20a1 and later, the CLI keeps its Noise key (the key that identifies it
to the server). In an earlier release, the CLI gets a new Noise key: run
`hivemind-core reset-noise-pin <node_id>` on the server, wait one minute, then start the CLI again.

The identity file also holds the pinned key of the server. After a reinstall, the server
can have a new key, and the CLI then does not connect. To forget the old key, run:

```bash
hivemind-client --app hivemind-cli forget-server --host <server-address> --port 5678
```

See [Identity file](../concepts/security.md#identity-file) in Security & Permissions.

---

## See also

The CLI has no one-shot mode. It reads input in a loop. With `--no-curses`, it stops with
exit code 0 when standard input ends. It does not wait for replies, so a piped
question can get no answer.

When the server connection is down, the CLI tries to connect again by itself. It does not
send a line that you type in that time, and prints `not sent: there is no connection to
HiveMind`. Type the line again after `connected to HiveMind again`.

For scripts, the `hivemind-client` command from the
[hivemind-bus-client](https://github.com/JarbasHiveMind/hivemind-websocket-client)
package offers subcommands such as `set-identity`, `terminal`, `send-mycroft`,
`escalate`, `propagate`, and `ping`. `send-mycroft` sends one message and exits without
printing a reply.

That is a separate package from `HiveMind-cli`. The
[CLI Reference](../reference/cli.md#hivemind-client) lists all its commands.

---

## Next

New to HiveMind? Start with the [Quick Start](../quickstart.md), or learn how the pieces fit in [Core Concepts](../concepts/index.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_cli_terminal/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-cli/blob/HEAD/hivemind_cli_terminal/__main__.py) — flags (`--access-key --password --host --port --no-curses --self-signed`), the `ws://`/`wss://` host requirement, and the network-scan fallback when `--host` is omitted
- [`hivemind_cli_terminal/__init__.py`](https://github.com/JarbasHiveMind/HiveMind-cli/blob/HEAD/hivemind_cli_terminal/__init__.py) — the `hivemind-cli` identity name, the utterance language and the input loop
- [`docs/usage.md`](https://github.com/JarbasHiveMind/HiveMind-cli/blob/HEAD/docs/usage.md) — usage walkthrough
- [`hivemind_bus_client/identity.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/identity.py) — the identity file and the shared file
- [`hivemind_presence/discovery.py`](https://github.com/JarbasHiveMind/HiveMind-presence/blob/HEAD/hivemind_presence/discovery.py) — the network scan
