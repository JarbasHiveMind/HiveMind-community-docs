# Database Backends

<!-- agent-hint
covers: client database backends of hivemind-core, how to select one, migrate-db, encryption at rest, Redis keys
source: JarbasHiveMind/HiveMind-core:hivemind_core/config.py, JarbasHiveMind/HiveMind-core:hivemind_core/database.py, JarbasHiveMind/HiveMind-core:hivemind_core/scripts.py, JarbasHiveMind/hivemind-sqlite-database:hivemind_sqlite_database/__init__.py, JarbasHiveMind/hivemind-json-db-plugin:hivemind_json_database/__init__.py, JarbasHiveMind/hivemind-redis-database:hivemind_redis_database/__init__.py
generated: no
verify: mkdocs build --strict
see: ../reference/config.md
-->

Somewhere, hivemind-core has to remember the guest list: which devices are allowed to
knock, what key each one holds, and what each is permitted to say once inside. For a
home setup that's a single file sitting quietly on disk — nothing to install, nothing to
run. Scale up to several servers sharing one guest list and that file becomes a shared
Redis instead. Same information either way; only *where it lives* changes, and swapping
that out never touches the rest of your setup.

!!! abstract "In a nutshell"
    - Three places to keep the guest list: **SQLite** (the default — a transactional file, nothing extra to run), **JSON** (the same idea but human-readable, and slower, because each commit rewrites the whole file), and **Redis** (a shared store for when several servers need one list).
    - You pick the backend in the `database` block of `~/.config/hivemind-core/server.json` — never a command-line flag. `listen` and every client command read that same file, so they agree on where the list lives. `migrate-db` is the exception: it ignores the `database` block.
    - Move an existing JSON list to SQLite with `migrate-db`, and lock either file backend at rest with a `password` key.

Three backends, and honestly most people never leave the first. Here they are side by side
— read the "Best for" column and you'll know which one is you:

| Backend | Module (package) | Default location | Best for |
|---|---|---|---|
| **SQLite** | `hivemind-sqlite-db-plugin` (`hivemind-sqlite-database`) | XDG data dir, e.g. `~/.local/share/hivemind-core/clients.db` | New installations (default) |
| **JSON** | `hivemind-json-db-plugin` | XDG data dir, e.g. `~/.local/share/hivemind-core/clients.json` | Existing installs; manual inspection |
| **Redis** | `hivemind-redis-db-plugin` (`hivemind-redis-database`) | `127.0.0.1:6379` | Distributed or multi-instance deployments |

---

## Choosing a backend

**SQLite** is the default for new installations. It is transactional and requires no additional infrastructure, just the Python standard library.

**JSON** is kept for installations that already have a `clients.json` file. It is human-readable and easy to inspect or back up manually. Each commit takes a file lock, merges its changes and rewrites the whole file, so it is slower than SQLite.

**Redis** is appropriate when you need to share client state across multiple `hivemind-core` processes (multi-instance deployments) or when you want high-throughput credential lookups. hivemind-core does not install the Redis plugin. Use Redis 7.2 or later: `hivemind-redis-database` 0.2.0a1 or later needs redis-py 8.2.0 or later, which does not support older servers. Install the plugin first:

```bash
pip install --pre hivemind-redis-database
```

On each backend, run `add-client` one command at a time. Two commands that run together can take the same node ID. One client then overwrites the other ([HiveMind-core#441](https://github.com/JarbasHiveMind/HiveMind-core/issues/441)). This also applies to two servers that share one Redis.

??? note "Advanced: how the default backend is actually chosen"
    When no `database` block is configured, `_default_database()` in `HiveMind-core/hivemind_core/config.py` decides:

    - A **brand-new install** defaults to **SQLite** (`clients.db`).
    - **But** if a legacy `clients.json` exists and there is no `clients.db` yet, it auto-keeps the **JSON** backend — so upgrading an older deployment never silently strands existing credentials.

    Relatedly, `migrate-db` defaults to `--from hivemind-json-db-plugin --to hivemind-sqlite-db-plugin`, matching the most common upgrade path.

---

## Migrating between backends

`migrate-db` takes the full plugin module names for source and target. `--from` defaults to the JSON backend; `--to` defaults to SQLite. There is no auto-detection.

```bash
hivemind-core migrate-db \
  --from hivemind-json-db-plugin \
  --to hivemind-sqlite-db-plugin
```

Records are copied with their full credentials and metadata. The source database is left untouched. Clients that only the target holds stay there.

The target can hold a client with the same id and access key as a source client. The command then keeps the target record and prints the names of the fields that differ. To copy the source record over it, use `--replace`.

The command does not change `server.json`. After the migration, set `database.module` to `hivemind-sqlite-db-plugin` and restart hivemind-core.

`migrate-db` ignores the `database` block, so it uses none of your settings there, for example a custom name, host, password or encryption key. Redis works as a source or target only at `127.0.0.1:6379` without a password. Do not remove the password from a Redis that other machines can reach: add the clients again with `add-client`.

When the target already holds a different client with the same id, the command copies nothing and names the ids. To replace those clients, repeat the command with `--replace`. This overwrites every client of the target that has an id of the source, with all its fields: the password, the allowed message types, the flags and the metadata. A permission that you removed in the target can come back. A deleted client in the target counts as a different client. With `--replace`, the access key that you deleted can work again.

The command also copies nothing when the target holds a source access key under another id. With `--replace`, it revokes the client that holds the key under the other id, as `delete-client` does. That client loses its name, password and permissions in the target.

---

## Selecting a backend

Whichever you pick, you point at it the same way — and it's a config edit, never a flag
(`hivemind-core listen` takes no arguments). Name the backend in the `database` block of
`~/.config/hivemind-core/server.json`, with a matching sub-block for its connection
details. Redis, for instance:

```json
{
  "database": {
    "module": "hivemind-redis-db-plugin",
    "hivemind-redis-db-plugin": {
      "host": "127.0.0.1",
      "port": 6379,
      "password": "<redis password>",
      "username": null,
      "db": 0
    }
  }
}
```

Set `module` to the desired plugin (`hivemind-sqlite-db-plugin`, `hivemind-json-db-plugin`, or `hivemind-redis-db-plugin`) and provide a same-named sub-block with that backend's connection settings. The same configuration is read by `listen` and by every client-management command (`add-client`, `allow-msg`, …), so they operate on the same database. `migrate-db` does not read it.

---

## Security notes

**SQLite and JSON**: The database file lives on disk. Restrict file permissions to the user running `hivemind-core`. Back up and encrypt backup copies. **Both file backends support encryption at rest** by setting a `password` key in their config sub-block:

- SQLite uses SQLCipher AES-256. Install the extra with `pip install --pre "hivemind-sqlite-database[cipher]"`. The `sqlcipher3` wheel holds its own SQLCipher on x86_64 and aarch64 Linux, macOS and Windows, so those need no system library. On a platform with no wheel, for example 32-bit ARM Linux, pip builds `sqlcipher3` from source. Without `sqlcipher3`, each command that opens the database stops with an `ImportError`.
- JSON uses `EncryptedJsonStorageXDG`. The password must be exactly 16 characters. The encrypted store is a separate file, `clients.ejson`. An existing `clients.json` is not read, and it stays on disk in clear text. With `hivemind-json-db-plugin` 0.0.8a1 or later, a damaged store or a wrong password gives the error `cannot read the client store`, and the file does not change.

Set the password before the first start of hivemind-core and before the first client command. At that time, `server.json` does not exist, so create it with the `database` block. A password does not encrypt a store that exists:

- SQLite cannot open an unencrypted `clients.db` with a password. The server does not start, and each client command fails. hivemind-core makes this file when it first opens the database.
- JSON starts with an empty `clients.ejson`, so hivemind-core refuses each client.

To encrypt an installation that has clients:

1. Stop hivemind-core.
2. Run `hivemind-core export-clients --path clients.csv`. The file holds the name, admin flag, access key and password of each client.
3. Move the old store out of the data directory: `clients.db` with its `-wal` and `-shm` files, or `clients.json`. The old store also holds the permissions and metadata.
4. In `server.json`, set `password` in the sub-block of the backend that `database.module` names. If the file has no `database` block, add one.
5. Add each client again with `hivemind-core add-client --name <name> --access-key <key> --password <password> --admin <True|False> --allow <type>`. Repeat `--allow` for each message type. Skip each row with the access key `revoked`, which is a deleted client. If the command refuses a weak password, add `--allow-weak-password`.
6. Set the other permissions and the metadata again with the [client commands](../reference/cli.md#hivemind-core).
7. Delete `clients.csv` and the old store. Both hold the passwords in clear text.

**Redis**: Set a password with `requirepass`, in `redis.conf` or on the command line of Redis. Put the same one in the `password` key of the config sub-block. A password from `CONFIG SET` is lost when Redis restarts. [Redis backend](../server/docker.md#redis-backend) has an example for Docker. Bind Redis to `127.0.0.1` or a trusted interface; do not expose it to the internet.

??? note "Advanced: full Redis connection and TLS keys"
    The Redis plugin's config sub-block accepts more than just `password`:

    | Key | Purpose |
    |---|---|
    | `host`, `port` | Address of the Redis server (default `127.0.0.1` and `6379`) |
    | `db` | Database number on a single Redis server (default `0`) |
    | `username` | Redis ACL username (default `"default"`) |
    | `password` | Redis auth password |
    | `use_ssl` | Enable TLS to Redis |
    | `ssl_certfile` | Client certificate path |
    | `ssl_keyfile` | Client private key path |
    | `ssl_ca_certs` | CA bundle path |
    | `ssl_cert_reqs` | `"required"` / `"optional"` / `"none"` (default `"required"`) |
    | `ssl_check_hostname` | Verify the server hostname (default `True`) |
    | `cluster_nodes` | List of `{"host": ..., "port": ...}` entries. It selects Redis Cluster mode |
    | `cluster_hash_tag` | Fixed hash tag for Redis Cluster. It keeps multi-key writes in one transaction and indexed search on |
    | `index_prefix` | Prefix of each key (default `"client"`). Give each separate deployment on one Redis its own prefix |
    | `max_connections` | Size of the connection pool (default `50`) |
    | `retry_attempts`, `retry_delay` | Number of retries (default `3`) and base delay of the backoff in seconds (default `0.1`) |
    | `admission_record_ttl` | Seconds that Redis keeps the lookup record of an access key (default `60`) |
    | `api_key_cache_ttl` | Seconds that a process keeps a looked-up client in memory (default `0`, off). Above `0`, a running server can use the old record for this time after `delete-client` |
    | `api_key_cache_size` | Largest number of entries in that memory cache (default `2048`) |

    Use TLS in untrusted network environments.

**All backends**: Store backup files encrypted.

---

## Related pages

- [`migrate-db` command](../reference/cli.md#migrate-db)
- [`database` config block](../reference/config.md#database)
- [Database plugins](plugins.md#database-plugins)
- [Write a database plugin](../developers/writing-plugins.md#4-database)
- [Scaling and multi-instance](../server/operations.md#scaling-and-multi-instance)

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — `_default_database()` SQLite/JSON auto-selection
- [`hivemind_core/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/scripts.py) — `migrate-db` and its defaults
- [`hivemind_sqlite_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-sqlite-database/blob/HEAD/hivemind_sqlite_database/__init__.py) — SQLCipher AES-256 encryption via `password`
- [`hivemind_redis_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-redis-database/blob/HEAD/hivemind_redis_database/__init__.py) — `username` and the full `ssl_*` connection keys
- [`hivemind_json_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-json-db-plugin/blob/HEAD/hivemind_json_database/__init__.py) — `EncryptedJsonStorageXDG` when `password` is set
