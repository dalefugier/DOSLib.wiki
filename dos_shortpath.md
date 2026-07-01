Converts a long path name to a short path name.

### Syntax
```
(dos_shortpath path)
```
### Parameters

`path`

A string containing a qualified, long path.

### Returns

A string containing a qualified, short path if successful.

**nil** on error.

### Example
```
Command: (setq x (dos_shortpath "C:\\Program Files\\AutoCAD 2006\\"))
"C:\\PROGRA~1\\AUTOCA~1\\"

Command: (dos_longpath x)
"C:\\Program Files\\AutoCAD 2006\\"
```
