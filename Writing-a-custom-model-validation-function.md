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
                Values =
                {
                    Field = fieldName
                }
            };
            Result.Errors.Add(error);
        }
    }
}
```


  [`Error`]: Error-class-(Lisa.Common.WebApi)
  [`Result`]: Result-class-(Lisa.Common.WebApi)
  [`Validator`]: Validator-class-(Lisa.Common.WebApi)