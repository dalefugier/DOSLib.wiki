Toggles the state of the Windows hourglass cursor.

### Syntax
```
(dos_waitcursor [T])
```
### Parameters

`T`

If specified, the hourglass cursor is turned on. Otherwise, it is turned off.

### Returns

**T** if the hourglass was turned on.

**nil** if the hourglass is turned off.

### Example
```
Command: (dos_waitcursor t)
T

Command: (dos_waitcursor)
nil
```
