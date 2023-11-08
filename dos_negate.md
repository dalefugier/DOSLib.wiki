Negates a list or series of numbers. Note, a negated vector has the same magnitude as before, but its direction is now opposite.

### Syntax

```text
(dos_negate number1 ...)
(dos_negate numbers1 ...)
```

### Parameters

`number1 ...`

The series of numbers.

`numbers1 ...`

The series of numeric lists.

### Returns

The negated numbers, if successful.

**nil** on error.

### Example

```text
Command: (dos_negate '(1 1 2 2 2 3 4 4 5 6 7 7 8 9))
(-1 -1 -2 -2 -2 -3 -4 -4 -5 -6 -7 -7 -8 -9)

Command: (dos_negate 1 1 2 2 2 3 4 4 5 6 7 7 8 9)
(-1 -1 -2 -2 -2 -3 -4 -4 -5 -6 -7 -7 -8 -9)

Command: (dos_negate '(3 2))
(-3 -2)
```
