Determines if two 2D or two 3D vectors are non-zero and mutually perpendicular.

### Syntax
```
(dos_orthogonalp x-axis y-axis)

(dos_orthogonalp x-axis y-axis z-axis)
```
### Parameters

`x-axis`

The x-axis vector.

`y-axis`

The y-axis vector.

`z-axis`

The z-axis vector.

### Returns

**T** if orthogonal.

**nil** if not orthogonal, or on error.

### Example
```
Command: (dos_orthogonalp '(1 0) '(0.70710 0.70710))
nil

Command: (dos_orthogonalp '(1 0 0) '(0 1 0) '(0 0 1))
T
```
