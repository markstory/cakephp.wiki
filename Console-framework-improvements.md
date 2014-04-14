The cake console has been iteratively improved in each of the major CakePHP releases. There are still a few opportunities to improve the console for 3.0.

### CLI bootstrap file in app skeleton

CLI context is often different from web context. Logging will be different, and additional cli command bootstrapping code may need to be loaded. To this end, an empty `cli_bootstrap.php` file could be included in the app skeleton. This would give an easy place for developers to hook their CLI only logic into.

### Options and arguments

* Args passed to shell methods - The non-option arguments for console commands should be passed to the shell methods like controller actions.
* The `--root`, `--app`, and `--working` options are no longer required. Since CakePHP 3.0 won't have shared libraries these arguments become less important and mostly bloat.

Shell/task methods will get positional arguments passed to their methods. Options will be available on `$this->params['verbose']`.

The `verbose` and `quiet` options are used as a convention to control the output level of console commands.

### Subcommand handling

Currently CakePHP makes every public method callable from the terminal. Much like controllers this is a balance of ease of use and being explicit. Currently the console libraries have no way of hiding public actions. A possible improvement would be to leverage the existing subcommands in the option parsers.

* If a shell has no defined subcommands, all public methods can be called from the terminal.
* If a shell defines subcommands, only those methods/tasks will be callable.
  * If a subcommand could match a task name, or a public method, the Task will be called. Tasks will have their main() called when they are set as a subcommand.
  * Tasks invoked as subcommands will have positional arguments sent to their main() method.
* Tasks cannot be directly called unless they are exposed through subcommands.


### Command names and aliases

By default the existing routing would be used for app/plugin commands. However, plugin or app shells can define shorter command aliases. Connected aliases would be looked at *only if* matching an app/core shell fails. For example:

```php
// In the asset_compress plugin bootstrap.
if (php_sapi_name() === 'cli') {
  ShellDispatcher::alias('asset', 'asset_compress.asset_compress');
}
```

This would enable `Console/cake asset` to be callable. If however, an application defines an `asset` shell, that shell will be used instead. Aliased shells can still be invoked from their original name as well. The aliased forms would also be output by the CommandListShell.

### Events

Perhaps this should wait until 3.1? 