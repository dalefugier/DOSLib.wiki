Adds, replaces, or removes the file extension to the end of a path string.

### Syntax
```
(dos_pathextension path [extension])
```
### Parameters

`path`

A path to manipulate.

`extension`

If not specified, the file extension will be removed. Otherwise, the specified file extension will replace the existing one. If a file extension does not exist, one will be added.

### Returns

The modified path string if successful.

**nil** on error.

### Example
```
Command: (dos_pathextension "C:\\Program Files\\AutoCAD 2006\\acad.exe")
"C:\\Program Files\\AutoCAD 2006\\acad"

Command: (dos_pathextension "C:\\Program Files\\AutoCAD 2006\\acad" ".exe")
"C:\\Program Files\\AutoCAD 2006\\acad.exe"

Command: (dos_pathextension "C:\\Program Files\\AutoCAD 2006\\acad.exe" ".xyz")
"C:\\Program Files\\AutoCAD 2006\\acad.xyz"
```
