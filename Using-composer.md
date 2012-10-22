## Problems with current installation tactics

Currently CakePHP ships with a fully functioning application in the repo.  This has been a huge boon for people getting started. It doesn't require any CLI work and you can get something in a browser right away.  However, the more advanced installation options have a number of problems.

### System wide CakePHP

Multiple version hell.  Having more than one version of CakePHP installed makes using `include_path` and the normal `cake` executable impossible.  You end up having to create aliases for `cake` and either hard-coding paths to CakePHP, or doing odd filesystem layouts like putting your apps inside a CakePHP 


## Composer as a solution

Composer neatly provides a solution for both installing CakePHP, plugins & vendor libraries.  As composer gains more adoption with the larger PHP community all of those libraries are easily used in CakePHP applications.  

### Benefits of composer as an installer

Composer presents a number of benefits compared to other installation options:

* There would be one unified way to install all the dependencies of an application.  Plugins, vendor libraries, and PEAR packages can be installed via composer.
* Nested dependencies are not an issue.
* `composer/installers` already handles CakePHP plugins.
* Provides easy access to the rest of the PHP community.
* Generated auto-loader should be easy to use with CakePHP applications.



## Composer & Plugins

The current practices around plugin installation could benefit from composer as well.  Generally people use one of the following approaches for installing plugins:

* Copy plugins into each application and check them in with the code.
* Git submodules.

### Problems with git submodules for plugins

* Git submodules are more pain to maintain than they should be.  Keeping plugins up to date can be tedious.
* They don't work if you're not using git.
* Not all libraries can work as submodules (PHPUnit).
* Nesting submodules requires advanced git knowledge.

### Use composer for installing plugins

The `composer/installers` package already provides an easy way to install CakePHP plugins.  This could be adapted to ensure that autoloaders are updated as well, should CakePHP applications use the composer `vendor/autoload.php` convention.

The `composer.json` format is simple & should be easy for plugin authors to use. Furthermore, it could be included as part of baking a new plugin.  In addition the existing `composer/installers` approach has full compatibility with installing plugins outside of composer.  Lastly, the community has requested for an easy to use plugin installer for a number of years.  Building on the composer infrastructure would save a ton of work, and fulfill a need in the community.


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