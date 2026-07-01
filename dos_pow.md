Calculates x raised to the power of y.

### Syntax
```
(dos_pow number power)
```
### Parameters

`number`

The base number.

`power`

The exponent to which the base number is raised.

### Returns

The base number raised to a power, if successful.

**nil** on error.

### Example
```
Command: (dos_pow 5 2)
25

Command: (dos_pow 98.6 3.2)
2.40108e+006

Command: (dos_pow 4 (/ 5.0 4.0))
5.65685
```
