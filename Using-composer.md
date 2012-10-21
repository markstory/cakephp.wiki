## Problems with current process

TODO

### Problems with system wide CakePHP

Multiple version hell.  Having more than one version of CakePHP installed makes using `include_path` and the normal `cake` executable impossible.  You end up having to create aliases for `cake` and either hard-coding paths to CakePHP, or doing odd filesystem layouts like putting your apps inside a CakePHP clone.

### Problems with git submodules for plugins.

* Git submodules are more pain to maintain than they should be.  Keeping plugins up to date can be tedious.
* They don't work if you're not using git.
* Not all libraries can work as submodules (PHPUnit).
* You cannot nest submodules (last time I checked).

## Composer as a solution

TODO

### Benefits of composer

Composer presents a number of benefits compared to other installation options:

* There would be one unified way to install all the dependencies of an application.  Plugins, vendor libraries, PEAR packages and random repositories can be installed via composer.
* Nested dependencies are not an issue.
* `composer/installers` already handles CakePHP plugins.
* Provides easy access to the rest of the PHP community.
* Generated auto-loader should be easy to use with CakePHP applications.

### Use composer for installing plugins

The `composer/installers` package already provides an easy way to install CakePHP plugins.  This could be adapted to ensure that autoloaders are updated as well, should CakePHP applications use the composer `vendor/autoload.php` convention.

### Use composer for installing CakePHP in an application

CakePHP applications have always had a dependency on specific versions of CakePHP.  Having a local dependency per application resolves many of the headaches surrounding the maintenance and testing of multiple versions of CakePHP with multiple applications.  The current bootstrap process in 3.x can easily be adapted to use the composer autoload/class loading system.

### Creating a new application

Creating a new CakePHP application could be done using one of the following:

* `composer.phar create-project cakephp/app`
* Download tarball & `composer.phar install`
* Using another cakephp application to bake a new project?


## Outstanding issues

* How to do composer work and provide easy to install setup from git/tarball.
* How to solve `Vendor` / `vendor` issues.
* Solving autoloader, and plugins with special namespaces.