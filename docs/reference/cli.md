# CLI Reference
<!-- agent-hint
covers: the commands and flags of hivemind-core, hivemind-client and hivemind-presence
source: JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/HiveMind-core:hivemind_core/protocol.py, JarbasHiveMind/HiveMind-core:hivemind_core/service.py, JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/scripts.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/identity.py, JarbasHiveMind/hivemind-websocket-client:hivemind_bus_client/client.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/scripts.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/presence.py, JarbasHiveMind/HiveMind-presence:hivemind_presence/discovery.py
generated: no
verify: mkdocs build --strict
see: config.md
-->

When you can't quite remember whether it's `--node-id` or a positional argument (it's
positional), this is the page to keep open. Every command and flag across the three
HiveMind command-line tools, grouped by the tool that provides them — `hivemind-core` for
the server, `hivemind-client` for satellites, `hivemind-presence` for discovery.

The page describes the pre-release line, so install the packages with `--pre`.
`pip install --pre hivemind-core` gives the `hivemind-core` command. `pip install --pre
hivemind-bus-client` gives the `hivemind-client` command, and hivemind-core also installs it.
`pip install --pre hivemind-presence zeroconf` gives the `hivemind-presence` command.

`hivemind-core` and `hivemind-presence` need Python 3.11 or later, and `hivemind-bus-client` needs
3.10 or later. On an older Python the installer can select an older release, which this page does
not describe.

The text client `hivemind-cli` is a different tool: see [HiveMind CLI](../satellites/cli.md).
Related pages are [Permissions](../concepts/security.md#permissions),
[Database Backends](../concepts/databases.md) and [Auto Discovery](../concepts/discovery.md).
The `send-mycroft`, `escalate` and `propagate` commands send
[OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) bus messages.

!!! abstract "In a nutshell"
    - `hivemind-core` — server-side management: client credentials, permissions, policy, and database.
    - `hivemind-client` — satellite-side: identity, terminal, and message injection (`escalate`, `propagate`, `ping`).
    - `hivemind-presence` — local-network discovery: `announce` and `scan`.
    - `NODE_ID`, `MSG_TYPE`, `SKILL_ID`, and `INTENT_ID` are positional arguments; omit `NODE_ID` to pick a client from a list.

---

## hivemind-core

This is the server operator's toolbox — everything you do to run the server and manage who
may connect. The full command list first, then each command's flags below it. Two habits
cover most of them: `add-client` mints credentials, and the `allow-*` / `blacklist-*` pairs
tune what a client may do.

```
Usage: hivemind-core [OPTIONS] COMMAND [ARGS]...

Commands:
  print-config         Print HiveMind server configuration
  listen               Start accepting satellite connections
  set-bind-host        Save the bind address of the enabled listeners
  add-client           Add credentials for a new client
  delete-client        Remove credentials for a client
  list-clients         List clients and credentials
  export-clients       Export clients and credentials to a CSV file
  rename-client        Rename a client in the database
  allow-msg            Allow a message type for a client
  blacklist-msg        Deny a message type for a client
  allow-escalate       Allow ESCALATE messages from a client
  blacklist-escalate   Deny ESCALATE messages from a client
  allow-propagate      Allow PROPAGATE messages from a client
  blacklist-propagate  Deny PROPAGATE messages from a client
  allow-skill          Remove a skill from a client's blacklist
  blacklist-skill      Blacklist a skill for a client
  allow-intent         Remove an intent from a client's blacklist
  blacklist-intent     Blacklist an intent for a client
  make-admin           Grant admin flag to a client
  revoke-admin         Revoke admin flag from a client
  set-metadata         Set arbitrary metadata on a client
  migrate-db           Migrate the database to a different backend
  policy               Inspect the policy admission chain
  derive-psk           Derive a Noise pre-shared key for a constrained client
  reset-noise-pin      Clear a client's pinned Noise static key
  allow-broadcast      Grant broadcast capability to a client
  blacklist-broadcast  Revoke broadcast capability from a client
```

> `NODE_ID` (and `MSG_TYPE` / `SKILL_ID` / `INTENT_ID`) are **positional** arguments, not options. `NODE_ID` can be the numeric ID or the access key of the client. If you omit it and there are two or more clients, the command shows a list and asks for one. With one client, it selects that client without a question. With no client, it prints `No clients found!`.
>
> A deleted client keeps its row, so it counts as a client here. When only a deleted client is left, a command without `NODE_ID` selects that row and reports success, but no device gets the grant.

### print-config

```
Usage: hivemind-core print-config
```

Prints the effective server configuration loaded from `~/.config/hivemind-core/server.json`.

### listen

```
Usage: hivemind-core listen
```

`listen` takes no options. Configuration comes from `~/.config/hivemind-core/server.json`, and a few settings can also come from [environment variables](config.md#environment-variables). In hivemind-core 5.4.16a1 and later, `listen` writes this file with the default values when it does not exist, and never changes an existing file. Edit that file (see the [Configuration Reference](config.md)) to change ports, database backend, agent/binary protocols, and the policy chain.

### set-bind-host

```
Usage: hivemind-core set-bind-host [OPTIONS] HOST

Options:
  --force  Skip the check that this machine can bind the address
```

Saves the bind address of the enabled WebSocket and HTTP listeners in `server.json`. `HOST` is
an IPv4 or IPv6 address, such as `127.0.0.1` or `::1`. Ports and the other settings do not
change, but the command removes the comments from the file, with a warning. Restart
hivemind-core to apply it.

### add-client

```
Usage: hivemind-core add-client [OPTIONS]

Options:
  --name TEXT        Friendly name for the client
  --access-key TEXT  Custom access key (generated if omitted)
  --password TEXT    Custom password (generated if omitted)
  --admin BOOLEAN    Grant admin powers to the client (default: false)
  --metadata TEXT    Client metadata as a JSON object
  --allow-weak-password  Skip the password-strength check (not recommended)
  --allow <type>     Message type that the client may send (repeatable)
```

The node ID is auto-assigned; there is no `--node-id` option.

Passing `--access-key` with a key that already belongs to another client is a hard error — the
command refuses to overwrite the existing client's password/admin flag and names the conflicting
Node ID and friendly name instead. Use `rename-client`, `allow-msg`, or `delete-client` on the
existing client, or omit `--access-key` to generate a fresh one.

There is no crypto-key. The access key admits the client, and the password derives the v3 Noise
PSK (see `derive-psk`) — the Noise handshake is the sole key exchange.

A weak, guessable `--password` is refused unless you pass `--allow-weak-password`. That option
skips only this check. The server checks the password again when the client connects, unless
[`runtime_password_strength_check`](config.md#min_password_bits-runtime_password_strength_check)
is `false`.

!!! warning "A new client is fail-closed until you allow a message type"
    A freshly added client has an **empty `allowed_types` whitelist**. It is **DENIED on every message to the agent**: `BUS` messages, the utterance in a `QUERY` or `CASCADE`, and binary payloads. It can still connect, and send `PROPAGATE` and `ESCALATE` frames. Allow the exact types that the client sends. For a voice or text client, grant both names of the utterance type:

    ```
    hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <NODE_ID>
    ```

    You can also grant types at creation: `add-client --allow recognizer_loop:utterance`.

    Admin clients are still subject to the `allowed_types` whitelist. Admin status permits
    `BROADCAST`, and the session id that an admin declares reaches the agent unchanged.

### list-clients

Lists all registered clients with their node IDs, names, access keys and passwords. The
passwords are in clear text. A narrow terminal cuts long values: `export-clients` gives them in
full. A deleted client stays in the list with its ID and the access key `revoked`.
For the grants of a client, see `policy test`.

### export-clients

```
Usage: hivemind-core export-clients [OPTIONS]

Options:
  --path TEXT  Output CSV file, or a directory that gets hivemind_clients.csv
```

Without `--path`, the CSV goes to standard output. It contains the passwords.

### delete-client

```
Usage: hivemind-core delete-client [NODE_ID]

Options:
  --yes  Skip the confirmation prompt (for scripting)
```

`NODE_ID` is a positional argument; omit it to pick from a prompt. Deleting a client
revokes its credentials, so the command confirms interactively unless `--yes`
is passed.

The command does not disconnect a connected client at once. hivemind-core can accept its messages
for up to 5 seconds more, and closes the connection at the first message after that time.

hivemind-core 5.4.17a1 and later also checks each connected client that has sent its `HELLO`, every
`revoke_check_interval` seconds (a key of `server.json`, default `30`). This check closes a client
that sends nothing, on every transport. Until then, the client still receives relayed messages. With
the value `0` there is no such check.

To disconnect the client at once, restart hivemind-core.

### allow-msg / blacklist-msg

```
Usage: hivemind-core allow-msg MSG_TYPE [MSG_TYPE...] [NODE_ID]
Usage: hivemind-core blacklist-msg MSG_TYPE [NODE_ID]
```

`MSG_TYPE` and `NODE_ID` are positional arguments. `allow-msg` accepts several types in one
call. With two or more arguments, the last one must be a known client, or nothing is granted.
Omit `NODE_ID` only with a single type.

The list controls only what a client *sends*. A client receives `speak` and other replies with
no grant.

### allow-escalate / blacklist-escalate

```
Usage: hivemind-core allow-escalate [NODE_ID]
Usage: hivemind-core blacklist-escalate [NODE_ID]
```

`NODE_ID` is a positional argument; omit it to pick from a prompt. Toggles whether the client may send `ESCALATE` and `QUERY` messages (the `can_escalate` flag, on by default). The server disconnects a client that sends one without the flag.

### allow-propagate / blacklist-propagate

```
Usage: hivemind-core allow-propagate [NODE_ID]
Usage: hivemind-core blacklist-propagate [NODE_ID]
```

`NODE_ID` is a positional argument; omit it to pick from a prompt. Toggles whether the client may send `PROPAGATE` and `CASCADE` messages (the `can_propagate` flag, on by default). `ping` travels in a `PROPAGATE`, so it needs the flag too. The server disconnects a client that sends one without the flag.

### rename-client

```
Usage: hivemind-core rename-client [OPTIONS] [NODE_ID]

Options:
  --name TEXT  The new friendly name for the client  [required]
```

`NODE_ID` is a positional argument; omit it to pick from a prompt. `--name` is required —
omitting it fails with "Missing option '--name'" rather than leaving the name unchanged.

### blacklist-skill / allow-skill

```
Usage: hivemind-core blacklist-skill SKILL_ID [NODE_ID]
Usage: hivemind-core allow-skill SKILL_ID [NODE_ID]
```

`SKILL_ID` and `NODE_ID` are positional arguments. These are OVOS-policy-specific and require `OVOSAgentPolicy` from [hivemind-ovos-agent-plugin](https://github.com/JarbasHiveMind/hivemind-ovos-agent-plugin) in the `policy.chain` of the server (module `hivemind-ovos-agent-policy`, which the default chain contains).

### blacklist-intent / allow-intent

```
Usage: hivemind-core blacklist-intent INTENT_ID [NODE_ID]
Usage: hivemind-core allow-intent INTENT_ID [NODE_ID]
```

`INTENT_ID` and `NODE_ID` are positional arguments. `INTENT_ID` is `<skill_id>:<intent_name>`. A name without the skill id matches no intent, and the command gives no error. These commands are OVOS-policy-specific and require `OVOSAgentPolicy` in the `policy.chain` of the server, as for the skill commands.

### make-admin / revoke-admin

```
Usage: hivemind-core make-admin [NODE_ID]
Usage: hivemind-core revoke-admin [NODE_ID]
```

`NODE_ID` is a positional argument; omit it to pick from a prompt.

### set-metadata

```
Usage: hivemind-core set-metadata [OPTIONS] [NODE_ID]

Options:
  --metadata TEXT  Metadata to merge, as a JSON object
  --key TEXT       Metadata key to set (requires --value)
  --value TEXT     Value for --key (parsed as JSON when possible)
  --unset TEXT     Remove a metadata key
```

`NODE_ID` is positional; omit it to pick from a prompt. Pass at least one of `--metadata`, `--key`/`--value`, or `--unset`. Metadata is read by policy plugins (e.g. `OVOSAgentPolicy`) to make per-client decisions.

### migrate-db

```
Usage: hivemind-core migrate-db [OPTIONS]

Options:
  --from MODULE  Source database backend module (default: hivemind-json-db-plugin)
  --to MODULE    Target database backend module (default: hivemind-sqlite-db-plugin)
  --replace      Let the source win: overwrite each client of the target that
                 has an id of the source
```

`--from` and `--to` take full plugin module names (e.g. `hivemind-json-db-plugin`, `hivemind-sqlite-db-plugin`, `hivemind-redis-db-plugin`).

The command ignores the `database` block of `server.json`: it always uses the name `clients`,
the subfolder `hivemind-core` and the default Redis address. It also does not change
`database.module`, so set that yourself afterwards.

The target can already hold clients, for example from an earlier run. Without `--replace`, such
a client keeps the values of the target, and the command names the fields that differ. The
command copies nothing and names the ids in two cases that `--replace` can solve:

- The target holds another access key under an id of the source.
- The target holds an access key of the source under another id.

Repeat the command with `--replace` to let the source win. `--replace` overwrites every client of
the target that has an id of the source, with all its fields: the password, the allowed message
types, the flags and the metadata. A change that you made only in the target is lost, and a
permission that you removed there can come back.

`--replace` also revokes a client of the target that holds an access key of the source under
another id. A deleted client counts as a different client, so `--replace` can bring back the
access key of a client that you deleted in the target.

The command also copies nothing when the source holds one access key under two ids, and `--replace`
does not change that. `delete-client` and `add-client` work on the database that `server.json` names.
While that is the source, revoke both ids with one `delete-client` call, then add the client again
with `add-client --access-key`.

### policy

```
Usage: hivemind-core policy COMMAND [ARGS]...

Commands:
  list  Print the loaded policy chain
  test  Dry-run a message through the chain
```

```
Usage: hivemind-core policy list
Usage: hivemind-core policy test API_KEY MSG_TYPE
```

`policy list` prints the two built-in policies (`MessageTypeACLPolicy`, then `DefaultSessionPolicy`), always first and non-removable, followed by the plugins configured in `policy.chain`. `policy test` looks up the client by `API_KEY` and runs a fake message of `MSG_TYPE` through the full chain, printing the verdict.

### derive-psk

```
Usage: hivemind-core derive-psk [OPTIONS]

Options:
  --password TEXT  Password to derive the key from (required)
  --node-id TEXT   This server's node ID, used to salt the derivation (required)
```

Derives the 32-byte v3 Noise pre-shared key for a microcontroller client that cannot run
argon2id. The client still does the full Noise handshake, with this key in place of the
password.

The node ID of the server is its RSA public key, the full PEM string in `public_key` of the
[identity file](../concepts/security.md#identity-file) that the server reads. That file is
`~/.config/hivemind/hivemind-core/_identity.json`, or the shared
`~/.config/hivemind/_identity.json` when the server has only the shared file.

Start hivemind-core one time first, because the first start creates the key. Use the files of the user
that runs it.

Any other node ID gives a wrong key and no error. Do not copy the text from the JSON file, which
shows each line break as `\n`. Use the command in
[Provisioned PSK](../satellites/microcontrollers.md#provisioned-psk).

### reset-noise-pin

```
Usage: hivemind-core reset-noise-pin [NODE_ID]
```

Clears the trust-on-first-use pinned Noise static key for one client, so it can re-pair
after a reinstall or reflash. `NODE_ID` is positional; omit it to pick from a prompt.

The command [keeps the pinned RSA key](https://github.com/JarbasHiveMind/HiveMind-core/issues/479). If the
reinstalled client sends `INTERCOM` to hivemind-core, also run
`hivemind-core set-metadata <NODE_ID> --unset intercom_pubkey`, then restart hivemind-core.

Then wait one minute and restart the satellite or bridge. After too many failed handshakes,
a client [stops and does not try again](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/413).
A restart before the minute ends can fail, because the
[limit of failed handshakes](config.md#handshake_failures_per_key-handshake_failures_per_ip-handshake_failure_window)
is still active.

### allow-broadcast / blacklist-broadcast

```
Usage: hivemind-core allow-broadcast [NODE_ID]
Usage: hivemind-core blacklist-broadcast [NODE_ID]
```

Grants or revokes the `can_broadcast` flag for a client. The flag is on by default, so
`allow-broadcast` is necessary only after `blacklist-broadcast`. The client must also be an
admin (`make-admin`).

---

## hivemind-client

Where `hivemind-core` runs the server, `hivemind-client` runs on the *satellite* side —
storing its identity, opening an interactive terminal to the hive, and firing individual
messages by hand for testing. The one you'll use constantly is `set-identity`; the rest
are for poking at a live hive.

```
Usage: hivemind-client [OPTIONS] COMMAND [ARGS]...

Options:
  --app TEXT  application name: use the identity in ~/.config/hivemind/<app>/
  --shared    use the shared ~/.config/hivemind/_identity.json, and create it
              if it does not exist
  --help      Show this message and exit.

Commands:
  set-identity       Write connection credentials to the identity file
  terminal           Interactive CLI: inject utterances and print speech
  test-identity      Test connection using the identity file
  reset-pgp          Recreate the RSA key pair for inter-node communication
  send-mycroft       Send a raw OVOS message to hivemind-core
  escalate           Send an OVOS message wrapped in ESCALATE
  propagate          Send an OVOS message wrapped in PROPAGATE
  ping               Flood-ping the mesh and print the responding topology
  forget-server      Drop the pinned Noise key of a master server
```

`--app` and `--shared` go **before** the command. Use the name that the application reads:
`voice-sat`, `voice-relay`, `mic-satellite`, `hivemind-cli`, or the `app_name` of your own
program. Every command that reads the identity needs the same option. With neither option, a
command reads the shared file if it exists and never creates it. When there is no shared file,
`set-identity` and `reset-pgp` stop with an error. In hivemind-bus-client 1.3.26a1 or later, the
other commands then use the identity of the application `hivemind-client`.

The `terminal`, `send-mycroft`, `escalate`, `propagate` and `ping` commands pin the key of the
server in the identity file at the first connection. In a release older than 1.3.26a1, they stop
with `refusing to pin a server key in the shared ...` when all these conditions are true:

- There is no shared file.
- You give the credentials with `--key`, `--password` and `--host`.
- You give neither `--app NAME` nor `--shared`.

In hivemind-bus-client 1.3.26a1 or later, these commands and `test-identity` print the reason and
stop with exit code 1 when the server refuses the client. A reason such as `invalid message` can
have another cause than the credentials: another application can use the same access key. The server
accepts only the application that used the key first. Give each application its own access key, or
see [reset-noise-pin](#reset-noise-pin).

### set-identity

```
Usage: hivemind-client --app NAME set-identity [OPTIONS]

Options:
  --key TEXT       Access key
  --password TEXT  Password
  --host TEXT      Server host (ws:// is added when there is no scheme)
  --port INTEGER   Server port (default: 5678)
  --siteid TEXT    Site identifier for context routing
```

Writes `~/.config/hivemind/NAME/_identity.json`. With `--shared` in place of `--app NAME`, it
writes the shared `~/.config/hivemind/_identity.json`. With neither option, it changes an
existing shared file, and stops with an error when there is none. An option that you do not
give keeps its stored value. See
[Identity file](../concepts/security.md#identity-file).

In hivemind-bus-client 1.3.20a1 and later, an application that reads the shared file keeps its
values when this command makes its own file: the access key, the password, the server address,
the pinned keys and the Noise key. A different `--key` keeps none of them. If the shared file has
an access key and no Noise key yet, the command stops with an error and changes nothing. Connect
one time first, or give the application its own access key, with `--key`, `--password` and `--host`.

### test-identity

```
Usage: hivemind-client test-identity [OPTIONS]

Options:
  --timeout FLOAT  Approximate seconds to wait for a connection (default: 30.0)
```

Connects using the saved identity file and reports success or failure. It tests the shared
file, unless you name an application: `hivemind-client --app voice-sat test-identity`. It is the quickest way
to confirm credentials still work after a server-side change. In hivemind-bus-client
1.3.26a1 or later, it also reports a refused Noise key, for example after a reinstall of the
satellite. An older release can
[report success](https://github.com/JarbasHiveMind/hivemind-websocket-client/issues/376) in that
case, so look in the server log for `contradicts the pinned key`.

### forget-server

```
Usage: hivemind-client --app NAME forget-server [OPTIONS]

Options:
  --host TEXT        Server host (default: from the identity file)
  --port INTEGER     Server port (default: from the identity file)
  --pinned-key TEXT  Drop the pin with this key that is stored under a server node_id,
                     not under host:port
```

Drops the pinned Noise static key for a master server. Reinstalling the master or
restoring it from a backup can give it a new key, so the satellite stops connecting until its
old pin is cleared with this command. Restart the satellite after it.

The HTTP client stores its pin under the `node_id` of the server. The command also drops that pin
when it has the same key as the `host:port` pin. Otherwise it prints the remaining pins, each with
the `--pinned-key` option that drops it. Do not use `--pinned-key` with `--host` or `--port`.

### terminal

```
Usage: hivemind-client terminal [OPTIONS]

Options:
  --key TEXT       HiveMind access key (default: from identity file)
  --password TEXT  HiveMind password (default: from identity file)
  --host TEXT      HiveMind host (default: from identity file)
  --port INTEGER   HiveMind port (default: from identity file, else 5678)
  --siteid TEXT    Site identifier
```

Interactive CLI: type utterances to inject and hivemind-core's speech is printed back. It
sends `recognizer_loop:utterance`, so the client needs a grant for that type.

### send-mycroft

```
Usage: hivemind-client send-mycroft [OPTIONS]

Options:
  --msg TEXT       OVOS message type (required)
  --payload TEXT   OVOS message data as JSON (required, '{}' for no data)
  --key TEXT       Access key
  --password TEXT  Password
  --host TEXT      Server host
  --port INTEGER   Port (default: from identity file, else 5678)
  --siteid TEXT    Site identifier
```

### escalate

```
Usage: hivemind-client escalate [OPTIONS]

Options:
  --msg TEXT       OVOS message type to inject (required)
  --payload TEXT   OVOS message data as JSON (required, '{}' for no data)
  --key TEXT       Access key (default: from identity file)
  --password TEXT  Password (default: from identity file)
  --host TEXT      Server host (default: from identity file)
  --port INTEGER   Port (default: from identity file, else 5678)
  --siteid TEXT    Target site of the message (default: from identity file)
```

Wraps the OVOS message built from `--msg`/`--payload` in an `ESCALATE` envelope and emits it. Requires the client to be allowed to send `ESCALATE` (see `hivemind-core allow-escalate`). A node gives the message to its agent only when its own `site_id` equals `--siteid`.

### propagate

```
Usage: hivemind-client propagate [OPTIONS]

Options:
  --msg TEXT       OVOS message type to inject (required)
  --payload TEXT   OVOS message data as JSON (required, '{}' for no data)
  --key TEXT       Access key (default: from identity file)
  --password TEXT  Password (default: from identity file)
  --host TEXT      Server host (default: from identity file)
  --port INTEGER   Port (default: from identity file, else 5678)
  --siteid TEXT    Target site of the message (default: from identity file)
```

Wraps the OVOS message built from `--msg`/`--payload` in a `PROPAGATE` envelope and emits it. Requires the client to be allowed to send `PROPAGATE` (see `hivemind-core allow-propagate`). A node gives the message to its agent only when its own `site_id` equals `--siteid`.

### ping

```
Usage: hivemind-client ping [OPTIONS]

Options:
  --key TEXT       HiveMind access key (default: from identity file)
  --password TEXT  HiveMind password (default: from identity file)
  --host TEXT      HiveMind host (default: from identity file)
  --port INTEGER   HiveMind port (default: from identity file, else 5678)
  --siteid TEXT    Site identifier
  --timeout FLOAT  Seconds to collect responses (default: 5.0)
  --json           Output raw JSON topology
```

Flood-pings the mesh and prints the peers that respond. The client needs `can_propagate`.

### reset-pgp

```
Usage: hivemind-client --app NAME reset-pgp
```

Recreates the RSA key pair of the application, which signs and decrypts `INTERCOM` messages.
It does not change the Noise key. The server keeps the old RSA key pinned for the access key of
this client, so hivemind-core
[drops each `INTERCOM`](https://github.com/JarbasHiveMind/HiveMind-core/issues/479) that the
client then sends to it.

To correct this, restart the satellite first, so that it uses the new key. Then remove the old pin on
the server with `hivemind-core set-metadata <NODE_ID> --unset intercom_pubkey`, and restart
hivemind-core. The server pins the RSA key that the client sends at its next connection. If
hivemind-core restarts before the satellite, it can pin the old key again.

An application can have no identity file of its own and read the shared file. In
hivemind-bus-client 1.3.20a1 and later, `reset-pgp` with `--app` then makes its file with the new
RSA key and the values of the shared file, the access key and the Noise key included. If the shared
file has an access key and no Noise key yet, the command stops with an error. Connect one time
first. In an older release, that file holds only the new key, so use `--shared` in place of
`--app NAME`.

---

## hivemind-presence

Discovery commands from the `hivemind-presence` package. The default transport, mDNS/Zeroconf,
needs the `zeroconf` package, which `hivemind-presence` does not install:

```bash
pip install --pre hivemind-presence zeroconf
```

Without `zeroconf`, and with UPnP off, `announce` advertises nothing and `scan` finds nothing.
In hivemind-presence 0.0.8a1 and later, each command logs a warning that names `zeroconf`. Older
releases give no warning. Both commands run until you press Ctrl+C. See
[Auto Discovery](../concepts/discovery.md).

```
Usage: hivemind-presence [OPTIONS] COMMAND [ARGS]...

Commands:
  announce  Advertise node in the local network
  scan      scan for hivemind nodes in the local network
```

### announce

```
Options:
  --port INTEGER       HiveMind port number (default: 5678)
  --name TEXT          friendly device name (default: HiveMind-Node)
  --service-type TEXT  HiveMind service type (default: HiveMind-websocket)
  --zeroconf BOOLEAN   advertise via zeroconf (default: True)
  --upnp BOOLEAN       advertise via UPNP (default: False)
  --ssl BOOLEAN        report ssl support (default: False)
```

### scan

```
Options:
  --zeroconf BOOLEAN   scan via zeroconf (default: True)
  --upnp BOOLEAN       scan via UPNP (default: False)
  --service-type TEXT  HiveMind service type (default: HiveMind-websocket)
```

---

**Next:** [Configuration Reference](config.md) · [Plugin Architecture](../concepts/plugins.md)

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/scripts.py) — every `hivemind-core` subcommand, its arguments, and the empty-`allowed_types` warning
- [`hivemind_bus_client/scripts.py`](https://github.com/JarbasHiveMind/hivemind-websocket-client/blob/HEAD/hivemind_bus_client/scripts.py) — every `hivemind-client` subcommand and flag
- [`hivemind_presence/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-presence/blob/HEAD/hivemind_presence/scripts.py) — the `hivemind-presence` `announce` / `scan` commands
