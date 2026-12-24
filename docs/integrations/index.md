# Integrations

<!-- agent-hint
covers: what a HiveMind bridge is, the integration pages, and the bridges without a page
source: JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/policy.py, JarbasHiveMind/hivemind-homeassistant:README.md, JarbasHiveMind/hivemind-homeassistant:custom_components/hivemind/notify.py, JarbasHiveMind/hivemind-email:hivemind_email/bridge.py, JarbasHiveMind/hivemind-gsm-bridge:readme.md, JarbasHiveMind/hivemind-twilio-bridge:readme.md, JarbasHiveMind/hivemind-whatsapp-bridge:readme.md
generated: no
verify: mkdocs build --strict
see: ../satellites/index.md
-->

A **bridge** connects HiveMind to a chat network or a phone service. People then talk to
your hive from apps they already use, such as Matrix or Twitch. The Home Assistant
integration works the other way: you control an OpenVoiceOS device from Home Assistant.

Under the hood every bridge is just another [satellite](../reference/glossary.md#roles):
it holds an access key and relays messages to
[`hivemind-core`](https://github.com/JarbasHiveMind/HiveMind-core).

!!! note "Bridges are satellites too"
    A bridge connects the same way the [Quick Start](../quickstart.md) satellite did.
    Register it with [`hivemind-core add-client`](../reference/cli.md#add-client). Give it
    the access key and password, and point it at `hivemind-core`. Then grant the bus message
    types that it sends, with [`allow-msg`](../reference/cli.md#allow-msg-blacklist-msg).
    A client starts with no grant, so the server denies each bus message that it sends. See
    [permissions](../concepts/security.md#permissions).

    Register one client for each bridge. The server binds an access key to the Noise key of
    the first program that uses it, and it refuses a program with a different Noise key. When
    you move or reinstall a bridge without its identity directory, run
    [`reset-noise-pin`](../reference/cli.md#reset-noise-pin) on the server.

    The [Home Assistant](home-assistant.md) client also needs the admin flag. The
    [Media Player](media-player.md) is different: it is an agent plugin inside its own
    `hivemind-core`, and other clients connect to it. The [Chatroom](chatroom.md) relays to
    no outside service: its members send encrypted messages to each other.

---

## What's in this section

| Integration | Connects HiveMind to | Credentials needed | Source |
|---|---|---|---|
| [Home Assistant](home-assistant.md) | Your smart home: control an OpenVoiceOS device from Home Assistant | HiveMind only | [hivemind-homeassistant](https://github.com/JarbasHiveMind/hivemind-homeassistant) |
| [Media Player](media-player.md) | A headless device, as a network-controlled [OCP](https://openvoiceos.github.io/beta-technical-manual/ovos-media/) player | HiveMind only (runs its own `hivemind-core`) | [hivemind-media-player](https://github.com/JarbasHiveMind/hivemind-media-player) |
| [Matrix](matrix.md) | A Matrix room (open, federated chat) | Matrix bot token | [HiveMind-matrix-bridge](https://github.com/JarbasHiveMind/HiveMind-matrix-bridge) |
| [DeltaChat](deltachat.md) | Email-based encrypted messaging | Email account | [HiveMind-deltachat-bridge](https://github.com/JarbasHiveMind/HiveMind-deltachat-bridge) |
| [Mattermost](mattermost.md) | A Mattermost team channel | Mattermost bot login | [HiveMind_mattermost_bridge](https://github.com/JarbasHiveMind/HiveMind_mattermost_bridge) |
| [Twitch](twitch.md) | Twitch stream chat | Twitch chat OAuth token | [HiveMind-twitch-bridge](https://github.com/JarbasHiveMind/HiveMind-twitch-bridge) |
| [Telegram](telegram.md) | A Telegram bot chat | Telegram bot token (@BotFather) | [hivemind-telegram-bridge](https://github.com/JarbasHiveMind/hivemind-telegram-bridge) |
| [SIP / baresip](sip.md) | Ordinary phone calls | Usually a SIP account (self-hosted or a provider) | [HiveMind-baresip-bridge](https://github.com/JarbasHiveMind/HiveMind-baresip-bridge) |
| [HackChat](hackchat.md) | An anonymous hack.chat channel | HiveMind only | [HiveMind-HackChatBridge](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge) |
| [Chatroom & Translator](chatroom.md) | Encrypted node-to-node text chat, with optional receiver-side translation | HiveMind only | [hivemind-chatroom](https://github.com/JarbasHiveMind/hivemind-chatroom) |

!!! tip "Start with the simplest"
    [HackChat](hackchat.md) needs no platform credentials at all — only your HiveMind
    identity — so it is the quickest to try first. The [Media Player](media-player.md) needs
    no platform account either, but it needs a `hivemind-core` on the player device. The
    pages from Matrix to HackChat in the table give the command to run and the message types
    to grant. The Home Assistant and Media Player pages give the message types to grant.

---

## Bridges without a page

The instructions for these bridges are in their repositories. Install them with
prereleases, for example `pip install --pre -U hivemind-twilio-bridge`.

- [hivemind-gsm-bridge](https://github.com/JarbasHiveMind/hivemind-gsm-bridge): SMS through a GSM modem.
- [hivemind-twilio-bridge](https://github.com/JarbasHiveMind/hivemind-twilio-bridge): SMS through Twilio.
- [hivemind-whatsapp-bridge](https://github.com/JarbasHiveMind/hivemind-whatsapp-bridge): the WhatsApp Business Cloud API.
- [hivemind-email](https://github.com/JarbasHiveMind/hivemind-email): a mailbox, with the
  `hivemind-email-bridge` command. The package needs Python 3.10, 3.11 or 3.12.

The tests of the GSM, Twilio and WhatsApp bridges replace the modem, Twilio and WhatsApp
with mocks. None of these three is tested against its live service.

!!! warning "The email bridge gives no answers"
    `hivemind-email-bridge` replies to each mail that it accepts with a fixed error text,
    not with an answer from the server. By default it accepts mail from every sender.

---

**Next:** pick a platform above, or see [Choosing a Satellite](../satellites/index.md)
for direct (non-bridge) clients. To write a bridge of your own, see the
[Client Library](../developers/client-library.md).
