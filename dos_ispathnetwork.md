Determines whether a path string represents a network resource.

### Syntax
```
(dos_ispathnetwork path)
```
### Parameters

`path`

A path to verify.

### Returns

**T** if the path is a network path.

**nil** if the path is not a network path, or on error.

### Example
```
Command: (dos_ispathnetwork "C:\\Program Files\\AutoCAD 2010\\")
nil

Command: (dos_ispathnetwork "Z:\\Program Files\\AutoCAD 2010\\")
T
```
