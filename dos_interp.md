Performs an interpolation between two numbers.

### Syntax

```text
(dos_interp min max t [mode])
```

### Parameters

`min`

The minimum value in the range.

`max`

The maximum value in the range.

`t`

The normalized value (ranging between 0 and 1) between `min` and `max`. Values of outside this range result in extrapolation.

`mode`

The interpolation method to use.

| Method | Description |
| ---- | ---- |
| 0 (default)     |  Linear    |
| 1    |  Cosine    |
| 2    |   Smooth step   |
| 3    |   Acceleration   |
| 4    |   Deceleration|

### Returns

**T** if the vector is a zero vector.

**nil** on error.

### Example

```text
Command: (dos_zerop '(0 0 0))
T
Command: (dos_zerop '(0 0 0.00001))
nil
```
