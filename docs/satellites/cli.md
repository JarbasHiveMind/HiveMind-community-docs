# HiveMind CLI

No microphone, no speaker, no models — just a cursor blinking in a terminal. You type a
question, hit enter, and the answer prints back. That's the whole satellite. It's the
thinnest possible way to reach your hive: the device does nothing but shuttle text, and
hivemind-core carries every bit of the thinking. Which makes it perfect for the moments
audio would only get in the way — poking at a new server over SSH, or wiring up a
headless box that has a network cable and nothing else.

!!! abstract "In a nutshell"
    - **On the device:** a terminal, and not one ounce of audio processing.
    - **On hivemind-core:** everything — STT, TTS, skills, intents. Replies come back as text.
    - Installs as the `hivemind-cli` console script (`pip install --pre "HiveMind-cli>=1.0.0a1"`).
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
pip install --pre "HiveMind-cli>=1.0.0a1"
```

Without `--pre`, pip installs an unrelated older package — different
distribution internals (`cli_satellite`), a different console script casing
(`HiveMind-cli`, not `hivemind-cli`), and a different, incompatible flag set. The `--pre`
install above gets the current tool this page documents, which provides the
`hivemind-cli` console script — a terminal client with no subcommands, just flags.

---

## Usage

On hivemind-core, register a client and let it send utterances. A client with an empty
whitelist cannot send bus messages, so the CLI prints no answers without this grant:

```bash
hivemind-core add-client --name my-cli
hivemind-core allow-msg "recognizer_loop:utterance" <node_id>
```

Interactive mode — type utterances and see responses:

```bash
hivemind-cli --access-key <key> --password <password> --host wss://192.168.1.10 --port 5678
```

The host **must** include the protocol prefix (`ws://` or `wss://`). If `--host` is
omitted, the CLI asks before it scans the local network for a HiveMind node. The scan uses
UPnP/SSDP, and also mDNS when the `zeroconf` package is installed.

Plain output (no curses UI) for SSH sessions:

```bash
hivemind-cli --access-key <key> --password <password> --host wss://192.168.1.10 --no-curses
```

---

## CLI flags

| Flag | Default | Description |
|---|---|---|
| `--access-key` | *(required)* | Client access key issued by `hivemind-core add-client`. |
| `--password` | `None` | Optional client password. |
| `--host` | *(scan)* | HiveMind host URI, including protocol: `ws://…` or `wss://…`. |
| `--port` | `5678` | WebSocket port. |
| `--no-curses` | off | Disable the curses UI; use plain stdout/stdin instead. |
| `--self-signed` | off | Accept self-signed SSL certificates. |

---

## See also

The CLI has no one-shot mode. It reads input in a loop and does not wait for a reply before
the input ends. For scripts, the `hivemind-client` command from the
[hivemind-bus-client](https://github.com/JarbasHiveMind/hivemind-websocket-client)
package offers subcommands such as `set-identity`, `terminal`, `send-mycroft`,
`escalate`, `propagate`, and `ping`. `send-mycroft` sends one message and exits without
printing a reply. That is a separate package from `HiveMind-cli`.

---

## Next

New to HiveMind? Start with the [Quick Start](../quickstart.md), or learn how the pieces fit in [Core Concepts](../concepts/mesh.md).

---

## Source

Validated against the HiveMind source:

- [`hivemind_cli_terminal/__main__.py`](https://github.com/JarbasHiveMind/HiveMind-cli/blob/HEAD/hivemind_cli_terminal/__main__.py) — flags (`--access-key --password --host --port --no-curses --self-signed`), the `ws://`/`wss://` host requirement, and the network-scan fallback when `--host` is omitted
- [`docs/usage.md`](https://github.com/JarbasHiveMind/HiveMind-cli/blob/HEAD/docs/usage.md) — usage walkthrough
