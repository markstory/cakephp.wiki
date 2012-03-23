The Router is an important, powerful and frequently used piece of CakePHP.  It is not without its problems though.

### Problems

* Reverse routing is slow.  With many connected routes, reverse routing can be slow, as its a linear search across all connected routes.
* Named parameters are a mess.  They are an unconventional way to build URL's that aren't implemented or supported by any other tools. They break the ideas of 'convention over configuration', as they are not a convention shared anywhere else on the internet.  This makes it difficult for other tools to parse and generate. In addition to this, named parameters incur some overhead when routes are matched, as various filtering steps are required.
* Prefixes are poorly implemented.  I feel that prefixes could be better implemented as sub-namespaces.  This would result in smaller, easier to test code as admin/other methods are separate and contained.

### Possible solutions

#### Named routes

Named routes, even if the names are not entirely unique, can speed up reverse routing.  By reducing the set of routes that needs to be traversed.  Using a bucketed array, routes with the same name could be put into sets that could be traversed.  If no names are provided, a linear search would be done.

Names could be explicit, or generated based on the route template.

```php
<?php
// Explicit name.
Router::connect('/:controller/:action/*', array(), array('_name' => 'Controller::_action'));

// Generated name. Results in 'Posts::_action'
Router::connect('/posts/:id/:action', array('controller' => 'posts'));
```

Generated names use the controller + action to create a name.  If a controller action has multiple routes that point to it, those routes are added to a single collection.  When reverse routing only the routes for a give plugin.controller::action are considered.  In many cases this will only match against one route.  Routes also fallback in a reliable order.  If `Posts::index` was matched the following keys would be attempted:

* Posts::index
* Posts::_action
* Controller::_action

If no routes are found for any fallbacks, an exception is raised.  Plugin routes fallback in a similar fashion but with the Plugin prefix always present.

### Reverse Routing examples

```php
<?php
// foo is unknown, and not a route element.
// There is also a matching route for Posts::index
// so the extra params become a query string parameter.
Router::url('Posts::index', array('foo' => 'bar'));
// Creates /posts/index?foo=bar

// lang is a url segment.
// Plugin.Foo allows plugin / sub-namespace access.
Router::url('Plugin.Posts::index', array('lang' => 'en'));
// Creates /plugin/posts/en/index

// Create a url for App\Controller\Admin\PostsController.
Router::url('Admin.Posts::index', array('lang' => 'en'));
// Creates /admin/posts/en/index
```

Reverse routing could use the following pseudo code:

```
If the url has a name, and exact match in the hashtable.
  Loop over each route in the matching set.
    If a route matches, return the generated url
Try the first fallback route name and
  Loop over matching routes
    If a route matches, return the generated url.
Try each subsequent fallback.
If no matches are found raise an exception.
```

Once routes have been limited to those matching the controller + action, route matching could follow the following pseudo-code:

```
If the route is not greedy, and there are numeric keyed values
  return false
If the route has additional route elements, check for their presence.
  If all the required keys are not present in the url
    return false.
Remove route element keys from the url.
Populate the route template.
If there are passed arguments, append those.
Append the serialized query string.
```

#### Backwards compatibility

Since most urls do not use the `Controller::action` format, the existing controller, action, and plugin keys could be used to create the controller name.  Then normal reverse routing would apply.

### Handling parameters

While named parameters have been removed, passed arguments could live on.  Route parameters with numeric keys, would be treated as passed arguments, and appended to the end of greedy routes.  Non greedy routes, will not be matched by arrays containing numeric keys.  Values with string keys will be treated as query string parameters, and are acceptable for any type of route.