*TODO* This page is in progress and incomplete.

### Problems with current Behaviors

* BehaviorCollection class needs to be updated. It uses deprecated features and relies on behavior that do not exist anymore.
* Behaviors provide two sets of features and straddle the frankenstein API. By providing both instance (validation) and table level callbacks (find, delete, save) the responsibilities get confusing and mixed up.
* Behaviors are shared across all models through ClassRegistry. This forces developers to namespace settings and properties.
* There are rarely used features like pattern based method matching/mapping.

### Configuring & using behaviors

Behaviors are included and used on the `Cake\ORM\Table` classes in 3.0. Most of the old behavior features map onto the new `Table` class. Behaviors are included/configured using addBehavior() method. 

```php
<?php
namespace App\Model;

class User extends Table {
  public function initialize() {
     $this->addBehavior('Tree');
     $this->addBehavior('Sluggable');
  }
}
```

You can also pass settings into Behaviors:

```php
<?php
namespace App\Model;

class User extends Table {
  public function initialize() {
     $this->addBehavior('Tree');
     $this->addBehavior('Sluggable', ['replacement' => '-']);
  }  
}
```

All settings will be passed into a Behavior's constructor method. Each Table object has an EventManager that behaviors directly bind callbacks to.

The `$actsAs` property will not be supported. Using methods solves a few problems:

* PHP is not a good language for declarative interfaces as the parser limits what can be done.
* Functions are always required to allow runtime modifications, creating duplication between the declarative and function based interfaces.


### Callback methods

Using a similar system as Helpers and Components. Behaviors will directly bind to a Table's EventManager. In addition they will use the native event subsystem like all other parts of the framework.  Callback signatures could look like:

* beforeFind(Event $event, Query $query)
* beforeDelete(Event $event, Entity $entity)
* beforeSave(Event $event, Entity $entity)
* afterSave(Event $event, Entity $entity)
* afterDelete(Event $event, Entity $entity)

Each callback receiving an Entity would be getting the record/entity being operated on. Stopping any before event will cancel the originating operation. For example `return false` from a beforeSave() listener would result in the Entity not being persisted.

The former `setup` and `cleanup` events will be replaced with constructor and destructor logic. With Behaviors not being shared, this is much simpler than before. The constructor for `Cake\ORM\Behavior` would be:

```php
public function __construct(Table $entity, array $settings)
```

The destructor would be a standard object destructor.

#### Validation callbacks

Validation callbacks are a tricky bit and straddle instance and table features. I'm not sure what to do with them yet.

**TODO** Figure out what to do with the validation callback.

### Mixin methods on Table objects

Regexp based mixin methods are rarely used and are not worth bringing forward as they create a clunky API with unused features. As in previous versions of CakePHP Behaviors can provide mixin methods via `Table::__call()`. An example mixin method would look like:

```php
public function slugify($param1, $param2)
```

Behaviors that need access to the table instance, should retain a reference in their constructor.


### Scoped finders

A feature gap in previous versions of CakePHP was that behaviors were not able to easily add custom finder types. In CakePHP 3.0 this will be easy to do.

By implementing `findXXX` methods behaviors can effortlessly add new scoped finders to a Table object. Table will automatically delegate methods that match to the appropriate behaviors.

In the case where two behaviors provide the same method or finder an exception will be thrown when the second behavior is attached. For example a SoftDelete behavior could provide `find('deleted')` in the following way:

```php
<?php
class SoftDeleteBehavior extends Behavior {
  public function findDeleted(Query $query, $options = []) {
    // add conditions.
  }
}
```

## Behavior registry

Behaviors would be loaded, and accessed through a registry, much like other features in CakePHP. Using a registry allows a uniform API with helpers, components, and tasks. In addition to the standard registry features, BehaviorRegistry would provide the following methods:

- `hasMethod($method)` Check to see if any Behavior in the registry can handle the named method.
- `call($method, $...args)` Invoke a behavior method.

## New behaviors

The current timestamping and countercache features of models should be extracted into behaviors. This allows these features to be opt-in and replaceable by userland implementations.

## Implementation ideas

Behavior mixins and scoped finders would be supported by modifications `__call` and `callFinder`. A sample implementation could be:

```php
<?php
	public function __call($method, $args) {
		$query = null;
		if (isset($args[0]) && $args[0] instanceof Query) {
			$query = array_shift($args);
		}
		$options = array_shift($args) ?: [];
		if ($this->Behaviors->hasMethod($method)) {
			return $this->Behaviors->call($method, $args);
		}
		return $this->callFinder($method, $query, $options);
	}

	public function callFinder($type, Query $query = null, $options = []) {
		$finder = 'find' . ucfirst($type);
		if ($this->Behaviors->hasMethod($finder)) {
			return $this->Behaviors->call($method, $query, $options);
		}
		if (!method_exists($this, $finder)) {
			throw new \BadMethodCallException(
				__d('cake_dev', 'Unknown table method %s', $type)
			);
		}
		if ($query === null) {
			return $this->find($type, $options);
		}
		return $this->{'find' . ucfirst($type)}($query, $options);
	}
```


### Entity method traits

In old versions of CakePHP entities did not exist. Because of this some behaviors implemented entity level logic using the Frankenstein API. In 3.0 there will be separate Table/Entity objects. As such horizontally re-usable logic in Entities can be accomplished using native traits.

Traits easily enable custom setter and getter functions for behavior specific properties or added columns. 