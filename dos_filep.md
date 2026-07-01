Tests for the existence of a file.

### Syntax
```
(dos_filep filename)
```
### Parameters

`filename`

The source filename.

### Returns

**T** if filename exists.

**nil** if filename does not exist, or on error.

### Example
```
Command: (dos_filep "C:\\Program Files\\Autocad 2006\\acad.exe")
T

Command: (dos_filep "C:\\Program Files\\Autocad 2006\\drawing1.dwg")
nil
```
