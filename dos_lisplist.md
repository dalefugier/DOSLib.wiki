Returns a list of loaded LISP files.
### Syntax
```
(dos_lisplist [T])
```
### Parameters
`T`

If specified, fully qualified paths are returned. Otherwise, just the filenames are returned.
### Returns
A list of string identifying the loaded LISP files if successful.

**nil** on error.
### Example
```
Command: (dos_lisplist)
("acetutil.fas" "acetauto.LSP" "acettest.fas" "dwfout.lsp" "acad2000.FAS" "acad2000doc.FAS" "acad.mnl" "acetmain.mnl")
```