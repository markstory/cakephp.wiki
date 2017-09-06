This is a proposal for a new CakePHP authorization layer. The current AuthComponent couples authorization and authentication into a single component. This has resulted in a complex hard to maintain class that is complected by multiple concerns & adapters for both concerns. Furthermore, the authorization aspects of AuthComponent are coupled to the controller layer, and are not usable in other domain/application layers. Authentication has already been addressed via the new [Authentication plugin](https://github.com/cakephp/authentication). Authorization is currently unsolved.

-----

# Policy Classes & AuthorizeTrait

## High-level Usage Example

Controllers and Application Services (Domain Services) are the target place where authorization would be applied. These services often fetch entities and build queries that then need authorization rules applied. An example controller action could be:

```php
class BookmarksController extends AppController
{
  use AuthorizeTrait;

  public function view($id)
  {
    $bookmark = $this->Bookmarks->get($id);
    // Check that the current user has access to the bookmark.
    // Use conventions to translate from the bookmark class to the matching policy.
    $this->authorize($bookmark);
    $this->set('bookmark', $bookmark);
  }
}
```

By default the policy method is inferred from the controller action. However, you can be explicit as well:

```php
class BookmarksController extends AppController
{
  use AuthorizeTrait;

  public function modify($id)
  {
    $bookmark = $this->Bookmarks->get($id);
    // Use the 'update' policy method.
    $this->authorize($bookmark, 'update');

    // Rest of action.
  }
}
```

Authorization is often applied to single records, but can also be applied to Query objects. Applying 'authorization' to query objects often means adding additional conditions/restrictions to the result set so that it only applies to the current user. A high-level example of that could look like:

```php
class BookmarksController extends AppController
{
  use AuthorizeTrait;

  public function index()
  {
    $query = $this->Bookmarks->find();
    // Apply conditions to restrict to the current user.
    $query = $this->authorizeScope($query);
    $this->set('bookmarks', $this->Paginator->paginate($query));
  }
}
```

You can also write policies for ideas that don't cleanly map onto resources.
After creating the appropriate Policy class, you can use the `authorize()`
helper like normal:

```php
$this->authorize('dashboard', 'view');
```

The `authorize()` and `authorizeScope` controller methods are provided by the
`AuthorizeTrait` which add sugar methods allowing you to more easily access the
current user and its policy classes.

## Policy Classes & Policy Resolution

Policy classes don't have a proper interface, but the default policy resolver
will apply the following conventions:

1. Policies live in `App\Policy`
2. Policy classes end with the `Policy` class suffix.
3. Policy class names are based off of the Entity class name.

In addition to the above, any entity not from the Application namespace will
have the following rules applied:

1. If a policy in the application is found it will be used. e.g
   `App\Policy\Bookmarks\BookmarkPolicy` for
   `Bookmarks\Model\Entity\Bookmark`.
2. If no application policy can be found, a plugin policy will be checked. e.g.
   `Bookmarks\Policy\Bookmark`

If no policy class can be resolved, an exception will be raised.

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
when necessary.


----

# Policy and gate based authorization

💡 Do we really need Policies and Gates? [Pundit](https://github.com/elabs/pundit) only offers policies, and I think having fewer terms/abstractions will make the initial offering simpler to understand *-mark* 💡 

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
