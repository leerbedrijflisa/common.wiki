[Patch](Patch).Patch
====================

Constructs a new instance of the [Patch](Patch) class.

```C#
public Patch()
```

```C#
public Patch(string action, string field, string value)
```

You usually don't create [Patch](Patch) objects from code. Instead, you accept an array of patches in a Web API controller and then use the [Patcher](Patcher) to apply them.

The constructor that accepts parameters is intended for use in unit tests. The [Value](Patch.Value) property of a [Patch](Patch) is inconvenient to initialize, because it is of type JToken. This constructor makes it easier.

Parameters
----------

*action*
The effect the patch should have on an object. Valid values are `replace`, `add`, and `remove`.

*field*
The name of the property the patch affects.

*value*
The value that the patch applies to the object. Exactly what the value does, depends on the patch's action. The value should be formatted as JSON. Note that if the value is a string, you need to put quotes around it, so in C# that would look like `"'Hello, world!'"`.

Examples
--------

You typically don't instantiate a [Patch](Patch) object yourself. Instead, you accept an array of patches in a Web API controller.


```C#
public class MoviesController
{
    [HttpPatch("{id}")]
    public IActionResult Patch(string id, [FromBody] Patch[] patches)
    {
        var movie = _db.FetchMovie(id);
        if (movie == null)
        {
            return new HttpNotFoundResult();        
        }

        var errors = Patcher.Apply(patches, movie);
        if (errors.Count() > 0)
        {
            return new BadRequestObjectResult(errors);
        }

        _db.UpdateMovie(movie);

        return new HttpOkObjectResult(movie);
    }
}
```

A unit test does need to instantiate its own patch.

```C#
public class ReplacePatchTest
{
    [Fact]
    public void ItReplacesAPropertyOfTypeString()
    {
        var movie = new Movie
        {
            Title = "Chocolate"
        };

        var patch = new Patch("replace", "title", "'Chocolat'");
        var errors = Patcher.Apply(new[] { patch }, movie);

        Assert.Equal(0, errors.Count());
        Assert.Equal("Chocolat", movie.Title);
    }
}
```

Availability
------------

**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher 