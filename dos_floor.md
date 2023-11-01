Calculates the floor of a number. The function returns a value representing the largest integer that is less than or equal to the number.

### Syntax

```text
(dos_floor number)
```

### Parameters

`number`

The number.

### Returns

The value representing the largest integer that is less than or equal to the number, if successful.

**nil** on error.

### Example

```text
Command: (dos_floor -1.6)
-2
Command: (dos_floor -1.5)
-2
Command: (dos_floor -1.4)
-2
Command: (dos_floor 1.4)
1
Command: (dos_floor 1.5)
1
Command: (dos_floor 1.6)
1
```
