PaginatorHelper has grown a pile of options over the years, this has made documentation, testing, and using the helper more complex and tedious over time. Instead of adding options forever more, restructuring how HTML is generated is necessary. In addition to option-itis, PaginatorHelper has a number of other flaws:

* Generated HTML should always emit the same number of HTML elements. Both disabled and active states should generate the same number of HTML elements by default.
* Use current conventions for HTML. Present day CSS frameworks prefer un-ordered lists for pagination links. Update the default HTML settings to generate markup that easily integrates with libraries like twitter bootstrap.

While updating the types + number of HTML elements is reasonably straightforward, curbing option-itis is a bit more difficult.

h3. Use template strings instead of options

TODO