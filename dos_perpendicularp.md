Determines if two 2D or two 3D vectors are perpendicular.

### Syntax
```
(dos_perpendicularp vector0 vector1 [angle_tol])
```
### Parameters

`vector0`

The first vector.

`vector1`

The second vector.

`angle_tol`

An optional angle tolerance in radians. If omitted, an angle tolerance of PI/180.0 is used.

### Returns

**T** if the vectors are perpendicular.

**nil** if the vectors are not perpendicular, or on error.

### Example
```
Command: (dos_perpendicularp '(1 0) '(0 1))
T

Command: (dos_perpendicularp '(1 0) '(0.707 1))
nil
```
