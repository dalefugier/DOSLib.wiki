Calculates the square root.

### Syntax

```text
(dos_sqrt number)
```

### Parameters

`number`

The non-negative number.

### Returns

The square root, if successful.

**nil** on error.

### Example

```text
Command: (dos_sqrt 16)
4
Command: (dos_sqrt -2)
nil
Command: (dos_sqrt (dos_abs -2))
1.41421
```
