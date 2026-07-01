Renames an existing file. You cannot use this function to rename multiple files. Use dos_move instead.

### Syntax
```
(dos_rename old-filename new-filename)
```
### Parameters

`old-filename`

The old filename.

`new-filename`

The new filename. new-filename must not be the same name as an existing file.

### Returns

**T** if successful.

**nil** on error.

### Example
```
Command: (dos_rename "drawing1.dwg" "drawing1.bak")
T

Command: (dos_rename "C:\\Program Files\\Autocad 2006\\drawing1.dwg" "C:\\Program Files\\Autocad 2006\\drawing1.bak")
T
```
