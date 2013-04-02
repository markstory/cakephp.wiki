PaginatorHelper has grown a pile of options over the years, this has made documentation, testing, and using the helper more complex and tedious over time. Instead of adding options forever more, restructuring how HTML is generated is necessary. In addition to option-itis, PaginatorHelper has a number of other flaws:

* Generated HTML should always emit the same number of HTML elements. Both disabled and active states should generate the same number of HTML elements by default.
* Use current conventions for HTML. Present day CSS frameworks prefer un-ordered lists for pagination links. Update the default HTML settings to generate markup that easily integrates with libraries like twitter bootstrap.

While updating the types + number of HTML elements is reasonably straightforward, curbing option-itis is a bit more difficult.

### Use template strings instead of options

Template strings could allow developers to more simply and directly express the rendered HTML they want generated. HtmlHelper already uses this approach successfully, albiet with a somewhat sub-optimal interface.

By adding a `templates()` method that allows developers to replace some or all of the templates with customized versions.

```php
<?php
$this->Paginator->templates([
  'nextDisabled' => '<li><span class="next">{:text}</span></li>',
  'nextActive' => '<li><a href="{:url}" class="next">{:text}</a></li>',
]);
```
By using the existing placeholder syntax already in use for PaginatorHelper::counter() we reduce the number of simple template formats a developer needs to learn, and keep substitution simple.

A template configuration file could also be provided to PaginatorHelper when included in a controller's `$helpers` array.

```php
<?php
class ArticlesController extends AppController {
  public $helpers = [
    'Paginator' => ['templates' => 'paginator-templates.php'
  ];
}
```
The above would load `App/Config/paginator-templates.php' and call the templates() function with the result of including the named file.

h3. Templates in PaginatorHelper

The list of templates required for PaginatorHelper is:

* nextActive - The next link + wrapping markup.
* nextDisabled - A disabled next link + wrapping markup.
* prevActive - The prev link + wrapping markup.
* prevDisabled - A disabled prev link + wrapping markup.
* counter - The counter text.
* sortAsc - Ascending sort link.
* sortDesc - Descending sort link.
* pagingActive - Links used in page numbers.
* pagingDisabled - Disabled links in page numbers.
* firstActive - First links HTML
* lastActive - Last links HTML