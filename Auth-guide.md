# Using AuthComponent

Identifying, authenticating and authorizing users is a common part of almost every web application.  In CakePHP AuthComponent provides a pluggable way to do these tasks.  AuthComponent allows you to combine authentication objects, and authorization objects to create flexible ways of identifying and checking user authorization.

## Authentication

Authentication is the process of identifying users by provided credentials and ensuring that users are who they say they are.  Generally this is done through a username and password, that are checked against a known list of users. In CakePHP, there are several built in ways of authenticating users stored in your application.

* `FormAuthenticate` allows you to authenticate users based on form POST data.  Usually this is a login form that users enter information into.
* `BasicAuthenticate` allows you to authenticate users using Basic HTTP authentication.
* `DigestAuthenticate` allows you to authenticate users using Digest HTTP authentication.

By default `AuthComponent` uses `FormAuthenticate`.


### Configuring Authentication handlers

You can configure multiple authentication handlers in your controllers `beforeFilter` or, in the `$components` array.  You can pass configuration information into each authentication object, using an array.

	// Basic setup
	$this->Auth->authenticate = array('Form');
	
	// Pass settings in
	$this->Auth->authenticate = array(
		'Form' => array('userModel' => 'Users.User'),
		'Basic' => array('userModel' => 'Users.User')
	);

In the second example you'll notice that we had to declare the `userModel` key twice. To help you keep your code DRY, you can use the `all` key.  This special key allows you to set settings that are passed to every attached object.  The all key is also exposed as `AuthComponent::ALL`.

	// Pass settings in using 'all'
	$this->Auth->authenticate = array(
		AuthComponent::ALL => array('userModel' => 'Users.User')
		'Form',
		'Basic'
	);

In the above example, both `Form` and `Basic` will get the settings defined for the 'all' key.  The core authentication objects support the following configuration keys.

- `fields` The fields to use to identify a user by.
- `userModel` The model name of the User, defaults to User.
- `scope` Additional conditions to use when looking up and authenticating users, i.e. `array('User.is_active' => 1).`


### Creating Custom Authentication objects

...


### Identifying users and logging them in

In the past `AuthComponent` auto-magically logged users in.  This was confusing for many people, and made using AuthComponent a bit difficult at times.  For 2.0, you'll need to manually call `$this->Auth->login()` to log a user in.
When authenticating users, attached authentication objects are checked in the order they are attached.  Once one of the objects can identify the user, no other objects are checked.  A sample login function for working with a login form could look like:

	public function login() {
		if ($this->request->is('post')) {
			if ($this->Auth->login()) {
				return $this->redirect($this->Auth->redirect());
			} else {
				$this->Session->setFlash(__('Username or password is incorrect'), 'default', array(), 'auth');
			}
		}
	}

The above code, will attempt to log a user in using the POST data, and if successful redirect the user to either the last page they were visiting, or `AuthComponent::$loginRedirect`.  If the login is unsuccessful, a flash message is set.

### Displaying auth related flash messages

...

### Hashing passwords

...

### Manually logging users in

Sometimes the need arises where you need to manually log a user in, such as just after they registered for your application.  You can do this by calling `$this->Auth->login()` with the user data you want to 'login'.

	public function register() {
		if ($this->User->save($this->request->data)) {
			$this->Auth->login($this->request->data['User']);
			$this->redirect('/users/home');
		}
	}


### Accessing the logged in user

Once a user is logged in, you will often need some particular information about the current user.  You can access the currently logged in user using `AuthComponent::user()`.  This method is static, and can be used globally after the AuthComponent has been loaded. You can access it both as an instance method or as a static method.

	// Use anywhere
	AuthComponent::user('id')

	// From inside a controller
	$this->Auth->user('id');


### Logging users out

Eventually you'll want a quick way to de-authenticate someone, and redirect them to where they need to go. This method is also useful if you want to provide a 'Log me out' link inside a members' area of your application.

	public function logout() {
		$this->redirect($this->Auth->logout());
	}


## Authorization

### Making actions public

( Using allow() )

### Making actions require authorization

( Using deny() )

### Configuring Authorization handlers

### Creating custom Authorization handlers
