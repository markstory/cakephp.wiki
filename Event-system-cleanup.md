The events system [has a number of problems](https://groups.google.com/forum/#!topic/cakephp-core/rFj50gJ_Hq4) that have been well documented. In CakePHP 3.0 I hope to address many of those issues, streamlining the events system making it simpler, and more efficient.

### Major problems

* ObjectCollections are half factory, half event system. This makes them a confusing class to work with as it handles multiple jobs.
* Events have a number of backwards compatible shims that allow compatibility with CakePHP 1.x.
* Events have multiple modes/flags that make understanding what is going to happen harder.
* Listeners are bound even if they are no-ops.

### Proposed changes

There are a few changes that will need to happen to solve the biggest problems. The solution could be broken down into several steps:

1. Update collection objects to reflect new factory class design. Each factory will take an Event\EventManager as a constructor argument. This will be used to bind constructed objects into the event system.
2. Retrofit ObjectCollection subclasses to use new factory classes.
3. Remove enabled/disabled features from collections. These features are rarely if ever used and are probably not useful in the long term. They can be replaced with simpler to use unsubscribe methods on the EventManager.
4. Make helpers and components bind their events directly to the EventManager using `implementedEvents()` the base classes could use reflection to determine which callbacks need to be registered. Event registration would be done in the factory object.
5. Remove object collections entirely. View and Controller will fire events using their eventmanagers. View and Controller will replace $this->Helpers & $this->Components with factory instances.
6. Update TaskCollection to be a simple factory.
7. Update LogEngineCollection to be a simpler Collection class, with a factory method. LogEngineCollection does not use the event/trigger feature at all and doesn't need them in the future. Ideally it would implement the iterator interface to allow for more concise internals.

### Updated collection objects

Updated factory classes for components, helpers and tasks will be needed. Behaviors are not required right not as they don't exist in 3.x yet. Each factory would be responsible for creating an object type and binding its events. Tasks don't have events so there is no need to handle events there.

```php
<?php
class HelperFactory {

  public function __construct(EventManager $eventManager, View $view) {

  }

  // Create a new helper instance.
  // Bind event helper to the eventManager.
  public function create($name, $options = []) {
  }

  // Check for a loaded helper and lazy load if necessary.
  public function __isset($name) {
  }

  // Get a loaded helper, or load one if necessary.
  public function __get($name) {
  }

}
```

Is an example interface for the new factories. The `__isset` & `__get` methods allow the factories to retain the existing lazy-load functionality of the existing ObjectCollections. Primary helpers/components would still be eagerly loaded so event handlers are properly registered, but helpers of helpers and components of components would continue to be lazy loaded.


### Slimmed down events

The events subsystem has a number of features that were added to permit backwards compatibility with old/current stable releases. These shims should be removed in 3.0. Instead all helper/component callbacks will receive a the `$event` object as the first argument. All other payload arguments will be provided as well. Example call signatures would look like:

```
ExampleHelper::beforeRender(Event $event, $viewFile)
ExampleComponent::beforeRender(Event $event, Controller $controller)
```

The following features would be removed from the event system:

* break
* breakOn
* modParams
* collectReturn
* omitSubject
* passParams

By default all events would use the `passParams` feature that is optional today. Events could be stopped either by using `$event->stopPropagation()` or `return false` just like today.

### More efficent event binding

Currently all events are fired on all objects even if the handling methods are noops. Ideally only implemented handlers would be fired. Since helpers + components would be directly bound to the EventManager, they should use `implementedEvents()`. Helpers/Components could use some simple reflection and a list of events -> methods to generate the final event bindings.

Once helpers/components are directly bound to the EventManager events would be fired against it. Example controller/view code would look like:

```php
<?php
// Trigger events in a controller
$event = new Event('Controller.beforeRender', $this);
$this->eventManager()->dispatch($event);

// Trigger events in a view
$event = new Event('View.beforeLayout', $this, $layoutFile);
$this->eventManager()->dispatch($event);
```

Some pseudo-code that could possibly work in Helper might be:

```php
<?php
public $eventToMethodMap = [
   'View.beforeRender' => 'beforeRender',
   'View.afterRender' => 'afterRender',
   // More.
];

public function implementedEvents() {
  $bind = [];
  foreach ($this->eventToMethodMap as $event => $method) {
    if (method_exists($this, $method) {
      $bind[$event] = $method;
    }
  }
  return $bind;
}
```

### Clearing events on destruct

When a View or Controller is destructed it should always loop over the loaded helpers/components and remove any bound events. This will help prevent memory leaks.


### Relevant changelog items

* No more enabled/disabled get/set methods on Collection/Factory objects.
* Many options removed from Event subsystem.
* passParams is always on now, and there is no way to disable it.
* Helpers now directly bind to event managers.
