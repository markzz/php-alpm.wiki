# Classes

php-alpm wraps libalpm's C structs in PHP objects. There is no way to
construct most of these directly with `new` — you get them back from
methods on other objects (usually starting from `AlpmHandle`).

| Class                                     | Wraps (libalpm)      | You get one from |
|--------------------------------------------|-----------------------|-------------------|
| [AlpmHandle](AlpmHandle)                  | `alpm_handle_t`       | `new AlpmHandle()` |
| [AlpmDb](AlpmDb)                          | `alpm_db_t`           | `AlpmHandle::get_localdb()`, `::register_syncdb()`, `::get_syncdbs()` |
| [AlpmPkg](AlpmPkg)                        | `alpm_pkg_t`          | `AlpmHandle::load_pkg()`, `AlpmDb::get_pkg()`, `AlpmDb::search()`, etc. |
| [AlpmTransaction](AlpmTransaction)        | `alpm_handle_t` (transaction state) | `AlpmHandle::init_transaction()` |
| [AlpmDepend](AlpmDepend)                  | `alpm_depend_t`       | `AlpmPkg::$depends`, `::$optdepends`, `::$provides`, `::$conflicts`, `::$replaces`, `AlpmHandle::$assumeinstalled` |
| [AlpmFile](AlpmFile)                      | `alpm_file_t`         | `AlpmPkg::$files` |
| [AlpmBackup](AlpmBackup)                  | `alpm_backup_t`       | `AlpmPkg::$backup` |
| [AlpmGroup](AlpmGroup)                    | `alpm_group_t`        | `AlpmDb::$grpcache`, `::read_grp()` |
| [AlpmConflict](AlpmConflict)              | `alpm_conflict_t`     | `AlpmTransaction::prepare()` error data |
| [AlpmDepMissing](AlpmDepMissing)          | `alpm_depmissing_t`   | `AlpmTransaction::prepare()` error data |
| [AlpmFileConflict](AlpmFileConflict)      | `alpm_fileconflict_t` | `AlpmTransaction::commit()` error data |

Each of `AlpmHandle`, `AlpmDb`, `AlpmPkg`, and `AlpmTransaction` has its own
exception class thrown on failure: `AlpmHandleException`,
`AlpmDbException`, `AlpmPkgException`, `AlpmTransactionException`. All four
extend the built-in `Exception`. Where the failure came from a libalpm
call, `getMessage()` is `alpm_strerror()`'s text and `getCode()` is the
underlying `alpm_errno_t` value; where it's a php-alpm-level check (e.g. a
required internal pointer is missing), the message is a short fixed
string and the code is `0`.

## AlpmHandle

This is the core of php-alpm — the object you start from.

```php
$handle = new AlpmHandle("/", "/var/lib/pacman");
```

The constructor takes the root directory of the pacman installation and
the pacman database directory. On a default Arch Linux install these are
`/` and `/var/lib/pacman`.

[More information on AlpmHandle](AlpmHandle)

## AlpmDb

`AlpmHandle::get_localdb()`, `::register_syncdb()`, and `::get_syncdbs()`
all hand back `AlpmDb` objects. This class manages one pacman database —
`local`, or a sync database like `core` or `extra`.

Installed-package information comes from the local database:
```php
$localdb = $handle->get_localdb();
```

Sync databases have to be registered by name before you can use them. To
see what's available on your system:
```sh
$ ls /var/lib/pacman/sync | grep '\.db$' | cut -d. -f1
```
```php
$core = $handle->register_syncdb("core", ALPM_SIG_USE_DEFAULT);
```

A given sync database name can only be registered once per handle —
calling `register_syncdb()` again with the same name returns `null`
rather than throwing. If you've lost your reference to a registered
`AlpmDb` object, get it back via `AlpmHandle::get_syncdbs()`.

[More information on AlpmDb](AlpmDb)

## AlpmPkg

Represents a single package, whether it's installed, sitting in a sync
database, or loaded straight from a `.pkg.tar.zst` file. Some properties
only make sense for packages that came from a particular source (e.g.
`$db` is `null` for a package loaded with `AlpmHandle::load_pkg()`).

The main ways to get one: `AlpmHandle::load_pkg()`, `AlpmDb::get_pkg()`,
`AlpmDb::search()`, or by iterating `AlpmDb::$pkgcache`.

[More information on AlpmPkg](AlpmPkg)

## AlpmTransaction

Represents an install/remove/upgrade transaction. You need permission to
write to the target root and database, or you'll hit an exception during
`prepare()`/`commit()`.

[More information on AlpmTransaction](AlpmTransaction)

## Supporting value classes

`AlpmDepend`, `AlpmFile`, `AlpmBackup`, and `AlpmGroup` are small
read-only value objects returned as properties of `AlpmPkg` and `AlpmDb` —
see their individual pages for details.

`AlpmConflict`, `AlpmDepMissing`, and `AlpmFileConflict` only show up as
error detail from `AlpmTransaction::prepare()` and `::commit()` — see
[AlpmTransaction](AlpmTransaction) for how they fit together.
