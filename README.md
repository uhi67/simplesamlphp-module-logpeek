SimpleSAMLphp logpeek module
============================

Fork of [simplesamlphp/simplesamlphp-module-logpeek](https://github.com/simplesamlphp/simplesamlphp-module-logpeek)

This module provides a web API that you can use to search for all to lines in the logs corresponding to a specific
session identifier.

Install
-------

Install with composer

```bash
vendor/bin/composer require uhi67/simplesamlphp-module-logpeek
```

Configuration
-------------

The next thing you need to do is to enable the module:

in `config.php`, search for the `module.enable` key and set `logpeek` to true:

```php
    'module.enable' => [ 'logpeek' => true, … ],
```

Copy the configuration template from the module `config/module_logpeek.php.dist` to the main config directory as `module_logpeek.php` and adjust it to your needs.

Change log
----------

1.3.0 (2026-12-13)

- SimpleSAMLphp 2.5 compatibility (Symfony 7.4, simplesamlphp/assert 2.x)
- Minimum PHP version is 8.3
- CI: PHPStan instead of Psalm, super-linter removed, dependency advisories do not block
- Coding style and static analysis fixes

1.2.1 (2026-01-07)

- Added CSS class to log entries
- Added Hungarian translations

1.2 (2025-01-11)

- SimpleSAMLphp 2.3 compatibility
- Back button and `backurl` config option added;
- translations (hu);

1.1 (2020-06-22)

- Added authorization config parameters (see config-templates/module-logpeek.php)
- Preserve last search tag
- Detailed error display
