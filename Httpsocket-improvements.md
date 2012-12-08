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
