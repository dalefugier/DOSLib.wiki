Sorts a list of strings, reals or integers. Sorting of string is case-sensitive.

### Syntax
```
(dos_sortlist list)
```
### Parameters

`list`

A list of string, real or integer values.

### Returns

A sorted list if successful.

**nil** on error.

### Example
```
Command: (dos_sortlist '(4 3 6 5 1 2 7 9 8))
(1 2 3 4 5 6 7 8 9)

Command: (dos_sortlist (dos_dir "*.dwg"))
("1st floor architectural.dwg" "1st floor electrical.dwg" "1st floor lighting.dwg" "1st floor plan.dwg" "1st floor.dwg" "Campus.dwg" "City base map.dwg" "City map.dwg" "City skyway map.dwg" "Colorwh.dwg" "Db_samp.dwg" "EXPO98 base.dwg" "EXPO98 maps.dwg" "Elevation.dwg" "Expo Headquarters model.dwg" "Lineweights.dwg" "MKMPlan.dwg" "Oceanarium.dwg" "Opera.dwg" "Plot Screening and Fill Patterns.dwg" "R300-20.dwg" "Single cavity mold.dwg" "Tablet 2000.dwg" "Truck model.dwg" "TrueType.dwg" "Watch.dwg" "Wilhome.dwg")
```
