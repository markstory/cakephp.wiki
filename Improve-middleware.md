**This is a work in progress**

## Problems with existing solution

The existing dispatcher filters(middleware) have a few problems that I think should be corrected:

* Managed through Configure. Instead of dependency injection classes are constructed deep inside the Dispatcher making it much harder for dependencies and configuration to be added to middleware
* Complicated configuration. Because everything is configuration based, the configuration is more complex than a simple stack of objects would be.
* Controllers are special. If the dispatch cycle became a stack of middleware then controllers would just become one of the layers.

## Adding a dispatcher factory

To facilitate dependency injection for the requests an application will handle a factory/registry could be used. Because a single client request could result in many internal requests a registry/singleton could be used. This removes the need to attach the dispatcher to the request object so an internal request can be dispatched.

```php
<?php
// Using a factory.
DispatcherFactory::add(new AssetMiddleware());
DispatcherFactory::add(new RoutingMiddleware());
DispatcherFactory::add(new SessionMiddleware());
DispatcherFactory::add(new DebugMiddleware());

$dispatcher = DispatcherFactory::create();
$dispatcher->handle(Request::createFromGlobals());

// Using a singleton
$dispatcher = Dispatcher::singleton();
$dispatcher->add(new AssetMiddleware());
$dispatcher->handle(Request::createFromGlobals());
```

Having a way to generate multiple copies, or re-use the same dispatcher across multiple requests is important for requestAction, or simulated ESI solutions.

### Stacked/wrapped request handling

Middleware added to a dispatcher forms a stack of middleware objects. Each object is responsible for applying its logic and calling the next handler in the chain. Each middleware would need to implement the following interface:

```php
function handle(Request $request, callable $next)
```

The `$next` callable would allow a middleware object to yield execution to the next object in the chain. By adding logic before & after the call to `$next` middleware can wrap. As an example:

```php
<?php
class AssetMiddleware implements Middleware {

	public handle(Request $request, callable $next) {
		$url = urldecode($request->url);
		if (strpos($url, '..') !== false || strpos($url, '.') === false) {
			$next();
			return;
		}

		$assetFile = $this->_getAssetFile($url);
		if ($assetFile === null || !file_exists($assetFile)) {
			$next();
		}

		$response = new Response();
		$response->modified(filemtime($assetFile));
		if ($response->checkNotModified($request)) {
			return $response;
		}

		$pathSegments = explode('.', $url);
		$ext = array_pop($pathSegments);
		$this->_deliverAsset($request, $response, $assetFile, $ext);
		return $response;
	}
}
```

## Request -> Response conversion

Currently the Response object is created *before* the request is dispatched. A more logical approach would be to allow the dispatcher *create* a response based on the request & middleware. Each middleware could halt the request cycle by returning a response object.

Alternatively we could continue creating the Response before the request is dispatched but once the response has been sent, the request cycle would be halted. This would modify the proposed handle method to look like:

`handle(Request $request, Response $response, callable $next)`

### Required changes

* Routing would become a middleware that modifies the request.
* The AssetDispatcher and CacheDispatcher would become middleware
* A ControllerMiddleware would be added to handle creating and calling controller methods.
  This middleware could create the response object that the Controllers currently depend on.