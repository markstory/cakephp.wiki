Bake is an important face of CakePHP that makes it super easy to get an application up and running. 

## Good things about bake

* Bake helps re-enforce the conventions in CakePHP.
* Bake templates make bake extensible and easy to adapt to specific applications.
* Bake makes it easy to generate the basic components of an application.

## Bad things about bake

* Bake's interactive mode is of questionable value, and creates significant complexity.
* Using PHP as a templating language for when generating PHP is awkward.
* Bake is hard to extend with plugin code. Ideally there would be event hooks that allow plugins to extend/enhance bake.
* Controller, View task require a model to be made before they can be used. Bake should fallback to automodels if concrete classes do not exist.

## Possible solutions/improvements

* Remove the interactive modes. They are of questionable value, and very complex.
* With the interactive modes removed, many additional options can be used to replace the missing interactive questions.
* Alternative `<%`, `%>`, and `<%=` delimeters can be used by TemplateTask.

### Model bake

Model bake needs to generate both entities and table classes. By default with no options both classes should be generated. Options can be used to only generate one of the classes. Possible new options for model task are:

* `--no-entity` don't generate the entity class.
* `--no-table` don't generate the table class.
* `--table` Use a non-conventional table name.
* `--no-validation` don't generate the validation rules.
* `--no-associations` don't generate any associations.
* `--theme` The bake templates to use.
* `--plugin` Generate into a specific plugin.
* `--connection` The connection data to generate against.
* `--no-fields` Don't generate whitelisted fields in the entity.
* `--fields` Comma separated list of fields to whitelist.

```
$ Console/cake bake model all
$ Console/cake bake model [name]
```
If the name argument is omitted all valid model names would be printed.

### Controller bake

Controller bake primarily needs to be updated to reflect changes in the 3.0 ORM. Some additional options that will help replace the interactive mode are:

* `--theme` The bake templates to use.
* `--plugin` Generate into a specific plugin.
* `--connection` The connection data to generate against.
* `--components` The components to include. A comma separated list.
* `--helpers` The helpers to include. A comma separated list.
* `--prefix` The namespace/routing prefix to use.

The arguments for the controller task would be:

```
$ Console/cake bake controller all
$ Console/cake bake controller [name]
```

If the name argument is omitted all valid model names would be printed.

### View bake

View baking needs to be updated to reflect changes in the ORM and new conventions. The new options that replace the interactive mode could be:

* `--connection` The connection data to generate against.
* `--theme` The bake templates to use.
* `--plugin` Generate into a specific plugin.
* `--connection` The connection data to generate against.
* `--prefix` The routing/namespace prefix to use.

```
$ Console/cake bake view all
$ Console/cake bake view [name]
```
If the name argument is omitted all valid model names would be printed.

## Test bake

Test bake needs a significant overhaul, as the conventions around test cases, and many of the components in CakePHP have had constructor signature changes. The interactive mode was never overly useful and can easily be removed.

```
$ Console/cake bake test <type> <class>
```

## Fixture bake

Fixture bake has an interactive mode that can be replaced with additional options.

* `--theme` The bake templates to use.
* `--plugin` Generate into a specific plugin.
* `--connection` The connection data to generate against.
* `--import-records` Import records.
* `--count` When using generated data, the number of records to include in the fixture(s).
* `--import-schema` Generate an importing fixture


## Implementation plan

* Update the tasks individually.
  * Remove interactive modes
  * Update templates to have new content.
  * Add new options.
  * Update tests.
* Update TemplateTask to use new syntax.
* Update all current templates.
