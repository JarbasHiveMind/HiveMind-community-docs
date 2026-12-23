# Chatroom and Universal Translator
<!-- agent-hint
covers: encrypted node-to-node chat and receiver-side translation on HiveMind
source: hivemind-chatroom/README.md, hivemind-chatroom/docs/tutorial.md, hivemind-core/hivemind_core/protocol.py
generated: no
verify: grep -q 'hivemind-chatroom' docs/integrations/chatroom.md && grep -q 'INTERCOM' docs/integrations/chatroom.md
see: ../developers/testing-mesh.md
-->

HiveMind carries encrypted node-to-node text with INTERCOM. The
[hivemind-chatroom](https://github.com/JarbasHiveMind/hivemind-chatroom) project builds
a chatroom on that transport. An optional translation transform turns the room into a
universal translator.

## How it works

Each member is a satellite. A direct message names one recipient. A group message goes to
every member of the roster.

Each line travels as an INTERCOM message. The sender encrypts it to each recipient's
public key and signs it. Relay nodes forward the encrypted payload without reading it.

The transform runs on the receiver. A member can translate, speak, or print an incoming
line. Each member chooses its own language. No central translator or shared room language
is necessary.

## Universal translator

Attach a translation transform to each member. Each member then reads every message in its
own language. Members can use different languages at the same time.

Translation can run on each member or on a shared translate service that the members call.
Receiver-side translation keeps the mesh a plain router.

## Trust and discovery

A member needs the public keys of the peers it addresses. It also needs those keys in its
trust store. INTERCOM verifies the sender's signature before delivery. A message from an
unknown key is dropped.

hivemind-core does not distribute a roster. Your application must collect the public key of
each peer and give the complete set to each member with `ChatNode.set_roster`. That call
sets the addresses and adds the keys to the trust store. The demo runs all members in one
process, so it reads the keys directly. In a deployment, exchange the keys through a
channel that you already trust.

If a member never receives a message, check the trust store first.

## Demo

The project demo uses three members in English, Spanish, and French. It connects to the
hivetree mesh with the test credentials of that mesh.

1. Start the mesh: see [Testing Mesh](../developers/testing-mesh.md#run-the-mesh). If you
   used the mesh before, for example for its probes,
   [reset it](../developers/testing-mesh.md#reset-the-mesh) first. The demo and the probes
   use the same access keys, and a mesh that has seen one refuses the other. After a reset,
   also delete the `client-config` directory that an earlier demo run made in
   `hivemind-chatroom`.

2. Start an [OVOS translate server](https://github.com/OpenVoiceOS/ovos-translate-server),
   and put its address in `TRANSLATE_URL` below.

3. In a directory outside `hivetree`, install the demo and run it:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-chatroom
cd hivemind-chatroom
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
export XDG_CONFIG_HOME="$PWD/client-config"
TRANSLATE_URL=http://127.0.0.1:9689 python -m hivemind_chatroom.demo
```

`XDG_CONFIG_HOME` keeps the identities of the demo in the `client-config` directory. They
hold the keys of the mesh servers, so delete that directory each time you reset the mesh.

When the translate server does not answer, the messages still arrive. Each one then shows
the original text after `[untranslated]`.

The [project tutorial](https://github.com/JarbasHiveMind/hivemind-chatroom/blob/HEAD/docs/tutorial.md)
shows the group and direct-message exchange.

## Source

- [hivemind-chatroom README](https://github.com/JarbasHiveMind/hivemind-chatroom/blob/HEAD/README.md) — `ChatNode`, the demo, and receiver-side translation
- [hivemind-chatroom tutorial](https://github.com/JarbasHiveMind/hivemind-chatroom/blob/HEAD/docs/tutorial.md) — roster, trust, and the demo
- [hivemind-core protocol.py](https://github.com/JarbasHiveMind/hivemind-core/blob/HEAD/hivemind_core/protocol.py) — INTERCOM signature verification and routing

---
[← HackChat](hackchat.md) · [Home](../index.md) · [Testing Mesh →](../developers/testing-mesh.md)
