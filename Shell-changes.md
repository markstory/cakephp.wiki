## Console changes

### Backwards incompatible Shell API changes

- Shell no longer has an `AppModel` instance.  This `AppModel` instance was not correctly built and was problematic
- `Shell::_loadDbConfig()` has been removed.  It was not generic enough to stay in Shell.  You can use the `DbConfigTask` if you need to ask the user to create a db config.
- Shells no longer use `$this->Dispatcher` to access stdin, stdout, and stderr.  They have `ConsoleOutput` and `ConsoleInput` objects to handle that now.
- Shells lazy load tasks, and use `TaskCollection` to provide an interface similar to that used for Helpers, Components, and Behaviors for on the fly loading of tasks.
- `Shell::$shell` has been removed.
- `Shell::_checkArgs()` has been removed. Configure a `ConsoleOptionParser`
- Shells no longer have direct access to `ShellDispatcher`.  You should use the `ConsoleInput`, and `ConsoleOutput` objects instead.  If you need to dispatch other shells, see the section on 'Invoking other shells from your shell'.

### Backwards incompatible ShellDispatcher API changes

- `ShellDispatcher` no longer has stdout, stdin, stderr file handles.
- `ShellDispatcher::$shell` has been removed.
- `ShellDispatcher::$shellClass` has been removed.
- `ShellDispatcher::$shellName` has been removed.
- `ShellDispatcher::$shellCommand` has been removed.
- `ShellDispatcher::$shellPaths` has been removed, use `App::path('shells');` instead.
- ShellDispatcher no longer uses 'help' as a magic method that has special status. Instead use the `--help/-h` options, and an option parser.

### Backwards incompatible Shell Changes

- Bake's ControllerTask no longer takes `public` and `admin` as passed arguments.  They are now options, indicated like `--admin` and `--public`

Its recommended that you use the help on shells you use to see what if any parameters have changed.

### app/Console

app/Console is a new directory in 2.0.  It contains a cake executable for windows and *nix system.  This removes the need to add cake to your PATH in order to easily access the cake console.  From inside an app dir.

	Console/cake bake

Would start up the bake shell.

### app/Console/Command

Application shells no longer live in `app/vendors/shells`.  They should be moved to `app/Console/Command`.  CakePHP will still look for shells in `app/vendors/shells`, but support for is deprecated and will be dropped next version.  Additionally you can put tasks and templates in app/Console.

- app/Console/Command/ - Where shells live
- app/Console/Command/Task - Where tasks live
- app/Console/templates/<name> - Application specific code generation templates.

### Plugin shells

Plugin shells should also be moved to `$plugin_name/Console/Command/` instead of `$plugin_name/vendors/shells`. This was done to make the directories more consistent with app, and cake internals.

## New Lib features

### String::wrap()

`String::wrap()` was added to help making fixed width formatting of text easier. Its used in Shells whenever you use `Shell::wrapText()`

### debug()

`debug()` no longer outputs html in the console.  Instead it makes output like the following

	########## DEBUG ##########
	Array
	(
	    [0] => test
	)
	###########################

This should improve readability of `debug()` on the command line.

## New Console/Shell Features

CakePHP has had a console framework since 1.2.  For 2.0 that framework was heavily re-factored and de-coupled. Several features have been introduced as separate classes.

- ConsoleOutput - For outputting console content.
- ConsoleInput - For getting user input in the console.
- ConsoleOptionParser - For defining command line API's to your shells, and providing help and parameter validation.
- TaskCollection - A loader for loading tasks.

Additional new features have been introduced on `Shell` as well.

### Plugin tasks

Tasks can now be loaded from plugins using the plugin dot syntax.

	public $tasks = array('ProgressBar.ProgressBar');

Would allow your Shell/Task to access $this->ProgressBar which will load and construct the task from inside the ProgressBar Task.

### Task chains can be infinite in depth

Previously getting Tasks of Tasks working required some workarounds.  Tasks and Shells now use TaskCollection to lazily load tasks.  This allows task chains to be traversed indefinitely.

### Loading tasks on the fly with TaskCollection

You can load tasks on the fly using the Task collection object.  You can load tasks that were not declared in `$tasks` this way.

	$Project = $this->Tasks->load('Project');

Would load and return a `ProjectTask` instance.  You can load tasks from plugins using 

	$ProgressBar = $this->Tasks->load('ProgressBar.ProgressBar');


## ConsoleOutput

ConsoleOutput is a new class for 2.0.  It encapsulates styling and outputting content from shells.  It replaces the `stderr()` and `stdout()` methods on `ShellDispatcher`.  Usually you won't have to directly interact with it, as you can just use the `out()`, `err()` and `error()` methods on your Shell.  The addition of ConsoleOutput means you can now style console output using [ansi colours](http://en.wikipedia.org/wiki/ANSI_escape_code) and formatting.

### Styling output

Styling output is done by including tags - just like html - in your output.  ConsoleOutput will replace these tags with the correct ansi code sequence, or remove the tags if you are on a console that doesn't support ansi codes. There are several built in styles, and you can create more.  The built in ones are

- `error` Error messages. Red underlined text.
- `warning` Warning messages. Yellow text.
- `info` Informational messages. Cyan text.
- `comment` Additional text. Blue text.

You can create additional styles using `$this->stdout->styles()`.  To declare a new output style you could do:

	$this->stdout->styles('flashy', array('text' => 'magenta', 'blink' => true));

This would then allow you to use a `<flashy>` tag in your shell output, and if ansi colours are enabled, the following would be rendered as blinking magenta text `$this->out('<flashy>Whoooa</flashy> Something went wrong');`.  When defining styles you can use the following colours for the `text` and `background` attributes:

- black
- red
- green
- yellow
- blue
- magenta
- cyan
- white

You can also use the following options as boolean switches, setting them to a truthy value enables them.

- bold
- underline
- blink
- reverse

Adding a style makes it available on all instances of ConsoleOutput as well, so you don't have to redeclare styles for both stdout and stderr objects.

### Turning off colouring

Although colouring is pretty awesome, there may be times when you want to turn it off, or force it on.

	$this->output->outputAs(ConsoleOutput::RAW);

The above will put the output object into raw output mode.  In raw output mode, no styling is done at all.  There are three modes you can use.

- `ConsoleOutput::RAW` - Raw output, no styling or formatting will be done. This is a good mode to use if you are outputting XML or, want to debug why your styling isn't working.
- `ConsoleOutput::PLAIN` - Plain text output, known style tags will be stripped from the output.
- `ConsoleOutput::COLOR` - Output with color escape codes in place.

By default on *nix systems ConsoleOutput objects default to colour output.  On windows systems, plain output is the default unless the `ANSICON` environment variable is present. 


## Console Input

Console input replaces `ShellDispatcher::stdin()` and is just a simple wrapper around the filehandle for `php://stdin`.

## ConsoleOptionParser

Console option parsing in CakePHP has always been a little bit different from everything else on the command line.  For 2.0 `ConsoleOptionParser` helps provide a more familiar command line option and argument parser. It greatly enhances the option parsing in CakePHP and allows you to easily generate help output which has always been another sore point for CakePHP console applications.

### Configuring the ConsoleOptionParser

The console framework gets your shell's option parser by calling `$this->getOptionParser()`.  Overriding this method allows you to configure the OptionParser to match the expected inputs of your shell.  You can also configure subcommand option parsers, which allow you to have different option parsers for subcommands and tasks.  The ConsoleOptionParser implements a fluent interface and includes methods for easily setting multiple options/arguments at once.

	public function getOptionParser() {
		$parser = parent::getOptionParser();
		//configure parser
		return $parser;
	}

### Adding arguments

Positional arguments are frequently used in command line tools, and `ConsoleOptionParser` allows you to define positional arguments as well as make them required.  You can add arguments one at a time with `$parser->addArgument();` or multiple at once with `$parser->addArguments();`

	$parser->addArgument('model', array('help' => 'The model to bake'));

You can use the following options when creating an argument:

- `help` The help text to display for this argument.
- `required` Whether this parameter is required.
- `index` The index for the arg, if left undefined the argument will be put onto the end of the arguments. If you define the same index twice the first option will be overwritten.
- `choices` A array of valid choices for this argument.  If left empty all values are valid. An exception will be raised when parse() encounters an invalid value.

Arguments that have been marked as required will throw an exception when parsing the command if they have been omitted. So you don't have to handle that in your shell.

If you have an array with multiple arguments you can use `$parser->addArguments()` to add multiple arguments at once.

	$parser->addArguments(array(
		'node', array('help' => 'The node to create', 'required' => true),
		'parent' => array('help' => 'The parent node', 'required' => true)
	));

As with all the builder methods on ConsoleOptionParser, addArguments can be used as part of a fluent method chain.

#### Validating arguments

In the past you could use `Shell::_checkArgs()` to check that you had received the correct number of arguments.  In 2.0 Shell::_checkArgs() has been removed. Instead you should use the `required` flag when creating arguments, and use sub-parsers for individual commands on your shell.  Additional you can use `choices` to force an argument to be from a list of valid choices.

	$parser->addArgument('type', array(
		'help' => 'The type of node to interact with.',
		'required' => true,
		'choices' => array('aro', 'aco')
	));

The above will create an argument that is required and has validation on the input.  If the argument is either missing, or has an incorrect value an exception will be raised and the shell will be stopped.

### Adding Options

Options or flags are also frequently used in command line tools.  In the past CakePHP only supported one format of option `-foo`.  This style of option is unlike most other command line tools, and no support for short aliases was provided.  `ConsoleOptionParser` supports creating options with short aliases, supplying defaults and creating boolean switches. Options are created with either `$parser->addOption()` or `$parser->addOptions()`.

	$parser->addOption('connection', array(
		'short' => 'c'
		'help' => 'connection',
		'default' => 'default'
	));

The above would allow you to use either `cake myshell --connection=other`, `cake myshell --connection other`, or `cake myshell -c other` when invoking the shell.  You can also create boolean switches, these switches do not consume values, and their presence just enables them in the parsed parameters.

	$parser->addOption('no-commit', array('boolean' => true));

With this option, when calling a shell like `cake myshell --no-commit something` the no-commit param would have a value of true, and 'something' would be a treated as a positional argument.  The built-in `--help`, `--verbose`, and `--quiet` options use this feature.

When creating options you can use the following options to define the behavior of the option:

- `short` - The single letter variant for this option, leave undefined for none.
- `help` - Help text for this option.  Used when generating help for the option.
- `default` - The default value for this option.  If not defined the default will be true.
- `boolean` - The option uses no value, its just a boolean switch. Defaults to false.
- `choices` An array of valid choices for this option.  If left empty all values are valid. An exception will be raised when parse() encounters an invalid value.

If you have an array with multiple options you can use `$parser->addOptions()` to add multiple options at once.

	$parser->addOptions(array(
		'node', array('short' => 'n', 'help' => 'The node to create'),
		'parent' => array('short' => 'p', 'help' => 'The parent node')
	));

As with all the builder methods on ConsoleOptionParser, addOptions is can be used as part of a fluent method chain.

### Validating options

Options can be provided with a set of choices much like positional arguments can be.  When an option has defined choices, those are the only valid choices for an option.  All other values will raise an `InvalidArgumentException`.

	$parser->addOption('accept', array(
		'help' => 'What version to accept.',
		'choices' => array('working', 'theirs', 'mine')
	));

### Using boolean options

Options can be defined as boolean options, which are useful when you need to create some flag options.  Like options with defaults, boolean options always include themselves into the parsed parameters.  When the flags are present they are set to true, when they are absent false.

	$parser->addOption('verbose', array(
		'help' => 'Enable verbose output.',
		'boolean' => true
	));

The following option would result in `$this->params['verbose']` always being available.  This lets you omit `empty()` or `isset()` checks for boolean flags.

	if ($this->params['verbose']) {
		// do something
	}

Since the boolean options are always defined as `true` or `false` you can omit additional check methods.

### Adding subcommands

Console applications are often made of subcommands, and these subcommands may require special option parsing and have their own help.  A perfect example of this is `bake`.  Bake is made of many separate tasks that all have their own help and options.  `ConsoleOptionParser` allows you to define subcommands and provide command specific option parsers so the shell knows how to parse commands for its tasks.

	$parser->addSubcommand('model', array(
		'help' => 'Bake a model',
		'parser' => $this->Model->getOptionParser()
	));

The above is an example of how could provide help and a specialized option parser for a shell's task. By calling the Task's `getOptionParser()` we don't have to duplicate the option parser generation, or mix concerns in our shell.  Adding subcommands in this way has two advantages.  First it lets your shell easily document its subcommands in the generated help, and it also allows easy access to the subcommand help.  With the above subcommand created you could call `cake myshell --help` and see the list of subcommands, and also run `cake myshell model --help` to view the help for just the model task.

When defining a subcommand you can use the following options:

- `help` - Help text for the subcommand.
- `parser` - A ConsoleOptionParser for the subcommand.  This allows you to create method specific option parsers.  When help is generated for a subcommand, if a parser is present it will be used. You can also supply the parser as an array that is compatible with `ConsoleOptionParser::buildFromArray()`

Adding subcommands can be done as part of a fluent method chain.

### Building a ConsoleOptionParser from an array

As previously mentioned, when creating subcommand option parsers you can define the parser spec as an array and use `ConsoleOptionParser::buildFromArray($spec);`.  This can help make building subcommand parsers easier, as everything is an array.

	$parser->addSubcommand('check', array(
		'help' => __('Check the permissions between an ACO and ARO.'),
		'parser' => array(
			'description' => array(
				__("Use this command to grant ACL permissions. Once executed, the ARO "),
				__("specified (and its children, if any) will have ALLOW access to the"),
				__("specified ACO action (and the ACO's children, if any).")
			),
			'arguments' => array(
				'aro' => array('help' => __('ARO to check.'), 'required' => true),
				'aco' => array('help' => __('ACO to check.'), 'required' => true),
				'action' => array('help' => __('Action to check'))
			)
		)
	));

Inside the parser spec, you can define keys for `definition`, `arguments`, `options`, and `epilog`.  You cannot define subcommands inside an array style builder.  The values for arguments, and options, should follow the format that ConsoleOptionParser::addArguments() and ConsoleOptionParser::addOptions use.  You can also use buildFromArray on its own, to build an option parser.

	public function getOptionParser() {
		return ConsoleOptionParser::buildFromArray(array(
			'description' => array(
				__("Use this command to grant ACL permissions. Once executed, the ARO "),
				__("specified (and its children, if any) will have ALLOW access to the"),
				__("specified ACO action (and the ACO's children, if any).")
			),
			'arguments' => array(
				'aro' => array('help' => __('ARO to check.'), 'required' => true),
				'aco' => array('help' => __('ACO to check.'), 'required' => true),
				'action' => array('help' => __('Action to check'))
			)
		));
	}

### Configuring an option parser with the fluent interface

All of the methods that configure an option parser can be chained, allowing you to define an entire option parser in one series of method calls.

	$parser->addArgument('type', array(
		'help' => 'Either a full path or type of class (model, behavior, controller, component, view, helper)'
	))->addArgument('className', array(
		'help' => 'A CakePHP core class name (e.g: Component, HtmlHelper).'
	))->addOption('method', array(
		'short' => 'm',
		'help' => __('The specific method you want help on.')
	))->description(__('Lookup doc block comments for classes in CakePHP.'));

The methods that allow chaining are:

- description()
- epilog()
- command()
- addArgument()
- addArguments()
- addOption()
- addOptions()
- addSubcommand()
- addSubcommands()

## Getting help from shells

With the addition of ConsoleOptionParser getting help from shells is done in a consistent and uniform way. By using the `--help` or -`h` option you can view the help for any core shell, and any shell that implements a ConsoleOptionParser.

    cake bake --help
    cake bake -h

Would both generate the help for bake.  If the shell supports subcommands you can get help for those in a similar fashion.

    cake bake model --help
    cake bake model -h

This would get you the help specific to bake's model task.

### Getting help as XML

When building automated tools or development tools that need to interact with CakePHP shells, its nice to have help available in a machine parse-able format.  The ConsoleOptionParser can provide help in xml by setting an additional argument.

    cake bake --help xml
    cake bake -h xml

The above would return an XML document with the generated help, options, arguments and subcommands for the selected shell.  A sample XML document would look like:

```xml
<?xml version="1.0"?>
<shell>
	<commmand>bake fixture</commmand>
	<description>Generate fixtures for use with the test suite. You can use `bake fixture all` to bake all fixtures.</description>
	<epilog>Omitting all arguments and options will enter into an interactive mode.</epilog>
	<subcommands/>
	<options>
		<option name="--help" short="-h" boolean="1">
			<default/>
			<choices/>
		</option>
		<option name="--verbose" short="-v" boolean="1">
			<default/>
			<choices/>
		</option>
		<option name="--quiet" short="-q" boolean="1">
			<default/>
			<choices/>
		</option>
		<option name="--count" short="-n" boolean="">
			<default>10</default>
			<choices/>
		</option>
		<option name="--connection" short="-c" boolean="">
			<default>default</default>
			<choices/>
		</option>
		<option name="--plugin" short="-p" boolean="">
			<default/>
			<choices/>
		</option>
		<option name="--records" short="-r" boolean="1">
			<default/>
			<choices/>
		</option>
	</options>
	<arguments>
		<argument name="name" help="Name of the fixture to bake. Can use Plugin.name to bake plugin fixtures." required="">
			<choices/>
		</argument>
	</arguments>
</shell>
```
### Invoking other shells from your shell

Shells no longer have direct access to the ShellDispatcher any more through `$this->Dispatch`.  There are still many cases where you will want to invoke one shell from another though.  `Shell::dispatchShell()` gives you the ability to call other shells by providing the `argv` for the sub shell.  You can provide arguments and options either as var argsor as a string.

	// As a string
	$this->dispatchShell('schema create Blog --plugin Blog');
	
	// As an array
	$this->dispatchShell('schema', 'create',  'Blog', '--plugin',  'Blog');

The above shows how you can call the schema shell to create the schema for a plugin from inside your plugin's shell.
