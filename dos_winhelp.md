Starts Windows Help (Winhelp.exe) and passes additional data that indicates the nature of the help requested by the application.

### Syntax
```
(dos_winhelp filename [index/topic])
```
### Parameters

`filename`

A Windows Help filename.

`index`/`topic`

Either an index number into the help file, or a topic string in the help file (depending on how the help file was designed).

### Returns

**T** if successful.

**nil** on error.

### Example
```
Command: (dos_winhelp "c:\\Program Files\\AutoCAD 2002\\Help\\readme.hlp")
T
```
