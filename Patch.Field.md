[Patch](Patch).Field
====================

The name of the property the patch affects.

```C#
public string Field { get; set; }
```

`Field` must contain a valid name of a public, non-static property on the object the patch is applied to and the property must have a public setter. The name is case-insensitive.

Availability
------------
**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher 