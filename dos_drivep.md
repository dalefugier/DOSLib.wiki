Checks for the existence of a drive.

### Syntax
```
(dos_drivep drive)
```
### Parameters

`drive`

The drive name (for example, C:, D:).

### Returns

**T** if the specified drive exists.

**nil** on error.

### Example
```
Command: (dos_drivep "D:")
T

Command: (dos_drivep "Z:")
nil
```
