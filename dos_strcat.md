Returns a string that is the concatenation of multiple strings.

### Syntax
```
(dos_strcat [string [string] ... ])
```
### Parameters

`string`

A string.

### Returns

A concatenated string if successful. If string supplied, a zero-length string is returned.

**nil** on error.

### Example
```
Command: (dos_strcat "Hockey " "is " "the " "best.")
"Hockey is the best."
```
