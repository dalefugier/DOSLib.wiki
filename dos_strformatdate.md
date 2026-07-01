Returns a formatted string containing a specified date and/or time.

### Syntax
```
(dos_strformatdate format date/time)
```
### Parameters

`format`

A string containing one or more formatting codes. Other characters in the formatting string are copied unchanged to the returned string. The formatting codes are as follows:

| Value | Description |
|:---|:---|
| %a | Abbreviated weekday name |
| %A | Full weekday name |
| %b | Abbreviated month name |
| %B | Full month name |
| %c | Date and time representation appropriate for locale |
| %d | Day of month as decimal number (01 – 31) |
| %H | Hour in 24-hour format (00 – 23) |
| %I | Hour in 12-hour format (01 – 12) |
| %j | Day of year as decimal number (001 – 366) |
| %m | Month as decimal number (01 – 12) |
| %M | Minute as decimal number (00 – 59) |
| %p | Current locale’s A.M./P.M. indicator for 12-hour clock |
| %S | Second as decimal number (00 – 59) |
| %U | Week of year as decimal number, with Sunday as first day of week (00 – 53) |
| %w | Weekday as decimal number (0 – 6; Sunday is 0) |
| %W | Week of year as decimal number, with Monday as first day of week (00 – 53) |
| %x | Date representation for current locale |
| %X | Time representation for current locale |
| %y | Year without century, as decimal number (00 – 99) |
| %Y | Year with century, as decimal number |
| %z or %Z | Time-zone name or abbreviation; no characters if time zone is unknown |
| %% | Percent sign |

The **#** flag may prefix any formatting code. In that case, the meaning of the format code is changed as follows:

| Value | Description |
|:---|:---|
| %#a, %#A, %#b, %#B, %#p, %#X, %#z, %#Z, %#% | # flag is ignored. |
| %#c | Long date and time representation, appropriate for current locale. For example: “Tuesday, March 14, 1995, 12:41:29”. |
| %#x | Long date representation, appropriate to current locale. For example: “Tuesday, March 14, 1995”. |
| %#d, %#H, %#I, %#j, %#m, %#M, %#S, %#U, %#w, %#W, %#y, %#Y | Remove leading zeros (if any). |

`date/time`

A list of numbers specifying the year (1970–3000), month (1–12), and day (1–31). Optionally, the list can contain the hour (0-23), minute (0-59), and second (0-59).

### Returns

A string identifying the date and/or time if successful.

**nil** on error.

### Example
```
Command: (dos_strformatdate "%m/%d/%y" (dos_date))
"11/06/09"

Command: (dos_strformatdate "%A, %B %d, %Y" (dos_getdate "Date"))
"Wednesday, November 11, 2009"
```
