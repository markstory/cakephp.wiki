Introducing composer to the CakePHP ecosystem lets us tackle two problems we currently have:

* Maintaining many applications with multiple CakePHP versions.
* Easy to use Plugin installer.


## Installing CakePHP

CakePHP is currently availiable with a fully functioning application in the repo.  This has been a huge boon for people getting started. It doesn't require any CLI work and you can get something in a browser right away.  However, the more advanced installation options have a number of problems.

### Problems with system wide CakePHP

Multiple version hell.  Having more than one version of CakePHP installed makes using `include_path` and the normal `cake` executable impossible.  You end up having to create aliases for `cake` and either hard-coding paths to CakePHP, or doing odd filesystem layouts like putting your apps inside a CakePHP.

### Benefits of using composer to install CakePHP

Composer neatly provides a solution for both installing CakePHP, plugins & vendor libraries.  As composer gains more adoption with the larger PHP community all of those libraries are easily used in CakePHP applications.  

* There would be one unified way to install all the dependencies of an application.  Plugins, vendor libraries, and PEAR packages can be installed via composer.
* Nested dependencies are not an issue.
* `composer/installers` already handles CakePHP plugins.
* Provides easy access to the rest of the PHP community.
* Generated auto-loader should be easy to use with CakePHP applications.

### Installing CakePHP

I think there are a few primary installation setups we need to consider when designing how composer and CakePHP should work:

1. New CakePHP developer (could also be a new developer) - Wants to clone/download some code and get up and running really fast.  The current CakePHP repo is ideal for this use case.
2. Installing updating CakePHP for an existing application - Wants to update CakePHP for one application, possibly many, but one at a time is the safest route.  This use case is not well handled today.
3. System wide CakePHP -  Wants to use one version of CakePHP for a bunch of utility tools.  I think this use case could be changed into 2. with some education.

CakePHP applications have always had a dependency on specific versions of CakePHP.  Having a local dependency per application resolves many of the headaches surrounding the maintenance and testing of multiple versions of CakePHP with multiple applications. Making local installation the primary 'advanced' way of setting up CakePHP seems like the ideal solution.

#### Using composer to create a new application

Composer provides hooks for creating new projects.  We could use this feature to provide an application skeleton that is easily setup using 

    composer.phar create-project cakephp/app my_new_app

This would partially or entirely replaces `cake bake project`.


#### Updating CakePHP in an existing application

This should be as simple as updating your applications `composer.json` and running `composer.phar install`.

### Downloading a quick start packaged app

In order to facilitate ease of creating separate packages for cakephp the framework and an application skeleton for use with `composer create-project` we could do one of the following:

* Create new repos for `cakephp/framework` and `cakephp/app`.  Use the *existing* `cakephp/cakephp` as the master repository and use automated subtree-splits to update the framework & app repositories.
* Create new repos for `cakephp/framework` and `cakephp/app` Use these *new* repositories as the master repositories.  We could use an automated subtree merge to maintain the existing `cakephp/cakephp` repository.

In both situations new repositories will be required.  The existing composer infrastructure does not seem to support creating multiple packages from a single repository.  

Maintaining the existing cakephp/cakephp repository is required for compatibly with existing clones, search engine rankings, and familiarity with existing developers.

### The vendor directory issue

Currently CakePHP uses `Vendor` while composer prefers to use `vendor`.  I think renaming the CakePHP directory to `vendor` will make life easier overall as we can leverage the generated autoloader for CakePHP core, app files and plugins.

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

#### Composer would not be the only option

It should be noted that CakePHP doesn't and won't require plugins to be installed with composer. Continuing to use git submodules, or simply include all plugins in an app's source tree.  Plugins being handled via composer could omit the `Plugin::load()` if they don't require bootstrap or routes to be loaded, as they would be autoloaded by composer's `vendor/autoload.php`.

## Recommended practices when using composer

One possibility for simplifying life with composer:

* Check dependencies/plugins in to your source tree. This makes deploying not require github/packagist/other service to be up.
* Use composer to manage dependency installation, but maintain dependencies in your code base as checked in files.  This is similar to the best practices surrounding `npm` in the nodejs community.

## Outstanding issues

* How to do composer work and provide easy to install setup from git/tarball.
* How to solve `Vendor` / `vendor` issues.
* Solving autoloader, and plugins with special namespaces.
* Best practices concerning deployment to hosts where the composer workflow might not work (phpfog etc.)