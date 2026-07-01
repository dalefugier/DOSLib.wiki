Toggles the state of the <Num Lock> key.

### Syntax
```
(dos_numlock [T])
```
### Parameters

`T`

If specified, the <Num Lock> is turned on. Otherwise, it is turned off.

### Returns

**T** if <Num Lock> is turned on.

**nil** if <Num Lock> is turned off.

### Example
```
Command: (dos_numlock t)
T

Command: (dos_numlock)
nil
```
