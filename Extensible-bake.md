Bake comes with several built in tasks. While these tasks are quite handy userland plugins or applications might want to include other generator tasks.

When bake is starting, it could scan the application and all plugins for suitable tasks and include them as subtasks of BakeShell.

## Finding suitable tasks

For each installed plugin the Bake could scan the `Console/Command/Task/` directory for any tasks that extend `BakeTask`. Matching classes would be collected and added to BakeShell's Task list. The scanning order would be:

1. CakePHP core
2. Application
3. Plugins

Since duplicates could be created if two plugins contain a task with the same name, duplicates would be ignored. For example if PluginA and PluginB both provide a `CellTask` the task from PluginA would be used and PluginB's would be ignored.  Duplicates between the core and app would be resolved later by the classname resolver. Plugin tasks would replace core ones.