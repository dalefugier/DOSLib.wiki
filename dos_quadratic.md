Find solutions of a quadratic equation. A quadratic equation is a polynomial equation of the second degree. The general form is `ax² + bx + c = 0`, where `x` represents a variable, and a, b, and c, constants, with a ≠ 0. (If a = 0, the equation becomes a linear equation.)

### Syntax
```
(dos_quadratic a b c)
```
### Parameters

`a`

The a coefficient.

`b`

The b coefficient.

`c`

The c coefficient.

### Returns

The list containing the results of the calculation, where:

| Element | Description |
|:---|:---|
| 0 | A status code:<br>0: successful - two distinct real roots (r0 < r1)<br>1: successful - one real root (r0 = r1)<br>2: successful - two complex conjugate roots (r0 +/- (r1)*sqrt(-1))<br>-1: failure - a = 0, b != 0 (r0 = r1 = -c/b)<br>-2: failure - a = 0, b = 0, c != 0 (r0 = r1 = 0.0)<br>-3: failure - a = 0, b = 0, c = 0 (r0 = r1 = 0.0) |
| 1 | r0 (root) |
| 2 | r1 (root) |

**nil** on error.

### Example
```
Command: (dos_quadratic 1 -3 -4)
(0 -1 4)
```
