CakeSchema is a bit of a beast handling multiple responsibilities and roles. Ideally there would be a more defined subsystem that only handled converting abstract schema data into concrete dialect specific SQL.

### Converting schema data into SQL

The current Connection objects provide a `describe()` function that gives basic schema data. By adding a `describeIndex()` method we can also get additional data on the indexes. The schema subsystem will take the array data that comes out of the describe methods and allow conversion back into into `CREATE TABLE` statements and possibly provide methods for comparing two schema snapshots.

### Schema\Table objects

The schema subsystem could use a simple Schema object to hold data about a schema:

```php
<?php
use Cake\Database\Schema\Table;

// Create a table one column at a time.
$t = new Table('posts');
$t->addField('id', [
  'type' => 'integer',
  'length' => 11,
  'null' => false,
  'default' => null,
]);
$t->addField('title', [
  'type' => 'string',
  'length' => 255
]);
$t->addIndex('primary', [
  'primary' => true,
  'columns' => ['id']
]);

// Schema\Table classes could also be created with array data
$t = new Table('posts', $columns, $indexes);
```

Schema\Table objects allow you build up a table's schema information in a containing object, that normalizes the various levels of detail CakePHP allows in schema definitions. For example

```php
<?php
$t->addColumn('title', 'string');
// and
$t->addColumn('title', [
  'type' => 'string'
]);
```

Are equivalent, but the 2nd form allows more detail and control. This emulates the existing features available in Schema files + Fixture schema for 2.x.

#### Column data

#### Indexes and foreign keys

#### Table parameters


### Required changes to dialects