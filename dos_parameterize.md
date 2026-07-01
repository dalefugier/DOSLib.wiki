Converts a normalized parameter, or value, to a parameter; one in the specified range.

### Syntax
```
(dos_parameterize number minimum maximum)
```
### Parameters

`number`

The normalized value, one that ranges between 0.0 and 1.0.

`minimum`

The minimum number in the range.

`maximum`

The maximum number in the range.

### Returns

The parameter, if successful.

**nil** on error.

### Example
```
Command: (dos_normalize 39 0 255)
0.152941

Command: (dos_parameterize 0.152941 0 255)
39.0
```
