# Home Assistant Integration

<!-- agent-hint
covers: how to install the hivemind-homeassistant integration, the entities that it gives, and the message types that its client needs
source: JarbasHiveMind/hivemind-homeassistant:custom_components/hivemind/__init__.py, JarbasHiveMind/hivemind-homeassistant:custom_components/hivemind/config_flow.py, JarbasHiveMind/hivemind-homeassistant:custom_components/hivemind/entity.py, JarbasHiveMind/hivemind-homeassistant:custom_components/hivemind/media_player.py, JarbasHiveMind/hivemind-homeassistant:hacs.json, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, OpenVoiceOS/ovos-media:ovos_media/bus/api.py, OpenVoiceOS/ovos-ocp-audio-plugin:ovos_plugin_common_play/ocp/player.py
generated: no
verify: mkdocs build --strict
see: media-player.md
-->

Home Assistant runs your house; your hive runs your voice. This integration introduces
them. Once it's installed, your OVOS device shows up in Home Assistant as a device with its
own entities — play and pause its audio, nudge the volume, mute the mic, read its status, even
power-cycle it — right alongside your lights and thermostats. From HA's side it's just
another device on the dashboard; underneath, every button press rides the encrypted
HiveMind connection to the OVOS instance and back. It's a custom
integration ([hivemind-homeassistant](https://github.com/JarbasHiveMind/hivemind-homeassistant))
that you install through HACS or by hand, added like any other from **Settings → Devices & Services**.

!!! abstract "In a nutshell"
    - A `custom_components/hivemind` integration installed through HACS or by hand, then added via **Settings → Devices & Services**.
    - Its HiveMind client must have **admin privileges** and explicit access to a broad set of bus message types.
    - Grant those message types with `hivemind-core allow-msg`, passing the node ID as the last argument.

---

## Before you start

You need:

- Home Assistant 2024.6.0 or later.
- A running [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) [server](../server/index.md)
  next to the OVOS device. The [OVOS Skills Server](../server/ovos-server.md) page shows the
  setup. Install the server from the prereleases: `pip install --pre -U hivemind-core`.
- An admin client on that server. Run `hivemind-core add-client --name ha --admin true` and
  keep the Node ID, the Access Key and the Password that it prints. Then grant the
  [message types](#required-permissions).

---

## Installation

With HACS, add `https://github.com/JarbasHiveMind/hivemind-homeassistant` as a custom
repository (category *Integration*) and install **HiveMind** instead of step 1.

1. Copy the `hivemind` folder into your Home Assistant `custom_components` directory:

    ```bash
    git clone https://github.com/JarbasHiveMind/hivemind-homeassistant
    cd hivemind-homeassistant
    mkdir -p /config/custom_components
    cp -r custom_components/hivemind /config/custom_components/
    ```

2. Restart Home Assistant.

3. Add the integration via **Settings → Devices & Services → Add Integration → HiveMind**.

    | Field | Value |
    | :--- | :--- |
    | Device type | `voice_assistant` (default), `media_player` or `agent` |
    | Name | the name of the device in Home Assistant |
    | Host | the host name or IP address of the server, or a `ws://` or `wss://` address |
    | Port | `5678` by default |
    | Access key, Password | the values that `add-client` printed |
    | Site ID | optional |
    | Allow self-signed certificates | off by default |

    The form connects to the server before it saves the entry.

Home Assistant installs the required client library when you add the integration.

---

## What you get

Each entry of the integration is one device in Home Assistant. Its entities depend on the device type:

| Device type | Entities |
| :--- | :--- |
| `agent` | Connection Status, ovos-PHAL Alive and Ready, the SSH Service switch, and the Reconnect to HiveMind, Stop, Reboot Device, Restart OVOS and Shutdown Device buttons |
| `media_player` | all of the `agent` entities, plus OCP Player, Speak (notify), Speaking, Volume Mute, and ovos-audio Alive and Ready |
| `voice_assistant` | all of the `media_player` entities, plus Start Listening, Microphone Mute, Sleep Mode, Listening Mode, Listen State, and Alive and Ready for ovos-core, ovos-listener and ovos-gui |

To make the device speak, call the notify action. This example is for a device with the
name `Living Room`:

```yaml
action: notify.send_message
target:
  entity_id: notify.living_room_speak
data:
  message: The kettle is ready
```

---

## Required permissions

This is the one place this integration asks more of you than a chat bridge does — so
here's *why* before the long lists. A bridge only sends utterances. This integration
actually drives the device: it mutes the mic, reads whether a service is alive, changes
the volume, controls playback. Each of those is a distinct bus message, and HiveMind's
deny-by-default posture means you have to allow every one you want to use.

This is a client like any other. Grant the message types below against the Node ID of the
client that you made in [Before you start](#before-you-start).

You don't have to grant them all — grant the ones behind the controls you care about. The
lists below are grouped by the OVOS service each message belongs to, so you can pick whole
capabilities at a time (skip the OCP block if you don't need media controls, skip the PHAL
blocks if you don't need volume or power).

This client also needs the **admin** flag. The
integration uses the OVOS session `default`, which is the session of the device itself. For a
client that is not an admin, `hivemind-core` changes that session id, and parts of OVOS then
ignore the message.

### ovos-core

```
mycroft.stop
mycroft.skills.is_alive
mycroft.skills.is_ready
```

### ovos-dinkum-listener

```
mycroft.voice.is_alive
mycroft.voice.is_ready
mycroft.mic.listen
mycroft.mic.mute
mycroft.mic.unmute
mycroft.mic.get_status
recognizer_loop:sleep
recognizer_loop:wake_up
recognizer_loop:state.get
recognizer_loop:state.set
```

The **Start Listening** button needs one more setting on the OVOS device. The listener ignores
`mycroft.mic.listen` when the message destination is not in `Audio.native_sources`, and
`hivemind-core` sets the destination to `hivemind`. Add that value to
`mycroft.conf` on the device, then restart the listener:

```json
{
  "Audio": {
    "native_sources": ["debug_cli", "audio", "mycroft-gui", "hivemind"]
  }
}
```

This setting applies to every client that has a grant for `mycroft.mic.listen`.

### ovos-gui

```
mycroft.gui_service.is_alive
mycroft.gui_service.is_ready
```

### ovos-audio

```
speak
mycroft.audio.is_alive
mycroft.audio.is_ready
mycroft.audio.speak.status
```

!!! note "Readiness and speaking probes"
    The integration polls each service over its device type with
    `mycroft.<service>.is_alive` / `mycroft.<service>.is_ready` readiness probes. Which
    `<service>` values apply depends on the device type picked in the config flow:
    `agent` gets `PHAL` only; `media_player` adds `audio`; `voice_assistant` adds
    `audio`, `skills`, `voice`, and `gui_service` on top of `PHAL`. The **Speaking**
    sensor on `media_player` and `voice_assistant` devices asks with
    `mycroft.audio.speak.status`, so grant that type. The reply needs no grant.

### OCP (OpenVoiceOS Common Play)

```
ovos.common_play.status
ovos.common_play.player.status
ovos.common_play.track_info
ovos.common_play.get_track_length
ovos.common_play.get_track_position
ovos.common_play.play
ovos.common_play.playlist.queue
ovos.common_play.resume
ovos.common_play.pause
ovos.common_play.stop
ovos.common_play.previous
ovos.common_play.next
ovos.common_play.set_track_position
ovos.common_play.playlist.clear
ovos.common_play.shuffle.set
ovos.common_play.shuffle.unset
ovos.common_play.repeat.set
ovos.common_play.repeat.unset
```

No single stack answers both status topics. `ovos-media` answers `ovos.common_play.status`
only, and the legacy OCP audio plugin answers `ovos.common_play.player.status` only. The
integration queries both, so grant both. The integration cannot repeat one track. It sends
`ovos.common_play.repeat.set` without a mode for repeat one and for repeat all, and both
repeat the playlist. It sends `ovos.common_play.repeat.unset` for off.

!!! note "Track position units"
    `ovos.common_play.set_track_position` carries the position in milliseconds, and
    `ovos-media` answers `ovos.common_play.get_track_position` and
    `ovos.common_play.get_track_length` in milliseconds. The integration converts the values,
    so the `media_player` attributes and the seek action use seconds. The legacy OCP audio
    plugin answers the two `get` topics in seconds when `ovos-audio` plays the track. The
    integration converts those answers too, so the position and the duration in Home
    Assistant are then 1000 times too small. Seek works with both stacks, but `ovos-audio`
    ignores a seek to position 0.

### PHAL

```
mycroft.PHAL.is_alive
mycroft.PHAL.is_ready
```

#### ovos-phal-plugin-alsa

```
mycroft.volume.get
mycroft.volume.set
mycroft.volume.increase
mycroft.volume.decrease
mycroft.volume.mute
mycroft.volume.unmute
```

Volume control on a `media_player` or `voice_assistant` device needs `ovos-PHAL` and a
volume plugin. See [Media Player](media-player.md#volume-control).

#### ovos-phal-plugin-system

```
system.reboot
system.shutdown
system.mycroft.service.restart
system.ssh.status
system.ssh.enable
system.ssh.disable
```

However many of those you decided you need, you grant them the same way. One
[`allow-msg`](../reference/cli.md#allow-msg-blacklist-msg) call takes several message types,
with the node ID last. This form needs `hivemind-core` 5.2.4a2 or later, which is a
prerelease. The stable release 4.0.0 takes one message type per call.

If you made the client
without `--admin true`, set the admin flag with `make-admin`:

```bash
hivemind-core allow-msg "speak" "mycroft.volume.get" "mycroft.volume.set" <id>
# ... add every message type you need

# only for a client that was made without --admin true
hivemind-core make-admin <id>
```

---

## Change, move and troubleshoot

The integration has no form to change a saved entry. Delete the entry and add it again.

The server pins the key of the first connection of a client. When you move Home Assistant,
keep the `<config>/hivemind` folder, which holds that key. If the folder is lost, run
`hivemind-core reset-noise-pin <node_id>` on the server. Wait one minute, then press **Reconnect to HiveMind**.

The integration repository has pages for
[setup](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/docs/setup.md),
[permissions](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/docs/permissions.md),
[entities](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/docs/entities.md) and
[troubleshooting](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/docs/troubleshooting.md).

---

## Related projects

- [Media Player](media-player.md): turn any device into a standalone HiveMind OCP player
- [`ovos-media-provider-mass`](https://github.com/OpenVoiceOS/ovos-media-provider-mass): OVOS media provider plugin that searches a Music Assistant server
- [`ovos-media-plugin-mass`](https://github.com/OpenVoiceOS/ovos-media-plugin-mass): OVOS plugin to control Music Assistant players
- OVOS services that answer these messages:
    - [ovos-core](https://github.com/OpenVoiceOS/ovos-core) ([manual](https://openvoiceos.github.io/beta-technical-manual/core/))
    - [ovos-dinkum-listener](https://github.com/OpenVoiceOS/ovos-dinkum-listener) ([manual](https://openvoiceos.github.io/beta-technical-manual/speech-service/))
    - [ovos-gui](https://github.com/OpenVoiceOS/ovos-gui) ([manual](https://openvoiceos.github.io/beta-technical-manual/gui-service/))
    - [ovos-audio](https://github.com/OpenVoiceOS/ovos-audio) ([manual](https://openvoiceos.github.io/beta-technical-manual/audio-service/))
    - [ovos-media](https://github.com/OpenVoiceOS/ovos-media) ([manual](https://openvoiceos.github.io/beta-technical-manual/ovos-media/))
    - [ovos-PHAL](https://github.com/OpenVoiceOS/ovos-PHAL) ([manual](https://openvoiceos.github.io/beta-technical-manual/phal/)) with [ovos-PHAL-plugin-alsa](https://github.com/OpenVoiceOS/ovos-PHAL-plugin-alsa) and [ovos-PHAL-plugin-system](https://github.com/OpenVoiceOS/ovos-PHAL-plugin-system)
- [OVOS and Home Assistant](https://openvoiceos.github.io/beta-technical-manual/home-assistant/): the other ways to join the two projects

---

## Source

Validated against the HiveMind source:

- [`custom_components/hivemind/__init__.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/__init__.py): the `hivemind` domain and bus client setup
- [`custom_components/hivemind/config_flow.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/config_flow.py): config-flow fields (device_type, name, host, access_key, password, port, site_id, allow_self_signed)
- [`custom_components/hivemind/binary_sensor.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/binary_sensor.py): connection / speaking / alive / ready sensors and their probes
- [`custom_components/hivemind/switch.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/switch.py): SSH, volume mute, mic mute, and sleep-mode switches
- [`custom_components/hivemind/media_player.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/media_player.py): OCP media-player entity
- [`custom_components/hivemind/button.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/button.py): reconnect / reboot / shutdown / restart / listen / stop buttons
- [`custom_components/hivemind/select.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/select.py): recognizer-loop state selector
- [`custom_components/hivemind/sensor.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/sensor.py): listener state sensor
- [`custom_components/hivemind/notify.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/notify.py): Speak notify entity
- [`custom_components/hivemind/entity.py`](https://github.com/JarbasHiveMind/hivemind-homeassistant/blob/HEAD/custom_components/hivemind/entity.py): entity base: availability and message sending
