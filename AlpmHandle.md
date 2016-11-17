Properties in [`AlpmHandle`](https://github.com/markzz/php-alpm/wiki/Classes#alpmhandle):

| Property   | Type          | Description                                 | Can Write |
| ---------- | ------------- | ------------------------------------------- | --------- |
| arch       | string        | Architecture set                            | Yes       |
| cachedirs  | array(string) | Array of cachedirs                          | No        |
| checkspace | boolean       | True to check disk space before commit      | Yes       |
| dbpath     | string        | Path of ALPM db (set in constructor)        | No        |
| deltaratio | double        | Download deltas if possible; a ratio value  | Yes       |
| gpgdir     | string        | Directory where GPG files are stored        | Yes       |
| ignoregrps | array(string) | Package groups to be ignored in transaction | No        |
| ignorepkgs | array(string) | Packages to be ignored in transaction       | No        |
| lockfile   | string        | Name of lock file                           | No        |
| logfile    | string        | Name of the log file                        | Yes       |
| noextracts | array(string) | Files to not be extracted from packages     | No        |
| noupgrades | array(string) | Files to not be upgraded                    | No        |
| root       | string        | Root directory (set in constructor)         | No        |
| usesyslog  | boolean       | Use syslog instead of log file              | Yes       |

Functions in [`AlpmHandle`](https://github.com/markzz/php-alpm/wiki/Classes#alpmhandle):
* [__construct()](#__construct)
* [add_cachedir()](#add_cachedir)
* [add_ignoregrp()](#add_ignoregrp)
* [add_ignorepkg()](#add_ignorepkg)
* [add_noextract()](#add_noextract)
* [add_noupgrade()](#add_noupgrade)
* [get_arch()](#get_arch)
* [get_cachedirs()](#get_cachedirs)
* [get_checkspace()](#get_checkspace)
* [get_dbpath()](#get_dbpath)
* [get_ignoregrps()](#get_ignoregrps)
* [get_ignorepkgs()](#get_ignorepkgs)
* [get_localdb()](#get_localdb)
* [get_noextracts()](#get_noextracts)
* [get_noupgrades()](#get_noupgrades)
* [get_syncdbs()](#get_syncdbs)
* [init_transaction()](#init_transaction)
* [load_pkg()](#load_pkg)
* [register_syncdb()](#register_syncdb)
* [remove_cachedir()](#remove_cachedir)
* [remove_ignoregrp()](#remove_ignoregrp)
* [remove_ignorepkg()](#remove_ignorepkg)
* [remove_noextract()](#remove_noextract)
* [remove_noupgrade()](#remove_noupgrade)
* [set_arch()](#set_arch)
* [set_checkspace()](#set_checkspace)

## Functions
### __construct()
* Parameters: Two or None
  * Two: rootpath (String) and dbpath (String)
  * None
    * Assumes "/" as rootpath and "/var/lib/pacman" as dbpath.
* Notes: Must be a valid rootpath and dbpath or it will fail with exception `AlpmHandleException`
* Returns: AlpmHandle object
* Example:
```php
$handle_object = new AlpmHandle();
$handle_object2 = new AlpmHandle("/", "/var/lib/pacman");
```

### add_cachedir()
* Parameters: One, path (String)
* Notes: A cachedir is a directory on the system where packages downloaded are cached (like a backup).
* Returns: NULL
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_cachedir("/path/to/cachedir");
```

### add_ignoregrp()
* Parameters: One, grpname (String)
* Notes: An ignore group is a group of packages that will be ignored on an upgrade. Groups include base, gnome, and plasma.
* Returns: NULL
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_ignoregrp("gnome");
```

### add_ignorepkg()
* Parameters: One, pkgname (String)
* Notes: An ignore package is a package that will be ignored on an upgrade.
* Returns: NULL
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_ignorepkg("linux");
```

### add_noextract()
* Parameters: One, path (String)
* Notes: This is a list of files that will not be extracted from any package to the system on a package install/upgrade.
* Returns: NULL
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_noextract("/path/to/file/to/not/extract");
```

### add_noupgrade()
* Parameters: One, path (String)
* Notes: This is a list of files that will not be upgraded on a package upgrade.
* Returns: NULL
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_noupgrade("/path/to/file/to/not/upgrade");
```

### get_arch()
* Parameters: None
* Notes: Architectures like `x86_64` and `i686`.
* Returns: Architecture set by `AlpmHandle::set_arch()` (String)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->set_arch("i686");
echo $handle_object->get_arch(); /* echos the arch set (i686) */
```

### get_cachedirs()
* Parameters: None
* Notes: A cachedir is a directory on the system where packages downloaded are cached (like a backup).
* Returns: A list of cachedirs set (array containing Strings)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_cachedir("/var/cache/pacman/pkg");
$cachedirs = $handle_object->get_cachedirs();
```

### get_checkspace()
* Parameters: None
* Notes: Gets the value of the setting that checks the disk space before a transaction.
* Returns: Long (0 for False and 1 for True)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->set_checkspace(1);
echo $handle_object->get_checkspace(); /* echos 1 */
```

### get_dbpath()
* Parameters: None
* Returns: database path (String)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
echo $handle_object->get_dbpath(); /* echos "/var/lib/pacman" */
```

### get_ignoregrps()
* Parameters: None
* Notes: An ignore group is a group of packages that will be ignored on an upgrade. Groups include base, gnome, and plasma.
* Returns: A list of ignoregrps set (array containing Strings)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_ignoregrp("gnome");
$ignoregrps = $handle_object->get_ignoregrps();
```

### get_ignorepkgs()
* Parameters: None
* Notes: An ignore package is a package that will be ignored on an upgrade.
* Returns: A list of ignorepkgs set (array containing Strings)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_ignorepkg("linux");
$ignorepkgs = $handle_object->get_ignorepkgs();
```

### get_localdb()
* Parameters: None
* Notes: Gets localdb from `$dbpath/local`.
* Returns AlpmDb object for local.
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$localdb = $handle_object->get_localdb();
echo $localdb->get_name(); /* echos "local" */
```

### get_noextracts()
* Parameters: None
* Notes: This is a list of files that will not be extracted from any package to the system on a package install/upgrade.
* Returns: A list of noextracts set (array containing Strings)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_noextract("/etc/noextract");
$noextracts = $handle_object->get_noextracts();
```

### get_noupgrades()
* Parameters: None
* Notes: This is a list of files that will not be upgraded on a package upgrade.
* Returns: A list of noupgrades set (array containing Strings)
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->add_noupgrade("/etc/php/conf.d/php-alpm.ini");
$noupgrades = $handle_object->get_noupgrades();
```

### get_syncdbs()
* Parameters: None
* Returns: Array of all syncdbs registered by [AlpmHandle::register_syncdb()](#register_syncdb) (Array of AlpmDb objects).
* Example
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$handle_object->register_syncdb("core", (1 << 30));
$handle_object->register_syncdb("extra", (1 << 30));
$dbs = $handle_object->get_syncdbs();
```

### init_transaction()
* Parameters: None
* Notes: Unimplemented
* Returns: NULL

### load_pkg()
* Parameters: One, filename (String)
* Returns: AlpmPkg object for the package at given filename.
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$pkg = $handle_object->load_pkg("/path/to/pkg/pkg-1.0-1-x86_64.pkg.tar.xz");
```

### register_syncdb()
* Parameters: Two, dbname (String) and signature level (long)
* Notes:
  * This function can only be used once per repository, or an `AlpmHandleException` will be thrown.
  * This function requires a signature level, which is based on an `enum` from libalpm. In a future version, there will be constants defined so that you don't need this reference.
```C
/** PGP signature verification options */
typedef enum _alpm_siglevel_t {
    ALPM_SIG_PACKAGE = (1 << 0),
    ALPM_SIG_PACKAGE_OPTIONAL = (1 << 1),
    ALPM_SIG_PACKAGE_MARGINAL_OK = (1 << 2),
    ALPM_SIG_PACKAGE_UNKNOWN_OK = (1 << 3),

    ALPM_SIG_DATABASE = (1 << 10),
    ALPM_SIG_DATABASE_OPTIONAL = (1 << 11),
    ALPM_SIG_DATABASE_MARGINAL_OK = (1 << 12),
    ALPM_SIG_DATABASE_UNKNOWN_OK = (1 << 13),

    ALPM_SIG_USE_DEFAULT = (1 << 30)
} alpm_siglevel_t;
```
* Returns: AlpmDb object for database
* Example:
```php
$handle_object = new AlpmHandle("/", "/var/lib/pacman");
$db = $handle_object->register_syncdb("core", (1 << 30));
```

### remove_cachedir()
### remove_ignoregrp()
### remove_ignorepkg()
### remove_noextract()
### remove_noupgrade()
### set_arch()
### set_checkspace()