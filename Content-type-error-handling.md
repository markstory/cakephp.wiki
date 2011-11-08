### Problem

Currently CakePHP has features to offer content-type based responses through RequestHandler and view switching.  However, error pages are always served as HTML.  Handling error pages as alternate content types is left up to the developer.

### Possible solution

Use the built-in content type detection features to switch error rendering to alternate content types. (JSON, and XML will be built-in).  Instead of duplicating 10's of templates a thin View class for each content type could be used.  The View class could take the view vars + an additional 'serialize' key.  The 'serialize' key informs the view class about which variables should be part of the alternate response.

### Other benefits

CakePHP will have simple JSON and XML view classes built-in.  These are common data transports in modern applications and easing their creation is something a full stack framework should probably do.


### Datatype views

Both JSON and XML are datatype views.  They both support a 'serialize' key, and the option to render a view + layout if data transformations are required.

#### Using the serialize key

When you just want a simple data export you can use the serialize key.  This key indicates a view variable that should be serialized to create the response data.  For example if your controller sets an array of posts, and when sending the json response you only want to send the `$posts`.  You could do the following:

    $this->set(array('posts' => $posts, 'serialize' => 'posts'));

#### Using a normal view

When you need to do some manipulation of data before creating the output, you can exclude the serialize key, and use a normal view + layout file. 

    // app/View/Posts/json/index.ctp
    <?php
    foreach ($posts as &$post) {
        unset($post['secret_field']); 
    }
    echo json_encode($posts);

    // app/View/Posts/json/default.ctp
    <?php
    echo $content_for_layout;



