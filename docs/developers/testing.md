# Testing Guide
<!-- agent-hint
covers: how to test HiveMind message routing, sessions and access control in one process with hivescope
source: JarbasHiveMind/hivescope:hivescope/topology.py, JarbasHiveMind/hivescope:hivescope/node.py, JarbasHiveMind/hivescope:hivescope/pytest_fixtures.py, JarbasHiveMind/hivescope:hivescope/assertions.py, JarbasHiveMind/hivescope:hivescope/plugins/loopback.py, JarbasHiveMind/hivescope:hivescope/plugins/ovoscope_agent.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py
generated: no
verify: mkdocs build --strict
see: testing-mesh.md
-->

Testing distributed software usually means standing up servers, opening sockets, and
praying the timing lines up. [`hivescope`](https://github.com/JarbasHiveMind/hivescope)
throws that whole ceremony out. You build a hive — a master, a couple of satellites,
maybe a relay — as plain Python objects wired directly together in memory. By default there
are no real sockets and no other processes. For an external client,
`add_master(..., use_loopback=True)` opens a real WebSocket on localhost. The nodes record the
`HiveMessage`s that they receive, so you can assert what was routed where, whether an ACL held,
and whether a session survived the trip. A whole multi-node topology becomes a fast,
ordinary unit test.

!!! abstract "In a nutshell"
    - Assemble a test topology from `MasterNode`, `SatelliteNode`, and `RelayNode` objects to validate message routing, session handling, ACL enforcement, and protocol compliance.
    - `MasterNode` and `SatelliteNode` each carry a `MessageRecorder`. The master's `TestAgentProtocol` records every OVOS message on its agent bus.
    - `hivescope.scenarios` ships pre-wired topology builders and `hivescope.assertions` ships ready-made checks; `pytest` fixtures wire the common ones up automatically.

[`hivemind-test-harness`](https://github.com/JarbasHiveMind/hivemind-test-harness) holds the
cross-repo integration suites of HiveMind, which use hivescope. It is not a library and it is not
on PyPI. To write your own tests, use hivescope.

---

## Install

```bash
pip install --pre hivescope pytest
```

The `--pre` flag is required. Without it, pip installs an older release that does not match
this page. hivescope runs hivemind-core in your test process, and hivemind-core needs Python 3.11
or later.

For OVOS skill-level tests backed by a live MiniCroft instance, install the
`ovos` extra:

```bash
pip install --pre "hivescope[ovos]" pytest
```

MiniCroft comes from [ovoscope](https://github.com/OpenVoiceOS/ovoscope). See
[Testing Skills with ovoscope](https://openvoiceos.github.io/beta-technical-manual/ovoscope-overview/)
in the OpenVoiceOS manual.

To run a real skill behind the master, give it an `OvoscopeAgentProtocol`. This example
needs the hello world skill:

```bash
pip install --pre ovos-skill-hello-world
```

```python
from hivescope import TopologyBuilder
from hivescope.plugins.ovoscope_agent import OvoscopeAgentProtocol
from ovos_bus_client.message import Message

def test_skill_reply():
    agent = OvoscopeAgentProtocol(skill_ids=["ovos-skill-hello-world.openvoiceos"])
    b = TopologyBuilder()
    m = b.add_master("M0", agent_protocol=agent)
    s = b.add_satellite("S0", upstream=m,
                        allowed_types=["recognizer_loop:utterance"])
    b.start_all()
    try:
        s.send(Message("recognizer_loop:utterance",
                       {"utterances": ["hello world"]}))
        agent.wait_for_skill_emission("ovos.utterance.speak", timeout=10)
    finally:
        b.stop_all()
```

`wait_for_skill_emission` polls the messages that the agent recorded, and raises
`AssertionError` when the timeout ends with no match. A skill speaks with the message type
`ovos.utterance.speak`, and the agent records that type.

---

## Overview

A test topology is assembled by a `TopologyBuilder` and made of nodes:

- **`MasterNode`** — wraps the `HiveMindListenerProtocol` of
  [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). Its
  `agent_protocol` is a `TestAgentProtocol` that records every OVOS message
  injected onto the agent bus.
- **`SatelliteNode`** — simulates a connected satellite client (slave protocol)
  with its own `internal_bus` (a `FakeBus`).
- **`RelayNode`** — a dual-role node (satellite upstream, master downstream).

`MasterNode` and `SatelliteNode` carry a **`MessageRecorder`** (`node.recorder`) that
captures inbound and outbound `HiveMessage`s as `RecordedMessage` entries. A `RelayNode`
has no recorder of its own. Use `relay.listener.recorder` for its downstream side and
`relay.upstream.recorder` for its upstream side.

A `MasterNode` records each inbound `HiveMessage` with its type. It records each frame that
it sends after the handshake as `_raw`, because the frame is encrypted. To assert what a
server sent, use the recorder of the satellite that receives it, for example
`satellite.recorder.assert_received("bus", count=1, direction="in")`.

`hivescope.scenarios` provides pre-wired builders (`single_satellite`,
`three_satellites`, `with_relay`, `star_topology`, `with_acl_enforcement`, …) and
`hivescope.assertions` provides ready-made checks. All scenario builders return a
**not-yet-started** builder — call `.start_all()` before testing and
`.stop_all()` in a `finally` block.

To connect an external client, register its credentials and read the URL of the server:

```python
from hivescope import TopologyBuilder
b = TopologyBuilder()
m = b.add_master("M0", use_loopback=True)
m.register_satellite(key="my-key", password="<long random password>",
                     allowed_types=["recognizer_loop:utterance"])
b.start_all()
url = m.network_protocol.url  # ws://127.0.0.1:<port>/
# connect the external client to url, run the test, then call b.stop_all()
```

The server starts at `start_all()`. An in-process `SatelliteNode` does not use this
WebSocket. To connect one to this master, give it a
[`Link`](https://github.com/JarbasHiveMind/hivescope/blob/HEAD/docs/faults.md): its frames
then cross the link in process, with no socket.

---

The four patterns below climb from simplest to richest — one server alone, then a
satellite talking to it, then a crowd, then sessions. Most real tests are a remix of these
four, so read them in order and you'll have the vocabulary for almost anything.

## Pattern A: Direct hivemind-core injection

Start with the smallest possible hive: one master, nobody else. Emit an OVOS message on
its agent bus and assert it landed — `emit_on_bus` stands in for a skill answering on
hivemind-core.

```python
from hivescope import TopologyBuilder
from ovos_bus_client.message import Message

def test_direct_injection():
    b = TopologyBuilder()
    m = b.add_master("M0")
    b.start_all()
    try:
        m.emit_on_bus(Message("speak", {"utterance": "hello"}))

        m.agent_protocol.assert_injected("speak", count=1)
        last = m.agent_protocol.last_injected("speak")
        assert last.data["utterance"] == "hello"
    finally:
        b.stop_all()
```

---

## Pattern B: Satellite-to-hivemind-core round-trip

Send a `BUS` message from a satellite and assert the master injected the inner
OVOS utterance onto its agent bus. `single_satellite(allowed_types=[...])` grants
the satellite permission to inject that message type.

```python
from hivescope.scenarios import single_satellite
from ovos_bus_client.message import Message

def test_satellite_roundtrip():
    b = single_satellite(allowed_types=["recognizer_loop:utterance"])
    b.start_all()
    try:
        m = b.get_master("M0")
        s = b.get_satellite("S0")

        # SatelliteNode.send wraps a bare OVOS Message in a BUS HiveMessage
        s.send(Message("recognizer_loop:utterance",
                       {"utterances": ["what time is it?"]}))

        m.agent_protocol.assert_injected("recognizer_loop:utterance", count=1)
        injected = m.agent_protocol.last_injected("recognizer_loop:utterance")
        assert injected.data["utterances"] == ["what time is it?"]
    finally:
        b.stop_all()
```

---

## Pattern C: Multi-satellite topology

Use a multi-node scenario and assert traffic with `assertions.*` helpers. Here a
response for one satellite is delivered downstream as a `BUS`
message, which that satellite's recorder captures.

The test imitates the reply of a skill. A real skill does not set an address: it replies to the message
that it got, and the reply carries the address that the server stamped on that message.

```python
from hivescope.scenarios import three_satellites
from hivescope.assertions import assert_message_received_by
from ovos_bus_client.message import Message

def test_downstream_routing():
    b = three_satellites()
    b.start_all()
    try:
        m = b.get_master("M0")
        s0 = b.get_satellite("S0")

        # Imitate the reply of a skill to S0: a real reply already has this
        # destination. TestAgentProtocol sends it to that satellite in a BUS
        # HiveMessage.
        m.emit_on_bus(Message(
            "speak",
            {"utterance": "hello S0"},
            context={"destination": [s0.peer]},
        ))

        assert_message_received_by(s0, "bus", count=1)
    finally:
        b.stop_all()
```

---

## Pattern D: Session and context verification

Attach an OVOS `Session` to the outgoing message and assert it survives injection
on hivemind-core. The server puts a private prefix before the session id of a client that is
not admin (`<namespace>:<declared id>`), so the test checks the end of the id.

```python
from hivescope.scenarios import single_satellite
from ovos_bus_client.message import Message
from ovos_bus_client.session import Session

def test_session_propagation():
    b = single_satellite(allowed_types=["recognizer_loop:utterance"])
    b.start_all()
    try:
        m = b.get_master("M0")
        s = b.get_satellite("S0")

        sess = Session("test-session-123")
        s.send(Message(
            "recognizer_loop:utterance",
            {"utterances": ["hello"]},
            context={"session": sess.serialize()},
        ))

        injected = m.agent_protocol.last_injected("recognizer_loop:utterance")
        session_id = injected.context["session"]["session_id"]
        assert session_id.endswith(":test-session-123")
    finally:
        b.stop_all()
```

---

## Pytest fixtures

Enable hivescope's fixtures from your `tests/conftest.py`:

```python
pytest_plugins = ['hivescope.pytest_fixtures']
```

This provides `topology` (an empty `TopologyBuilder`), `master_node`,
`satellite_node` (connected and handshook to `master_node`), `admin_satellite`,
and `restricted_satellite` — all auto-stopped on teardown. Add nodes to `topology` and call
`topology.start_all()` yourself. The
`restricted_satellite` is granted `allowed_types=["recognizer_loop:utterance"]`,
so its utterances reach the agent bus. It has `can_propagate` and `can_escalate` off, so
hivemind-core disconnects it when it sends a `PROPAGATE`, `ESCALATE`, `QUERY` or `CASCADE`:

```python
from ovos_bus_client.message import Message

def test_with_fixtures(master_node, restricted_satellite):
    restricted_satellite.send(Message("recognizer_loop:utterance",
                                      {"utterances": ["hi"]}))
    master_node.agent_protocol.assert_injected(
        "recognizer_loop:utterance", count=1
    )
```

`satellite_node` and `admin_satellite` have an empty `allowed_types` list, so hivemind-core
denies every `BUS` message that they send. Admin status does not change this.

To inject a message, add your own satellite with
`topology.add_satellite("S1", upstream=master_node, allowed_types=["recognizer_loop:utterance"])`,
then call `topology.start_all()`.

To prove a denial, assert the `hive.policy.denied` reply that the satellite gets. The
recorder of the master logs a message before the policy chain runs, so
`assert_bus_message_routed` also passes for a denied message.

```python
from ovos_bus_client.message import Message
from hivescope.assertions import assert_policy_denied

def test_type_denied(master_node, restricted_satellite):
    restricted_satellite.send(Message("speak", {"utterance": "hi"}))
    assert_policy_denied(master_node, restricted_satellite, "speak",
                         deny_code="acl_disallowed_type")
    master_node.agent_protocol.assert_not_injected("speak")
```

---

## Common assertions

```python
# OVOS messages injected onto the master's agent bus
m.agent_protocol.assert_injected("speak", count=1)
m.agent_protocol.assert_not_injected("recognizer_loop:utterance")
last = m.agent_protocol.last_injected("speak")
assert last.data["utterance"] == "hello world"

# HiveMessages at a MasterNode or SatelliteNode (recorder; msg_type is the
# lowercase HiveMessageType value, e.g. "bus", "propagate", "shake").
# A master records the encrypted frames that it sends as "_raw".
node.recorder.assert_received("bus", count=1)
node.recorder.assert_not_received("propagate")

# Block until a message arrives (returns the RecordedMessage or None on timeout)
rec = master_node.wait_for("shake", timeout=5)

# Ready-made helpers from hivescope.assertions
from hivescope.assertions import (
    assert_handshake_complete,
    assert_bus_message_routed,
    assert_message_received_by,
)
assert_bus_message_routed(m, count=1)
```

---

## Message flow in tests

```
SatelliteNode.send(HiveMessage | Message)
  ↓  (Message is wrapped in a BUS HiveMessage)
MasterNode.hm_protocol.handle_message(message, connection)
  ↓
HiveMindListenerProtocol routes by HiveMessageType:
  ├─ BUS:       policy chain, then inject onto the agent bus (TestAgentProtocol
  │             records it); a denied message gets a hive.policy.denied reply
  ├─ PROPAGATE: deliver locally, then relay to the other peers and upstream
  └─ INTERCOM:  consumed or dropped here; to reach another satellite, send it
                inside a PROPAGATE
  ↓
TestAgentProtocol.bus (FakeBus) — the reply of a skill arrives here
  (or imitate one with MasterNode.emit_on_bus(message) and a "destination")
  ↓
TestAgentProtocol reverse-routes by context["destination"]
  ↓  → BUS HiveMessage sent downstream
SatelliteNode.recorder records it; SatelliteNode.internal_bus fires
  ↓
Test assertion (recorder / agent_protocol.injected / assertions.*)
```

---

## CI integration

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: "3.11"
      - run: pip install --pre -e . hivescope pytest pytest-cov
      - run: pytest tests/ -v --cov=mypackage --cov-report=term-missing
```

---

## Running locally

```bash
# Install test dependencies
pip install --pre hivescope pytest pytest-cov

# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ -v --cov=mypackage --cov-report=term-missing

# Run specific test
pytest tests/test_routing.py -v
```

---

## See also

- [Client Library](client-library.md): `HiveMessageBusClient` API
- [Testing Mesh](testing-mesh.md): a three-tier mesh in Docker, with real sockets and relays
- [Writing Plugins](writing-plugins.md): building HiveMind plugins
- [Protocol Concepts](../concepts/protocol.md): message types and routing

---

## Source

Validated against the HiveMind source:

- [`hivescope/scenarios.py`](https://github.com/JarbasHiveMind/hivescope/blob/HEAD/hivescope/scenarios.py): `single_satellite`, `three_satellites`, `with_relay`, `star_topology`, `with_acl_enforcement` and the other pre-wired builders
- [`hivescope/assertions.py`](https://github.com/JarbasHiveMind/hivescope/blob/HEAD/hivescope/assertions.py): `assert_message_received_by`, `assert_bus_message_routed`, `assert_handshake_complete` and the rest of the ready-made checks
- [`hivemind-test-harness/docs/index.md`](https://github.com/JarbasHiveMind/hivemind-test-harness/blob/HEAD/docs/index.md): cross-repo / multi-topology stress suites built on top of hivescope
