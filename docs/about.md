# What is HiveMind?
<!-- agent-hint
covers: a plain-language overview of HiveMind: hivemind-core, its back ends, and the satellite types
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-persona-agent-plugin:hivemind_persona_agent_plugin/__init__.py, JarbasHiveMind/HiveMind-cli:hivemind_cli_terminal/__init__.py, JarbasHiveMind/hivemind-webspeech:src/config.js, JarbasHiveMind/hivemind-mic-satellite:hivemind_mic_sat/__init__.py, JarbasHiveMind/HiveMind-voice-relay:hivemind_voice_relay/service.py, JarbasHiveMind/HiveMind-voice-sat:hivemind_voice_satellite/service.py, OpenVoiceOS/ovos-config:ovos_config/mycroft.conf, JarbasHiveMind/hivemind-audio-binary-protocol:hivemind_audio_binary_protocol/protocol.py, OpenVoiceOS/ovos-dinkum-listener:ovos_dinkum_listener/service.py
generated: no
verify: mkdocs build --strict
see: quickstart.md
-->

Voice assistants like Alexa or Google Home are two things wearing one shell: the
*ears and mouth* (a microphone and a speaker) and the *brain* (the part that
understands you and answers). In those products the brain lives in someone else's
data center. By default, what you say after the wake word goes to the cloud.

HiveMind pulls those two apart. You run the brain once, on a computer in your own
home, and the ears and mouth become small, cheap, interchangeable devices —
**satellites** — that connect to it over your network. The server that they connect to is
[**hivemind-core**](https://github.com/JarbasHiveMind/HiveMind-core). Everything else plugs into it.

!!! abstract "In a nutshell"
    - Satellites take your question and give you the answer, by voice or as text. hivemind-core and its back end handle *understanding and answering*. One server serves many satellites at once, each with its own identity and permissions.
    - Give hivemind-core an [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) (OVOS) skills back end for a full voice assistant, or a persona back end to just chat with an LLM.
    - Satellites range from a one-line CLI to a full on-device voice stack — the thinner the device, the more hivemind-core does for it.
    - It's a private gateway around your own assistant, on hardware you own. The default OVOS speech plugins use public servers, so install local speech-to-text (STT) and text-to-speech (TTS) plugins if speech must stay at home.

!!! tip "Keep this open"
    The [Glossary](reference/glossary.md) defines the main HiveMind terms on a single
    page.

## Why split them apart?

Because the brain is expensive and the ears are cheap.

Speech recognition, intent parsing, and an LLM need real memory and CPU. A doorway
sensor, a desk button, or a ten-dollar board has none of that. With a microphone, a speaker,
a network connection, and a HiveMind client, a small device can still be a satellite. Run
the brain *once*, on a machine that can handle it. Each such satellite can then offer the
assistant: it forwards audio to hivemind-core and plays back the reply. The server
needs an [audio plugin](server/audio-binary-protocol.md) for that.

Three things fall out of that split, for free:

- **Privacy.** The brain is in your closet, not a cloud. By default, the OVOS speech plugins
  send audio and text to public community servers. With local STT and TTS plugins, your
  voice stays in the building. A persona that uses a remote LLM sends the text of your
  questions to that provider.
- **Reach.** A device that runs a HiveMind client can be a satellite — a browser tab,
  a phone, a Raspberry Pi, a chat room. In its default mode, the
  [browser page](satellites/webspeech.md#limitations) accepts only about half a second of
  speech at a time. The
  [microcontroller clients](satellites/microcontrollers.md) are experimental, are not
  tested on hardware, and have known limits.
- **Resilience.** Satellites talk to hivemind-core over the local network. With local STT
  and TTS plugins and their models downloaded, speech recognition and speech synthesis
  work without internet. Skills that read online data, such as weather, and a persona
  that uses a remote LLM still need it.

```
[Mic Satellite]  ──┐
[Voice Relay]    ──┤──→  hivemind-core  ──→  skills · LLM · intents
[Browser Tab]    ──┤        (the server)
[CLI Client]     ──┘        └──→  the reply goes back to whichever satellite asked
```

## What's the brain, exactly?

hivemind-core is the meeting point — it authenticates satellites, routes messages,
and [enforces permissions](concepts/security.md). It is *not* the intelligence itself. You choose that and
plug it in:

| Back end | You get | Good for |
|---|---|---|
| [**OVOS skills server**](server/ovos-server.md) | a full self-hosted voice assistant. You install the skills, for example weather, timers, music or home control | replacing a smart speaker |
| [**Persona (LLM)**](server/persona-server.md) | an LLM with a personality, no skills, simplest setup | open-ended conversation |
| **Your own** | anything, via the [agent-protocol plugins](developers/writing-plugins.md), for example an [A2A agent](server/a2a-server.md) | custom back ends |

Swap the back end and the satellites need no change. They connect to hivemind-core, never
to the back end. HiveMind is a *gateway* around an assistant like OVOS, not a
replacement for it.

## What's a satellite, exactly?

Satellites form a spectrum, and the only question that places a device on it is
**where the audio is processed**. At the thin end, the device forwards raw audio and
the server does the rest. At the thick end, the device has its own wake word, speech
recognition, and speech synthesis plugins. It sends hivemind-core the final text and bus
events, but no audio.

| Satellite | Runs on the device | Runs on the server |
|---|---|---|
| [CLI client](satellites/cli.md) | nothing (you type) | everything |
| [WebSpeech](satellites/webspeech.md) (browser) | mic capture, voice activity detection (VAD), optional wake word; the reply shows as text | speech recognition · intents · skills |
| [Mic satellite](satellites/mic-satellite.md) | mic, VAD | wake word · speech recognition and synthesis · intents · skills |
| [Voice relay](satellites/voice-relay.md) | mic, VAD, wake word | speech recognition and synthesis · intents · skills |
| [Voice satellite](satellites/voice-sat.md) | mic, VAD, wake word, its own STT and TTS plugins (public servers by default) | intents · skills |

With a persona back end, the LLM takes the place of the intents and skills.

A thin satellite is cheaper and simpler but leans on the network. A thick one sends no
audio to hivemind-core, but its default STT and TTS plugins use public servers. With local
plugins, the audio never leaves the device. The
[Quick Start](quickstart.md) uses a voice satellite. [Choosing a Satellite](satellites/index.md)
compares it with the others.

Source code: [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) ·
[OVOS agent plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin) ·
[persona agent plugin](https://github.com/JarbasHiveMind/hivemind-persona-agent-plugin) ·
[CLI client](https://github.com/JarbasHiveMind/HiveMind-cli) ·
[WebSpeech](https://github.com/JarbasHiveMind/hivemind-webspeech) ·
[mic satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite) ·
[voice relay](https://github.com/JarbasHiveMind/HiveMind-voice-relay) ·
[voice satellite](https://github.com/JarbasHiveMind/HiveMind-voice-sat)

**Next:** [Quick Start](quickstart.md) — stand up hivemind-core and connect your first satellite.
