Returns the list of installed Windows printers. These printers were installed through the Windows Control Panel.

### Syntax
```
(dos_printers)
```
### Returns

A list strings identifying the installed Windows printers if successful

**nil** on error.

### Example
```
Command: (dos_printers)
("HP LaserJet 8100 Series PCL 6" "hp LaserJet 1300 PCL 6" "HP DeskJet 935C" "HP Color LaserJet 4500")
```
