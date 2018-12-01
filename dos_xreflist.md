Returns a list of externally referenced drawing files.
### Syntax
```
(dos_xreflist [filename])
```
### Parameters
`filename`

An AutoCAD drawing filename. If not specified, the externally referenced drawing files within the current drawing are returned.
### Returns
A list of drawing file names if successful.

**nil** if not successful or on error.
### Example
```
Command: (dos_xreflist)
("C:\\Program Files\\AutoCAD 2010\\Drawing1.dwg" "C:\\Program Files\\AutoCAD 2010\\Drawing2.dwg")
 Command: (dos_xreflist "C:\\Program Files\\AutoCAD 2010\\Sample\\1st floor.dwg")
("1st floor plan.dwg" "1st floor architectural.dwg" "1st floor electrical.dwg" "1st floor lighting.dwg")
```