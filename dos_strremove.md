Removes indicated characters from a string.

### Syntax
```
(dos_strremove string char)
```
### Parameters

`string`

A string.

`char`

The character to remove.

### Returns

The modified string if successful.

**nil** on error.

### Example
```
Command: (dos_strremove "AutoCAD 2006" "A")
"utoCD 2006"
```
