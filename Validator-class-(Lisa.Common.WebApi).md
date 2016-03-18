```C#
public abstract class Validator
```

Allows you to validate models and patches. You can specify validation rules in a class derived from `Validator`.

Properties
----------

* [`protected DynamicModel `**`Model`**` { get; }`](Model-property-(Lisa.Common.WebApi))

  The [`DynamicModel`] currently being validated. Only accessible from custom validation functions implemented in a class derived from `Validator`.

* [`protected KeyValuePair<string, object> `**`Property`**` { get; }`](Property-property-(Lisa.Common.WebApi))

  The property currently being validated. Only accessible from custom validation functions implemented in a class derived from `Validator`.

* [`protected Patch `**`Patch`**` { get; }`](Patch-property-(Lisa.Common.WebApi))

  The [`Patch`] object currently being validated. Only accessible from custom validation functions implemented in a class derived from `Validator`.

* [`protected ValidationResult `**`Result`**` { get; }`](Result-property-(Lisa.Common.WebApi))

  The results of the validation. Only accessible from custom validation functions implemented in a class derived from `Validator`.

Methods
-------

* [`protected void `**`Allow`**`(string fieldName)`](Allow-method-(Lisa.Common.WebApi))

  Called from [`ValidatePatch()`] to indicate that the given field can be patched.

* [`protected virtual void `**`NotEmpty`**`(string fieldName, object value)`](NotEmpty-method-(Lisa.Common.WebApi))

  Model validation function that reports an error if the given value is empty.

* [`protected void `**`Optional`**`(string fieldName, params Action<string, object>[] validationFunctions)`](Optional-method-(Lisa.Common.WebApi))

  Called from [`ValidateModel()`] to indicate that the given field is optional and that the specified validation rules apply.

* [`protected void `**`Required`**`(string fieldName, params Action<string, object>[] validationFunctions)`](Required-method-(Lisa.Common.WebApi))

  Called from `ValidateModel()` to indicate that the given field is required and that the specified validation rules apply.

* [`public ValidationResult `**`Validate`**`(DynamicModel model)`](Validate-method-(Lisa.Common.WebApi))

  Validates the given [`DynamicModel`].

* [`public ValidationResult `**`Validate`**`(IEnumerable<Patch> patches, DynamicModel model)`](Validate-method-(Lisa.Common.WebApi))

  Validates the given list of [`Patch`] objects and the given [`DynamicModel`] after the patches have been applied.

* [`protected internal abstract void `**`ValidateModel`**`()`][`ValidateModel()`]

  When implemented in a derived class, specifies the rules for validating a [`DynamicModel`].

* [`protected internal virtual void `**`ValidatePatch`**`()`][`ValidatePatch()`]

  When implemented in a derived class, specifies the rules for validating a list of [`Patch`] objects.

Example
-------

The following class shows how a class derived from `Validator` can specify a set of validation rules.

```C#
public class BookValidator : Validator
{
    protected override void ValidateModel()
    {
        Required("title", NotEmpty);
        Optional("author", NotEmpty);
    }

    protected override void ValidatePatch()
    {
        Allow("title");
        Allow("author");
    }
}
```

You typically validate your model in the `Post` action of a controller by calling [`Validate(DynamicModel)`].

```C#
[HttpPost]
public async Task<ActionResult> Post([FromBody] DynamicModel book)
{
    if (book == null)
    {
        return new BadRequestResult();
    }

    var validationResult = _validator.Validate(book);
    if (validationResult.HasErrors)
    {
        return new UnprocessableEntityObjectResult(validationResult.Errors);
    }

    dynamic result = await _database.CreateBookAsync(book);
    string location = Url.RouteUrl("SingleBook", new { id = result.Id }, Request.Scheme);
    return new CreatedResult(location, result);
}
```

You typically validate a list of patches in the `Patch` action of a controller by calling [`Validate(IEnumerable<Patch>, DynamicModel)`].

```C#
[HttpPatch("{id}")]
public async Task<ActionResult> Patch([FromBody] Patch[] patches, int id)
{
    if (patches == null)
    {
        return new BadRequestResult();
    }

    var book = await _database.FetchBookAsync(id);
    if (book == null)
    {
        return new HttpNotFoundResult();
    }

    var validationResult = _validator.Validate(patches, book);
    if (validationResult.HasErrors)
    {
        return new UnprocessableEntityObjectResult(validationResult.Errors);
    }

    ModelPatcher.Apply(patches, book);
    var result = await _database.UpdateBookAsync(book);
    return new HttpOkObjectResult(result);
}
```

  [`DynamicModel`]: DynamicModel-class-(Lisa.Common.WebApi)
  [`Validate(DynamicModel)`]: Validator.Validate(DynamicModel)-method-(Lisa.Common.WebApi)
  [`Validate(IEnumerable<Patch>, DynamicModel)`]: Validator.Validate(DynamicModel,-IEnumerable<Patch>-method-(Lisa.Common.WebApi)
  [`ValidateModel()`]: Validator.DynamicModel-method-(Lisa.Common.WebApi)
  [`ValidatePatch()`]: Validator.ValidatePatch-method-(Lisa.Common.WebApi)
  [`Patch`]: Patch-class-(Lisa.Common.WebApi)