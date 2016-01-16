
> Single table inheritance is a way to emulate object-oriented inheritance in a relational database. When mapping from a database table to an object in an object-oriented language, a field in the database identifies what class in the hierarchy the object belongs to.

[wikipedia](https://en.wikipedia.org/wiki/Single_Table_Inheritance)

By supporting single table inheritance in the ORM we can provide an API for mapping object inheritance without additional tables. In order to distinguish which row represents which type in the hierarchy a so-called discriminator column is used.

## Behavior Setup

Single Table Inheritance could be provided as behavior that allows parent classes to map their child types through a specific type field. For example:

```php
// Admins are a type of user.
class UsersTable extends Table
{
  public function initialize(array $config)
  {
     $this->addBehavior('SingleTableInheritance', [
       'table' => 'users',  // required.
       'typeField' => 'user_role' // defaults to 'type'
       // Map of typeField values to model aliases.
       'typeMap' => ['admin' => 'Admins', 'staff' => 'Staff']
     ]);
  }
}
```

This registration does a few things:

1. It configures the `UsersTable` to output entities of the correct types on `find()`.
2. It allows the `UsersTable` to save `Admin` & `Staff` users and correctly set the typeField value.
3. It allows the parent class to configure the table on each child class.

### Dynamic Registration

To accomodate child classes in plugins or CMS extensions, the single-table behavior should allow dynamic registration of subclasses. 

```php
// In a plugin bootstrap file.
$users = TableRegistry::get('Users');
$users->behaviors()->get('SingleTableInheritance')->addType('clowns', 'Clowns');
```

### Prior Art

* [Doctrine](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/inheritance-mapping.html#single-table-inheritance)
* [robertusers/cakephp-table-inheritance](https://github.com/robotusers/cakephp-table-inheritance)
* [Rails](http://api.rubyonrails.org/classes/ActiveRecord/Inheritance.html)
