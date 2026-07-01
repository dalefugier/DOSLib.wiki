Tests a given string to determine if it conforms to a valid URL format.

### Syntax
```
(dos_ispathurl path)
```
### Parameters

`path`

The string to be validated.

### Returns

**T** if the path conforms to a valid URL format.

**nil** if the path does not conforms to a valid URL format, or on error.

### Example
```
Command: (dos_ispathurl "C:\\Program Files\\AutoCAD 2006\\")
nil

Command: (dos_ispathurl "http://www.mcneel.com")
T
```
