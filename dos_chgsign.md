Reverses the sign of a number.

### Syntax

```text
(dos_chgsign number)
```

### Parameters

`number`

The number to be changed.

### Returns

The number with its sign reversed, if successful.

**nil** on error.

### Example

```text
Command: (dos_chgsign 3.14)
-3.14
Command: (dos_chgsign -3.14)
3.14
```
