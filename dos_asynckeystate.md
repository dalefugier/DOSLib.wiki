Determines whether a key is up or down at the time the function is called, and whether the key was pressed after a previous call to **dos_asynckeystate**. For more information, see MSDN for information on the [GetAsyncKeyState](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getasynckeystate) Windows API function.
### Syntax
```
(dos_asynckeystatetitle vKey)
```
### Parameters
`vKey`

The virtual-key code. For more information, see [Virtual Key Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).
### Returns
If the function succeeds, the return value specifies whether the key was pressed since the last call to **dos_asynckeystate**, and whether the key is currently up or down. If the most significant bit is set, the key is down, and if the least significant bit is set, the key was pressed after the previous call to **dos_asynckeystate**.
### Examples
```
Command: (setq rc (dos_asynckeystate 32)))
"C:\\Program Files\\AutoCAD 2010\\Sample\\A-01.dwg"
```