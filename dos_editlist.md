Displays a sizeable Windows dialog box with an editable list box. Items can be added or removed from the list, and the order of the list can be changed.

### Syntax
```
(dos_editlist title prompt list)
```
### Parameters

`title`

A string containing the dialog box title.

`prompt`

A string containing the dialog box prompt.

`list`

A list of string values.

### Returns

A list of string items selected from the list if successful. Note, if the list is empty, a list containing a single **nil** symbol is returned.

**nil** on cancel or on error.

### Example
```
Command: (dos_editlist "Edit Items" "Add, remove, or edit items" '("Item1" "Item2" "Item3"))
("Item1" "Item2" "Item3" "NewItem4")
```
