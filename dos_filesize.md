Returns a list containing filenames and sizes in bytes.

### Syntax
```
(dos_filesize filespec)
```
### Parameters

`filespec`

The desired file or files. filespec can contain wildcard characters ("*" and "?"). If filespec is not supplied, it is assumed to be *.*.

### Returns

An association list containing filenames and their corresponding sizes in bytes if successful. Note, file sizes are returned as real numbers.

nil on error.

### Example
```
Command: (dos_filesize "C:\\Program Files\\Autocad 2006\\Support\\*.dwg")
(("chroma.dwg" . 42419.0) ("direct.dwg" . 34704.0) ("overhead.dwg" . 34991.0) ("rm_sdb.dwg" . 35183.0) ("sh_spot.dwg" . 35248.0))
```
