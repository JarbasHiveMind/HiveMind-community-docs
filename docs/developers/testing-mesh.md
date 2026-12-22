# Testing Mesh
<!-- agent-hint
covers: how to run a three-tier HiveMind mesh and probe routing, delivery, and relay loss
source: hivetree/README.md, docs/developers/testing.md
generated: no
verify: grep -q 'docker compose' docs/developers/testing-mesh.md && grep -q 'tree_probe.py' docs/developers/testing-mesh.md
see: testing.md
-->

A single hivemind-core server exercises client traffic, but not routing between nodes.
The [hivetree](https://github.com/JarbasHiveMind/hivetree) project builds a three-tier
mesh with one `docker compose up` command. Use it to test escalation, propagation,
INTERCOM, QUERY, and relay loss.

## Topology

```text
            m0   root hivemind-core + echo agent
           /  \
         r1    r2   relays, upstream -> m0
        /  \   /  \
   sat-1a 1b 2a 2b   leaf probe clients
```

Each node runs one container with a local OVOS message bus and hivemind-core. The root
runs an echo agent. The relays connect upstream to the root. Leaf clients connect to a
relay.

## Run the mesh

```bash
cp .env.example .env
docker compose --env-file .env build
docker compose --env-file .env up -d
docker compose logs -f r1 r2
```

The `.env` file holds throwaway test credentials. The relays form upstream sessions
automatically.

## Run the probes

```bash
python -u probes/tree_probe.py all
```

The probes check these paths:

- `escalate`: a leaf sends an utterance to the root agent and receives the answer.
- `propagate`: a message crosses subtrees through the root.
- `intercom`: one leaf sends an encrypted, signed message to another leaf.
- `query`: the answer returns only to the asking leaf. A forged `is_response` from
  another subtree is dropped.

## Relay loss

```bash
docker stop hivetree-r1
```

Run a probe on an r2 leaf. It must not stall. Then remove the mesh:

```bash
docker compose down -v
```

## Configuration notes

Plugin names in `server.json` are entry-point names, not package names. The WebSocket
network plugin is `hivemind-websocket-plugin`.

`allowed_types` is deny-by-default. It also gates the inner message type of a BUS, QUERY,
or ESCALATE payload. A client that sends an utterance needs `recognizer_loop:utterance`
allowed.

The image installs the latest published HiveMind alphas and the pinned hivemind-core wheel
in `wheels/`. To test another build, place its wheel in `wheels/` and rebuild the image.

## Source

- [hivetree README](https://github.com/JarbasHiveMind/hivetree/blob/HEAD/README.md) — topology, commands, and probes
- [Testing](testing.md) — hivescope fixtures and assertions

---
[← Testing](testing.md) · [Home](../index.md) · [Client Library →](client-library.md)
