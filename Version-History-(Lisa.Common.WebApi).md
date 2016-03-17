* [2.0.0](#2.0.0)
* [1.0.0](#1.0.0)

2.0.0
-----

### Breaking changes

* `Validator.ValidateModel()` is now `protected` instead of `public`.

### Features

* Added `Patch` class for receiving `PATCH` requests.
* Added `ModelPatcher` class for applying `replace` patches to a `DynamicModel` in memory.
* The `Validator` class can now also validate patches.

1.0.0
-----

### Features

* Added `UnprocessableEntityObjectResult` class for sending HTTP responses with status code 422.
* Added `DynamicModel` class for receiving data from HTTP requests and sending data in HTTP responses without the need to create separate model classes for each resource type.
* Added `Validator` class for validating `DynamicModel` objects.