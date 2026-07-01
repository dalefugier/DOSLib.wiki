Displays a popup tray window similar to the MSN Messenger style notification window.

### Syntax
```
(dos_traywnd title text width height [operation [duration]])
```
### Parameters

`title`

The title of the popup window.

`text`

The popup window text.

`width`

The width of the popup window in pixels.

`height`

The height of the popup window in pixels.

`operation`

The operation to run if the user clicks on either the title or the window text.

`duration`

The duration time in milliseconds.

### Returns

**nil** if successful or on error

### Examples
```
Command: (dos_traywnd "DOSLib" "To check for updates\nclick here!" 200 100 "www.mcneel.com")
nil
```
