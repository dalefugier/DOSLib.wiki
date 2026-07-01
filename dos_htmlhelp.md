Starts HTML Help (HH.exe) and passes additional data that indicates the nature of the help requested by the application.

### Syntax
```
(dos_htmlhelp filename [index/topic])
```
### Parameters

`filename`

An HTML Help filename.

`index`/`topic`

Either an index number into the help file, or a topic string in the help file (depending on how the help file was designed).

### Returns

**nil** successful or on error.

### Example
```
Command: (dos_htmlhelp "C:\\Program Files\\AutoCAD 2006\\help\\readme.chm")
nil
```
