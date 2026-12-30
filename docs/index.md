
# HiveMind
<!-- agent-hint
covers: what HiveMind is, the server and satellite roles, the agent back ends, and where to start
source: JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-persona-agent-plugin:hivemind_persona_agent_plugin/__init__.py, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, JarbasHiveMind/hivemind-mic-satellite:hivemind_mic_sat/__init__.py, JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/__main__.py, JarbasHiveMind/hivemind-esp32-client:components/hivemind/src/hivemind.c, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf, OpenVoiceOS/ovos-skill-weather:weather_helpers/openmeteo.py
generated: no
verify: mkdocs build --strict
see: quickstart.md
-->

![HiveMind Logo](https://github.com/JarbasHiveMind/HiveMind-assets/raw/master/logo/hivemind-512.png)

!!! warning "Pre-release software"
    HiveMind is under active development. Expect bugs and breaking changes between releases.

Run one voice assistant, or one chatbot, on a computer you already own, and let
every other device in your home talk to it. The Raspberry Pi in the kitchen, a
second small computer on the nightstand, an old phone, a browser tab on your
laptop: each becomes a **satellite** of the same assistant. Your server does the
thinking, and HiveMind needs no account. With local speech plugins, no outside speech
service gets your voice. A skill that uses an online service, such as weather, and a
remote LLM still need the internet.

That server is **[hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core)**. The
small devices are **satellites**. HiveMind is the language they speak to each other.

!!! abstract "In a nutshell"
    - **One brain, many bodies.** The assistant runs once, on hivemind-core; cheap devices connect as satellites and borrow it.
    - **It's yours.** Self-hosted, with an encrypted connection between each device and hivemind-core. The OVOS default speech plugins use public servers, so install local speech plugins to keep speech at home.
    - **A device with a HiveMind client can be a satellite.** A browser, a phone, a Pi, a terminal: all use one protocol, over a [transport](server/transports.md) that both ends support.

## Picture it

You set up hivemind-core once, on a mini PC in a closet. Then you scatter satellites
around the house:

```
   "what's the weather?"                          "set a 10 minute timer"
        kitchen Pi  ───────┐                 ┌─────── bedroom Pi
                           │                 │
      laptop browser ──────┤   hivemind-core ├────── your phone
                           │  (the assistant │
        garage CLI  ───────┘   lives here)   └─────── a friend's house, over the internet
```

Every satellite reaches the *same* assistant, with the same installed skills. Each satellite
has its own session, so a conversation on one device does not continue on another.
A [voice satellite](satellites/voice-sat.md) speaks with the voice of its own TTS plugin.

Add a device in three steps: create a key and a password, give them to the device, and grant
it the messages that it may send. A [mic satellite](satellites/mic-satellite.md) does not
run speech recognition or an LLM. It captures audio, lets hivemind-core do the heavy work
with an [audio plugin](server/audio-binary-protocol.md), and plays the reply. Thus it can
run on small, cheap hardware. The [microcontroller clients](satellites/microcontrollers.md)
are experimental. They are not tested on hardware, and their examples
[play no speech from hivemind-core](https://github.com/JarbasHiveMind/hivemind-esp32-client/issues/23).

hivemind-core runs on hardware that you control, and HiveMind has no service to sign up
for. One thing to change first: the default OVOS speech plugins send audio and text to
public community servers. Install local STT and TTS plugins, and download their models
and the wake word model.
Then speech works without internet, and so does each skill that needs no online service.
The [browser satellite](satellites/webspeech.md) is an exception: its page loads scripts from the internet.

## What can it run?

hivemind-core is the server. The *intelligence* is a back end that you choose and plug in:

- an [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) skills server: a full,
  self-hosted voice assistant (weather, timers, music, home control, hundreds of skills).
- a **persona**: an LLM with a personality, for open-ended conversation.
- or your own back end, through the agent-protocol plugins.

You can change the back end without a change on any satellite.

A persona reads and writes only text. A mic satellite or the browser page sends speech as audio,
so a persona server needs an [audio plugin](server/audio-binary-protocol.md) for them. A mic
satellite needs this plugin with each back end. One plugin on the server serves all satellites.
A satellite that sends text, for example a terminal, needs no audio plugin.

## Where to start

=== "I just want to use it"

    You don't need to write any code.

    | I want to… | Go to |
    |---|---|
    | Understand HiveMind in plain terms | [About](about.md) |
    | Set up hivemind-core and connect my first satellite | [Quick Start](quickstart.md) |
    | Run it all from a friendly web UI | [Admin Panel](server/admin-panel.md) |
    | Pick the right satellite for my hardware | [Choosing a Satellite](satellites/index.md) |
    | Run it in Docker | [Docker Deployment](server/docker.md) |
    | Just chat with an LLM | [Persona Server](server/persona-server.md) |
    | Connect Home Assistant | [Home Assistant](integrations/home-assistant.md) |
    | Understand the parts and how they connect | [Core Concepts](concepts/index.md) |
    | Set up and run the server | [Self-Hosting](server/index.md) · [OVOS Skills Server](server/ovos-server.md) |
    | Connect a chat service or a media player | [Integrations](integrations/index.md) |
    | Get unstuck | [FAQ](faq.md) · [Glossary](reference/glossary.md) |

=== "I want to build on it"

    Connect from code, port the protocol elsewhere, or extend hivemind-core.

    | I want to… | Go to |
    |---|---|
    | See the developer guide | [Developer Guide](developers/index.md) |
    | Connect from Python | [Client Library](developers/client-library.md) |
    | Implement HiveMind in another language | [Protocol Specification](developers/protocol-spec.md) |
    | Add a transport, back end, database, or policy | [Writing Plugins](developers/writing-plugins.md) |
    | Test a satellite, server, or whole mesh | [Testing](developers/testing.md) |
    | Look up a flag, config key, or message type | [Reference](reference/index.md) |

    Under the hood: every satellite authenticates with its own key and password,
    the session with hivemind-core is encrypted by a Noise handshake (TLS is optional),
    and hivemind-core instances chain into a mesh —
    messages `ESCALATE` up to a bigger brain or `BROADCAST` down to a room full
    of devices.
    Start with the [Protocol Specification](developers/protocol-spec.md).

!!! tip "Totally new to this?"
    Read [About](about.md) for the plain-language tour, keep the
    [Glossary](reference/glossary.md) open in a tab, then do the
    [Quick Start](quickstart.md). Running HiveMind does not require being a developer.

## Community

- [Matrix chat](https://matrix.to/#/#jarbashivemind:matrix.org) — news, support, and discussion
- [GitHub](https://github.com/JarbasHiveMind) — source and issues
- [OpenVoiceOS on YouTube](https://www.youtube.com/channel/UCYoV5kxp2zrH6pnoqVZpKSA/) — demos of OpenVoiceOS, some with HiveMind

**Next:** [Quick Start](quickstart.md) — set up hivemind-core and connect your first satellite.
