Replaces certain folder names in a fully qualified path with their associated environment string.
### Syntax
`(dos_unexpandenv path)`
### Parameters
`path`

The path to be unexpanded. The path can contain one or more environment-variable strings in the form: `%variableName%`. For each such reference, the `%variableName%` portion is replaced with the current value of that environment variable. Case is ignored when looking up the environment-variable name. If the name is not found, the `%variableName%` portion is left unexpanded.
### Returns
The unexpanded path if successful.

**nil** on error.
### Example
```
Command: (dos_unexpandenv "C:\\Users\\Dale\\AppData\\Roaming\\McNeel\Install.log")
"%APPDATA%\\McNeel\Install.log"
```
