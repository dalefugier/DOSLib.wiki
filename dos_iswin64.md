Determines if AutoCAD is running on a 64-bit version of Windows, such as Windows XP x64 or Windows Vista x64. This function **does not** determine if you are running a 64-bit version of AutoCAD.

### Syntax
```
(dos_iswin64)
```
### Returns

**T** if Windows is a 64-bit version.

**nil** otherwise.

### Example
```
Command: (dos_iswin64)
T
```
