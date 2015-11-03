[Patch](Patch).Field
====================

The name of the property the patch affects.

```C#
public string Field { get; set; }
```

When applying the patch, `Field` must contain the name of the property of the object being patched. The name is case-insensitive, but the property must abide by the following rules.

* The property is public.
* The property is non-static.
* The property has a public setter.

Availability
------------
**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher 