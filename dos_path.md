Returns a list describing the current search path for executable programs as specified by the PATH environment variable.

### Syntax
```
(dos_path)
```
### Returns

A list containing each directory found in the PATH environment variable if successful.

**nil** on error.

### Example
```
Command: (dos_path)
("C:\\WINDOWS\\system32" "C:\\WINDOWS" "C:\\WINDOWS\\System32\\Wbem" "C:\\Program Files\\Microsoft SDK\\Bin\\." "C:\\Program Files\\Microsoft SDK\\Bin\\WinNT\\." "C:\\Program Files\\Common Files\\Autodesk Shared\\" "C:\\Program Files\\Rational\\common" "C:\\Program Files\\Microsoft Visual Studio 8\\" "C:\\Program Files\\Microsoft Visual Studio 8\\VC\\bin")
```
