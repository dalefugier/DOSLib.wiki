Returns a perpendicular vector. The resulting vector is not unitized.

### Syntax
```
(dos_perpendicularto vector)
```
### Parameters

`vector`

The vector.

### Returns

The perpendicular if successful.

**nil**on error.

### Example
```
Command: (dos_perpendicularto '(1 0))
(0 1)

Command: (dos_perpendicularto '(3 2 1))
(-2 3 0)
```
