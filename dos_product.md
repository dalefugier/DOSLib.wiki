Multiplies numbers, including lists of numbers, and returns the product.

### Syntax
```
(dos_product number0 ...)
(dos_product list0 ...)
```
### Parameters

`number0 ...`

A series of numbers.

`list0`

The series of numeric lists.

### Returns

The product, if successful.

**nil** on error.

### Example
```
Command: (dos_product 50 2 5)
500

Command: (dos_product '(50 2 5))
500

Command: (dos_product '(50 25) '(2 5))
(100 125)
```
