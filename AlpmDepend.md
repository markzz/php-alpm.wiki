# AlpmDepend

A dependency specification — a package name plus an optional version
constraint. Shows up all over the place: `AlpmPkg::$depends`,
`::$optdepends`, `::$provides`, `::$conflicts`, `::$replaces`, and
`AlpmHandle::$assumeinstalled`.

You never construct this directly.

## Properties

All readonly.

| Property   | Type            | Description |
|------------|-----------------|--------------|
| `name`     | `string`        | Package name |
| `version`  | `string\|null`  | Version constraint, `null` if unconstrained |
| `desc`     | `string\|null`  | Description (optional-dependency entries only) |
| `mod`      | `int`           | Comparison operator — one of `ALPM_DEP_MOD_*`, see [Constants](Constants) |

## Methods

### __toString() / compute_string()
```php
public function __toString(): string
public function compute_string(): string
```
Both return the same thing: the dependency rendered back out as a string
(e.g. `"pkg>=1.0"`, or just `"pkg"` for `ALPM_DEP_MOD_ANY`).

```php
foreach ($pkg->depends as $dep) {
    echo $dep, "\n"; // or $dep->compute_string()
}
```
