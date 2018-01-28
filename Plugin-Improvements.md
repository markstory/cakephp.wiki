## Problem

Plugins have no central/single place to define their behavior around
bootstrapping, routes and CLI commands. We rely on plugin users to copy the
correct `Plugin::load()` call from plugin README files resulting in an error
prone process.

With the creation of the `Application` classes the differences between
applications and plugins has grown more visible. Plugins initialization has
no easy way to leverage command classes, and aliased commands. Furthermore, it
will be very difficult to amend plugins to use a dependency container in the
future as plugins are created from snippet files and global statics.

## Goals of the Solution

The new plugin initialization should aim to solve the above problems, and have
the following properties:

* Should work well with the `Application` class and be compatible with
  DI containers defined in the application, or by CakePHP in the future.
* Should avoid adding new global static features.
* Backwards compatibility with `Plugin` methods. This 'facade' class is a useful
  shortcut for accessing which plugins are loaded.
* Enable loading plugins with a single method call.
* Allow plugins to load configuration, routes, add console commands, and
  middleware automatically.
* Allow application developers to disable all of the above and handle those
  resource types manually.
