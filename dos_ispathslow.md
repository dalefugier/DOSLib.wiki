Determines whether a file path is a high-latency network connection.

### Syntax
```
(dos_ispathslow path)
```
### Parameters

`path`

A path to verify.

### Returns

**T** if the path is slow.

**nil** if the path is not slow, or on error.

### Example
```
Command: (dos_ispathslow "C:\\Program Files\\AutoCAD 2010\\")
nil

Command: (dos_ispathslow "Z:\\RemoteUsers\\Data\\")
T
```
