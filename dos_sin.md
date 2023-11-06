Calculates the sine of an angle.

### Syntax

```text
(dos_sin angle)
```

### Parameters

`angle`

The angle in radians.

### Returns

The sine, if successful.

**nil** on error.

### Example

```text
Command: (dos_sin (dos_pi))
0
Command: (dos_sin (/ (dos_pi) 2))
1
Command: (dos_sin (dos_dtr 30))
0.5
```
