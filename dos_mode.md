Returns the mode (the value that occurs most often) of a list or series of numbers.

### Syntax

```text
(dos_mode numbers)
(dos_mode number1 ...)
```

### Parameters

`numbers`

A list of numbers.

`number1 ...`

A series of numbers.

### Returns

A list containing the modes, if successful.

**nil** on error.

### Example

```text
Command: (dos_mode '(1 1 2 2 2 3 4 4 5 6 7 7 8 9))
(2)
Command: (dos_mode 1 1 2 2 2 3 4 4 5 6 7 7 8 9)
(2)
```
