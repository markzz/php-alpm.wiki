# Constants

All constants are `ALPM_*`, mirror libalpm's own enums, and are plain
integers. Values are stable within a libalpm release series but are
sourced straight from `alpm.h` at build time — treat them as opaque and
refer to them by name, don't hardcode the numbers shown here.

## Signature levels (`ALPM_SIG_*`)

Used with `AlpmHandle::register_syncdb()` and read from
`AlpmDb::$siglevel`. Bitwise-OR them together.

| Constant                          | Value | Meaning |
|------------------------------------|-------|---------|
| `ALPM_SIG_PACKAGE`                 | 1     | Require package signatures |
| `ALPM_SIG_PACKAGE_OPTIONAL`        | 2     | Package signatures optional |
| `ALPM_SIG_PACKAGE_MARGINAL_OK`     | 4     | Allow marginally-trusted package sigs |
| `ALPM_SIG_PACKAGE_UNKNOWN_OK`      | 8     | Allow unknown-trust package sigs |
| `ALPM_SIG_DATABASE`                | 16    | Require database signatures |
| `ALPM_SIG_DATABASE_OPTIONAL`       | 32    | Database signatures optional |
| `ALPM_SIG_DATABASE_MARGINAL_OK`    | 64    | Allow marginally-trusted database sigs |
| `ALPM_SIG_DATABASE_UNKNOWN_OK`     | 128   | Allow unknown-trust database sigs |
| `ALPM_SIG_USE_DEFAULT`             | 256   | Use `AlpmHandle`'s default siglevel instead |

```php
$db = $handle->register_syncdb("core", ALPM_SIG_PACKAGE | ALPM_SIG_DATABASE_OPTIONAL);
```

## Signature check results

Returned inside `AlpmDb::check_pgp_signature()` / `AlpmPkg::check_pgp_signature()`.

`ALPM_SIGSTATUS_*` (per-signature `status`):
`ALPM_SIGSTATUS_VALID`, `ALPM_SIGSTATUS_KEY_EXPIRED`,
`ALPM_SIGSTATUS_SIG_EXPIRED`, `ALPM_SIGSTATUS_KEY_UNKNOWN`,
`ALPM_SIGSTATUS_KEY_DISABLED`, `ALPM_SIGSTATUS_INVALID`.

`ALPM_SIGVALIDITY_*` (per-signature `validity`):
`ALPM_SIGVALIDITY_FULL`, `ALPM_SIGVALIDITY_MARGINAL`,
`ALPM_SIGVALIDITY_NEVER`, `ALPM_SIGVALIDITY_UNKNOWN`.

## Database usage flags (`ALPM_DB_USAGE_*`)

| Constant                    | Value | Meaning |
|-------------------------------|-------|---------|
| `ALPM_DB_USAGE_INSTALL`       | 1     | Use for install operations |
| `ALPM_DB_USAGE_SEARCH`        | 2     | Use for search operations |
| `ALPM_DB_USAGE_UPGRADE`       | 8     | Use for upgrade operations |
| `ALPM_DB_USAGE_SYNC`          | 4     | Use for sync operations |
| `ALPM_DB_USAGE_ALL`           | 31    | All of the above |

## Dependency modifiers (`ALPM_DEP_MOD_*`)

`AlpmDepend::$mod`.

| Constant             | Value | Meaning |
|-----------------------|-------|---------|
| `ALPM_DEP_MOD_ANY`    | 1     | No version constraint |
| `ALPM_DEP_MOD_EQ`     | 2     | `=` |
| `ALPM_DEP_MOD_GE`     | 3     | `>=` |
| `ALPM_DEP_MOD_LE`     | 4     | `<=` |
| `ALPM_DEP_MOD_GT`     | 5     | `>` |
| `ALPM_DEP_MOD_LT`     | 6     | `<` |

## Package install reason (`ALPM_PKG_REASON_*`)

`AlpmPkg::$reason`, `AlpmPkg::set_reason()`.

* `ALPM_PKG_REASON_EXPLICIT` (0) — user explicitly asked for this package
* `ALPM_PKG_REASON_DEPEND` (1) — pulled in as someone else's dependency

## Package origin (`ALPM_PKG_FROM_*`)

Where a package object came from: `ALPM_PKG_FROM_FILE`,
`ALPM_PKG_FROM_LOCALDB`, `ALPM_PKG_FROM_SYNCDB`.

## Package validation (`ALPM_PKG_VALIDATION_*`)

How a package's integrity was verified: `ALPM_PKG_VALIDATION_UNKNOWN`,
`ALPM_PKG_VALIDATION_NONE`, `ALPM_PKG_VALIDATION_MD5SUM`,
`ALPM_PKG_VALIDATION_SHA256SUM`, `ALPM_PKG_VALIDATION_SIGNATURE`.

## File conflict type (`ALPM_FILECONFLICT_*`)

`AlpmFileConflict::$type`: `ALPM_FILECONFLICT_TARGET` (conflicts with a
file from another package in the transaction) or
`ALPM_FILECONFLICT_FILESYSTEM` (conflicts with a file already on disk).

## Transaction flags (`ALPM_TRANS_FLAG_*`)

`AlpmTransaction::get_flags()` returns a bitmask of these. Most of them
correspond directly to a boolean parameter of
`AlpmHandle::init_transaction()` — see [AlpmTransaction](AlpmTransaction)
for the exact mapping.

| Constant                              | Meaning |
|-----------------------------------------|---------|
| `ALPM_TRANS_FLAG_NODEPS`                | Ignore dependency checks |
| `ALPM_TRANS_FLAG_NOSAVE`                | Delete files even if tagged as backup |
| `ALPM_TRANS_FLAG_NODEPVERSION`          | Ignore version numbers when checking deps |
| `ALPM_TRANS_FLAG_CASCADE`               | Also remove packages depending on a removed package |
| `ALPM_TRANS_FLAG_RECURSE`               | Remove unneeded (non-explicit) dependencies too |
| `ALPM_TRANS_FLAG_DBONLY`                | Modify the database only, not the filesystem |
| `ALPM_TRANS_FLAG_NOHOOKS`               | Don't run hooks (not settable via `init_transaction()`) |
| `ALPM_TRANS_FLAG_ALLDEPS`               | Mark all installed packages as non-explicit (dependency) |
| `ALPM_TRANS_FLAG_DOWNLOADONLY`          | Only download, don't install |
| `ALPM_TRANS_FLAG_NOSCRIPTLET`           | Don't run install scriptlets |
| `ALPM_TRANS_FLAG_NOCONFLICTS`           | Ignore dependency conflicts |
| `ALPM_TRANS_FLAG_NEEDED`                | Don't reinstall an already up-to-date package |
| `ALPM_TRANS_FLAG_ALLEXPLICIT`           | Mark all installed packages as explicit |
| `ALPM_TRANS_FLAG_UNNEEDED`              | Don't remove a package still needed by another |
| `ALPM_TRANS_FLAG_RECURSEALL`            | Also remove explicitly-installed unneeded deps (use with `RECURSE`) |
| `ALPM_TRANS_FLAG_NOLOCK`                | Don't take the database lock |

## Event types (`ALPM_EVENT_*`)

Passed to the callback set via `AlpmHandle::$eventcb` during a
transaction, e.g. `ALPM_EVENT_CHECKDEPS_START` /
`ALPM_EVENT_CHECKDEPS_DONE`, `ALPM_EVENT_RESOLVEDEPS_START/DONE`,
`ALPM_EVENT_FILECONFLICTS_START/DONE`, `ALPM_EVENT_INTERCONFLICTS_START/DONE`,
`ALPM_EVENT_TRANSACTION_START/DONE`,
`ALPM_EVENT_PACKAGE_OPERATION_START/DONE`,
`ALPM_EVENT_INTEGRITY_START/DONE`, `ALPM_EVENT_LOAD_START/DONE`,
`ALPM_EVENT_SCRIPTLET_INFO`, `ALPM_EVENT_DISKSPACE_START/DONE`,
`ALPM_EVENT_OPTDEP_REMOVAL`, `ALPM_EVENT_DATABASE_MISSING`,
`ALPM_EVENT_KEYRING_START/DONE`, `ALPM_EVENT_KEY_DOWNLOAD_START/DONE`,
`ALPM_EVENT_PACNEW_CREATED`, `ALPM_EVENT_PACSAVE_CREATED`,
`ALPM_EVENT_HOOK_START/DONE`, `ALPM_EVENT_HOOK_RUN_START/DONE`.

## Question types (`ALPM_QUESTION_*`)

Passed to the callback set via `AlpmHandle::$questioncb`:
`ALPM_QUESTION_INSTALL_IGNOREPKG`, `ALPM_QUESTION_REPLACE_PKG`,
`ALPM_QUESTION_CONFLICT_PKG`, `ALPM_QUESTION_CORRUPTED_PKG`,
`ALPM_QUESTION_REMOVE_PKGS`, `ALPM_QUESTION_SELECT_PROVIDER`,
`ALPM_QUESTION_IMPORT_KEY`.

## Log levels (`ALPM_LOG_*`)

Passed to the callback set via `AlpmHandle::$logcb`: `ALPM_LOG_ERROR`,
`ALPM_LOG_WARNING`, `ALPM_LOG_DEBUG`, `ALPM_LOG_FUNCTION`.

## Progress types (`ALPM_PROGRESS_*`)

Passed to the callback set via `AlpmHandle::$progresscb`:
`ALPM_PROGRESS_ADD_START`, `ALPM_PROGRESS_UPGRADE_START`,
`ALPM_PROGRESS_DOWNGRADE_START`, `ALPM_PROGRESS_REINSTALL_START`,
`ALPM_PROGRESS_REMOVE_START`, `ALPM_PROGRESS_CONFLICTS_START`,
`ALPM_PROGRESS_DISKSPACE_START`, `ALPM_PROGRESS_INTEGRITY_START`,
`ALPM_PROGRESS_LOAD_START`, `ALPM_PROGRESS_KEYRING_START`.
