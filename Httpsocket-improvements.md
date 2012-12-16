## Problems

* Code is crazy
* No multipart file uploads
* Handcoded HTTP parser & serializer.

## Proposal

* Split HttpSocket into more smaller pieces.
* Share HTTPMessage code with the rest of the framework.
* Use PHP's [stream API](http://ca3.php.net/manual/en/context.http.php) to remove need to manually parse/serialize HTTP responses/requests.


### Class descriptions

The existing HttpSocket class has a number of responsibilities that can be decomposed into smaller objects:

* Cake\Network\Http\Client - End user interface, replaces HttpSocket
* Cake\Network\Http\Adapter\Stream - Implements sending requests using php streams, and creating response objects.
* Cake\Network\Http\Authentication\Basic - Basic authentication support.
* Cake\Network\Http\Authentication\Digest - Digest authentication support.
* Cake\Network\Http\Message - Base class for request/response
* Cake\Network\Http\Request - Used by Client + Adapter\Stream to do requests.
* Cake\Network\Http\Response - Created by Client for handling responses.

### Examples

Doing requests should be simple and straight forward.  Doing a get request should work like:

```php
<?php
use Cake\Network\Http\Client;

$http = new Client();

// Simple get
$response = $http->get('http://example.com/test.html');

// Simple get with querystring
$response = $http->get('http://example.com/search', ['q' => 'widget']);

// Simple get with querystring & additional headers
$response = $http->get('http://example.com/search', ['q' => 'widget'], [
  'header' => ['X-Requested-With' => 'XMLHttpRequest']
]);
```

Doing other types of requests should be equally simple:

```php
<?php
$http = new Client();
$response = $http->post('http://example.com/posts/add', [
  'title' => 'testing',
  'body' => 'content in the post'
]);
$response = $http->put('http://example.com/posts/add', [
  'title' => 'testing',
  'body' => 'content in the post'
]);

// Other methods as well.
$http->delete(...);
$http->head(...);
$http->patch(...);
```

The general signature of each method would be:

`$method($uri, $data, $options)`

$options is used to provide addition request information.  The following keys could be used in $options:

- header - Array of additional headers
- cookie - Array of cookies to use.
- proxy - Array of proxy information.
- auth - Array of authentication data, the `type` key is used to delegate to an authentication strategy. By default Basic auth is used.

## Using basic authentication

An example of basic authentication.

```php
<?php
$http = new Client();
$response = $http->get('http://example.com/profile/1', [], [
  'auth' => ['username' => 'mark', 'password' => 'secret']
]);
```

By default Http\Client will use basic authentication is there is no `'type'` key in the auth option.


## Using digest authentication

An example of basic authentication.

```php
<?php
$http = new Client();
$response = $http->get('http://example.com/profile/1', [], [
  'auth' => [
    'type' => 'digest',
    'username' => 'mark',
    'password' => 'secret',
    'realm' => 'myrealm',
    'nonce' => 'onetimevalue',
    'qop' => 1,
    'opaque' => 'someval'
  ]
]);
```

By setting the 'type' key to 'digest', you tell the authentication subsystem to use digest authentication.  Different authentication strategies can be added by developers. Auth strategies are called before the request is sent, and allow headers to be added to the request context.