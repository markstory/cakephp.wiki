> Single table inheritance is a way to emulate object-oriented inheritance in a relational database. When mapping from a database table to an object in an object-oriented language, a field in the database identifies what class in the hierarchy the object belongs to.

[wikipedia](https://en.wikipedia.org/wiki/Single_Table_Inheritance)

By supporting single table inheritance in the ORM we can provide an API for mapping object inheritance without additional tables. In order to distinguish which row represents which type in the hierarchy a so-called discriminator column is used.

### Example

Single Table Inheritance could be provided as behavior that allows sub-classes to map themselves to a different table with a specific type field. For example:

```php
// Admins are a type of user.
class AdminsTable extends Table
{
  public function initialize(array $config)
  {
     $this->addBehavior('SingleTableInheritance', [
       'table' => 'users',  // required.
       'typeField' => 'user_role' // defaults to 'type'
       'typeValue' => 'Admins' // defaults to $this->alias()
     ]);
  }
}
```

This allows each sub-class to map themselves to a table. This approach would allow subclasses to be 'registered' with the base class so that find() operations on the base class retrieve the correct row types.

## TODO 

* more examples.
* limitations.


### Prior Art

* [Doctrine](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/inheritance-mapping.html#single-table-inheritance)
* [robertusers/cakephp-table-inheritance](https://github.com/robotusers/cakephp-table-inheritance)
* [Rails](http://api.rubyonrails.org/classes/ActiveRecord/Inheritance.html)
