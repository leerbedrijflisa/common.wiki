## Model validation

### 32768 - Field missing

The field is required, but you didn't specify it.

Value | Description
------|------------
Field | The name of the field that didn't pass validation.

### 65536 - Extra field

The resource doesn't have a field named `Field`. Did you make a typo?

Value | Description
------|------------
Field | The name of the field that didn't pass validation.

### 98304 - Empty value

The field should not be `null` or empty.

Value | Description
------|------------
Field | The name of the field that didn't pass validation.

### 131072 - Invalid length

The length of the field should be `Expected`, but is `Actual`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Expected | The expected length of the field. This is either a single number or an array of numbers.
Actual   | The actual length of the field.

### 163840 - Too short

The length of the field should be at least `Minimum`, but is `Actual`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Minimum  | The minimum length in characters (for a string) or items (for an array).
Actual   | The actual length in characters (for a string) or items (for an array).

### 196608 - Too long

The length of the field should be at most `Maximum`, but is `Actual`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Maximum  | The maximum length in characters (for a string) or items (for an array).
Actual   | The actual length in characters (for a string) or items (for an array).