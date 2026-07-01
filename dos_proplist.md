Displays a sizeable Windows dialog box with an editable properties list box.

### Syntax
```
(dos_proplist title prompt assoclist)
```
### Parameters

`title`

A string containing the dialog box title.

`prompt`

A string containing the dialog box prompt.

`assoclist`

An association list of string descriptions and their values.

### Returns

The association list with the state values updated to reflect the changed made by the user if successful.

**nil** on cancel or on error.

### Example
```
Command: (setq x '(("Title" . "Floorplan") ("Project" . "Project A")))
(("Title" . "Floorplan") ("Project" . "Project A"))

Command: (dos_proplist "Drawing Properties" "Modify Properties" x)
(("Title" . "Floorplan") ("Project" . "Project B"))
```
