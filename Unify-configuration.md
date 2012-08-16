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


# Proposal 2

Use configure for all configuration