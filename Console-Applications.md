The `Application` class added in 3.3 is not currently used in the CLI context. This will prevent `Application` from being the canonical way to bootstrap an application, load configuration, define routing and more. To remedy this the Console entry points need to start using `Application`.

## Application::console hook

The `Application::console()` hook is passed a `CommandCollection` that allows commands to be added and aliases to be set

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

In addition to the hook method a `Console.buildCommands` event would be emitted to enable plugins to register commands by default.

Each added command defines their respective option parsers and sub-commands as they do today. The additional console hook lets us do the following:

1. Deprecate the existing bootstrap process and rely on `Application`
2. Use `Application::bootstrap()` to bootstrap the application
3. Use `Application::routes()` to load the HTTP routing so URL generation works.
4. Use `Application::console()`` to load the console routing.
5. Use the created CommandCollection to dispatch the CLI command.

:warning: Finish off what the interface of CommandCollection looks like.

### Changes to ShellDispatcher

:warning: Build this.

### Backwards Compatibility for upgrading applications

* :warning: How does that stay backwards compatible? Autodiscovery by default?