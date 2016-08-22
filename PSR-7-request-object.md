In 3.3, we added a PSR7 'bridge' component. For 3.4, I'm proposing that `Cake\Network\Request` implement the PSR7 `ServerRequestInterface`. This provides a few benefits:

* Consistency across the framework. Both middleware and controllers/components will have access to the PSR7 interface methods.
* More immutable objects. Immutable objects have some nice benefits and having more of them feels like a good thing.
* Less duplication. Currently our request object, and the PSR7 transformers duplicate a significant amount of code with diactoros. By adopting the PSR7 features in `Cake\Network\Request` we would be able to remove a large chunk of duplicate code.

I also feel that the PSR7 interfaces help promote consistency across different PHP frameworks, which is beneficial to new users who have used other PHP frameworks. We of course will continue to offer additional 'sugar' methods that make using the PSR7 objects more ergonomic. For example setting cache headers will continue to have higher level methods, as the PSR7 interfaces are too low-level.

## Dealing with Mixed Mode Operations in Requests

Currently our request objects are mutable, while PSR7 requests are *immutable*. Bridging this gap will seamlessly is not be feasible. Instead, I'm proposing we take the same approach we took with `Cake\Http\Client\Response`, and continue to honor in-place mutation for the existing methods, while offering new immutable interfaces.

## Combined Getter/Setters

The methods that act as both a setter & getter would have their setter mode deprecated. The existing getter mode would remain unchanged, but may be deprecated where there exists a clear overlap with the PSR7 methods. For example `header()` and `getHeaderLine()`. We would introduce new methods for the setter mode in the conventional PSR7 style:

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

The ArrayAccess interface was added in 2.x to provide an easier upgrade path from 1.x. This interface would be deprecated in 3.4. It is not possible to support ArrayAccess and immutable objects long term. Long term, this would remove calls like:

```php
$request['controller']; // Access $request->params['controller']
$request['url']; // Alias for $request->query;
$request['data']; // Alias for $request->data;
```

## Deprecate magic methods

The current magic methods `__get`, `__isset` would be deprecated. These interfaces are infrequently used, and become harder to support in an immutable context. This would break access like:

```php
$request->controller; // Access $request->params['controller']
```

## Deprecate public properties

The existing public properties `query`, `data`, `here`, `cookies`, `url`, `webroot` would be deprecated. Instead data should be read through new/existing public methods. `url`, `here` and `webroot` would be set through `withAttribute()` in the PSR7 interface.


*TODO* Outline how this would work better.

There are a few potential issues I can see coming up from deprecating public properties. I'm proposing we replace these properties with PSR7 attributes, however, keeping the attributes and public parameters in sync will require using `__get` and `__set`. This kind of approach creates some edge cases around array functions operating on the fake properties.


# Impact to Existing Components

Several core components would be effected by the switch to immutable request objects, and would need to be re-factored/re-built. While these updates are not critical for 3.4.0 as we'll continue to support the in-place mutation methods, long term we need to replace the effected components with middleware based solutions, and I think it is important to have plans now on how those updates will be done.

I am not recommending these changes be done in 3.4.0. In order to keep releases smaller, component to middleware changes could be done in 3.5.0.

## Convert CsrfComponent to Middleware

This component could be replaced entirely by a middleware layer. The component could be deprecated entirely, we could recommend people update to the new Middleware layer.

## RequestHandlerComponent Input Parsing

The input parsing feature of `RequestHandlerComponent` would need to be moved into middleware. The other features of RequestHandlerComponent could stay in the component.

### beforeRedirect conversion into requestAction

This feature should be deprecated and planned for removal in 4.x. This feature was missed in the 2.x deprecations and should be removed now.

## Convert SecurityComponent to Middleware

SecurityComponent token validation could be converted into Middleware as well. The `requireAuth` and `requireSecure` features could be moved into a separate middleware allowing each layer to be more focused on solving specific problems. The underlying token validation and token generation should be moved into a utility class that can be re-used in both the component and middleware layer.

# Unimpacted Core Components

* AuthComponent - No impact as auth manipulates the session which is not-immutable.
* FlashComponent - Uses Session data exclusively.
* CookieComponent - Uses Cookies which go into the Response (which is a separate harder problem).
