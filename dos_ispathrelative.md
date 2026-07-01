Searches a path and determines if it is relative.

### Syntax
```
(dos_ispathrelative path)
```
### Parameters

`path`

A path to search.

### Returns

**T** if the path is relative.

**nil** if the path is not relative, or on error.

### Example
```
Command: (dos_ispathrelative "C:\\Program Files\\AutoCAD 2006\\")
nil

Command: (dos_ispathrelative "..\\..\\drawings\\xrefs\\")
T
```
