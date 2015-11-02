[Patcher](Patcher).Apply
========================

Applies a collection of patches to an object.

```C#
public static IEnumerable<string> Apply(IEnumerable<Patch> patches, object obj)
```

When one of the patches fails, none of the patches will be applied.

Parameters
----------

*patches*
A list of [Patch](Patch) objects that represent the patches that need to be applied to the object.

*obj*
The object to which to apply the patches.

Return value
------------

A list of error messages that describe what went wrong while applying the patches. If applying the patches succeeds, the list will be empty.

Example
-------

You typically use `Patcher.Apply` in a Web API controller.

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

Availability
------------

**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher