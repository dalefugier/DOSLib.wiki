Check for the existence of a directory.

### Syntax
```
(dos_dirp path)
```
### Parameters

`path`

A string containing an existing path.

### Returns

**T** if the directory exists.

**nil** if the directory does not exist, or on error.

### Example
```
Command: (dos_dirp "C:\\Program Files\\AutoCAD 2006\\")
T

Command: (dos_dirp "C:\\Program Files\\AutoCAD 2005\\")
nil
```
