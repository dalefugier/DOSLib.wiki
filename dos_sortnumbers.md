Sorts a list of numbers.

### Syntax

```text
(dos_sortnumbers list [ascending])
```

### Parameters

`list`

A list of real or integer values.

`ascending`

Sort the list in either ascending (**T**) or descending (**nil**) order. If omitted, the list is sorted in ascending order.

### Returns

A sorted list if successful.

**nil** on error.

### Example

```text
Command: (dos_sortnumbers '(4 3 6 5 1 2 7 9 8))
(1 2 3 4 5 6 7 8 9)
Command: (dos_sortnumbers '(4 3 6 5 1 2 7 9 8) nil)
(9 8 7 6 5 4 3 2 1)
```
