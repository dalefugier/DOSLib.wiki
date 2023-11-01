Calculates the dot product of two 2D or two 3D vectors.

### Syntax

```text
(dos_dotproduct vector1 vector2)
```

### Parameters

`vector1 `

The first vector.

`vector2`

The second vector.

### Returns

The dot product, if successful.

**nil** on error.

### Example

```text
Command: (dos_dotproduct '(1 0) '(0.70710 0.70710))
0.7071
Command: (dos_dotproduct '(1 0 0) '(0 0 1))
0
```
