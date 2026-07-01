Screen capture utility.

### Syntax
```
(dos_printscrn filename [mode [prompt]])
```
### Parameters

`filename`

The name of the bitmap file to create, or **nil** to copy the screen capture to the Windows Clipboard. The allowable file types are as follows:

| Value | Description |
|:---|:---|
| BMP | Windows Bitmap |
| JPG | JFIF Compliant |
| GIF | Compuserve Graphics Interchange |
| TIF | Tagged Image File Format |
| PNG | Portable Network Graphics |

`mode`

The screen capture mode. The allowable file types are as follows:

| Value | Description |
|:---|:---|
| 0 (Default) | Capture the primary display. |
| 1 | Capture the AutoCAD main window. |
| 2 | Capture the AutoCAD document window. |
| 3 | Capture the foreground-most window. |
| 4 | Capture a user-defined region. |

`prompt`

A string to be displayed to prompt the user when in user-defined region capture mode.

### Returns

A string identifying the created bitmap file if successful.

**nil** on error.

### Example
```
Command: (dos_printscrn "C:\\test.bmp")
"C:\\test.bmp"
```
