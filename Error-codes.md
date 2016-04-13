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

### 229376 - Incorrect value

The field has value `Actual`, but should have one of the values in `Values`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Values   | A list of acceptable values.
Actual   | The actual value.

### 262144 - Invalid type

The value of the field is of type `Actual`, but should be one of the following types: `Expected`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Value    | The value of the field.
Expected | The expected type of the field's value. If multiple types are acceptable, this is an array; otherwise, it's a string.
Actual   | The actual type of the field's value.

### 294912 - No match

The value of the field should match the regular expression `Pattern`.

Value    | Description
---------|------------
Field    | The name of the field that didn't pass validation.
Value    | The value of the field.
Pattern  | The regular expression against which the field's value is matched.

## Patch validation

### 8388608 - Invalid action

`Action` is not a valid patch action.

Value    | Description
---------|------------
Action   | The specified patch action.

### 16777216 - Invalid field

The resource doesn't have a field named `Field`.

Value  | Description
-------|------------
Field  | The name of the field you're trying to patch.

### 25165824 - Patch not allowed

The field you're trying to patch exists on the resource, but you are not allowed to patch it.

Value  | Description
-------|------------
Field  | The name of the field you're trying to patch.