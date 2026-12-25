# Media Player
<!-- agent-hint
covers: the HiveMind media player agent plugin: install, playback backends, volume control, permissions and readiness
source: JarbasHiveMind/hivemind-media-player:hivemind_player_protocol/__init__.py, JarbasHiveMind/hivemind-media-player:pyproject.toml, JarbasHiveMind/hivemind-media-player:docs/permissions.md, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, OpenVoiceOS/ovos-media:ovos_media/media_backends/base.py, OpenVoiceOS/ovos-audio:ovos_audio/service.py, OpenVoiceOS/ovos-PHAL-plugin-alsa:ovos_PHAL_plugin_alsa/__init__.py
generated: no
verify: mkdocs build --strict
see: home-assistant.md
-->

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

This is a HiveMind [**agent-protocol plugin**](../concepts/plugins.md#agent-protocol-plugins), not an OVOS skill. The installed package
is `hivemind-player-protocol`, which registers a `hivemind.agent.protocol` entry point
exposing the `HiveMindPlayerProtocol` class.

When `hivemind-core` loads it, the
protocol embeds [`ovos-media`](https://github.com/OpenVoiceOS/ovos-media) (the
OCP-native media daemon, [manual](https://openvoiceos.github.io/beta-technical-manual/ovos-media/))
for all playback. It also embeds [`ovos-audio`](https://github.com/OpenVoiceOS/ovos-audio)
([manual](https://openvoiceos.github.io/beta-technical-manual/audio-service/)) for TTS only,
plus optional [`ovos-PHAL`](https://github.com/OpenVoiceOS/ovos-PHAL)
([manual](https://openvoiceos.github.io/beta-technical-manual/phal/)). It routes incoming
playback messages to them. The OpenVoiceOS manual describes this plugin as a
[remote media renderer](https://openvoiceos.github.io/beta-technical-manual/hivemind-agents/#a-remote-media-renderer-hivemind-player-agent-plugin).

??? note "Advanced: why an agent protocol and not a skill"
    The player answers **no** natural-language questions — its
    `natural_language_query` declines so the node escalates such queries upstream to a
    real agent. Its only job is to receive OCP/audio bus messages forwarded by
    `hivemind-core` and play them through the local audio stack. Running it as an agent
    protocol inside `hivemind-core` (rather than a skill inside `ovos-core`) is what
    lets a device with no assistant of its own act purely as a remote player.

---

## Install

On the device that will become the player, use Python 3.11 or later. Install
[`hivemind-core`](../server/index.md) as a prerelease. The stable release needs
`ovos-bus-client` below 2, and the player needs version 2. Then install the player:

```bash
pip install --pre -U hivemind-core
pip install hivemind-player-protocol
```

This install has no playback backend. The device can speak, but it cannot play media
until you install a backend.

For the VLC playback backend, install the VLC program with your system package manager.
Then install the extras:

```bash
pip install "hivemind-player-protocol[extras]"
```

For the MPV playback backend, install the `mpv` program with your system package
manager. Then install the plugin release that works with the embedded `ovos-media`:

```bash
pip install "ovos-media-plugin-mpv>=1.0.3a1,<2.0.0"
```

!!! warning "Keep `ovos-plugin-manager` below version 3"
    Do not install `ovos-media-plugin-mpv` 2.x or `ovos-audio[extras]` on the player.
    `ovos-media-plugin-mpv` 2.x needs `ovos-plugin-manager` 3, and `ovos-audio[extras]`
    lets pip install plugin releases that need it. The player and `hivemind-core` need
    a version below 3.

Then set the agent protocol in `~/.config/hivemind-core/server.json`:

```json
{
  "agent_protocol": {
    "module": "hivemind-player-agent-plugin",
    "hivemind-player-agent-plugin": {}
  }
}
```

The `disable_media` key (default `false`) goes in the `hivemind-player-agent-plugin`
block. Set it to `true` to skip the embedded `ovos-media` daemon, for a device that only
speaks, or to test the plugin without a media backend.

The `tts` section of `mycroft.conf` selects the TTS engine. The default engine is
`ovos-tts-plugin-server`.

Register a client with
[`hivemind-core add-client`](../reference/cli.md#add-client), grant its message types,
and start the server with `hivemind-core listen`. See
[Getting started](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/docs/getting-started.md)
in the repository for each step. The repository also has a control script,
`python hivemind-player-ctl.py`, which pip does not install.

### Volume control

Volume control needs `ovos-PHAL` with a volume plugin. On Linux with ALSA, install the
ALSA development headers. Then install the two packages:

```bash
pip install "ovos-phal>=0.3.2a1" "ovos-phal-plugin-alsa>=0.1.9a1"
```

Grant the client each volume message that it sends: `mycroft.volume.get`,
`mycroft.volume.set`, `mycroft.volume.increase`, `mycroft.volume.decrease`,
`mycroft.volume.mute` and `mycroft.volume.unmute`.

The ALSA plugin obeys a volume message only when its session id is `default`.
`hivemind-core` changes the session id of a client that is not an admin, so the plugin
ignores that client.

To control the volume, use an admin client
(`hivemind-core add-client --admin true`) that sends the session id `default`. The
[Home Assistant integration](home-assistant.md) sends that session id by default. An
admin client also needs each grant. Give admin rights only to a client that you trust.

---

## Permissions

A client that controls the player needs a grant for each message that it sends. Give
each grant with [`hivemind-core allow-msg`](../reference/cli.md#allow-msg-blacklist-msg),
for example:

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
nothing here.

`mycroft.media.is_ready` reports that the embedded `ovos-media` daemon is ready. The
device answers `mycroft.audio.is_ready` and `mycroft.audio.is_alive` with `false`, also
when speech works. Do not use them as a check.

The repository's
[permissions reference](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/docs/permissions.md)
lists the full OCP, audio, and (optional) PHAL volume message sets.

A freshly added client is denied every message type until you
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

- [hivemind-homeassistant](home-assistant.md): exposes HiveMind player devices as Home Assistant media players
- [`ovos-media-provider-mass`](https://github.com/OpenVoiceOS/ovos-media-provider-mass): media provider plugin that searches a Music Assistant server
- [`ovos-media-plugin-mass`](https://github.com/OpenVoiceOS/ovos-media-plugin-mass): OVOS plugin to control Music Assistant players
- [OVOS and Music Assistant](https://openvoiceos.github.io/beta-technical-manual/music-assistant/): the OpenVoiceOS manual page on the ways to connect OVOS and Music Assistant

---

## Source

Validated against the HiveMind source:

- [`docs/getting-started.md`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/docs/getting-started.md), [`docs/architecture.md`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/docs/architecture.md) and [`docs/permissions.md`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/docs/permissions.md)
- [`pyproject.toml`](https://github.com/JarbasHiveMind/hivemind-media-player/blob/HEAD/pyproject.toml) — the `hivemind-player-protocol` package and its `hivemind.agent.protocol` entry point
