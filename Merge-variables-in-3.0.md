In previous versions the variable merging features have been a bit inconsistent as variables were only merged with the `AppController`, or `PluginAppController` for plugin controllers.  For example in controllers any intermediary classes between `AppController` are not merged with the sub-class. The chain of `Controller -> AppController -> AdminController -> AdminPagesController` would omit merging content with `AdminController`.  This creates a somewhat surprising behavior when compared with plugin controllers.  While this isn't overly problematic now, I think the problems above, will be intesified because of changes in prefix routing.  Since prefix routes are handled by separate classes/subclasses their parent classes will be skipped when merging variables.

Merge properties with all parents
---------------------------------

Merging all parent classes solves a few problems, and gives a predictable behavior to variable merging at all times:

* Intermediary classes are no longer skipped.
* Prefix controllers are no longer skipped/behave incorrectly.
* The behavior more closely follows standard inheritance.

The new behavior could be exposed as a trait, and allow for the two existing types of merging:

* Associative merging - Where properties are normalized with `Hash::normalize()` before merging.
* List merging - Properties are handled as normal list types and content merged.

While the functionality for merging would be exposed as a trait, implementing classes can configure how
merging properties should be done with the arguments to `_mergeVars`:

	// Define the merged properties & how merging should be preformed
	$this->_mergeVars([
		'uses' => false,
		'helpers' => true,
		'components' => true,
	]);

Properties to be merged should be the keys in the parameter, while the merge style should be the values:

* `true` means treat as an associative array.  Values will be normalized and then merged.
* `false` means treat as a list value.  Values will simply be merged together.

The trait's method `_mergeVars()` could be called by the implementing classes to merge the defined properties with *all* parent classes.  The following rules would also apply:

* If there is no `_mergedVariables` property set, or its an empty value merging will be skipped.
* Falsey values in the leaf classes are handled in the following:
  * `false`, `null` will prevent merging with parent classes.
  * `[]` will merge properties with all parents.
* All non-empty array values will be merged.
* String values will be array cast, and then merged.

Merging will be done via `Hash::merge()` so its behavior can be expected.

