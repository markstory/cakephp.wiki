## Problems with current implementation

* Cyclic objects are dumped endlessly until depth is reached.
* HTML output doesn't use any interactive features making the output fully expanded by default.
* Output has no formatting/highlight in HTML or CLI modes.

## Good things to keep

* Disable in non-debug mode.
* Includes line ref to where the dump is.
* CLI output has start/end delimiters.

## Things to improve

* Fix cyclic reference handling.
* Before creating output traverse the tree with an object that can find and resolve cyclic references. Extract the properties and data for each node in the tree using `__debugInfo` or property extraction. Each object could be stored in the context map based on its id. This could help prevent duplicate visits.
* Use a formatter (CLI/HTML) that can render output based on the data graph generated in the step above. The formatter would need to track which nodes have had their representation dumped and which can be output as a 'reference'.
* For HTML dumping clicking a reference would need JS to reveal the path to the representation, and highlighting.
