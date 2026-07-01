Toggles the state of the <Scroll Lock> key.

### Syntax
```
(dos_scrolllock [T])
```
### Parameters

`T`

If specified, the <Scroll Lock> is turned on. Otherwise, it is turned off.

### Returns

**T** if <Scroll Lock> is turned on.

**nil** if <Scroll Lock> is turned off.

### Example
```
Command: (dos_scrolllock t)
T

Command: (dos_scrolllock)
nil
```
