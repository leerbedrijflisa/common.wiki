* `IsArray(`[`DataTypes`]` expected)`

  The value should be an array and all its items should have the `expected` type. You can use a bitwise OR to specify multiple acceptable types. For example, `IsArray(DataTypes.String | DataTypes.Number)` means that any item can be either a string or a number.

* `Length(int length)`

  The value should be exactly `length` long. For strings, `length` refers to the number of characters. For arrays, `length` refers to the number of items.

* `Match(string pattern)`

  `Match(string pattern, `[`RegexOptions`]` options)`

  The value should match the regular expression `pattern`. You can specify `options` to [customize how pattern matching works](https://msdn.microsoft.com/library/yd1hzczs(v=vs.110).aspx).

* `MinLength(int minimum)`

  The value should be at least `minimum` long. For strings, `minimum` refers to the number of characters. For arrays, `maximum` refers to the number of items.

* `MaxLength(int maximum)`

  The value should be at most `maximum` long. For strings, `maximum` refers to the number of characters. For arrays, `maximum` refers to the number of items.

* `NotEmpty`

  The value should not be `null` and it should not be an empty string (whitespace is ignored).

* `OneOf(`[`ValidationOptions`]` options, params string[] accepted)`

  `OneOf(params string[] accepted)`

  `OneOf(params double[] accepted)`

  The value should be one of the `accepted` values, or it should be an array containing only `accepted` values. You can use `options` to specify whether strings are case sensitive or not. By default, strings are case insensitive.

* `TypeOf(`[`DataTypes`]` expected)`

  The value should have the `expected` data type. You can use a bitwise OR to specify multiple acceptable types. For example, `TypeOf(DataTypes.String | DataTypes.Number)` means that the value can be either a string or a number.


  [`DataTypes`]:         ../DataTypes-enum-(Lisa.Common.WebApi)
  [`RegexOptions`]:      https://msdn.microsoft.com/library/system.text.regularexpressions.regexoptions(v=vs.110).aspx
  [`ValidationOptions`]: ../ValidationOptions-enum-(Lisa.Common.WebApi)