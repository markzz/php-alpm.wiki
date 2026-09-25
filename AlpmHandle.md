# AlpmHandle

The core object of php-alpm. Everything else — databases, packages,
transactions — comes from an `AlpmHandle`.

```php
$handle = new AlpmHandle("/", "/var/lib/pacman");
```

## Constructor

```php
public function __construct(string $root, string $dbpath)
```

* `$root` — root directory package operations apply to (`/` on a normal
  system)
* `$dbpath` — pacman database directory (`/var/lib/pacman` on a normal
  system)

Throws `AlpmHandleException` if the handle can't be created (e.g. paths
don't exist or aren't accessible).

```php
try {
    $handle = new AlpmHandle("/", "/var/lib/pacman");
} catch (AlpmHandleException $e) {
    // ...
}
```

`(string) $handle` returns a short description of the handle.

## Properties

Unless noted, these are `readonly` — set them through the `add_*`/
`remove_*` methods below, not by assignment.

| Property                       | Type              | Description |
|----------------------------------|-------------------|--------------|
| `architectures`                  | `string[]`        | Allowed architectures |
| `assumeinstalled`                | `AlpmDepend[]`    | Packages assumed to be installed for dependency resolution |
| `cachedirs`                      | `string[]`        | Package cache directories |
| `checkspace`                     | `bool`            | Check disk space before a transaction commits |
| `dbext`                          | `string`          | Database file extension |
| `dbpath`                         | `string`          | Database path (set in constructor) |
| `default_siglevel`               | `int`             | Default signature level for new sync databases |
| `disable_dl_timeout`             | `bool`            | Whether the download timeout is disabled |
| `disable_sandbox_filesystem`     | `bool`            | Whether the filesystem part of the download sandbox is disabled |
| `disable_sandbox_syscalls`       | `bool`            | Whether the syscall part of the download sandbox is disabled |
| `dlcb`                           | `callable\|null`  | **Writable.** Download callback |
| `eventcb`                        | `callable\|null`  | **Writable.** Event callback (see `ALPM_EVENT_*` in [Constants](Constants)) |
| `fetchcb`                        | `callable\|null`  | **Writable.** Fetch callback |
| `gpgdir`                         | `string`          | Directory where GPG files live |
| `hookdirs`                       | `string[]`        | Hook directories |
| `ignoregrps`                     | `string[]`        | Package groups ignored during upgrade |
| `ignorepkgs`                     | `string[]`        | Packages ignored during upgrade |
| `local_file_siglevel`            | `int`             | Signature level for local file operations |
| `lockfile`                       | `string`          | Path of the database lock file |
| `logcb`                          | `callable\|null`  | **Writable.** Log callback (see `ALPM_LOG_*` in [Constants](Constants)) |
| `logfile`                        | `string`          | Log file path |
| `noextracts`                     | `string[]`        | Files never extracted from a package |
| `noupgrades`                     | `string[]`        | Files never upgraded |
| `parallel_downloads`             | `int`             | Number of parallel download streams |
| `progresscb`                     | `callable\|null`  | **Writable.** Progress callback (see `ALPM_PROGRESS_*` in [Constants](Constants)) |
| `questioncb`                     | `callable\|null`  | **Writable.** Question callback (see `ALPM_QUESTION_*` in [Constants](Constants)) |
| `remote_file_siglevel`           | `int`             | Signature level for remote file operations |
| `root`                           | `string`          | Root path (set in constructor) |
| `sandboxuser`                    | `string`          | User privilege-dropped downloads run as |
| `usesyslog`                      | `bool`            | Log to syslog instead of `$logfile` |

`checkspace` also has a dedicated `set_checkspace()` setter — either
works.

## Methods

### add_architecture() / remove_architecture()
```php
public function add_architecture(string $architecture): bool
public function remove_architecture(string $architecture): bool
```
Add/remove an allowed architecture (e.g. `"x86_64"`). Returns whether the
value was added/removed.

### add_assumeinstalled() / remove_assumeinstalled()
```php
public function add_assumeinstalled(string $assumeinstalled): bool
public function remove_assumeinstalled(string $assumeinstalled): bool
```
Add/remove a package (optionally versioned, e.g. `"pkg>=1.0"`) that
dependency resolution should treat as already installed, without it
actually being in the local database. Shows up as `AlpmDepend` objects in
`$assumeinstalled`.

### add_cachedir() / remove_cachedir()
```php
public function add_cachedir(string $cachedir): bool
public function remove_cachedir(string $cachedir): bool
```
A cache directory is where downloaded packages are kept.
```php
$handle->add_cachedir("/path/to/cachedir");
$handle->remove_cachedir("/path/to/cachedir"); // true
$handle->remove_cachedir("/bad/path");         // false
```

### add_hookdir() / remove_hookdir()
```php
public function add_hookdir(string $hookdir): bool
public function remove_hookdir(string $hookdir): bool
```
Add/remove a directory pacman hooks (`*.hook`) are read from.

### add_ignoregrp() / remove_ignoregrp()
```php
public function add_ignoregrp(string $group): bool
public function remove_ignoregrp(string $group): bool
```
An ignored group's packages (e.g. `"gnome"`) are skipped on upgrade.

### add_ignorepkg() / remove_ignorepkg()
```php
public function add_ignorepkg(string $package): bool
public function remove_ignorepkg(string $package): bool
```
An ignored package is skipped on upgrade.

### add_noextract() / remove_noextract()
```php
public function add_noextract(string $filename): bool
public function remove_noextract(string $filename): bool
```
A noextract file pattern is never extracted from a package during
install/upgrade.

### add_noupgrade() / remove_noupgrade()
```php
public function add_noupgrade(string $filename): bool
public function remove_noupgrade(string $filename): bool
```
A noupgrade file pattern is left alone (not overwritten) on upgrade even
if the package ships a new version of it.

### get_localdb()
```php
public function get_localdb(): ?AlpmDb
```
Returns the local database (`$dbpath/local`) as an `AlpmDb`.
```php
$localdb = $handle->get_localdb();
echo $localdb->name; // "local"
```

### get_syncdbs()
```php
public function get_syncdbs(): ?array
```
Returns every sync database registered so far via `register_syncdb()`,
as `AlpmDb[]`.

### register_syncdb()
```php
public function register_syncdb(string $dbname, int $pgp_level): ?AlpmDb
```
Registers a sync database by name, e.g. `"core"`, `"extra"`. `$pgp_level`
is a bitwise-OR of `ALPM_SIG_*` constants — see [Constants](Constants).
Returns `null` if registration fails, which includes registering the same
name twice on one handle — check for `null`, don't rely on a caught
exception.
```php
$core = $handle->register_syncdb("core", ALPM_SIG_USE_DEFAULT);
$again = $handle->register_syncdb("core", ALPM_SIG_USE_DEFAULT); // null
```
To find what sync databases exist on your system:
```sh
$ ls /var/lib/pacman/sync | grep '\.db$' | cut -d. -f1
```

### load_pkg()
```php
public function load_pkg(string $filename, bool $checksig = false): ?AlpmPkg
```
Loads a package straight from a `.pkg.tar.*` file (not from a database).
Throws `AlpmHandleException` if the file can't be loaded. Signature
checking currently always runs with `ALPM_SIG_PACKAGE_OPTIONAL`
internally — **the `$checksig` parameter isn't actually consumed by the
implementation**, so pass only the filename; calling this with a second
argument fails parameter parsing.
```php
$pkg = $handle->load_pkg("/path/to/pkg-1.0-1-x86_64.pkg.tar.zst");
```

### init_transaction()
```php
public function init_transaction(
    bool $nodeps = false,
    bool $force = false,
    bool $nosave = false,
    bool $nodepversion = false,
    bool $cascade = false,
    bool $recurse = false,
    bool $dbonly = false,
    bool $alldeps = false,
    bool $downloadonly = false,
    bool $noscriptlet = false,
    bool $noconflicts = false,
    bool $needed = false,
    bool $allexplicit = false,
    bool $unneeded = false,
    bool $recurseall = false,
    bool $nolock = false
): ?AlpmTransaction
```
Starts a transaction and returns an [AlpmTransaction](AlpmTransaction).
Each boolean sets the correspondingly-named `ALPM_TRANS_FLAG_*` bit (see
[Constants](Constants)) — e.g. `$nodeps` sets `ALPM_TRANS_FLAG_NODEPS`.
`$force` is accepted for parameter-order compatibility but doesn't
currently map to any libalpm flag (it's a no-op). `ALPM_TRANS_FLAG_NOHOOKS`
has no parameter here and can't be set through this method.

Throws `AlpmHandleException` if a transaction can't be started (for
example, one is already in progress, or the database is locked) —
`getMessage()`/`getCode()` carry libalpm's error text/number.
```php
$trans = $handle->init_transaction(nodeps: true);
```

## Deprecated getters/setters

These exist for backward compatibility and just proxy the properties
above — use the property directly instead. They will be removed in 1.0.

| Method | Use instead |
|---|---|
| `get_architectures(): ?array` | `$handle->architectures` |
| `get_cachedirs(): ?array` | `$handle->cachedirs` |
| `get_checkspace(): bool` | `$handle->checkspace` |
| `get_dbpath(): string` | `$handle->dbpath` |
| `get_ignoregrps(): ?array` | `$handle->ignoregrps` |
| `get_ignorepkgs(): ?array` | `$handle->ignorepkgs` |
| `get_noextracts(): ?array` | `$handle->noextracts` |
| `get_noupgrades(): ?array` | `$handle->noupgrades` |
| `set_checkspace(bool $checkspace): bool` | assign `$handle->checkspace` (or keep using this) |

## Exceptions

`AlpmHandleException` (extends `Exception`) is thrown by the constructor
and by `load_pkg()`/`init_transaction()` on failure. `register_syncdb()`
does *not* throw — it returns `null` on failure, including when the name
is already registered. Where a thrown exception comes from libalpm,
`getMessage()`/`getCode()` carry libalpm's error text and error number;
internal checks (like "handle already destroyed") use a short fixed
message and code `0`.
