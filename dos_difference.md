Subtracts numbers, including lists of numbers, and returns the difference.

### Syntax

```text
(dos_difference number1 ...)
(dos_difference list1 ...)
```

### Parameters

`number1 ...`

A series of numbers.

`list1 ...`

A series of numeric lists.

### Returns

The difference, if successful.

**nil** on error.

### Example

```text
Command: (dos_difference 10)
-10
Command: (dos_difference 10 3 5 8)
-6
Command: (dos_difference '(10 3 5 8))
2
Command: (dos_difference '(10 3) '(2 7))
(8 -4)
```
