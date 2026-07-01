Toggles the state of the <Caps Lock> key.

### Syntax
```
(dos_capslock [T])
```
### Parameters

`T`

If specified, the <Caps Lock> is turned on. Otherwise, it is turned off.

### Returns

**T** if <Caps Lock> is turned on.

**nil** if <Caps Lock> is turned off.

### Example
```
Command: (dos_capslock t)
T

Command: (dos_capslock)
nil
```
