# Media Player

Turn a spare Raspberry Pi or an old speaker into a networked player you drive from your
hive. [hivemind-media-player](https://github.com/JarbasHiveMind/hivemind-media-player)
makes a headless device do one thing well: play audio on command. Tell it — from
anywhere in your hive — to play a track, pause, skip, or turn up, and it does the actual
playing while you do the controlling. The commands are standard
[OCP](../reference/glossary.md#ocp-ovos-common-play) playback messages travelling across
the encrypted HiveMind connection; the device just listens and plays.

!!! abstract "In a nutshell"
    - The `hivemind-player-protocol` package registers a `hivemind.agent.protocol` entry point exposing `HiveMindPlayerProtocol` — an agent plugin, not an OVOS skill.
    - For devices with no voice assistant of their own. It plays media through an embedded `ovos-media` daemon and speaks through an embedded `ovos-audio`.
    - Complements the [Home Assistant integration](home-assistant.md): player devices appear as Home Assistant media players.

!!! tip "Beginner's mental model"
    Turn a Raspberry Pi or a spare speaker into a player you control from your hive.
    Tell it to play a track from anywhere in your network — it does the actual
    playing, you do the controlling.

This is for devices that are **not** running a full voice assistant — a dedicated
networked speaker, for example. It complements the
[Home Assistant integration](home-assistant.md): with both installed, your HiveMind
player devices show up as media players in Home Assistant, and Home Assistant can send
music to them. The entity does not support media browsing.

---

## How it fits in

This is a HiveMind **agent-protocol plugin**, not an OVOS skill. The installed package
is `hivemind-player-protocol`, which registers a `hivemind.agent.protocol` entry point
exposing the `HiveMindPlayerProtocol` class. When `hivemind-core` loads it, the
protocol embeds `ovos-media` (the OCP-native media daemon) for all playback, plus
`ovos-audio` for TTS only, plus optional `ovos-PHAL`, and routes incoming playback
messages to them.

??? note "Advanced: why an agent protocol and not a skill"
    The player answers **no** natural-language questions — its
    `natural_language_query` declines so the node escalates such queries upstream to a
    real agent. Its only job is to receive OCP/audio bus messages forwarded by
    `hivemind-core` and play them through the local audio stack. Running it as an agent
    protocol inside `hivemind-core` (rather than a skill inside `ovos-core`) is what
    lets a device with no assistant of its own act purely as a remote player.

---

## Install

On the device that will become the player, next to [`hivemind-core`](../server/index.md):

```bash
pip install hivemind-player-protocol
```

For the VLC playback backend, install the extras:

```bash
pip install "hivemind-player-protocol[extras]"
```

MPV playback needs `ovos-media-plugin-mpv` separately — it lives in `ovos-audio`'s own
`[extras]` group, not this one:

```bash
pip install --pre "ovos-audio[extras]"
```

Then enable the protocol in `hivemind-core` by setting it as the
`agent_protocol` in `~/.config/hivemind-core/server.json`, configure `ovos-audio`,
register a client credential, and start `hivemind-core listen`. See the repository
README for the full step-by-step quickstart. The repository also has a control script,
`python hivemind-player-ctl.py`, which pip does not install.

---

## Permissions

A client that controls the player needs a grant for each message that it sends, for
example:

```bash
hivemind-core allow-msg "speak" <id>
hivemind-core allow-msg "ovos.common_play.status" <id>
hivemind-core allow-msg "ovos.common_play.play" <id>
hivemind-core allow-msg "ovos.common_play.pause" <id>
hivemind-core allow-msg "ovos.common_play.resume" <id>
hivemind-core allow-msg "ovos.common_play.stop" <id>
hivemind-core allow-msg "ovos.common_play.next" <id>
hivemind-core allow-msg "ovos.common_play.previous" <id>
```

The status topic is `ovos.common_play.status`, served by the embedded `ovos-media`
daemon. `ovos.common_play.player.status` is the legacy OCP audio-service topic and does
nothing here. Readiness is per-daemon too: `mycroft.audio.is_ready` covers TTS, and
`mycroft.media.is_ready` covers the embedded `ovos-media` playback daemon.

The `disable_media` config key disables the embedded `ovos-media` daemon entirely. This is useful when testing the protocol
plugin without a real media backend.

The repository's permissions reference lists the full OCP, audio, and (optional) PHAL
volume message sets. A freshly added client is denied every message type until you
grant it. This is the step people skip. hivemind-core replies with `hive.policy.denied`, but the
client doesn't show that error. Commands appear accepted but nothing plays.

!!! warning "Headless devices need a null audio sink"
    If the device has no physical speakers — a server, a container — give the
    audio system a null sink, for example PulseAudio's `module-null-sink`. The VLC plugin
    starts libVLC with fixed options, so a VLC flag such as `--aout=dummy` cannot be set
    from the config. Without a working sink, real or null, playback commands are accepted
    but nothing plays.

---

## Related projects

- [hivemind-homeassistant](home-assistant.md) — exposes HiveMind player devices as Home Assistant media players
- [`ovos-skill-music-assistant`](https://github.com/OpenVoiceOS/ovos-skill-music-assistant) — OVOS skill for Music Assistant media search
- [`ovos-media-plugin-mass`](https://github.com/OpenVoiceOS/ovos-media-plugin-mass) — OVOS plugin to control Music Assistant players

---

## Source

Validated against the HiveMind source:

- [`README.md`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/README.md) — architecture, install, quickstart, and permissions reference
- [`pyproject.toml`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/pyproject.toml) — the `hivemind-player-protocol` package and its `hivemind.agent.protocol` entry point
