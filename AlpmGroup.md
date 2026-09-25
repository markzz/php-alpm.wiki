# AlpmGroup

A package group (e.g. `base`, `gnome`, `plasma`) — a named bundle of
packages within a database. Found in `AlpmDb::$grpcache` and returned by
`AlpmDb::read_grp()`.

You never construct this directly.

## Properties

All readonly.

| Property   | Type          | Description |
|------------|---------------|--------------|
| `name`     | `string`      | Group name |
| `packages` | `AlpmPkg[]`   | Packages in this group |

## Methods

### __toString()
```php
public function __toString(): string
```
Returns `$name`.

```php
$grp = $core->read_grp("base-devel");
if ($grp !== null) {
    foreach ($grp->packages as $pkg) {
        echo $pkg->name, "\n";
    }
}
```
