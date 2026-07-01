Displays a Windows Format dialog box allowing the user for prepare a disk or diskette for use.

### Syntax
```
(dos_format drive)
```
### Parameters

`drive`

The drive name (for example, A:, B:).

### Returns

**T** if successful.

**nil** on error.

### Example
```
Command: (dos_format "A:")
T
```
