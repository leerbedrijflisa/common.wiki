* `Length(int length)`

  The value should be exactly `length` long. For strings, `length` refers to the number of characters. For arrays, `length` refers to the number of items.

* `MinLength(int minimum)`

  The value should be at least `minimum` long. For strings, `minimum` refers to the number of characters. For arrays, `maximum` refers to the number of items.

* `MaxLength(int maximum)`

  The value should be at most `maximum` long. For strings, `maximum` refers to the number of characters. For arrays, `maximum` refers to the number of items.

* `NotEmpty`

  The value should not be `null` and it should not be an empty string (whitespace is ignored).

* `OneOf(ValidationOptions options, params string[] accepted)`

  `OneOf(params string[] accepted)`

  `OneOf(params double[] accepted)`

  The value should be one of the `accepted` values, or it should be an array containing only `accepted` values. You can use `options` to specify whether strings are case sensitive or not. By default, strings are case insensitive.