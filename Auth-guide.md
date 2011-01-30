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

	<?php
	// Basic setup
	$this->Auth->authenticate = array('Form');
	
	// Pass settings in
	$this->Auth->authenticate = array(
		'Form' => array('userModel' => 'Users.User'),
		'Basic' => array('userModel' => 'Users.User')
	);

In the second example you'll notice that we had to declare the `userModel` key twice. To help you keep your code DRY, you can use the `all` key.  This special key allows you to set settings that are passed to every attached object.  The all key is also exposed as `AuthComponent::ALL`.

	<?php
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

Because authentication objects are pluggable, you can create custom authentication objects in your application or plugins.  If for example you wanted to create an OpenID authentication object.  In `app/controller/components/auth/openid_authenticate.php` you could put the following:

	<?php
	App::import('Component', 'auth/base_authenticate');
	
	class OpenidAuthenticate extends BaseAuthenticate {
		public function authenticate(CakeRequest $request, CakeResponse $response) {
			// Do things for openid here.
		}
	}

Authentication objects should return `false` if they cannot identify the user.  And an array of user information if they can. Its not required that you extend `BaseAuthenticate`, only that your authentication object implements an `authenticate()` method.  The `BaseAuthenticate` class provides a number of helpful methods that are commonly used.

#### Using custom authentication objects

Once you've created your custom authentication object, you can use them by including them in AuthComponents authenticate array.

	<?php
	$this->Auth->authenticate = array(
		'Openid', // app authentication object.
		'AuthBag.Combo', // plugin authentication object.
	);


### Identifying users and logging them in

In the past `AuthComponent` auto-magically logged users in.  This was confusing for many people, and made using AuthComponent a bit difficult at times.  For 2.0, you'll need to manually call `$this->Auth->login()` to log a user in.
When authenticating users, attached authentication objects are checked in the order they are attached.  Once one of the objects can identify the user, no other objects are checked.  A sample login function for working with a login form could look like:

	<?php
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

In order to display the session error messages that Auth generates, you need to add the following code to your layout. Add the following two lines to the views/layouts/default.ctp file in the body section preferable before the content_for_layout line.


	<?php
	echo $session->flash();
	echo $session->flash('auth');
	?>

You can customize the error messages, and flash settings AuthComponent uses.  Using `$this->Auth->flash` you can configure the parameters AuthComponent uses for setting flash messages.  The available keys are

- `element` - The element to use, defaults to 'default'.
- `key` - The key to use, defaults to 'auth'
- `params` - The array of additional params to use, defaults to array()

In addition to the flash message settings you can customize other error messages AuthComponent uses. In your controller's beforeFilter, or component settings you can use `authError` to customize the error used for when authorization fails.

	<?php
	$this->Auth->authError = "This error shows up with the user tries to access a part of the website that is protected.";
	


### Hashing passwords

AuthComponent no longer automatically hashes every password it can find.  This was removed because it made a number of common tasks like validation difficult.  You should **never** store plain text passwords, and before saving a user record you should always hash the password.  You can use the static `AuthComponent::password()` to hash passwords before saving them.  This will use the configured hashing strategy for your application.

After validating the password, you can hash a password in the beforeSave callback of your model:

	<?php
	class User extends AppModel {
		function beforeSave($options = array()) {
			$this->data['User']['password'] = AuthComponent::password($this->data['User']['password']);
			return true;
		}
	}

You don't need to hash passwords before calling `$this->Auth->login()`.  The various authentication objects will hash passwords individually.


#### Hashing passwords for digest authentication

Because Digest authentication requires a password hashed in the format defined by the RFC.  In order to correctly hash a password for use with Digest authentication you should use the special password hashing function on `DigestAuthenticate`.  If you are going to be combining digest authentication with any other authentication strategies, its also recommended that you store the digest password in a separate column, from the normal password hash.

	<?php
	class User extends AppModel {
		function beforeSave($options = array()) {
			// make a password for digest auth.
			$this->data['User']['digest_hash'] = DigestAuthenticate::password(
				$this->data['User']['username'], env('SERVER_NAME'), $this->data['User']['password']
			);
			return true;
		}
	}

Passwords for digest authentication need a bit more information than other password hashes, based on the RFC for digest authentication.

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
