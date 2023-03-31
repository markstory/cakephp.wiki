With namespaced functions, I think we are at a place where we could offer a more succinct and expressive ORM. We can take code
like: 

```php
$hour = $query->func()->date_format([
    'Activities.created' => 'identifier',
    "'%Y-%m-%d %H:%i'" => 'literal',
]);
$query->select([
 'total' => $query->func()->count('DISTINCT process_id')
 'hour' => $hour
]);
```

And convert it into

```php
use function Cake\ORM\Query\countExpr;
use function Cake\ORM\Query\dateFormat;
use function Cake\ORM\Query\identifier;
use function Cake\ORM\Query\literal;

$query->select([
    'total' => countExpr('DISTINCT process_id'),
    'hour' => dateFormat(identifier('Activities.created'), literal("'%Y-%m-%d %H:%i'")),
]);
```

These functions would be 'bound' to the query as part of the `QueryFunctionBuilder` being added to the `Query`. The `QueryFunctionBuilder` would have an interface like:

```php
interface QueryFunctionBuilder() {
    // Build the required state for the parameters of this function builder.
    // This could be primitives or more FunctionBuilder instances.
    // Each builder would be able to define its own types.
    public function __construct(...$args) {
    }

    // Called by Database\Query and Orm\Query when a function builder is added to the query.
    public function build(Cake\Database\Query $query): Cake\Database\Query
    {
        // Use the existing imperative pattern to modify the query.
    }
}
```

This interface also gives us an extensible interface that application developers can use to build their own typehinted DSL to build queries.
