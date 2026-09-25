# AlpmPkg

Represents a single package — installed, in a sync database, or loaded
straight from a package file. You never construct this directly:

```php
$pkg = $handle->load_pkg("/path/to/pkg-1.0-1-x86_64.pkg.tar.zst");
$pkg = $localdb->get_pkg("firefox");
$pkgs = $core->search(["firefox"]);
```

`(string) $pkg` returns `"name version"`.

## Properties

Almost all properties are read-only — writing to them logs an
`E_NOTICE` ("cannot set ...") and is silently ignored. `$reason` is the
one exception (see below).

| Property         | Type              | Description |
|-------------------|-------------------|--------------|
| `arch`            | `string`          | Architecture |
| `backup`          | `AlpmBackup[]`    | Backup files |
| `base64_sig`      | `string\|null`    | Base64-encoded package signature |
| `builddate`       | `int`             | Build timestamp |
| `conflicts`       | `AlpmDepend[]`    | Conflicting packages |
| `db`              | `AlpmDb\|null`    | Source database, `null` if loaded from a file |
| `depends`         | `AlpmDepend[]`    | Dependencies |
| `desc`            | `string`          | Description |
| `download_size`   | `int`             | Download size in bytes |
| `filename`        | `string`          | Package filename |
| `files`           | `AlpmFile[]`      | Files installed by this package |
| `groups`          | `string[]`        | Groups this package belongs to |
| `has_scriptlet`   | `bool`            | Has an install scriptlet |
| `installdate`     | `int`             | Install timestamp (local packages) |
| `isize`           | `int`             | Installed size in bytes |
| `licenses`        | `string[]`        | Licenses |
| `name`            | `string`          | Package name |
| `optdepends`      | `AlpmDepend[]`    | Optional dependencies |
| `packager`        | `string`          | Packager name/email |
| `provides`        | `AlpmDepend[]`    | Provided names |
| `reason`          | `int`             | Install reason — `ALPM_PKG_REASON_EXPLICIT` or `ALPM_PKG_REASON_DEPEND`. **Writable** — see below. |
| `replaces`        | `AlpmDepend[]`    | Replaced packages |
| `sha256sum`       | `string\|null`    | SHA256 checksum |
| `size`            | `int`             | Package (archive) size in bytes |
| `url`             | `string`          | Upstream URL |
| `version`         | `string`          | Version (`pkgver-pkgrel`) |

### Setting the install reason

Unlike every other property, `reason` actually writes through:
```php
$pkg->reason = ALPM_PKG_REASON_EXPLICIT;
```
This calls straight into libalpm with no validation — assigning
anything other than `ALPM_PKG_REASON_EXPLICIT`/`ALPM_PKG_REASON_DEPEND`
is on you. `set_reason()` (below) is the older, deprecated entry point,
and it *does* validate the value — prefer it if you want that check.

## Methods

### compute_requiredby()
```php
public function compute_requiredby(): array
```
Returns the names (`string[]`) of installed packages that depend on this
one. Requires the package to be looked up from the local database to be
meaningful.

### get_xdata()
```php
public function get_xdata(): array
```
Returns package `xdata` (extra key/value metadata some packages ship) as
an associative `array<string, string>`. Empty array if there is none.

### set_reason()
```php
public function set_reason(int $reason): bool
```
Deprecated — assign `$pkg->reason` instead (see above). Validates
`$reason` is `ALPM_PKG_REASON_EXPLICIT` or `ALPM_PKG_REASON_DEPEND` and
throws `AlpmPkgException` if it isn't.

### check_pgp_signature()
```php
public function check_pgp_signature(): array
```
Verifies the package's PGP signature. Same return shape as
`AlpmDb::check_pgp_signature()`:
```
[
  "result" => int,
  "signatures" => [
    ["status" => int, "validity" => int, "fingerprint" => string|null,
     "uid" => string|null, "name" => string|null, "email" => string|null,
     "created" => int, "expires" => int],
    ...
  ],
]
```

## Deprecated getters

Emit an `E_DEPRECATED` notice and will be removed in 1.0 — use the
matching property instead: `get_arch()`, `get_backup()`,
`get_base64_sig()`, `get_builddate()`, `get_conflicts()`, `get_db()`,
`get_depends()`, `get_desc()`, `get_download_size()`, `get_filename()`,
`get_files()`, `get_groups()`, `get_has_scriptlet()`, `get_installdate()`,
`get_isize()`, `get_licenses()`, `get_name()`, `get_optdepends()`,
`get_packager()`, `get_provides()`, `get_reason()`, `get_replaces()`,
`get_sha256sum()`, `get_size()`, `get_url()`, `get_version()`.

## Exceptions

`AlpmPkgException` (extends `Exception`) is thrown by `set_reason()` for
an invalid reason value. Note that loading a package via
`AlpmHandle::load_pkg()` throws `AlpmHandleException`, not
`AlpmPkgException` — see [AlpmHandle](AlpmHandle).
