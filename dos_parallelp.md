Determines if two 2D or two 3D vectors are parallel.

### Syntax
```
(dos_parallelp vector0 vector1 [angle_tol])
```
### Parameters

`vector0`

The first vector.

`vector1`

The second vector.

`angle_tol`

An optional angle tolerance in radians. If omitted, an angle tolerance of PI/180.0 is used.

### Returns

1 if the vectors are parallel.

0 if the vectors are not parallel.

-1 if the vectors are anti-parallel.

**nil** on error.

### Example
```
Command: (dos_parallelp '(1 1) '(2 2))
1

Command: (dos_parallelp '(1 1) '(2 3))
0
```
