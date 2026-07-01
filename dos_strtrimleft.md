Trims leading characters from a string.

### Syntax
```
(dos_strtrimleft string [chars])
```
### Parameters

`string`

A string.

`chars`

A string containing the target characters to be trimmed. All trailing occurrences of characters in `chars`will be trimmed from `string`. If `chars`is not specified, this function removes leading newline, space, and tab characters from string.

### Returns

The modified string if successful.

**nil** on error.

### Example
```
Command: (setq str "****Hockey is the best")
"****Hockey is the best"

Command: (dos_strtrimleft str "*")
"Hockey is the best"

Command: (setq str "\t\tHockey is the best")
"\t\tHockey is the best"

Command: (dos_strtrimleft str)
"Hockey is the best"
```
