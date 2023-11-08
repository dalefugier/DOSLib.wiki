Returns the minimum number from a list or series of numbers.

### Syntax

```text
(dos_min list)
(dos_min number1 ...)
```

### Parameters

`list`

The list of numbers.

`number1 ...`

The series of numbers.

### Returns

The minimum number, if successful.

**nil** on error.

### Example

```text
Command: (dos_min '(1 2 3 4 5 6 7 8 9))
1
Command: (dos_min 1 2 3 4 5 6 7 8 9)
1
```
