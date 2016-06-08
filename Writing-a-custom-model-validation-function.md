While `Lisa.Common.WebApi` provides already provides some model validation functions, there are times when you need to write your own. In such a case, you can add the validation function to the validator class you derived from [`Validator`].

Basic validation function
=========================

A model validation function takes two parameters: the name of the field being validated and the value of the field being validated. You can check these two parameters in any way you need. When you decide there is a validation error, you create your own [`Error`] object and add it to the [`Result`] property in order to report it.

The following example shows a validation function that reports an error if the value is not all lowercase.

```C#
private void Lowercase(string fieldName, object value)
{
    if (value is string)
    {
        string stringValue = (string) value;
        if (stringValue.ToLowerInvariant() != stringValue)
        {
            var error = new Error
            {
                Code = 1,
                Message = $"'{fieldName}' must be all lowercase",
                Values = new
                {
                    Field = fieldName
                }
            };
            Result.Errors.Add(error);
        }
    }
}
```

Reporting a validation error
============================

You use an [`Error`] object to report a validation error. An [`Error`] object has three properties: the error code, the error message, and a collection of values.

The error code identifies the error to the clients of your web API. Once you decided on an error code for a certain type of error, you shouldn't change it, because it would be a breaking change in your web API. You can freely choose any value smaller than 65536 for your error codes. Error codes from 65536 and upwards are used by `Lisa.Common.WebApi`.

The error message is primarily used for debugging purposes. Clients of your web API shouldn't use it directly, but a programmer of a client can use it during debugging to figure out what went wrong.

The values collection, provided as an anonymous object, provides values to the client that they can use for providing translations. The fields you specify and the names of those fields depend on the error you report, so you are free to choose which fields you add to the collection.

Using custom validation functions
=================================

You can use custom validation functions in the same way as default ones. The following example shows a field that can't be empty (a default validation function) and that should be lowercase (the custom validation function from the example above).

```C#
protected virtual void ValidateModel()
{
    Required("title", NotEmpty, Lowercase);
}
```

Validation function with parameters
===================================

Sometimes, you want to provide parameters to your custom validation function. In that case, the function you write needs to return the validation function.

```C#
private Action<string, object> Length(int length)
{
    return (fieldName, value) =>
    {
        if (value is string)
        {
            string stringValue = (string) value;
            if (stringValue.Length != length)
            {
                var error = new Error
                {
                    Code = 1,
                    Message = $"'{fieldName}' must be {length} characters long.",
                    Values = new
                    {
                        Field = fieldName,
                        Expected = length,
                        Actual = stringValue.Length
                    }
                };
                Result.Errors.Add(error);
            }
        }
    }
}
```


  [`Error`]: Error-class-(Lisa.Common.WebApi)
  [`Result`]: Result-class-(Lisa.Common.WebApi)
  [`Validator`]: Validator-class-(Lisa.Common.WebApi)