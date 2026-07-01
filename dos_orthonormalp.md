Determines if two 2D or two 3D vectors are [[dos_orthogonalp]] and of unit length.

### Syntax
```
(dos_orthonormalp x-axis y-axis)

(dos_orthonormalp x-axis y-axis z-axis)
```
### Parameters

`x-axis`

The x-axis vector.

`y-axis`

The y-axis vector.

`z-axis`

The z-axis vector.

### Returns

**T** if orthonormal.

**nil** if not orthonormal, or on error.

### Example
```
Command: (dos_orthonormalp '(1 0) '(0 1))
T

Command: (dos_orthonormalp '(3 0) '(0 2))
nil
```
