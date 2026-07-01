Returns or sets the demand-loading method used by DOSLib.

### Syntax
```
(dos_demandload [val])
```
### Parameters

`val`

If **T** is specified, DOSLib will load on AutoCAD startup. If **nil** is specified, DOSLib will load on command invocation. If no argument is specified, the current demand load state is returned.

### Returns

**T** if demand-loading at startup.

**nil** if command invocation, or on error.

### Example
```
Command: (dos_demandload T)
T

Command: (dos_demandload)
T
```
