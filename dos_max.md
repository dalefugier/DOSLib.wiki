Returns the maximum number from a list or series of numbers.

### Syntax

```text
(dos_max numbers)
(dos_max number1 ...)
```

### Parameters

`numbers`

The list of numbers.

`number1 ...`

The series of numbers.

### Returns

The maximum number, if successful.

**nil** on error.

### Example

```text
Command: (dos_max '(1 2 3 4 5 6 7 8 9))
9
Command: (dos_max 1 2 3 4 5 6 7 8 9)
9
```
