The `Application` class added in 3.3 is not currently used in the CLI context. This will prevent `Application` from being the canonical way to bootstrap an application, load configuration, define routing and more. To remedy this the Console entry points need to start using `Application`.

## TODO

* Does Application define console 'routing'?
* How does that stay backwards compatible? Autodiscovery by default?
* How does ShellDispatcher load the application? Parameter enables new CLI mode?
* What does the interface for mounting console commands look like? Look at CLImate and Symfony/Console