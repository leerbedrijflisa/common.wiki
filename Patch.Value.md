[Patch][].Value
====================

The value that the patch applies to the object.

```C#
public JToken Value { get; set; }
```

Exactly what the value does, depends on the [`Action`]() property.

*replace*
`Value` is the new value of the property specified by [`Field`](). `Value` must be of a type that can be converted to the type of the property.

*add*
`Value` is added to the list specified by [`Field`][]. `Value` must be of a type that can be converted to the type expected by the list.

*removed*
The first occurrence of `Value` in the list specified by [`Field`][] will be removed. If the list doesn't contain an item with `Value`, the patch has no effect. `Value` must be of a type that can be converted to the type expected by the list.  

Availability
------------
**Namespace**
Lisa.Common.WebApi

**Package**
Lisa.Common.WebApi

**Version**
1 or higher

  [Patch]:    Patch
  [`Action`]: Patch.Action
  [`Field`]:  Patch.Field