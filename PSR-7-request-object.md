In 3.3, we added a PSR7 'bridge' component. For 3.4, and beyond I'm proposing that `Cake\Network\Request` also implement the PSR7 `ServerRequestInterface`. This provides a few benefits:

* Consistency across the framework. Both middleware and controllers/components have access to the PSR7 interface methods.
* More immutable objects. Immutable objects have some nice benefits and having more of them feels like a good thing.
* Less duplication. Currently our request object, and the PSR7 transformer duplicates a significant amount of code with the diactoros. By adopting the PSR7 features in `Cake\Network\Request` we would be able to remove a large chunck of duplicate code.

I also feel that the PSR7 interfaces help promote consistency across the various PHP frameworks, which is beneficial to new users who have used other PHP frameworks. We of course will continue to offer 'sugar' methods that make using the lower level APIs simpler.

## Dealing with Mixed Mode Requests

Currently out request objects are mutable, while the PSR7 requests are *immutable*. Bridging this gap will not be feasible. Instead we should continue to honor in-place mutation for the existing methods, and offer new immutable interfaces. The various methods to manipulate request data would have their setter mode deprecated.

## Combined Getter/Setters

The various methods to manipulate request data would have their setter mode deprecated. The existing get mode would remain unchanged, while we'd introduce new methods for the setter mode in the conventional PSR7 style:

```php
// The following would become deprecated
$request->data('Post.title', 'Some title');
$request->query('page', 2);
$request->param('controller', 'Articles');
```

New setters would be introduced:

```php
$request = $request->withData('Post.title', 'Some title');
$request = $request->withQuery('page', 2);
$request = $request->withParam('controller', 'Articles');
```

## Deprecate ArrayAccess methods

The ArrayAccess interface was added in 2.x to provide an easier upgrade path from 1.x. It would be officially deprecated in 3.4. It is not possible to support ArrayAccess and immutable objects long term. This would break access like:

```php
$request['controller']; // Access $request->params['controller']
$request['url']; // Alias for $request->query;
$request['data']; // Alias for $request->data;
```

## Deprecate magic methods

The current magic methods `__get`, `__isset` would also be deprecated. These interfaces are infrequently used, and become harder to support in an immutable context. This would break access like:

```php
$request->controller; // Access $request->params['controller']
```

## Deprecate public properties

The existing public properties `query`, `data`, `here`, `cookies`, `url`, `webroot` would all be deprecated. Instead reads should be done through new/existing public methods. `url`, `here` and `webroot` would be set through `withAttribute()` in the PSR7 interface.

There are a few potential issues I can see coming up from deprecating public properties. I'm proposing we replace these properties with PSR7 attributes, however, keeping the attributes and public parameters in sync will require using `__get` and `__set`. This kind of approach creates some edge cases around array functions operating on the fake properties.


# Impact to Existing Framework & Application code

Several of the core components would be effected by the change to immutable request objects, and would need re-factoring/re-working. While these updates are not critical for 3.4.0 as we'll continue to support the mutable interfaces, but long term we need to replace the effected components with middleware based solutions.

## Convert CsrfComponent to Middleware

This component could be replaced entirely by a middleware layer. The component could be deprecated entirely, we could recommend people update to the new Middleware layer.

## RequestHandlerComponent Input Parsing

The input parsing feature of `RequestHandlerComponent` would need to be moved into middleware. The other features of RequestHandlerComponent could stay in the component.

### beforeRedirect conversion into requestAction()

This feature should be deprecated and planned for removal in 4.x. This feature was missed in the 2.x deprecations and should be removed now.

## Convert SecurityComponent to Middleware

SecurityComponent token validation could be converted into Middleware as well. The `requireAuth` and `requireSecure` features could be moved into a separate middleware allowing each layer to be more focused on solving specific problems. The underlying token validation and token generation should be moved into a utility class that can be re-used in both the component and middleware layer.

# Unimpacted Core Components

* AuthComponent - No impact as auth manipulates the session which is not-immutable.
* FlashComponent - Uses Session
* CookieComponent - Uses Cookies which go into the Response (which is a separate problem)
