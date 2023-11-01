Calculates the floating-point remainder of x/y.

### Syntax

```text
(dos_fmod numerator denominator)
```

### Parameters

`numerator`

The numerator.

`denominator`

The denominator.

### Returns

The floating point remainder, if successful.

**nil** on error.

### Example

```text
Command: (dos_fmod 5.3 2)
1.3
Command: (dos_fmod 18.5 4.2)
1.7
```
