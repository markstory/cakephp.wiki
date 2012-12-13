## Problems

* Code is crazy
* No multipart file uploads

## Proposal

* Split HttpSocket into more smaller pieces.
* Share HTTPMessage code with the rest of the framework.
* Better use PHP's stream API to remove need to manually parse/serialize HTTP responses/requests.


### Class descriptions

* Cake\Network\Http\Client - external interface, replaces HttpSocket
* Cake\Network\Http\Adapter\Stream - Implements sending requests down the wire, and creating responses.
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

`get($uri, $data, $options)`

$options is used to provide addition request information.  The following keys could be used in $options:

- header - Array of additional headers
- cookie - Array of cookies to use.
- proxy - Array of proxy information.
- auth - Array of authentication data, the `type` key is used to delegate to an authentication strategy. By default Basic auth is used.

TODO complete this.
