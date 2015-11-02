Patch
=====

A patch that needs to be applied to an object.

You can use the `Patch` class in a Web API controller to catch patches send in JSON-format. A `Patch` instance represents one patch, but a `PATCH` request to the Web API can represent multiple patches.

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

Use the [Patcher](Patcher) to apply the patches.

Members
-------

Methods              | Description
---------------------|---------------------------
[Patch](Patch.Patch) | Constructor (2 overloads).

Properties              | Description
------------------------|------------------------------------------------
[Action](Patch.Action)  | The effect the patch should have on an object.
[Field](Patch.Field)    | The name of the property the patch affects.
[Value](Patch.Value)    | The value that the patch applies to the object.

Availability
------------
**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher 