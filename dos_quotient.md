Divides numbers, including lists of numbers, and returns the quotient.

### Syntax
```
(dos_quotient number0 ...)
(dos_quotient list0 ...)
```
### Parameters

`number0 ...`

A series of numbers.

`list0`

The series of numeric lists.

### Returns

The quotient, if successful.

**nil** on error.

### Example
```
Command: (dos_quotient 50 2 5)
5

Command: (dos_quotient '(50 2 5))
5

Command: (dos_quotient '(50 25) '(2 5))
(25 5)
```
