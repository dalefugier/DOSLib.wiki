Displays a multi-threaded Windows bitmap splash screen.

### Syntax
```
(dos_splash filename duration [T])
```
### Parameters

`filename`

The filename of the bitmap to display. The allowable file types are as follows:

| Value | Description |
|:---|:---|
| BMP | Windows Bitmap |
| JPG | JFIF Compliant |
| GIF | Compuserve Graphics Interchange |
| PNG | Portable Network Graphics |

`duration`

The duration time in seconds.

`T`

If specified, the user can dismiss the splash screen by pressing a key or clicking the mouse.

### Returns

**nil** if successful or on error

### Examples
```
Command: (dos_splash "mylogo.bmp" 10)
nil
```
