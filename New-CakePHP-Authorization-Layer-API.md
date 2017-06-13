# New CakePHP Authorization Layer API

This is a proposal for a new CakePHP authorization layer. The current implementation of the framework has authentication and authorization coupled in the AuthComponent. Authentication had been addressed by implementing the new Authentication plugin. This document here will address authorization.

## Policy and gate based authorization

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