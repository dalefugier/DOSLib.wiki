Adds numbers, including lists of numbers, and returns the sum.

### Syntax

```text
(dos_sum number0 ...)
(dos_sum list0 ...)
```

### Parameters

`number0 ...`

The series of numbers.

`list0 ...`

The series of numeric lists.

### Returns

The sum, if successful.

**nil** on error.

### Example

```text
Command: (dos_sum 1 1 2 2 2 3 4 4 5 6 7 7 8 9)
61
Command: (dos_sum '(1 1 2 2 2 3 4 4 5 6 7 7 8 9))
61
Command: (dos_sum '(3 2 1) '(2 4 -3))
(5 6 -2)
```
