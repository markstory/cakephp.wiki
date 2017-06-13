# New CakePHP Authorization Layer API

This is a proposal for a new CakePHP authorization layer. The current implementation of the framework has authentication and authorization coupled in the AuthComponent. Authentication had been addressed by implementing the new Authentication plugin. This document here will address authorization.

## Policy and gate based authorization

## Example use cases

## Identity / User resolution

Without a DI container or (ab)using globals a static method to set and change the identity resolver as needed. This would allows us to set the resolver pretty early in the stack, actually right after we've got the identity from the authentication middleware.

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

```php
public function index() {
   $this->Gate->can('index', $arg1, $arg2, ...)
}
```

### Entity

Checking row / field level access in a view on an entity using a Gate helper.

```php
if ($this->Gate->can($entity, 'field')) {
    // Do something
}
```

### Query / Model

```php
if ($this->gate()->can($entity, 'field')) {
    // Do something
}
```