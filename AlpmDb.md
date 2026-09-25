# AlpmDb

Represents one pacman database: the `local` database of installed
packages, or a registered sync database like `core` or `extra`. You never
construct this directly — you get it from `AlpmHandle`:

```php
$localdb = $handle->get_localdb();
$core    = $handle->register_syncdb("core", ALPM_SIG_USE_DEFAULT);
$dbs     = $handle->get_syncdbs(); // AlpmDb[]
```

`(string) $db` returns the database name, same as `$db->name`.

## Properties

All readonly.

| Property    | Type            | Description |
|-------------|-----------------|--------------|
| `name`      | `string`        | Database name (`"local"`, `"core"`, ...) |
| `servers`   | `string[]`      | Server URLs (sync databases only) |
| `grpcache`  | `AlpmGroup[]`   | Package groups defined in this database |
| `pkgcache`  | `AlpmPkg[]`     | Every package in this database |
| `siglevel`  | `int`           | Signature level (bitwise-OR of `ALPM_SIG_*`) |
| `usage`     | `int`           | Usage flags (bitwise-OR of `ALPM_DB_USAGE_*`) |
| `valid`     | `bool`          | Whether the database is valid |

## Methods

### get_pkg()
```php
public function get_pkg(string $name): ?AlpmPkg
```
Looks up a package by exact name in this database. Returns `null` if not
found.

### search()
```php
public function search(array $search): ?array
```
Searches package names/descriptions for all of the given terms (an
implicit AND, same as `pacman -Ss`). Returns `AlpmPkg[]`, empty if there
are no matches.
```php
$results = $core->search(["firefox"]);
```

### read_grp()
```php
public function read_grp(string $group): ?AlpmGroup
```
Looks up a package group by name. Returns `null` if the group doesn't
exist.

### check_pgp_signature()
```php
public function check_pgp_signature(): array
```
Verifies the database's own PGP signature (requires `ALPM_SIG_DATABASE*`
to have been set when registering). Returns:
```
[
  "result" => int,          // 0 on success
  "signatures" => [
    [
      "status" => int,      // ALPM_SIGSTATUS_*
      "validity" => int,    // ALPM_SIGVALIDITY_*
      "fingerprint" => string|null,
      "uid" => string|null,
      "name" => string|null,
      "email" => string|null,
      "created" => int,     // timestamp
      "expires" => int,     // timestamp, 0 if it doesn't expire
    ],
    ...
  ],
]
```

### update()
```php
public function update(bool $force = false): bool
```
Sync-downloads this database (sync databases only — meaningless for
`local`). `$force` re-downloads even if the local copy looks current.
Returns `true` if the database was updated, `false` if it was already
up to date. Throws `AlpmDbException` on a download/write failure —
`getMessage()`/`getCode()` carry libalpm's error text/number.

### add_server() / remove_server()
```php
public function add_server(string $server): bool
public function remove_server(string $server): bool
```
Add/remove a mirror URL this (sync) database downloads from. Returns
success.

## Deprecated getters

Emit an `E_DEPRECATED` notice and will be removed in 1.0 — use the
property instead.

| Method | Use instead |
|---|---|
| `get_name(): string` | `$db->name` |
| `get_servers(): ?array` | `$db->servers` |
| `get_grpcache(): ?array` | `$db->grpcache` |
| `get_pkgcache(): ?array` | `$db->pkgcache` |

## Exceptions

`AlpmDbException` (extends `Exception`) is thrown when the underlying
database pointer is gone (a short fixed message, code `0`) or, from
`update()`, when libalpm's own update fails (libalpm's message/code).
