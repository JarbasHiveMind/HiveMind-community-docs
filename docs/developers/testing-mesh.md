# Testing Mesh
<!-- agent-hint
covers: how to run a three-tier HiveMind mesh and probe routing, delivery, and relay loss
source: JarbasHiveMind/hivetree:probes/tree_probe.py, JarbasHiveMind/hivetree:Dockerfile, JarbasHiveMind/hivetree:entrypoint.sh, JarbasHiveMind/hivetree:docker-compose.yml, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py
generated: no
verify: mkdocs build --strict
see: testing.md
-->

A single [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) server exercises
client traffic, but not routing between nodes. The
[hivetree](https://github.com/JarbasHiveMind/hivetree) project runs a three-tier mesh
in Docker. Use it to test escalation, propagation, INTERCOM, response routing, and relay
loss. [Mesh Topology](../concepts/mesh.md) describes the routing message types.

## Topology

```text
            m0   root hivemind-core + echo agent   port 6700
           /  \
         r1    r2   relays, upstream -> m0         ports 6701, 6702
        /  \   /  \
   sat-1a 1b 2a 2b   leaf probe clients (not containers)
```

`m0`, `r1` and `r2` each run in one container, with a local
[OVOS message bus](https://openvoiceos.github.io/beta-technical-manual/bus-service/) and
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

The probe script needs the [HiveMind client library](client-library.md)
([hivemind-websocket-client](https://github.com/JarbasHiveMind/hivemind-websocket-client)).
Run these commands in the `hivetree` directory:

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
between the client logs. `ERROR` in that line means that the probe stopped on an exception,
for example because a leaf could not connect. The text after `ERROR` gives the cause.

| Probe | What it does | Good result |
|---|---|---|
| `escalate` | `sat-1a` sends an utterance up the tree in an `ESCALATE` | `SENT` (see below) |
| `propagate` | `sat-1a` sends a message that must reach `sat-2b` through the root | `PASS` |
| `intercom` | `sat-1a` sends an encrypted, signed message to `sat-2b`. `sat-2a` must not get it | `PASS` |
| `query` | `sat-2b` sends a forged QUERY response that names `sat-1a`. The mesh must drop it | `query-forgery: SAFE` |

`ESCALATE` is one-way, so no answer returns to the leaf. The probe names no site, so no
node gives the utterance to its agent. The `escalate` probe always prints
`SENT` and "delivery confirmed", but it does not check the delivery. Look for the message
in the log of the root:

```bash
docker compose logs m0 | grep "Received escalate message"
```

The `query` probe sends no real query. `sat-2b` sends a forged response to `r2`, and
`sat-1a` is not connected to `r2`. `SAFE` shows only that `sat-1a` did not receive the
response. It does not prove that hivemind-core matches a response to its request.

## Relay loss

This check stops `r1` and shows that a leaf of `r2` still gets answers. The probe script
cannot do it, because each probe starts `sat-1a`, a leaf of `r1`. Use the
[`ping` command](../reference/cli.md#ping) of the client library instead.

If you did not run the probes, first install the client library and set the identity
directory. Run these commands in the `hivetree` directory:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-bus-client
export XDG_CONFIG_HOME="$PWD/client-config"
```

If you ran the probes, [reset the mesh](#reset-the-mesh) first. Then stop the relay and
send the ping:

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

`allowed_types` is deny-by-default. It lists the bus message types that a client can send.
hivemind-core checks it for a `BUS` message and for the utterance in a `QUERY` or
`CASCADE`. It checks a `BUS` message in an `ESCALATE` or a `PROPAGATE` only when that frame
names the site of the node. It also checks the `BUS` message in an `INTERCOM` that is
addressed to the node. The `can_escalate` permission controls `QUERY` and `ESCALATE`. The
`can_propagate` permission controls `CASCADE` and `PROPAGATE`.

hivemind-core admits a client on the exact topic that the client sends. An utterance uses
`ovos.utterance.handle`, or the legacy name `recognizer_loop:utterance`, which the
`escalate` probe sends. See [Security & Permissions](../concepts/security.md#permissions).

The image installs the latest published HiveMind alphas at its first build. Docker caches
that step. To get newer alphas, build again without the cache:

```bash
docker compose --env-file .env build --no-cache
```

To test another build:

1. Put its wheel in a `wheels/` directory next to the `Dockerfile`.
2. Remove the comment marks from the two `wheels` lines of the `Dockerfile`.
3. Build the image again.

After each build, [reset the mesh](#reset-the-mesh). The containers then have different
server keys, and a client refuses a server key that differs from its pinned key.

## Source

- [hivetree README](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/README.md): topology and commands
- [`probes/tree_probe.py`](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/probes/tree_probe.py): what each probe sends and checks
- [`Dockerfile`](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/Dockerfile): the installed packages and the `wheels/` lines
- [Testing](testing.md): hivescope fixtures and assertions

---
[← Testing](testing.md) · [Home](../index.md) · [Reference →](../reference/index.md)
