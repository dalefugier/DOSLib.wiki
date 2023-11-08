Returns the mean, or average, of a list or series of numbers.

### Syntax

```text
(dos_mean number1 ...)
(dos_mean list1 ...)
```

### Parameters

`number1 ...`

A series of numbers.

`list1 ...`

A series of numeric lists.

### Returns

The mean value, if successful.

**nil** on error.

### Example

```text
Command: (dos_mean 1 2 3 4 5 6 7 8 9)
5

Command: (dos_mean '(1 2 3 4 5 6 7 8 9))
5

Command: (dos_mean '(1 2) '(3 6) '(1 7))
(1.66667 5)
```
