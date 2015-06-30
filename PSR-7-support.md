With PSR-7 solidified, I think CakePHP can benefit from adopting/implementing the middleware aspects of the specification. I see supporting this new standard as providing a few benefits to the CakePHP:

* Access to middleware from other communities.
* Ability to share CakePHP middleware with other communities.
* Ability to reduce/remove the amount of HTTP server code we maintain in the future. This wouldn't be completely achievable until 4.0, as we'd need to maintain the existing request/response API's until then.

PSR-7 Middleware naturally fits into the existing dispatcher, and is somewhat similar to the existing events we provide. There are two competing approachs to PSR-7 middleware. The 'nodejs' approach (as implented by [diactros](https://github.com/zendframework/zend-diactoros), and the 'wsgi' approach as implemented by [relayphp](http://relayphp.com/). I feel that the 'wsgi' approach provides a better functional model for building applications. Having used wsgi quite a bit, it is a very flexible and powerful approach.

### PSR-7 Middleware and Dispatcher Filters

There are obvious overlapping responsibilies with the existing DispatcherFilters and PSR-7 middleware. Two options I see are:

1. Deprecated Dispatch Filters and recommend PSR-7 middleware going forward.
2. Make Dispatch Filters into PSR-7 middleware that also supports the existing events.

There are likely other alternatives, and I feel we should discuss alternatives if they are compelling.

### Option 1: Adapting Dispatch Filters into Middleware

Adapating dispatch filters into middleware is the most attractive solution to me, as we can maintain existing functionality/compatibility, and leverage the new standards as well. The current dispatch process looks like:

1. Build the Request and Response
2. Trigger the `Dispatcher.beforeDispatch` event. All attached filters are triggered in priority order.
3. If a response was returned, abort the request.
4. If the event had a controller attached, dispatch the requested action onto that controller.
5. Trigger the `Dispatcher.afterDispatch` event.
6. Send the response.

Middleware fits very nicely in to step 4. Instead of the existing controller invocation code, the following flow could be used:

1. Build the Request and Response
2. Trigger the `Dispatcher.beforeDispatch` event. All attached filters are triggered in priority order.
3. If a response was returned, abort the request.
4. Convert the CakePHP request & response into their PSR7 equivalents.
5. Invoke each attached Dispatch Filter in the order they were attached. Controller invocation would become just another piece of middleware.
6. The controller invoker would convert the PSR7 request back into a CakePHP request/response. This allows controllers, components and views to continue using the same interface they enjoy today.
7. After the middleware stack has been resolved, trigger the `Dispatcher.afterDispatch` event using a CakePHP request/response.
8. Send the response that was part of the `Dispatcher.afterDispatch` process.

While this approach does involve a few translations into and out of PSR7 requests, it would allow us to maximize compatibility and still offer PSR7 support.

Using this new hybrid mode would likely see new methods added to DispatchFilters allowing them to opt into the PSR-7 mode.

### Option 2: Deprecating Dispatch Filters

In this approach we deprecate dispatch filters and the existing Dispatcher entirely. In their place we start advocating that people begin using the new Dispatcher. This dispatcher would take a PSR7 request/response, and follow the following process:

1. Apply each piece of middleware in sequence collecting a response.
2. CakePHP would provide Development Assets, Routing, ControllerFactory, and ControllerInvoker middleware objects
3. The controller invoker middleware would convert the PSR7 request/response into the current CakePHP objects. This allows controllers to continue enjoying the same objects they currently do.
4. The result of the ControllerInvoker would be converted back into a PSR-7 response and pushed back out the middleware stack.

This approach is much cleaner and requires fewer translations between PSR7 objects and our existing classes. It also lets people opt into the behavior as it makes sense for them.

In this approach we'd get a few new classes to implement the PSR7 features that we can't get from [zendframework/zend-diactoros](https://github.com/zendframework/zend-diactoros):

* HttpFactory - Accepts the various middleware components and acts as a factory for dispatchers. Also provides factory methods for requests and respones as diactoros is somewhat verbose.
* Middleware - Base class that provides sugar like `InstanceConfigTrait`. Optional.
* HttpDispatcher - A concrete dispatcher with the various middleware callables set.

Some sample code for this could be:

```php
// Add closures
HttpFactory::addMiddleware(function ($request, $response) {
});

// Add objects implementing __invoke
HttpFactory::addMiddleware(new InvokableObject);

// Add classes by name.
HttpFactory::addMiddleware('SomeClassName');

$request = HttpFactory::requestFromGlobals();
$response = HttpFactory::response();
HttpFactory::dispatcher()->dispatch($request, $response);
```


### Open Issues

* While I've suggested using zend-diactoros, we could either re-implement the interfaces, or use a different implementation. I'm open to anything at this point.
* Are there other high-level approaches we should consider?
