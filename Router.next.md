### Reverse Routing

```php
<?php
// foo is unknown, so it becomes a query string parameter.
Router::url('Posts::index', array('foo' => 'bar'));
// Creates /posts/index?foo=bar

// lang is a url segment.
// Plugin.Foo allows plugin / sub-namespace access.
Router::url('Plugin.Posts::index', array('lang' => 'en'));
// Creates /plugin/posts/en/index

// Create a url for App\Controller\Admin\PostsController.
Router::url('Admin.Posts::index', array('lang' => 'en'));
// Creates /admin/posts/en/index

```