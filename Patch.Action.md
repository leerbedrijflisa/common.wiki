[Patch][].Action
================

The effect the patch should have on an object.

```C#
public string Action { get; set; }
```

`Action` must always be one of the following values.

*replace*
Replaces the value of the property specified by [`Field`][] with the value specified by [`Value`][]. 

*add*
Adds the value specified by [`Value`][] to the list specified by [`Field`][].

*remove*
Removes the first occurrence of the value specified by [`Value`][] from the list specified by [`Field`][]. If the value doesn't exist, the patch has no effect.

Availability
------------
**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher

  [Patch]:   Patch
  [`Field`]: Patch.Field
  [`Value`]: Patch.Value