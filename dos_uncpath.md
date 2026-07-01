Converts a drive-based path or filename for a resource to a Universal Naming Convention (UNC) path or filename.

### Syntax
```
(dos_uncpath path)
```
### Parameters

`path`

A string containing a qualified path or filename.

### Returns

A string containing a UNC path or filename if successful.

**nil** on error.

### Examples
```
Command: (dos_uncpath "P:\\Drawings\\")
"\\\\cadserver\\projects\\drawings\\"

Command: (dos_uncpath "P:\\Drawing1.dwg")
"\\\\cadserver\\projects\\drawings\\drawing1.dwg"
```
