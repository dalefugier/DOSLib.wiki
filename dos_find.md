Recursively searches for instances of a file or files. The function is very similar the command prompt's **DIR /S** command.

### Syntax
```
(dos_find [filespec [format]])
```
### Parameters

`filespec`

The desired file or files. filespec can contain wildcard characters ("*" and "?"). If filespec is not specified, all files (*.*) in the current directory and in all subdirectories are returned.

`format`

The format of the filenames returned. The default value is 0. The allowable values are as follows:

| Value | Description |
|:---|:---|
| 0 | None. |
| 1 | Sorted alphabetically, ascending. |
| 2 | Sorted alphabetically, descending. |
| 3 | Sorted by date, ascending. |
| 4 | Sorted by date, descending. |
| 5 | Sorted by size, ascending. |
| 6 | Sorted by size, descending. |

### Returns

A list of fully qualified filenames if successful.

**nil** on error.

### Example
```
Command: (dos_find "C:\\Program Files\\Autocad 2006\\b*.dwg")
("C:\\Program Files\\Autocad 2006\\Express\\brkline.dwg" "C:\\Program Files\\Autocad 2006\\Help\\Tutorials\\createTransmittal\\Brush Roller.dwg" "C:\\Program Files\\Autocad 2006\\Help\\Tutorials\\PlaceView\\Building Elevations.dwg" "C:\\Program Files\\Autocad 2006\\Help\\Tutorials\\sheetListTable\\Base Plate.dwg" "C:\\Program Files\\Autocad 2006\\Sample\\DesignCenter\\Basic Electronics.dwg" "C:\\Program Files\\Autocad 2006\\Sample\\Sheet Sets\\Architectural\\Res\\Building Section.dwg" "C:\\Program Files\\Autocad 2006\\Sample\\Blocks and Tables - Imperial.dwg" "C:\\Program Files\\Autocad 2006\\Sample\\Blocks and Tables - Metric.dwg")
```
