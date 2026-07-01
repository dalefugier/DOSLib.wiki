Determines if two 2D or two 3D vectors are [[dos_orthonormalp]] and right handed.

### Syntax
```
(dos_righthandp x-axis y-axis)
(dos_righthandp x-axis y-axis z-axis)
```
### Parameters

`x-axis`

The x-axis vector.

`y-axis`

The y-axis vector.

`z-axis`

The z-axis vector.

### Returns

**T** if right handed.

**nil** if not right handed, or on error.

### Example
```
Command: (dos_righthandp '(1 0) '(0 1))
T

Command: (dos_righthandp '(0 1) '(1 0))
nil
```
