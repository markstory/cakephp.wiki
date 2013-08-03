*TODO* This page is in progress and incomplete.

### Problems with current Behaviors

* BehaviorCollection class needs to be updated. It uses deprecated features and relies on behavior that does not exist anymore.
* Behaviors provide two sets of features and straddle the frankenstein API. By providing both instance (validation, delete, save callbacks) and table level callbacks (find) the responsibilities get confusing and mixed up.
* Behaviors are shared across all models. This forces developers to namespace settings and properties.
* TODO - add more.

### Configuring & using behaviors

Behaviors are included and used on the `Cake\ORM\Table` classes in 3.0. Most of the old behavior features map onto the new `Table` class. Behaviors are included/configured using the `$actsAs` property as in previous versions of CakePHP:

```php
<?php
namespace App\Model;

class User extends Table {
  public $actsAs = [
    'Tree', 'Slug'
  ];
}
```

You can also pass settings into Behaviors using `$actsAs`:

```php
<?php
namespace App\Model;

class User extends Table {
  public $actsAs = [
    'Tree',
    'Slug' => ['replacement' => '-']
  ];
}
```

All settings will be passed into a Behavior's constructor method. Each Table object holds an EventManager that callbacks are bound to.

### Callback methods

Using a similar system as Helpers and Components. Behaviors should directly bind to a Table's EventManager. In addition they should use the native event subsystem like all other parts of the framework.  Callback signatures could look like:

* beforeFind()
* beforeDelete()
* afterDelete()

Validation callbacks are a tricky bit and straddle instance and table features. I'm not sure what to do with them yet.

### Mixin methods on Table objects

#### Pattern matched method names

### Entity method traits