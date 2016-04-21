3.2.0
-----
Wednesday, April 13, 2016

### Features

* You can perform model validation on fields inside (nested) objects and (nested) arrays.
* `DynamicModel` now supports nested fields.
* Added `TypeOf` for validating the type of a value.
* Added `IsArray` for validating the type of array items.
* Added `Match` for validating a value against a regular expression.
* The `OneOf` validation function can now validate values inside arrays.
* You can now indicate whether the `OneOf` validation function should be case sensitive or not.

3.1.0
-----
Thursday, March 24, 2016

### Features

* You can now use `Ignore()` in `ValidateModel()` to indicate that a field should not be validated at all.
* `DynamicModel` now returns `null` for properties that don't exist.
* Added `Length`, `MaxLength`, and `MinLength` for validating the length of an array or string.
* Added `OneOf` for validating that a value adheres to a specific set of values.

3.0.0
-----
Friday, March 18, 2016

### Breaking changes

* `Patch` now accepts any type of value, not just strings.

2.0.0
-----

Thursday, March 17, 2016

### Breaking changes

* `Validator.ValidateModel()` is now `protected` instead of `public`.

### Features

* Added `Patch` class for receiving `PATCH` requests.
* Added `ModelPatcher` class for applying `replace` patches to a `DynamicModel` in memory.
* The `Validator` class can now also validate patches.

1.0.0
-----

Sunday, March 13, 2016

### Features

* Added `UnprocessableEntityObjectResult` class for sending HTTP responses with status code 422.
* Added `DynamicModel` class for receiving data from HTTP requests and sending data in HTTP responses without the need to create separate model classes for each resource type.
* Added `Validator` class for validating `DynamicModel` objects.