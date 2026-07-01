Returns the range (the difference between the lowest and highest values) of a list or series of numbers.

### Syntax
```
(dos_range numbers)
(dos_range number0 ...)
```
### Parameters

`numbers`

The list of numbers.

`number0 ...`

A series of numbers.

### Returns

The range, if successful.

**nil** on error.

### Example
```
Command: (dos_range '(1 1 2 2 2 3 4 4 5 6 7 7 8 9))
8

Command: (dos_range 1 1 2 2 2 3 4 4 5 6 7 7 8 9)
8
```
