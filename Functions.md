This extension provides two functions, `alpm_version()` and `php_alpm_version()`.

## alpm_version()

* Parameters: None
* Returns: Version of libalpm installed on the machine (String)
* Example:
```php
echo alpm_version(); /* echos "10.0.1" as of 2016-07-25 on an up to date Arch Linux system */
```

## php_alpm_version()

* Parameters: None
* Returns: Version of this extension (String)
* Example
```php
echo php_alpm_version() /* echos "0.1" */
```