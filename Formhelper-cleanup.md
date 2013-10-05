### Note: this page is incomplete.

FormHelper suffers from many of the same problems that PaginatorHelper does:

* Option bloat makes testing and documentation more complex.
* Features like multiple text boxes are mixed in with un-related code.
* God class - FormHelper is an enormous class with an enormous test suite.
* Highly coupled to `Model`

## Option bloat

Options should be reduced to the minimal set of options. Options that provide class and arbitrary attribute control would be removed and replaced with string templates, much like it was in PaginatorHelper.

Some options would continue to be necessary. Options like:

- disabled
- required
- value
- id
- name
- secure (for integration with SecurityComponent)

Options for generating divs, their classes would no longer be available.

## Complex intermixed concerns

TODO

## God class

FormHelper could solve many of its god class problems by being decomposed into a set of classes that can handle the logic for each of the complex input types. Simple types like text, textarea, hidden, file and many HTML5 inputs could share a simple type. More complex input types likes datetime pickers, multiple checkboxes, radios, checkbox sets would be provided by separate objects. These objects would not be directly exposed to the end developer.  They would be used by FormHelper to help simplify the internal implementation, allow user-land extensions, or allow developer to augment/replace existing complex types.

### Simple types

A single simple type class would handle the simple types that are just a single HTML element. For example, the following types are easily handled by the same block of code.

- text
- hidden
- date
- tel
- url
- number
- email

The simple type would also act as a catch basin for any unknown types.

### Complex types

Complex types would use one class per complex input type a list of existing complex types are:

- datetime
- date
- time
- checkbox
- multi-checkbox
- radio
- select
- button
- file (only because of the custom logic required for token management.

These classes would have a common interface that allows FormHelper to use them. Each complex type would have the following methods:

- `__construct(StringTemplate $templates, FieldContext $context)` - Constructor takes the template set and context which allows access to the field metadata and fields participating in form tampering prevention.
- `render()` string - Get the HTML/rendered content for the type.
- `set(array)` - Set the data/options for the type. Each type would implement the validation/logic required for the options they need. For example radio would support the 'options' and 'value' keys.


## Tightly coupled to Model/Entity

Presently FormHelper uses ClassRegistry to access Model objects and then digs through the object properties looking for things it is interested in. Ideally FormHelper would be able to accept either `Entity` classes, or an array of metadata to allow use independent of the internal Entity class. While Entity will be an integral part of CakePHP supporting array metadata allows simpler testing.

```php
<?php
$this->Form->create($article);
$this->Form->create($metadata);
```

When an Entity or object with matching methods is provided, the following pseudo code would run:

```php
<?php
if ($entity instanceof Entity) {
  $metadata = [];
  $me
}
```
* FormHelper::create() should accept an Entity, or an array of data, required fields and existing validation errors.
* Converting entities into an array structure allows independent operation with other ORM providers.

