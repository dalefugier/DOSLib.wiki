Displays a date selection dialog box.

### Syntax
```
(dos_getdate title [date])
```
### Parameters

`title`

A string containing the dialog box title.

`date`

A list of numbers specifying the year (1970–3000), month (1–12), and day (1–31) to select. Of omitted, the current date is selected.

### Returns

A list of numbers identifying the selected year, month, and day if successful.

**nil** on cancel or on error

### Example

Command: (dos_getdate "Select Date")

(2009 11 2)
