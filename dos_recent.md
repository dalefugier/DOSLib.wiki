Adds to or clears the Windows recently used document list.

### Syntax
```
(dos_recent [filename])
```
### Parameters

`filename`

The source filename. If no argument is specified, the recently used document list will be cleared.

### Returns

**nil** if successful or on error.

### Example
```
Command: (dos_recent "C:\\Program Files\\Autocad 2006\\drawing1.dwg")
nil
```
