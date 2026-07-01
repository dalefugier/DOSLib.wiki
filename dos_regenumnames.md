Enumerates the value names in a specified key in the Windows Registry.

**WARNING**: Using registry functions incorrectly can cause serious problems that may require you to reinstall your operating system. Use the registry functions carefully.

### Syntax
```
(dos_regenumnames hive key)
```
### Parameters

`hive`

The registry hive. Valid values include:

| Hive |
|:---|
| HKEY_CURRENT_USER |
| HKEY_LOCAL_MACHINE |
| HKEY_USERS |
| HKEY_CURRENT_CONFIG |
| HKEY_CLASSES_ROOT |
| HKEY_PERFORMANCE_DATA |
| HKEY_DYN_DATA |

`key`

The registry key to enumerate.

### Returns

A list of value names if successful.

**nil** on error.

### Examples
```
Command: (dos_regenumnames "HKEY_CURRENT_USER" "Software\\Autodesk\\AutoCAD\\R16.2")
("CurVer")

Command: (dos_regenumnames "HKEY_CURRENT_USER" "Software\\Autodesk\\AutoCAD\\R16.2\\ACAD-4001:409")
("LocalRootFolder" "RoamableRootFolder" "" "NFWFile" "LaunchNFW" "AutoMigrate")
```
