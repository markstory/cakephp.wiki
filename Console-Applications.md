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

Each added command defines their respective option parsers and sub-commands as they do today. The additional console hook lets us do the following:

1. Deprecate `ShellDispatcher` and 

* Does Application define console 'routing'?
* How does that stay backwards compatible? Autodiscovery by default?
* How does ShellDispatcher load the application? Parameter enables new CLI mode?
* What does the interface for mounting console commands look like? Look at CLImate and Symfony/Console