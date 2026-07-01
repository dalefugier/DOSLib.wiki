Renames a directory.

### Syntax
```
(dos_rendir old_path new_path)
```
### Parameters

`old_path`

A string containing an existing path.

`new_path`

A string containing a non-existing path.

### Returns

A qualified path containing the new directory name if successful.

**nil** if not successful, or on error.

### Example
```
Command: (dos_rmdir "c:\\temp\\" "c:\\mydrawings")
"c:\\mydrawings"
```
