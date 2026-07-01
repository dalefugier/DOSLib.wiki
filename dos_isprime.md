Determines if an integer is a prime number.

### Syntax
```
(dos_isprime number)
```
### Parameters

`number`

The integer to test.

### Returns

**T** if `number` is prime.

**nil** if `number` is not prime or on error.

### Example
```
Command: (dos_isprime 7)
T

Command: (dos_isprime 10)
nil
```
