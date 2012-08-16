CakePHP's bootstrapping currently offers some degree of control and flexibility to end developers, however not all aspects of bootstrapping can be changed by developers.  A pile of it is locked into `Configure::bootstrap()` .  `core.php` is routinely misused, and can be confusing when compared to how database and email configuration is created.

### Normalise configuration

See [[Unify Configuration]] for more information.

### Remove the magic and still use conventions

There is a reasonable amount of magic in CakePHP's bootstrapping process.  It might be beneficial to expose that magic and give developers full control over the bootstrapping process.

```php
<?php
// Define constants and paths used elsewhere 
// including the path to CakePHP libraries.
require __DIR__ . '/paths.php';

// Configure the autoloader + paths to find classes.
require __DIR__ . '/autoload.php';

Configure::write('debug', 2);

// Configure error handlers.
require __DIR__ . '/error.php';

// Configure datasources.
require __DIR__ . '/datasources.php';

// Configure email
require __DIR__ . '/email.php';

// Configure cache.
require __DIR__ . '/cache.php';

// Configure Session
require __DIR__ . '/session.php';

// Configure logging
require __DIR__ . '/logging.php';

```

There could be more or fewer files used to bootstrap an application.  This also provides a way for developers to organize configuration and bootstrapping code.

### Not done yet.

* Support for composer and its `vendor/autoload.php` system.
* API suggestions for the various static classes currently missing config() methods like `Session` and error handling.
* Where things like `App` settings fit.
* View caching and dispatcher filters.
