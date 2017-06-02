The `Application` class added in 3.3 is not currently used in the CLI context. This will prevent `Application` from being the canonical way to bootstrap an application, load configuration, define routing and more. To remedy this the Console entry point needs to start using `Application`.

## Application::console hook

The `Application::console()` hook is called after bootstrapping is complete, and is passed a `CommandCollection` that allows commands to be added and aliases to be set

```php
public function console(CommandCollection $collection)
{
   $collection->add('bake', BakeShell::class);
   $collection->add('asset_compress' AssetCompressShell::class);

   // Auto-discover commands in the app/plugin (current behavior)
   $collection->autoDiscover();

   return $collection;
}
```

In addition to the hook method a `Console.buildCommands` event would be emitted to enable plugins to register commands through the global event listener. This mirrors the `Server.buildMiddleware` event for the HTTP server.

Each added command defines its option parser and sub-commands as they do today. The additional console hook lets users define the commands they want loaded, with short aliases, and load commands from plugins. It also makes it easier to split the console libraries into a standalone library.

:warning: Finish off what the interface of CommandCollection looks like.

## Deprecate and replace ShellDispatcher

`ShellDispatcher` is the current entry point into the console environment. To preserve full backwards compatibility, `ShellDispatcher` would be left unchanged. A new class `Cake\Console\CommandRunner` would be added. This new class would be responsible for:

1. Accepting an `Application` instance and `$argv`.
2. Use `Application::bootstrap()` to bootstrap the application
3. Use `Application::routes()` to load the HTTP routing so URL generation works.
4. Use `Application::console()`` to load the console routing.
5. Use the created CommandCollection to dispatch the CLI command.

## Rename Shell to Command

To better fit the conventional names used across other frameworks and libraries, `Cake\Console\Shell` should be renamed to `Cake\Console\Command`.

## Backwards Compatibility for upgrading applications

By leaving the old ShellDispatcher alone, we ensure backwards compatibility. Upgrading applications would replace `bin/cake.php` with a new file from the skeleton, and implement the `console()` hook in their Application if the default auto-discovery was not sufficient.