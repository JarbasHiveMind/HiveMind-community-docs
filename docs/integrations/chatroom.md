# Chatroom and Universal Translator
<!-- agent-hint
covers: encrypted node-to-node chat and receiver-side translation on HiveMind
source: JarbasHiveMind/hivemind-chatroom:hivemind_chatroom/node.py, JarbasHiveMind/hivemind-chatroom:hivemind_chatroom/demo.py, JarbasHiveMind/hivemind-chatroom:docs/tutorial.md, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py
generated: no
verify: grep -q 'hivemind-chatroom' docs/integrations/chatroom.md && grep -q 'INTERCOM' docs/integrations/chatroom.md
see: ../developers/testing-mesh.md
-->

HiveMind carries encrypted node-to-node text with
[INTERCOM](../reference/message-types.md#intercom) messages. The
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

## Use `ChatNode`

`ChatNode` is one member of the room. Step 3 of the [Demo](#demo) shows how to install its
package from the repository. The `hivemind-chatroom` package on PyPI is a different program,
Mycroft Chatroom, and it does not contain `ChatNode`.

```python
from hivemind_chatroom import ChatNode, server_translator

member = ChatNode(
    name="alice",
    access_key="<access key>",
    password="<password>",
    host="ws://127.0.0.1",
    port=5678,
    lang="en",
    translate=server_translator("http://127.0.0.1:9686", "en"),
    on_message=lambda sender, text, src_lang: print(sender, text),
)
member.connect()           # call this before set_roster
print(member.public_key)   # give this key to the other members

input("Save the public key of bob in bob_public.pem, then press Enter\n")
bob_key = open("bob_public.pem").read().strip()  # a final newline breaks the address
member.set_roster({"alice": member.public_key, "bob": bob_key})

input("Press Enter when every member has the roster\n")
member.say("Good morning")     # to every other member of the roster
member.dm("bob", "See you")    # to one member

input("Press Enter to leave\n")  # lines arrive while the program runs
member.close()
```

- `host` and `port` are the address of hivemind-core.
- `access_key` and `password` come from
  [`hivemind-core add-client`](../reference/cli.md#add-client). Each member needs its own
  client.
- `translate` is any function `(text, src_lang) -> text`. `ChatNode` calls it for a line
  in a language other than `lang`. Without it, `on_message` gets each line as sent.

## Trust and discovery

A member needs the public keys of the peers it addresses. It also needs those keys in its
trust store. INTERCOM verifies the sender's signature before delivery. A message from an
unknown key is dropped. A member also accepts a message that its own hivemind-core signed,
without a trust store entry.

A valid signature proves that the holder of an accepted key signed the message. It does not
prove the sender name. `ChatNode` shows the `from` field of the message, so one trusted
member can write the name of another. The client library puts the key that verified in
`context["hivemind_verified_source_peer"]` of the delivered message. `ChatNode` does not
pass that key to `on_message`.

hivemind-core does not distribute a roster. Your application must collect the public key of
each peer and give the complete set to each member with `ChatNode.set_roster`. That call
sets the addresses and adds the keys to the trust store. It does not replace the trusted
key of a name that the store already holds. When a peer gets a new key pair, restart each
member that trusts it, then call `set_roster` again. The demo runs all members in one
process, so it reads the keys directly. In a deployment, exchange the keys through a
channel that you already trust.

If a member never receives a message, check the trust store first. For the trust store and
the signature check, see
[Security](../concepts/security.md#bootstrapping-satellite-to-satellite-trust).

## Demo

The project demo uses three members in English, Spanish, and French. It connects to the
[hivetree](https://github.com/JarbasHiveMind/hivetree) mesh with the test credentials of
that mesh.

1. Start the mesh: see [Testing Mesh](../developers/testing-mesh.md#run-the-mesh). If you
   used the mesh before, for example for its probes,
   [reset it](../developers/testing-mesh.md#reset-the-mesh) first. The demo and the probes
   use the same access keys, and a mesh that has seen one refuses the other. After a reset,
   also delete the `client-config` directory that an earlier demo run made in
   `hivemind-chatroom`.

2. In a second terminal, install and start an
   [OVOS translate server](https://github.com/OpenVoiceOS/ovos-translate-server) with a
   translation plugin. The
   [OVOS manual](https://openvoiceos.github.io/beta-technical-manual/translate-server/)
   lists the options of the server.

    ```bash
    uv venv translate-venv
    source translate-venv/bin/activate
    uv pip install --prerelease=allow ovos-translate-server ovos-translate-plugin-nllb
    ovos-translate-server --tx-engine ovos-translate-plugin-nllb --port 9686
    ```

    The first start downloads the translation model. Wait until the server listens.

3. In a different terminal, in a directory outside `hivetree`, install the demo and run it:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-chatroom
cd hivemind-chatroom
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
export XDG_CONFIG_HOME="$PWD/client-config"
TRANSLATE_URL=http://127.0.0.1:9686 python -m hivemind_chatroom.demo
```

The demo looks for a translate server on port 9689 when `TRANSLATE_URL` is not set.
ovos-translate-server listens on 9686, so always set `TRANSLATE_URL`. The demo reads the
address of the mesh from `HIVE_HOST` (default `127.0.0.1`).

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
