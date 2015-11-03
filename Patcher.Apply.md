[Patcher](Patcher).Apply
========================

Applies a collection of patches to an object.

```C#
public static IEnumerable<string> Apply(IEnumerable<Patch> patches, object obj)
```

`Patcher.Apply` verifies the patches before applying them. It runs the following verifications on all patches.

* [`Action`][] is either `replace`, `add`, or `remove`.
* The member specified by [`Field`][] exists on the object being patched.

It also runs the following verifications on `replace` patches.

* [`Value`][] can be assigned to the member specified by [`Field`][] (based on type).

it also runs the following verifications on `add` and `remove` patches.

* The member specified by [`Field`][] implements `IList<>`.
* [`Value`][] can be added to or removed from the member specified by [`Field`][] (based on type).

If one of the patches fails verification, none of the patches will be applied.

It is possible that the setter of the property being patched throws an exception. In that case, `Patcher.Apply` propagates the exception to the caller without rolling back any of the patches already applied.   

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

  [`Action`]: Patch.Action
  [`Field`]:  Patch.Field
  [`Value`]:  Patch.Value