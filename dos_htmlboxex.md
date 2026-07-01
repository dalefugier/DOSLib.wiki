Displays an HTML web page in a modeless, sizable dialog box.

### Syntax
```
(dos_htmlboxex title address [width height])
(dos_htmlboxex T)
(dos_htmlboxex )
```
### Parameters

`title`

A string containing the dialog box title.

`address`

A web address (URL) or a path to an HTML-formatted file.

`width`

An optional dialog box width.

`height`

An optional dialog box height.

`T`

Closes the dialog box.

### Returns

Returns **nil** when initializing and closing the dialog box.

When checking the open status, it return **T** if the dialog box is open, otherwise, **nil** is returned.

### Example
```
Command: (dos_htmlboxex "McNeel" "www.mcneel.com")
nil
```
