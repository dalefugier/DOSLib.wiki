Calculates the arccosine (inverse cosine) of a number.
### Syntax
```
(dos_acos number)
```
### Parameters
`number`

The number, which should be in the range [-1, 1].
### Returns
The arccosine of the number, in the range [0, π] radians, if successful.

**nil** on error.
### Example
```
Command: (dos_acos 0.0)
1.5708

Command: (dos_acos 1.0)
0
```