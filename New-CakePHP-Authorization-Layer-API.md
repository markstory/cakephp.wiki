This is a proposal for a new CakePHP authorization layer. The current AuthComponent couples authorization and authentication into a single component. This has resulted in a complex hard to maintain class that is complected by multiple concerns & adapters for both concerns. Furthermore, the authorization aspects of AuthComponent are coupled to the controller layer, and are not usable in other domain/application layers. Authentication has already been addressed via the new [Authentication plugin](https://github.com/cakephp/authentication). Authorization is currently unsolved.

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
    $this->authorize($bookmark, 'view');
    $this->set('bookmark', $bookmark);
  }
}
```

Authorization is often applied to single records, but can also be applied to Query objects. Applying 'authorization' to query objects often means adding additional conditions/restrictions to the result set so that it only applies to the current user. A high-level example of that could look like:

```php
class BookmarksController extends AppController
{
  public function index()
  {
    $query = $this->Bookmarks->find();
    // Apply conditions to restrict to the current user.
    $query = $this->authorizeScope($query);
    $this->set('bookmarks', $this->Paginator->paginate($query));
  }
}
```

:warning: Totally not done. The above is also just Mark's bad ideas.

## Policy and gate based authorization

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