### Problem

Currently CakePHP has features to offer content-type based responses through RequestHandler and view switching.  However, error pages are always served as HTML.  Handling error pages as alternate content types is left up to the developer.

### Possible solution

Use the built-in content type detection features to switch error rendering to alternate content types. (JSON, and XML will be built-in).  Instead of duplicating 10's of templates a thin View class for each content type could be used.  The View class could take the view vars + an additional 'serialize' key.  The 'serialize' key informs the view class about which variables should be part of the alternate response.

### Other benefits

CakePHP will have simple JSON and XML view classes built-in.  These are common data transports in modern applications and easing their creation is something a full stack framework should probably do.

