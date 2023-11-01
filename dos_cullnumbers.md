Culls, or removes, duplicate values from a list of numbers.

### Syntax

```text
(dos_cullnumbers list [tolerance])
```

### Parameters

`list`

A list of real or integer values.

`tolerance`

The culling tolerance. If omitted, a tolerance of 1.0e-12 is used.

### Returns

A culled list if successful.

**nil** on error.

### Example

```text
Command: (dos_cullnumbers '(3 8 4 8 2 3 9 5 8))
(3 8 4 2 9 5)
```
