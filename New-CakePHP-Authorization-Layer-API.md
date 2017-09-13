
This is a proposal for a new CakePHP authorization layer. The current AuthComponent couples authorization and authentication into a single component. This has resulted in a complex hard to maintain class that is complected by multiple concerns & adapters for both concerns. Furthermore, the authorization aspects of AuthComponent are coupled to the controller layer, and are not usable in other domain/application layers. Authentication has already been addressed via the new [Authentication plugin](https://github.com/cakephp/authentication). Authorization is currently unsolved.

-----

# Policy Classes & AuthorizeTrait

## High-level Usage Example

Controllers and Application Services (Domain Services) are the target place where authorization would be applied. These services often fetch entities and build queries that then need authorization rules applied. An example controller action could be:

```php
class BookmarksController extends AppController
{

  public function view($id)
  {
    $bookmark = $this->Bookmarks->get($id);
    // Check that the current user has access to the bookmark.
    // Use conventions to translate from the bookmark class to the matching policy.
    $this->Authorization->authorize($bookmark);
    $this->set('bookmark', $bookmark);
  }
}
```

By default the policy method is inferred from the controller action. The policy method is prefixed with `can` prefix. However, you can be explicit as well:

```php
class BookmarksController extends AppController
{
  public function modify($id)
  {
    $bookmark = $this->Bookmarks->get($id);
    // Use the 'canUpdate' policy method.
    $this->Authorization->authorize($bookmark, 'update');

    // Rest of action.
  }
}
```

If you need more context than a single object to make your authorization
decision, you can pass additional context to `authorize()`:

```php
$this->authorize($bookmark, 'update', $more, $context);

// The policy class would look like
class BookmarkPolicy
{
    public function canUpdate($user, $bookmark, $more, $context)
    {
    }
}
```

Authorization is often applied to single records, but can also be applied to
Query objects. Applying 'authorization' to query objects often means adding
additional conditions/restrictions to the result set so that it only applies to
the current user. A high-level example of that could look like:

```php
class BookmarksController extends AppController
{
  use AuthorizeTrait;

  public function index()
  {
    $query = $this->Bookmarks->find();

    // Apply conditions to restrict to the current user.
    $query = $this->Authorization->authorize('bookmarks', 'index', $query);

    $this->set('bookmarks', $this->Paginator->paginate($query));
  }
}
```

You can also write policies for ideas that don't cleanly map onto resources.
After creating the appropriate Policy class, you can use the `authorize()`
helper like normal:

```php
$this->Authorization->authorize('dashboard', 'view');
```

The `authorize()` method are provided by the
`AuthorizationComponent` which would be provided by a plugin. This component provides a simpler API to find the user, and call `can()` on it.

## Policy Classes

Policy classes don't have a defined interface, but the authorization plugin expects the following:

1. Policy methods are prefixed with `can` prefix
2. Policy methods always take a `$user`.
3. Policy methods may optionally take a `$resource`, and other arguments
4. Policy methods return `true` or `null` when the action is allowed, and `false` when it
   is not allowed.
5. If a policy method raises an exception it will be interpreted as an authorization failure.

Policy classes also allow for resource wide checks to be applied. If a policy defines the `before` method, it will be called before the policy method is called. This allows you to easily enforce permissions that effect all operations with a resource.

```php
public function before($user)
{
  if (!$user->isSiteAdmin()) {
    return false;
  }
}
```

If a `before` returns anything other than `false`, the policy method will be invoked.

When an authorization fails a `Cake\Authorization\FailedAuthorizationException` will be raised. The exception will contain the check that failed and resource that failed authorization.

## Policy Resolution

Policy resolution is used to locate policy classes for application objects. By
default the authorization plugin features a conventions based policy resolver,
but you can replace the resolver if it doesn't fit your needs.

The conventions based PolicyResolver applies the following conventions:

1. Policies live in `App\Policy`
2. Policy classes end with the `Policy` class suffix.

Using conventions the default resolver uses the following rules:

#### EntityInterface

1. The entity classname is used to generate the policy class name. e.g
   `App\Model\Entity\Bookmark` will map to `App\Policy\BookmarkPolicy`
2. Plugin entities will first check for an application policy e.g
   `App\Policy\Bookmarks\BookmarkPolicy` for `Bookmarks\Model\Entity\Bookmark`.
3. If no application override policy can be found, a plugin policy will be checked. e.g.
   `Bookmarks\Policy\Bookmark`

If no policy class can be resolved, an exception will be raised.

### Replacing the Policy Resolver

If the conventions based resolver does not fit your needs you can implement your
own resolver or use the `MapPolicyResolver` when building the middleware:

```php
$resolver = new ApplicationPolicyResolver();
$authz = new AuthorizationMiddleware($resolver);


// Use the MapPolicyResolver
$resolver = new MapPolicyResolver([
    Bookmark::class => BookmarkPolicy::class
    Human::class => UserPolicy::class
]);
$authz = new AuthorizationMiddleware($resolver);
```

This allows you to integrate the policy resolver with a DI container if you are
using one, or provide specific mappings between your domain objects and their
policies.

## Identity Decoration

The plugin would provide an `AuthorizationMiddleware` that would wrap the
identity set by the `AuthenticationMiddleware` in a decorator that add the
`can()` and `cant()` methods. The decorator is provided access to  the
application's 'policy resolver' via its constructor. All other methods and
property reads/writes will be forwarded to the decorated object using PHP's
magic methods.

Using a decorator allows you to check policies anywhere you can pass a user with
relative ease.


```php
// In Application::middleware()
// The authorization middleware must be applied *after* middleware that provides
// the 'identity' attribute. If not an error will be raised.
$middleware->add(new AuthenticationMiddleware(...));
$middleware->add(new AuthorizationMiddleware(...));


// In lower layers of middleware/controllers
$user = $this->request->getAttribute('identity');

// Use can() to check permissions against policies.
$user->can('update', $bookmark);
```

The decorator will implement an interface allowing typehints to be updated.
However, it should be noted that the decorator approach will break naive
`instanceof` checks. These should be replaced with interface typehints where
possible.

The `AuthorizationMiddleware` will allow the `IdentityDecorator` to be customized
via an option:

```php
$middleware = new AuthorizationMiddleware([
  'identityDecorator' => function ($user) {
     return new AppIdentityDecorator($user);
  }
]);
```

## Ensuring Authorization is used

Because calling policy methods is a manual step, it can be forgotten/missed by accident. By enabling the `verifyAuthorization` configuration option of the plugin, you can ensure that during debug mode a policy is always applied. This feature is only intended as a development aid and is not intended as a failsafe.

When the `AuthorizationMiddleware` receives a response, it will raise an exception when a policy was not called. For methods that require no authorization, you can use `$this->Authorize->skipAuthorization()` to mark an action as one that doesn't require explicit authorization.

----

# Policy and gate based authorization

 * **A gate** is the entry to a policy. It will allow you to map an ability (like editing a record) to a resource. A resource can be in theory any object in a system. The gate will pass the identity and ability to a policy based on the object.
 * **A policy** will resolve the ability of an identity to do something with a specific object.

## Policy Interface

A policy doesn't implement any interface but it's methods must always take the identity as first arguments, followed by a technically unlimited number of optional arguments.

## Gate Interface

## Example use cases

## Identity / User resolution

Without a DI container or (ab)using globals a static method to set and change the identity resolver as needed. This would allows us to set the resolver pretty early in the stack, actually right after we've got the identity from the authentication middleware. A gate needs to resolve the identity so policies can use it for checking abilities against that identity.

### Proposed interface

```php
namespace Cake\Authorization;

class Bouncer implements GateInterface
{
    protected static $identityResolver;

    public static function setIdentityResolver(callable $resolver)
    {
        static::$identityResolver = $resolver;
    }

    /**
     * Returns the current logged in identity
     *
     * @return array|EntityInterface|null
     */
    public function resolveIdentity()
    {
        $callable = static::$identityResolver;
        return $callable();
    }
}
```

### Controller

A *GateComponent* will try to auto load a policy for a controller object based on conventions. The component will also get the identity from the request if no identity resolver was configured for the gate object.

```php
public function index() {
   $this->Gate->can('index', $arg1, $arg2, ...)
}
```

### Entity

Checking row / field level access in a view on an entity using a *GateHelper*.

```php
if ($this->Gate->can($entity, 'field')) {
    // Do something
}
```

### Model

A *GateBehavior* will try to auto load a policy for a repository object based on conventions. The behavior will provide access to the gate object through a gate() method that the behavior exposes to the model object.

```php
if ($this->gate()->can($entity, 'field')) {
    // Do something
}
```
