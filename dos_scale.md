Scales a list of numbers. The list can represent 2D and 3D points and vectors.

### Syntax

```text
(dos_scale list scale)
```

### Parameters

`list`

The list of numbers.

`scale`

The scale factor.

### Returns

The scaled list, if successful.

**nil** on error.

### Example

```text
Command: (dos_scale '(1 2 3) 5)
(5 10 15)
```
