**Note** This wiki page reflect my thoughts, and don't indicate changes that will actually happen in CakePHP.

The current model class/system has served CakePHP well for the last 6 years, however its showing its age, and some of the decisions made in the past have aged poorly.  There have been advancements in PHP as well, which allow the creation of a better data access layer.

### Problems

Existing model has a few problems.

* Frankenstein - is it a record, or a table? Currently its both.
* Inconsistent API - Model::read() for example.
* No query object - Queries are always defined as arrays, this has some limitations and restrictions.
* Returns arrays.  This is a common complaint about CakePHP, and has probably reduced adoption at some levels.
* No record object - This makes attaching formatting methods difficult/impossible.
* Containable - Should be part of the ORM, not a crazy hacky behaviour.
* Recursive - This should be better controlled as defining which associations are included, not a level of recursiveness.
* DboSource - Its a beast, and Model relies on it more than datasource.  That separation could be cleaner easier.
* Validation - Should be separate, its a giant crazy function right now.  Making it a reusable bit would make the framework more extensible.

### Possible solution

Separate the row/record behaviour.  App models would represent the record, and there would be an easy way to replace a table gateway for a specific model.  This allows extension at the record and table gateway/entity manager level.  Separating the row/table/query/driver layers allows a more flexible and robust API.  Developers can choose the API that provides them what they need.

#### Example Table/Record API

```php
<?php
// create a new record
$post = Post::create();
  
// save that record
$post->save();
Post::table()->save($post);

// delete that record
$post->delete();
Post::table()->delete($post);

// Fetch a record with id = 1
$post = Post::find(1);

// Fetch a record with some conditions
// Since conditions are provided, the query is evaluated right away.
$post = Post::find('first', array(
      'conditions' => array('Post.id' => 1)
));

// Gets a query object
$query = Post::find('all')->where('Post.active', true);
$query->order('Post.id', 'ASC');

// Iterating a query executes & fetches the results.
foreach ($query as $post) { ... }

// Include associations.  By default no associations are included.
$posts = Post::find('all', array('with' => array('Comment', 'User');
$query = Post::find('all')->with('Comment', 'User');

// update all the posts
Post::updateAll($conditions, $values);
```

### Table objects

Table objects are a new concept to CakePHP.  By default models would use a generic instance, which could be customized per model.  Table objects can load/persist/delete objects.  They also provide access to table level operations like find(), deleteAll, updateAll() and creating new records.  Table objects also reverse-engineer the table schema. Many of the static methods on model instances proxy to the table object.

```php
<?php
$table = Post::table();

// get a record.
$post = $table->create();

// get a query object
$query = $table->find('all');
$query = $table->find();

// Delete a pile of records
$conditions = array('Post.id' => array(1,2,3));
$table->delete($conditions);

// Update a pile of records
$table->update($fields, $conditions);
```


### Record classes

Record classes contain the logic related to a single row/instance.  They can access associated data and perform operations and checks for instance data.

```php
<?php
$post = Post::find('first')->where('Post.id', 1);
$post->title; // get the post's title.

// The text of the first comment attached to the post.  
// Since no 'with' was used, comments are lazy loaded with an extra query.
$post->Comment[0]->text;

$post->User->id;
```

#### Getters and Setters

Having to write attribute accessors for every property is a pain.  However there are many times you want to have methods handle the get/set of a field.  By defining a get/set method you can override the default behavior:

```php
<?php
class User extends \App\Model\AppModel {
    function setPassword($value) {
        $this->_attributes['password'] = $this->_hash($value);
    }
}

$user = new User();
$user->password = 'something';
var_dump($user->password); // Hashed value.
```


### Validation

Validation is currently contained in one giant function, that munges through various validation definitions, runs callbacks and creates error messages.  Ideally Model validation would be a separate class that can be re-used in other places as well.  Separating the responsibilities will also ease testing, and make validation easier to replace should someone want that.

Whenever a model is validated the current validation rules will be converted into a validation object and the record will be validated against it.

```php
<?php
use app\Model\AppModel
class Post extends AppModel {
    static $validate = array(
        'title' => array('notEmpty')
    );
}

$post->validate(); //return boolean
$post->errors; // array of invalid fields + messages.
```

The userlevel api would be consistent with previous versions, however there would also be a standalone validation api available.

```php
<?php
$validator = new \Cake\Model\Validation();
$validator->add('title', array(
    'rule' => function ($value) { },
    'message' => 'Wrong!'
));
$errors = $validator->validate(array());
```

## Open issues

* Callbacks - some callbacks are table level (beforeFind, afterFind), the rest are record level.
* Behaviors - They straddle the boundary as well.  Half table, half record.  Having to create two behaviour classes seems terrible.
* 