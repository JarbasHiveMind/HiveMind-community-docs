# Testing Mesh
<!-- agent-hint
covers: how to run a three-tier HiveMind mesh and probe routing, delivery, and relay loss
source: hivetree/README.md, hivetree/probes/tree_probe.py, hivetree/Dockerfile, hivetree/entrypoint.sh
generated: no
verify: grep -q 'docker compose' docs/developers/testing-mesh.md && grep -q 'tree_probe.py' docs/developers/testing-mesh.md
see: testing.md
-->

A single hivemind-core server exercises client traffic, but not routing between nodes.
The [hivetree](https://github.com/JarbasHiveMind/hivetree) project runs a three-tier mesh
in Docker. Use it to test escalation, propagation, INTERCOM, response routing, and relay
loss.

## Topology

```text
            m0   root hivemind-core + echo agent   port 6700
           /  \
         r1    r2   relays, upstream -> m0         ports 6701, 6702
        /  \   /  \
   sat-1a 1b 2a 2b   leaf probe clients (not containers)
```

`m0`, `r1` and `r2` each run in one container, with a local OVOS message bus and
hivemind-core. The root also runs an echo agent. The leaves are clients that the probe
script starts on your machine.

## Run the mesh

You need Git, Docker with Compose, and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/JarbasHiveMind/hivetree
cd hivetree
cp .env.example .env
docker compose --env-file .env build
docker compose --env-file .env up -d
docker compose logs -f r1 r2
```

The `.env` file holds throwaway test credentials. Each relay connects to the root by
itself, which can take a minute. The mesh is ready when `r1` and `r2` have each logged
`protocol v3 Noise session established`. Press Ctrl+C to leave the log.

## Run the probes

The probe script needs the HiveMind client library. Run these commands in the `hivetree`
directory:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-bus-client
export XDG_CONFIG_HOME="$PWD/client-config"
python -u probes/tree_probe.py all
```

`XDG_CONFIG_HOME` puts the client identities in the `client-config` directory, so your own
files in `~/.config/hivemind` do not change. Use the same terminal for the rest of this
page.

To run one probe, give its name instead of `all`. Each probe prints a `VERDICT` line
between the client logs. `ERROR` in that line means that a leaf could not connect:

| Probe | What it does | Good result |
|---|---|---|
| `escalate` | `sat-1a` sends an utterance up the tree in an `ESCALATE` | `SENT` (see below) |
| `propagate` | `sat-1a` sends a message that must reach `sat-2b` through the root | `PASS` |
| `intercom` | `sat-1a` sends an encrypted, signed message to `sat-2b`. `sat-2a` must not get it | `PASS` |
| `query` | `sat-2b` sends a forged QUERY response that names `sat-1a`. The mesh must drop it | `query-forgery: SAFE` |

`ESCALATE` is one-way, so no answer returns to the leaf. The `escalate` probe always prints
`SENT` and "delivery confirmed", but it does not check the delivery. Look for the message
in the log of the root:

```bash
docker compose logs m0 | grep "Received escalate message"
```

The `query` probe sends no real query. It tests only that a forged response is dropped.

## Relay loss

This check stops `r1` and shows that a leaf of `r2` still gets answers. The probe script
cannot do it, because each probe starts `sat-1a`, a leaf of `r1`. Use the `ping` command
of the client library instead. If you ran the probes, [reset the mesh](#reset-the-mesh)
first:

```bash
docker stop hivetree-r1
hivemind-client --app hivetree-check ping --host 127.0.0.1 --port 6702 \
  --key sat-2a-key --password sat-2a-pw-30a850b45e3f582a
```

The key and the password are the `SAT2A` values in `.env`. The command ends after about
five seconds and prints a `== Hive Map ==` with at least one node below `[self]`. The map
does not show which relays run.

## Reset the mesh

hivemind-core pins the first Noise key that it sees for each access key. The client also
pins the key of each server. The probes, the `ping` command and the
[chatroom demo](../integrations/chatroom.md#demo) use the same access keys with different
identities. The second one to use an access key on the same mesh is refused with
`client Noise static key contradicts the pinned key`.

Start a fresh mesh before you change from one to another:

```bash
docker compose down -v
rm -rf client-config
docker compose --env-file .env up -d
```

The `rm` command deletes the client identities, which hold the keys of the old servers.
Wait until both relays have connected again.

To remove the mesh and its image:

```bash
docker compose down -v
docker image rm hivetree-node
```

## Configuration notes

Plugin names in `server.json` are entry-point names, not package names. The WebSocket
network plugin is `hivemind-websocket-plugin`.

`allowed_types` is deny-by-default. It also gates the inner message type of a BUS, QUERY,
or ESCALATE payload. A client that sends an utterance needs `recognizer_loop:utterance`
allowed.

The image installs the latest published HiveMind alphas. To test another build:

1. Put its wheel in a `wheels/` directory next to the `Dockerfile`.
2. Remove the comment marks from the two `wheels` lines of the `Dockerfile`.
3. Build the image again.

## Source

- [hivetree README](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/README.md): topology and commands
- [`probes/tree_probe.py`](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/probes/tree_probe.py): what each probe sends and checks
- [`Dockerfile`](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/Dockerfile): the installed packages and the `wheels/` lines
- [Testing](testing.md): hivescope fixtures and assertions

---
[← Testing](testing.md) · [Home](../index.md) · [Client Library →](client-library.md)
