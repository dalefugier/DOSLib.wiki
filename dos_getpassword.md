Windows Dialog box equivalent to LISP **getstring** function. The Dialog box displays a password-style edit control.

### Syntax
```
(dos_getpassword title message [default [length]])
```
### Parameters

`title`

A string containing the dialog box title.

`message`

A string containing a message.

`default`

A default string value.

`length`

A maximum character length limit.

### Returns

A string value, if successful.

nil on cancel or on error

### Example
```
Command: (dos_getpassword "Password" "Enter your password")
"password"
```
