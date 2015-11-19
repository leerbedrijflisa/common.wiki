Handling `PATCH` requests
=========================

The way Lisa handles a `PATCH` request is described in [Web API - Overview][]. There's no need to go through all the trouble of clicking that link, however, I'll just show you a relevant example right here.

```JSON
PATCH /movies/shawshank-redemption
Host: www.example.com

[{
    "action": "replace",
    "field": "title",
    "value": "The Shawshank Redemption"
}, {
    "action": "add",
    "field": "writers",
    "value": "Stephen King"
}, {
    "action": "remove",
    "field": "awards",
    "value": {
        "prize":"Academy Award",
        "category": "Best Picture",
        "year": "1994"
    }
}]

```

As you can see, a `PATCH` request can contain many patches and each patch has an action, a field, and a value. `Lisa.Common` provides a [`Patch`][] class to receive the patches and a [`Patcher`][] class to apply the patches to an object.

Example
-------

If you don't care for all the ramblings about the hows and the whys, and you just want some code to copy, here it is. Note that this code doesn't check whether the user has authorization to apply patches, nor does it validate the resource after applying the patches, so you still need to add that. 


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

That should be all you need to get patches to work, but if you do care about the hows and whys, read on.

Requirements for objects being patched
--------------------------------------

The [`Patcher`][] class can apply a patch to any C# object as long as the member to which the patch applies follows a few basic rules.

* The member must be a property.
* The member must be public.
* The member must be non-static.

There are some additional rules for `add` and `remove` patches.

* The member must implement `IList<>`.
* The member should not be `null`.

Patch verification and exceptions
---------------------------------
[`Patcher.Apply`][] normally doesn't throw exceptions. Instead, if there's anything wrong with a patch, it returns an error message. The patcher runs the following verifications on each patch.

* [`Action`][] is either `replace`, `add`, or `remove`.
* The member specified by [`Field`][] exists on the object being patched.

The patcher also runs the following verifications on `replace` patches.

* [`Value`][] can be assigned to the member specified by [`Field`][] (based on type).

The patcher also runs the following verifications on `add` and `remove` patches.

* The member specified by [`Field`][] implements `IList<>`.
* [`Value`][] can be added to or removed from the member specified by [`Field`][] (based on type).

If all patches pass verification, the patcher will apply them to the specified object. It is possible that the setter of the property being patched throws an exception. In that case [`Patcher.Apply`][] just propagates the exception to the caller. 

All or nothing
--------------

As you can see from the example, you can apply multiple patches at once. This is, of course, more efficient – you don't need a separate request for each patch – but there is another reason this is important: if one patch fails, none will be applied.

Suppose you are creating blogging software and you receive two patches on a blog post: the status has changed from `draft` to `published` and the contents of the post have changed. The first patch gets applied without a hitch. There's a problem with the second post, however, because the field is specified as `content` instead of `contents`. Now the blog post gets published without the new contents.   

The [`Patcher`][] class helps out with scenarios like these. [`Patcher.Apply`][] accepts a list of patches and verifies each patch before applying them all. In case anything is wrong, it gives back a list of error messages and cancels all patches. As long as [`Patcher.Apply`][] doesn't [throw an exception](#patch-verification-and-exceptions), it will either apply all patches or none of them.

Keep in mind that this doesn't solve all your problems. A list of patches always applies to a single resource, so if you have a transaction that involves multiple resources, you need to find a different solution. For example, if you want to move money between bank accounts, you need a `PATCH` request on the paying bank account and a `PATCH` request on the receiving bank account. `Lisa.Common` doesn't provide a solution for this scenario.

  [`Patch`]:            Patch
  [`Action`]:           Patch.Action
  [`Field`]:            Patch.Field
  [`Value`]:            Patch.Value
  [`Patcher`]:          Patcher
  [`Patcher.Apply`]:    Patcher.Apply
  [Web API - Overview]: https://docs.google.com/document/d/1SJn9Zyxusw3sTF1u6qfqxaxHIb1GuqEbVNG4nyARIjU/edit#heading=h.ixlidfv5s9vm