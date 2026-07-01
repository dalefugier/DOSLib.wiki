Returns a list of directories and any subdirectories found in the specified directory.

### Syntax
```
(dos_dirtree [path])
```
### Parameters

`path`

A string containing an existing path. If not specified, the current directory is used.

### Returns

A list of subdirectories if successful.

**nil** on error.

### Example
```
Command: (dos_dirtree "C:\\Program Files\\AutoCAD 2006\\Support\\")
("C:\\Program Files\\AutoCAD 2006\\Support\\" "C:\\Program Files\\AutoCAD 2006\\Support\\Color\\")
```
