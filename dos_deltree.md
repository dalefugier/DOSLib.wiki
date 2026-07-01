Deletes a directory and all of its subdirectories.

### Syntax
```
(dos_deltree path)
```
### Parameters

`path`

A string containing an existing path.

### Returns

A string containing the specified directory if successful.

**nil** on error.

### Example
```
Command: (dos_deltree "C:\\Temp\\")
"C:\\Temp\\"
```
