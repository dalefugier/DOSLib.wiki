Replaces certain folder names in a fully qualified path with their associated environment string.
### Syntax
`(dos_unexpandenv path)`
### Parameters
`path`

The path to be unexpanded. The path can contain one or more environment-variable strings in the form: `%variableName%`. For each such reference, the `%variableName%` portion is replaced with the current value of that environment variable. Case is ignored when looking up the environment-variable name. If the name is not found, the `%variableName%` portion is left unexpanded.

| Folder | Environment String |
|:--------|:--------|
| The All Users profile folder | %ALLUSERSPROFILE% |
| The current user's application data folder | %APPDATA% |
| The system name | %COMPUTERNAME% |
| The Program Files folder | %COMPUTERNAME%  |
| The system root folder | %SystemRoot% |
| The system drive letter | %SystemDrive% |
| The current user's profile folder | %USERPROFILE% |
### Returns
The unexpanded path if successful.

**nil** on error.
### Example
```
Command: (dos_unexpandenv "C:\\Users\\Dale\\AppData\\Roaming\\McNeel\Install.log")
"%APPDATA%\\McNeel\Install.log"
```
