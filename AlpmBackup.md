# AlpmBackup

A backup-file entry — a config file a package asks pacman to preserve
(`.pacnew`/`.pacsave` handling) rather than overwrite blindly. Found in
`AlpmPkg::$backup`. Most packages have none, so `$pkg->backup` is often
an empty array.

You never construct this directly.

## Properties

All readonly.

| Property | Type            | Description |
|----------|-----------------|--------------|
| `name`   | `string`        | File path, relative to the install root |
| `hash`   | `string\|null`  | Hash of the file as shipped by the package (per libalpm, "used internally") |

## Methods

### __toString()
```php
public function __toString(): string
```
Returns `$name`.

```php
foreach ($pkg->backup as $bkp) {
    echo $bkp, "\n"; // e.g. "etc/pacman.conf"
}
```
