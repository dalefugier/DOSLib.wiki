Sends existing files to the Windows Recycle Bin.

### Syntax
```
(dos_recycle filespec)
```
### Parameters

`filespec`

The desired file or files. filespec can contain wildcard characters ("*" and "?").

### Returns

**T** if successful.

**nil** on error.

### Example
```
Command: (dos_recycle "C:\\Temp\\test1.dwg")
T

Command: (dos_recycle "C:\\Temp\\*.dwg")
T
```
