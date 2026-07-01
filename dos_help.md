Displays the DOSLib HTML help file.

### Syntax
```
(dos_help [function])
```
### Parameters

`function`

The name of the function to display help on. If omitted, the table of contents will be displayed.

### Returns

**nil** on success or on error.

### Example
```
Command: (dos_help)
nil

Command: (dos_help "dos_dir")
nil
```
