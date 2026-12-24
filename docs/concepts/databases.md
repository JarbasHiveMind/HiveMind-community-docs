# Database Backends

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

**SQLite** is the default for new installations. It is transactional and requires no additional infrastructure, just the Python standard library. Run `add-client` one command at a time. Two that run together can take the same node ID, and one client then overwrites the other.

**JSON** is kept for installations that already have a `clients.json` file. It is human-readable and easy to inspect or back up manually. Each commit takes a file lock, merges its changes and rewrites the whole file, so it is slower than SQLite.

**Redis** is appropriate when you need to share client state across multiple `hivemind-core` processes (multi-instance deployments) or when you want high-throughput credential lookups. hivemind-core does not install the Redis plugin. Install it first:

```bash
pip install --pre hivemind-redis-database
```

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

The command does not change `server.json`. After the migration, set `database.module` to `hivemind-sqlite-db-plugin` and restart hivemind-core.

`migrate-db` ignores the `database` block, so it uses none of your settings there, for example a custom name, host, password or encryption key. Redis works as a source or target only at `127.0.0.1:6379` without a password. Do not remove the password from a Redis that other machines can reach: add the clients again with `add-client`.

When the target already holds a different client with the same id, the command copies nothing and names the ids. To replace those clients, repeat the command with `--replace`. A deleted client in the target counts as a different client. With `--replace`, the access key that you deleted can work again.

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

- SQLite uses SQLCipher AES-256. It needs the `libsqlcipher` system library and `pip install --pre "hivemind-sqlite-database[cipher]"`. Without them, every command stops with an `ImportError`.
- JSON uses `EncryptedJsonStorageXDG`. The password must be exactly 16 characters. The encrypted store is a separate file, `clients.ejson`. An existing `clients.json` is not read, and it stays on disk in clear text.

**Redis**: Set a password with `requirepass`, in `redis.conf` or on the command line of Redis. Put the same one in the `password` key of the config sub-block. A password from `CONFIG SET` is lost when Redis restarts. [Redis backend](../server/docker.md#redis-backend) has an example for Docker. Bind Redis to `127.0.0.1` or a trusted interface; do not expose it to the internet.

??? note "Advanced: full Redis connection and TLS keys"
    The Redis plugin's config sub-block accepts more than just `password`:

    | Key | Purpose |
    |---|---|
    | `username` | Redis ACL username (default `"default"`) |
    | `password` | Redis auth password |
    | `use_ssl` | Enable TLS to Redis |
    | `ssl_certfile` | Client certificate path |
    | `ssl_keyfile` | Client private key path |
    | `ssl_ca_certs` | CA bundle path |
    | `ssl_cert_reqs` | `"required"` / `"optional"` / `"none"` (default `"required"`) |
    | `ssl_check_hostname` | Verify the server hostname (default `True`) |

    Use TLS in untrusted network environments.

**All backends**: Store backup files encrypted.

---

## Source

Validated against the HiveMind source:

- [`hivemind_core/config.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/config.py) — `_default_database()` SQLite/JSON auto-selection
- [`hivemind_core/scripts.py`](https://github.com/JarbasHiveMind/HiveMind-core/blob/HEAD/hivemind_core/scripts.py) — `migrate-db` and its defaults
- [`hivemind_sqlite_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-sqlite-database/blob/HEAD/hivemind_sqlite_database/__init__.py) — SQLCipher AES-256 encryption via `password`
- [`hivemind_redis_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-redis-database/blob/HEAD/hivemind_redis_database/__init__.py) — `username` and the full `ssl_*` connection keys
- [`hivemind_json_database/__init__.py`](https://github.com/JarbasHiveMind/hivemind-json-db-plugin/blob/HEAD/hivemind_json_database/__init__.py) — `EncryptedJsonStorageXDG` when `password` is set
