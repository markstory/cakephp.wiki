When this was last brought up Jose-Lorenzo wanted middleware integrated into routing. I originally thought this might be really hard, and it still might be, but here is a rough idea of what the API could be:

* The `Cake\Routing\Middleware\RoutingMiddleware` class would take an `Application` as a parameter. If that parameter is provided, the middleware will invoke the `routing` hook method on the application.
* The `Application::routing()` method would provide an object wrapper for `config/routes.php`  like `Application::bootstrap()` provides for `config/bootstrap.php`. This method would be passed an instance of `Cake\Routing\MiddlewareRoutingBuilder` (name subject to change). Alternatively we could expand the existing `RouteBuilder`.

By default the `routing` hook would simply include `config/routes.php`, but it could be overridden as well.

An example of the routing hook and the routing middleware in action would be:

```php
function routing($routes)
{
    // Register middleware, for use in routing scopes
    $routes->registerMiddleware('auth', new AuthenticationMiddleware(...))
        ->registerMiddleware('cookies', new EncryptedCookieMiddleware(...))
        ->registerMiddleware('csrf', new CsrfMiddleware(...));
        ->registerMiddleware('cors', new CorsMiddleware(...));

    // Create a routing scope (as you do today)
    $routes->scope('/api', function ($routes) {
        // Enable middleware
        $routes->middleware('csrf', 'cors', 'auth');
        $routes->connect('/ping', ['controller' => 'Pings']);
    });

    $routes->scope('/bookmarks', function ($routes) {
        // Enable middleware
        $routes->middleware('csrf', 'cookies', 'auth');
        $routes->connect('/bookmarks/:action', ['controller' => 'Bookmarks']);
    });
}
```

* The `RouteBuilder` could register scopes -> middleware stacks into a collection.
* The `RoutingMiddleware` could fetch the middleware for a given URL similar to how we do scope matching today.
* Once middleware if any is found, the `$next` passed to the RoutingMiddleware, could be decorated in the path specific stack and invoked.