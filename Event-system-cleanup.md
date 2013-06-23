The events system [has a number of problems](https://groups.google.com/forum/#!topic/cakephp-core/rFj50gJ_Hq4) that have been well documented. In CakePHP 3.0 I hope to address many of those issues, streamlining the events system making it simpler, and more efficient.

### Major problems

* ObjectCollections are half factory, half event system. This makes them a confusing class to work with as it handles multiple jobs.
* Events have a number of backwards compatible shims that allow compatibility with CakePHP 1.x.
* Events have multiple modes/flags that make understanding what is going to happen harder.
* Listeners are bound even if they are no-ops.

### Proposed changes

There are a few changes that will need to happen to solve the biggest problems. The solution could be broken down into several steps:

1. Create new factory classes for each object type that currently uses a collection. Each factory will take an Event\EventManager as a constructor argument. This will be used to bind constructed objects into the event system.
2. Convert ObjectCollection subclasses to use factories.
3. Remove enabled/disabled features from collections. These features are rarely if ever used and are probably not useful in the long term. They can be replaced with simpler to use unsubscribe methods on the EventManager.
4. Make helpers and components bind their events directly to the EventManager using `implementedEvents()` the base classes could use reflection to determine which callbacks need to be registered. Event registration would be done in the factory object.
5. Remove object collections entirely. View and Controller will fire events using their eventmanagers.

### New factories

New factory classes for components, helpers and tasks will be needed. Behaviors are not required right not as they don't exist in 3.x yet. Each factory would be responsible for creating an object type and binding its events.

```php
<?php
class HelperFactory {
  public function create($name, $options = []) {
  }
  public function __isset($name) {
  }
  public function __get($name) {
  }
}
```

Is an example interface for the new factories. 