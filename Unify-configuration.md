# Proposal 1

Some configuration like that used for database and email configuration should be normalized with the rest of configuration in CakePHP,  instead of defining a class methods should be used on the correct container:

```php
<?php
// app/Config/database.php
use Cake\Database\ConnectionManager;

ConnnectionManager::create('default', [
   // details.
]);

// app/Config/email.php
use Cake\Network\EmailConfig;

EmailConfig::create('default', [
   // details.
]);
```

These example API's create a more congruent api to how Configure is used to manage configuration for other aspects of CakePHP.  It would also be possible to put all configuration into Configure, and have classes like `Cake\Network\Email` and `Cake\Database\ConnectionManager` get the required configuration from there as needed.  `Email.default` and `Datasource.default` would be example configuration paths.

### Pros

* Dependencies are injected.
* No global registry for configuration data.
* Many similar public methods in different classes.
* No synchronization issues.

### Cons

* No global registry for configuration data.
* Similar code in several places, although base classes could be created to handle this.


# Proposal 2

* Use `Configure` for all configuration.
* Remove all existing config() methods, as configuration will be pulled out of Configure as needed.
* Adapter based classes should all have drop() methods to drop adapters created through configuration data.
* Configuration synchronization will not be done.  Once a class reads configuration and creates adapters/does actions, drop() or other methods should be used to remove/update configured objects.

### Pros

* All classes can be lazy loaded.
* All configuration is done in one place, in one class.
* Familiarity for existing developers.
* Trivial to make all configuration ini or xml/json/yaml based.
* Simple to remember, easy to use.

### Cons

* Tighter coupling.  Many classes will depend on Configure for adapters etc.
* Dependency injection is harder as all configuration is pulled from Configure.
* Synchronization issues are possible.
