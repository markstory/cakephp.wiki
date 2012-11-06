Introducing composer to the CakePHP ecosystem lets us tackle two problems we currently have:

* Maintaining many applications with multiple CakePHP versions.
* Easy to use Plugin installer, see [[Composer for plugins]] for more information on this.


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

I think there are a two main user types we need to accomodate when considering  installation.

* The new developer - He doesn't want to use command line to set things up, he doesn't know what git is and doesn't have the time to figure it out.  He's heard of frameworks, and wants to try one out.  Ideally he'd download a zip file and get started.
* The advanced user - She is comfortable using git, or other cli tools.  She wants to get started on a new project and would like a simple way to do that.

With those two user types in mind, I think the different ways we could recommend people install CakePHP would be as follows.

### Installing from a zip file

We should always offer a zipfile as an installation method. Having a simple 1 minute setup has been a huge advantage in the past, and will continue to be one. 

* Download zipfile
* Unpack in webserver document root.
* View traffic light homepage.

#### Updating CakePHP

When it comes time to update CakePHP, the developer would simply re-download Cakephp and replace the lib directory.

### Using composer create-project

Composer provides features for creating new projects.  We could use this feature to provide an application skeleton that is easily setup using 

    composer.phar create-project cakephp/app my_new_app

This also partially or entirely replaces `cake bake project`.

* Download & install composer.
* Run the above command inside webserver document root.
* View traffic light homepage.

#### Updating CakePHP

This should be as simple as updating your applications `composer.json` and running `composer.phar install`.

Both installation methods would contain a local CakePHP, and installing CakePHP as a systemwide library would no longer be a recommended method.  This helps avoid a number of problems with systemwide dependencies that 
are always painful when using tools like `pear` or `easy_install`.

## Repository changes required

In order to facilitate ease of creating separate packages for cakephp the framework and an application skeleton for use with `composer create-project` we could:

* Create new repos for `cakephp/framework` and `cakephp/app`.  
* Use the *existing* `cakephp/cakephp` as the master repository and use automated subtree-splits to update the framework & app repositories.

In both situations new repositories will be required.  The existing composer infrastructure does not seem to support creating multiple packages from a single repository.  

Maintaining the existing cakephp/cakephp repository is required for compatibly with existing clones, search engine rankings, and familiarity with existing developers.

### The vendor directory issue

Currently CakePHP uses `Vendor` while composer prefers to use `vendor`.  I think renaming the CakePHP directory to `vendor` will make life easier overall as we can leverage the generated autoloader for CakePHP core, app files and plugins.


## Recommended practices when using composer

One possibility for simplifying life with composer:

* Check dependencies/plugins in to your source tree. This makes deploying not require github/packagist/other service to be up.
* Use composer to manage dependency installation, but maintain dependencies in your code base as checked in files.  This is similar to the best practices surrounding `npm` in the nodejs community.

## Outstanding issues

* How to do composer work and provide easy to install setup from git/tarball.
* Solving autoloader, and plugins with special namespaces.
* Best practices concerning deployment to hosts where the composer workflow might not work (phpfog etc.)