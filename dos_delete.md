Deletes existing files.

### Syntax
```
(dos_delete filespec)
```
### Parameters

`filespec`

The desired file or files. filespec can contain wildcard characters ("*" and "?").

### Returns

**T** if successful.

**nil** on error.

### Example
```
Command: (dos_delete "C:\\Temp\\test1.dwg")
T

Command: (dos_delete "C:\\Temp\\*.dwg")
T
```
