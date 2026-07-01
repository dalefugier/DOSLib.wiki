Displays an HTML web page in a sizable dialog box.

### Syntax
```
(dos_htmlbox title address [width height])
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

### Returns

**nil** if successful or on error.

### Example
```
Command: (dos_htmlbox "McNeel" "www.mcneel.com")
nil
```
